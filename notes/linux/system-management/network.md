# 网络

## 静态 IP 地址
切到 DHCP，看当前配置：
- 查看连接状态：`ip addr show`，记下网卡名。
- 查看网关：`ip route`，记下网关。它是紧跟在 `via` 后面的那个地址。

假设：
- 目标网卡是 `eth0`
- 所在网段是 `192.168.1.0/24`
- 网关是 `192.168.1.1`
- 静态 IP 地址是 `192.168.0.100`

需要先确认是谁在管理网络。

### ifupdown
1. 条件
```bash
systemctl status networking # Active
```

2. 配置
```bash
sudo cp /etc/network/interfaces{,.bak}
sudo vim /etc/network/interfaces
```

```
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.168.1.100/24
    gateway 192.168.1.1
    dns-nameservers 192.168.1.1
```

3. 应用
```bash
sudo ifdown eth0
sudo ifup eth0
ip a # 检查
```

### Netplan (Ubuntu 18.04+)
1. 条件
```bash
sudo netplan status --all # 查看 Netplan 状态
```

2. 配置 Netplan
```bash
ls /etc/netplan/ # 查看已有配置
sudo vim /etc/netplan/01-netcfg.yaml
```

```yaml
network:
  version: 2
  ethernets:
    eth0: # Network adapter
      dhcp4: no
      addresses:
        - 192.168.1.100/24 # IP address / prefix length
      routes:
        - to: default
          via: 192.168.1.1 # Gateway
      nameservers:
        addresses:
          - 1.1.1.1 # DNS server
          - 1.0.0.1

```

```bash
sudo chmod 600 /etc/netplan/01-netcfg.yaml # 修改权限
```

3. 应用配置
```bash
sudo netplan apply
```

### systemd-networkd

[systemd.network(5) - freedesktop](https://www.freedesktop.org/software/systemd/man/latest/systemd.network.html)

> 所有 .network 主配置文件集中合并后按字典序处理。第一个匹配某接口的 .network 文件生效，之后匹配的文件全部忽略。
> 
> > network 文件包含一个 [Match] 节，用于确定某个网络文件是否可以应用于给定接口；还包含一个 [Network] 节，用于指定该接口应如何配置。对于给定接口，按字母数字顺序第一个匹配的网络文件会被应用，之后的所有文件都会被忽略，即使它们也同样匹配。
> 
> drop-in 目录里的 .conf 文件按字典序合并，并且在主文件解析完之后再解析。后解析的同名配置项会覆盖先解析的值

1. 条件

```console
# systemctl status systemd-networkd
systemd-networkd.service - Network Configuration
Active: active (running) since ...
```

2. 创建配置文件

```console
# ls -lah /etc/systemd/network  # 查看已有配置文件
# vim /etc/systemd/network/eth0.network  # 创建或编辑配置文件
```

```ini
[Match]
Name=eth0

[Network]
Address=192.168.1.100/24
Gateway=192.168.1.1
DNS=1.1.1.1
```

3. 应用配置

```console
# networkctl reload
```

### 其它方法
<!-- - systemd-networkd 已写 -->
- nmcli

<!--

## 网桥
### 终端命令（未验证）
假设 `eno1` 为原网卡，DHCP。将其作为桥端口，使用 `nmcli` 创建网桥 `br0`。

```bash
# 查看当前连接
nmcli con show
nmcli dev status

# 创建网桥
sudo nmcli con add type bridge con-name br0 ifname br0 \
  ipv4.method auto bridge.stp no

# 把 eno1 作为 br0 的从属
sudo nmcli con add type bridge-slave con-name eno1-br ifname eno1 master br0

# 禁止旧连接自动连接并断开
sudo nmcli con mod "Wired connection 1" connection.autoconnect no
sudo nmcli con down "Wired connection 1"

# 启用网桥
sudo nmcli con up br0

# 验证成功后再删除旧连接
sudo nmcli con delete "Wired connection 1"
```

### 图形化界面 (KDE Plasma)
TODO.

-->

## IPv6

### 开启 IPv6 转发

开启所有网络接口的 IPv6 转发：

```console
# sysctl -n net.ipv6.conf.all.forwarding  # 查看 IPv6 转发状态
0
# echo 'net.ipv6.conf.all.forwarding=1' | tee /etc/sysctl.d/99-ipv6-forward.conf >/dev/null
# sysctl --system  # 应用配置
```

## DNS

安装 BIND 工具包:

```bash
sudo apt update && sudo apt install -y bind9-dnsutils  # Debian / Ubuntu
sudo dnf install -y bind-utils  # RHEL / Fedora / ...
```

解析 DNS:

```bash
dig example.com
dig example.com A +short  # 查询 A 记录 (IPv4)
dig example.com AAAA +short  # 查询 AAAA 记录 (IPv6)
getent hosts example.com  # 遵循 NSS 配置，更接近应用程序的解析行为
```

## iptables

[iptables project - netfilter](https://www.netfilter.org/projects/iptables/index.html)

[iptables(8) - Linux manual page](https://man7.org/linux/man-pages/man8/iptables.8.html) | [iptables-extensions(8) - Linux manual page](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html)

用于 IPv4 / IPv6 数据包过滤和 NAT 的管理工具。

### 概念

表 (table) 指一个不具有特定语义的链容器；链 (chain) 指一个规则列表；规则 (rule) 指要在链内配置的动作。规则可以匹配一组数据包。每条规则都规定了对于匹配到的数据包要执行什么动作。“规则匹配成功后要执行的动作”被称为目标 (target)。目标可以是“跳转到同一个表中的用户自定义链 (user-defined chain)”。

> iptables 是用户态管理工具，用来配置 Linux 内核 Netfilter 框架中的报文处理规则。Netfilter 是内核网络栈里的包处理框架，其配置是内核内存中的运行时状态，因此重启后规则默认不保留，需要额外持久化。

#### 链 chain

- 内置链 (built-in chain): 是数据包经过某 netfilter hook 时，该 hook 上按优先级被调用的表在此 hook 的入口链/遍历起点。内置链有 policy，通常为 ACCEPT 或 DROP；当数据包走到内置链末尾，或在内置链中命中 RETURN 时，由该 policy 决定数据包命运。
- 用户自定义链 (user-defined chain): 由管理员显式创建的链，只能通过 -j 或 -g 进入。用户自定义链没有 policy。

#### 目标 target

> A firewall rule specifies criteria for a packet and a target. If the packet does not match, the next rule in the chain is examined; if it does match, then the next rule is specified by the value of the target, which can be the name of a user-defined chain, one of the targets described in [iptables-extensions(8)](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html), or one of the special values ACCEPT, DROP or RETURN.
> 
> ACCEPT means to let the packet through. DROP means to drop the packet on the floor. RETURN means stop traversing this chain and resume at the next rule in the previous (calling) chain. If the end of a built-in chain is reached or a rule in a built-in chain with target RETURN is matched, the target specified by the chain policy determines the fate of the packet.

iptables 对数据包的处理类似“函数递归”或“DFS (深度优先搜索)”。

数据包进入内置链，从第一条规则开始匹配。规则不匹配就检查下一条；匹配则执行其 target，并由目标决定后续。

- ACCEPT: 接受数据包，停止 (当前表当前链的) 处理。
- DROP: 丢弃数据包，停止处理。
- 无目标: 继续当前链的下一条规则。
- RETURN: 结束当前链的遍历，沿调用栈返回。  
  若当前链是通过 -j 调用的用户自定义链，则回到调用链中该跳转规则的下一条规则；若当前链是内置链，由 policy 决定命运。链执行到末尾，效果等同于 RETURN。
- `-j <用户自定义链>`: 压栈，进入子链遍历。
- `-g <用户自定义链>`: 不压栈，进入子链执行。  
  遇到 RETURN 时，不回到当前链的下一条规则，而是沿调用栈回退到通过 -j 调用当前链的那一层。
- 扩展目标 (extended target modules): 由具体模块决定。

#### 表 table

`-t <table>` 指定命令要操作的表。

- filter: 默认表。包含内置链 INPUT (发往本地套接字的数据包), FORWARD (经由本机路由转发的数据包) 和 OUTPUT (本机生成的数据包)。
- nat: 只对 conntrack 判定为 new 的连接首包进行规则匹配。包含内置链:
  - PREROUTING: 用于修改所有入站数据包。进网卡之后，路由决策之前。
  - INPUT: 用于修改目的为本机的数据包。路由决策之后，进本地套接字之前。
  - OUTPUT: 用于修改本机生成的数据包。进程产生数据包之后，路由决策之前。
  - POSTROUTING: 用于修改所有出站数据包。路由决策之后，出网卡之前。
- mangle: 用于专门的数据包修改。包含内置链 PREROUTING, INPUT, FORWARD, OUTPUT 和 POSTROUTING。
- raw: 在 conntrack 之前。包含内置链 PREROUTING 和 OUTPUT。
- security: 用于强制访问控制网络规则。包含内置链 INPUT, OUTPUT 和 FORWARD。

### 用法

```bash
# rule-specification := [matches...] [target]
# match  := -m matchname [per-match-options]
# target := -j targetname [per-target-options]
# matches 为空: 对所有包执行目标; target 为空: 不改变命运.

# 列出已有规则. 常用参数: --numeric --verbose --line-numbers
iptables [-t table] -L [chain] [options...]

# 追加规则到链尾
iptables [-t table] -A chain rule-specification

# 插入规则, 默认到第一条
iptables [-t table] -I chain [rulenum] rule-specification

# 删除规则
iptables [-t table] -D chain rule-specification  # 只删一条
iptables [-t table] -D chain rulenum

# 替换指定编号的规则
iptables [-t table] -R chain rulenum rule-specification

# 自定义链
iptables [-t table] -N chain    # 新建链
iptables [-t table] -X [chain]  # 删除空链
```

## WireGuard

[Quick Start - WireGuard](https://www.wireguard.com/quickstart/)

[wg(8) - Linux manual page](https://man7.org/linux/man-pages/man8/wg.8.html) | [wg.8 - wireguard-tools man](https://git.zx2c4.com/wireguard-tools/about/src/man/wg.8)

WireGuard 是一种基于 UDP 的现代虚拟专用网 (VPN) 协议及其开源实现。配置简洁，性能高。WireGuard 工作在网络层 (OSI 第 3 层)，封装和转发 IP 数据包。它于 Linux 5.6 进入内核。
