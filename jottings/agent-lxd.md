# 随记：借助 LXD 控制网络，使用闭源 Agent 工具

正在施工……

## 想法

Claude Code, CodeX, Google Antigravity...

使用 LXD 容器承载一个透明 PROXY。

<!-- 为什么不直接在宿主机上配置路由规则？ -->

## 原理

nft 放行这些数据包:
- 来自其他网卡
- 源在

<!-- TODO -->

DNS

设计细节

~~将网络策略与 gost 主进程解耦，写成单独的 unit，放在网络配置之前执行。~~

## 准备

准备一个 SOCKS5 代理，需要确保域名由远端代理解析。下文假设其运行在 127.0.0.1:7890。

宿主机安装 Canonical LXD

<!-- TODO -->

## 网桥配置

创建网桥 lxdbr0：开启 ipv4，关闭 ipv6。

```yaml
name: lxdbr0
type: bridge
config:
  ipv4.address: auto
  ipv6.address: none
```

创建网桥 lxdbr1：关闭 ipv4 和 ipv6，确保宿主机没有 IP 地址。

```yaml
name: lxdbr1
type: bridge
config:
  ipv4.address: none
  ipv6.address: none
```

## proxy 容器配置

### 创建容器

- 镜像: Debian trixie (default)
- 网卡 eth0: lxdbr0, IP 10.163.146.228
- 网卡 eth1: lxdbr1, IP 10.124.41.1/24 (稍后配置)

```yaml
name: proxy-e7b79d02
type: container
profiles:
  - default
source:
  type: image
  certificate: ''
  fingerprint: 3a946b7aa4c7bbac9be6c4cedb94dff9b066398ad0b9f1cfd385553e21ec7816
  allow_inconsistent: false
devices:
  eth0:
    type: nic
    network: lxdbr0
    ipv4.address: 10.163.146.228
  eth1:
    type: nic
    network: lxdbr1
config: {}
```

进入容器：

```console
user@host:~$ lxc exec proxy-e7b79d02 -- bash
root@proxy-e7b79d02:~# 
```

### 前置条件

#### 检查网络状态

```console
# ip a  # 确认目标网卡: eth0, eth1
# ls -lah /etc/systemd/network  # 查看已有配置文件
```

确认是 systemd-networkd 在管理网络：

```console
# systemctl is-active systemd-networkd
active
```

检查是谁在管理防火墙。如果没人管理，把 nftables 拉起来。

```console
# systemctl enable --now nftables
```

#### 检查名称占用

假设要创建的 ip 表为 152，创建的 nft 表名为 gost-gateway，gost 监听 0.0.0.0:5613。

<details>
<summary>查看已有 ip 表, 已有 nft 表与端口占用状态</summary><p></p>

如果是空容器，不太可能撞上。

```console
# ip route show table all  # 查看所有 ip 表
# nft list tables  # 查看所有 family 的表名
# sudo ss -tulnp | grep ':5613'  # 查看 5613 端口占用状态
```

</details><p></p>

#### 检查 IP 转发状态

需要确保 IPv4 及 IPv6 转发均处于关闭状态。

```console
# sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 0
# sysctl net.ipv6.conf.eth1.forwarding
net.ipv6.conf.eth1.forwarding = 0
```

<details>
<summary>关闭 IP 转发</summary><p></p>

[sysctl.d(5) - Linux manual](https://man7.org/linux/man-pages/man5/sysctl.d.5.html)

先看是不是容器内的配置文件导致的。

```console
# grep -R "ip_forward" /etc /run/sysctl.d /usr/local/lib/sysctl.d /usr/lib/sysctl.d 2>/dev/null
```

如果有，覆盖配置或者去改原文件，重启后观察。

如果没有，先看一下哪些服务会在开机时被拉起来，以及他们有没有写转发配置；再看一下 IP 转发是不是被 cloud-init 配置了。

如果都没有，并且容器中仅开启了 IPv4 转发，IPv6 未开启，那么我要说答案了：它和 netns (network namespace, 网络命名空间) 有关。

[Documentation for /proc/sys/net/ - The Linux Kernel documentation](https://docs.kernel.org/admin-guide/sysctl/net.html#devconf-inherit-init-net)

LXD 在创建网桥时，会将宿主的 `net.ipv4.ip_forward` 配置为 1 ([driver_bridge.go](https://github.com/canonical/lxd/blob/main/lxd/network/driver_bridge.go))。内核在创建容器 netns 时，会按默认策略将 init_net (即宿主机所在的 netns) 的一整套 IPv4 devconf 复制进新 netns，包括 forwarding。

如果出现这种情况，在 LXD 配置项中覆盖即可。离开容器，在宿主机终端执行：

```console
$ lxc config set proxy-e7b79d02 linux.sysctl.net.ipv4.ip_forward 0
$ lxc restart proxy-e7b79d02  # 重启容器
$ lxc exec proxy-e7b79d02 -- sysctl net.ipv4.ip_forward  # 查看应用情况
net.ipv4.ip_forward = 0
```

</details><p></p>

### 安装依赖

- nftables: 提供 nft 命令，用于加载路由规则。
- gost: 用于透明 TCP 代理。需要根据架构选择合适的预编译二进制文件。

```console
# apt update && apt install nftables curl
# curl -fsSL -o /tmp/gost.tar.gz https://github.com/go-gost/gost/releases/download/v3.3.3/gost_3.3.3_linux_amd64v3.tar.gz
# tar -xzf /tmp/gost.tar.gz -C /usr/local/bin gost
# gost -V  # 验证
```

### 准备文件

```text
/etc/gost-gateway/
├── gost.yml               # gost 服务配置
└── nft-gost-gateway.conf  # eth1 nft 规则
/etc/systemd/network
└── eth1.network           # eth1 静态 IP 与本地投递
/etc/systemd/system/
└── gost-proxy.service     # 运行 gost 进程
```

```console
# mkdir -p /etc/gost-gateway /usr/local/libexec/gost-gateway
```

#### eth1 网络配置

eth1.network
- 为 eth1 配置静态 IP 地址。
- 配置策略路由，将来自 eth1 的所有包投递到本地。

见 [systemd-networkd](../notes/linux/system-management/network.md#systemd-networkd)。

写 `/etc/systemd/network/eth1.network`：

```ini
[Match]
Name=eth1

[Network]
Address=10.124.41.1/24

[RoutingPolicyRule]
IncomingInterface=eth1
Table=152

[Route]
Destination=0.0.0.0/0
Type=local
Table=152
```

#### eth1 防火墙

gost-gateway nftables 规则
- 在路由决策前，处理来自 eth1 的入向流量：对源地址属于特定网段、且目的地址不是本机的包，做 TPROXY (不改写 IP 地址)，交给 gost 的监听端口 5613；其余丢掉。
- 丢弃从 eth0 进入且目的端口为 5613 的流量，防止 gost 的 TPROXY 监听端口被外部直接访问。
- 防御性地丢弃全部转发流量。

写 `/etc/gost-gateway/nft-gost-gateway.conf`：

```text
#!/usr/sbin/nft -f
# /etc/gost-gateway/nft-gost-gateway.conf

table inet gost-gateway {
  # prerouting: eth1 only. IPv4 TCP from 10.124.41.0/24, except traffic to the
  # gateway itself, is TPROXY'd to :5613. All other eth1 traffic (foreign
  # source, gateway IP, IPv6, non-TCP) is dropped. Other interfaces are
  # untouched.
  chain prerouting {
    type filter hook prerouting priority mangle;
    iifname != eth1 return
    ip saddr != 10.124.41.0/24 drop
    ip daddr 10.124.41.1 drop
    ip protocol tcp tproxy ip to :5613 accept
    drop
  }

  # input: drop inbound traffic arriving on eth0 that is destined for the gost
  # TPROXY port 5613.
  chain input {
    type filter hook input priority filter; policy accept;
    iifname "eth0" tcp dport 5613 drop
  }

  # forward: Defensively drop all forwarded packets.
  chain forward {
    type filter hook forward priority filter; policy drop;
  }
}
```

在 `/etc/nftables.conf` 末尾追加 include：

```console
# printf '\ninclude "/etc/gost-gateway/nft-gost-gateway.conf"\n' | tee -a /etc/nftables.conf >/dev/null
```

#### gost

写 `/etc/gost-gateway/gost.yml`：

```yaml
# /etc/gost-gateway/gost.yml

services:
  - name: tcp-transparent
    addr: ":5613"
    handler:
      type: red
      chain: socks5-out
      metadata:
        tproxy: true
    listener:
      type: red
      metadata:
        tproxy: true

chains:
  - name: socks5-out
    hops:
      - name: hop-0
        nodes:
          - name: proxy
            addr: "127.0.0.1:7890"
            connector:
              type: socks5
```

写 `/etc/systemd/system/gost-proxy.service`：

```ini
[Unit]
Description=gost transparent SOCKS5 gateway for lxdbr1
Requires=nftables.service
After=nftables.service

[Service]
Type=simple
ExecStart=/usr/local/bin/gost -C /etc/gost-gateway/gost.yml
Restart=on-failure
RestartSec=3
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

</details><p></p>

### 应用更改

应用网络配置：

```console
# systemctl restart systemd-networkd  # 加载网络配置
# ip rule show | grep 152  # 查看策略路由规则
32765:  from all iif eth1 lookup 152 proto static
# ip route show table 152  # 查看路由表条目
local default dev eth1 proto static scope host
```

应用防火墙：

```console
# systemctl reload nftables  # 加载防火墙
# nft list table inet gost-gateway >/dev/null && echo nft-ok  # 检查防火墙应用情况
nft-ok
```

拉起 gost 进程：

```console
# systemctl daemon-reload
# systemctl enable --now gost-proxy.service
# systemctl is-active gost-proxy
active
```

重启：

```console
root@proxy-e7b79d02:~# reboot
user@host:~$ lxc exec proxy-e7b79d02 -- bash
root@proxy-e7b79d02:~# 
```

再次检查三者运行状态。

## agent 容器/虚拟机 配置

### 创建容器

- 名称: agent-f0f3d9a7
- 网卡 eth0: lxdbr1, IP 10.124.41.57 (稍后配置)

其余随意。

<details>
<summary>示例配置</summary><p></p>

以 Debian trixie (default) 容器镜像为例

```yaml
name: agent-f0f3d9a7
type: container
profiles:
  - default
source:
  type: image
  certificate: ''
  fingerprint: 3a946b7aa4c7bbac9be6c4cedb94dff9b066398ad0b9f1cfd385553e21ec7816
  allow_inconsistent: false
devices:
  eth0:
    type: nic
    network: lxdbr1
config: {}
```

</details><p></p>

进入容器：

```console
user@host~$ lxc exec agent-f0f3d9a7 -- bash
root@agent-f0f3d9a7:~# 
```

容器出口只允许 TCP 连接，且全量走远端代理。没有 UDP, IMCP 等，DNS 解析需要费些心思。

### 配置静态 IP 地址

配置静态 IP 地址为 10.124.41.57/24，网关 10.124.41.1，不配置 DNS 服务器。

<details>
<summary>networkd 示例</summary><p></p>

```console
# systemctl is-active systemd-networkd  # 确认是 networkd 在管理网络
active
# ls -lah /etc/systemd/network  # 查看已有配置文件
# vim /etc/systemd/network/eth0.network  # 创建或编辑配置文件
```

```ini
[Match]
Name=eth0

[Network]
Address=10.124.41.57/24
Gateway=10.124.41.1
```

```console
# networkctl reload  # 应用配置
```

</details><p></p>

### IPv6

已经从外面挡掉了。如果觉得乱或者不希望回退，可以手动关闭。

<details>
<summary>方法</summary><p></p>

写 `/etc/sysctl.d/99-disable-ipv6.conf`：

```ini
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
```

应用配置：

```console
# sysctl --system
```

</details><p></p>

### TCP + TLS 测试

```console
# timeout 10 openssl s_client -connect 1.1.1.1:443 -servername one.one.one.one -brief </dev/null
...
Verification: OK
```

### 配置 DNS

建议使用 DoT (DNS-over-TLS)。

> DoT 容易被运营商封锁。这需要你的远端是干净的。

下面以 systemd-resolved 为例，配置 DoT。

先确认 systemd-resolved 接管 DNS 查询：

```console
# readlink -f /etc/resolv.conf  # 确认 DNS 查询发给本地 stub
/run/systemd/resolve/stub-resolv.conf
# systemctl is-active systemd-resolved  # 确认 resolved 正在运行
active
```

配置 DoT：

```console
# mkdir -p /etc/systemd/resolved.conf.d
# vim /etc/systemd/resolved.conf.d/99-dot.conf  # 写配置文件
```

```ini
[Resolve]
DNS=1.1.1.1#one.one.one.one  # Not a comment
DNSOverTLS=yes
Domains=~.
```

应用：

```console
# systemctl restart systemd-resolved && resolvectl flush-caches
# resolvectl status  # 查看 resolved 状态
...
# resolvectl query one.one.one.one  # 测试 DNS 解析
one.one.one.one: 1.1.1.1
...
```

### 检查网络环境

```console
# curl -4 ipinfo.io; echo  # 查看出口 IPv4
# curl -6 ipinfo.io; echo  # 查看出口 IPv6
# curl -sS -o /dev/null -w '%{http_code}\n' https://www.google.com/  # 检查 HTTPS 连通性
200

# dig +short whoami.akamai.net  # 记下结果
x.x.x.x
# curl -4 -sS https://ipinfo.io/x.x.x.x/json; echo  # 填进去, 初步检查 DNS 泄漏
```

<!-- TODO -->
