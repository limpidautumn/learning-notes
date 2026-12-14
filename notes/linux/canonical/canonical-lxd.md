# Canonical LXD

[LXD - Canonical](https://canonical.com/lxd) | [canonical/lxd - GitHub](https://github.com/canonical/lxd)

跟随 [Tutorial](https://canonical.com/lxd/docs/default/tutorial/first_steps/) 了解步骤，跟随 [Getting started](https://canonical.com/lxd/docs/default/getting_started/) 实现。

## 介绍

LXD 是一个系统容器与虚拟机管理器。

概念：
- `lxd`: LXD 守护进程，管理实例、存储、网络，提供 REST API；
- `lxc`: LXD 客户端；
- LXC: Linux 容器工具集，LXC ≠ LXD。

LXD 实例 (instance)：
- A. 系统容器 (container): 共享宿主机内核。与 Docker 不同，运行完整 Linux 用户空间。
- B. 虚拟机 (VM): 自带内核，完全隔离，依赖宿主机 KVM。

## 安装与配置

建议通过 [Snap](./snap.md) 安装。

```bash
sudo snap install lxd
```

### 安装后步骤

[Post-installation - Canonical LXD](https://canonical.com/lxd/docs/default/installing/#post-installation)

```bash
# 添加至用户组
getent group lxd | grep -qwF "$USER" || sudo usermod -aG lxd "$USER"
# You will need to log out and log back in again for the change to appear in a new terminal.
```

### 初始化

[How to initialize LXD - Canonical](https://canonical.com/lxd/docs/default/howto/initialize/)

在创建 LXD 实例之前，必须配置并初始化 LXD。

需要纳入考虑的几点：
1. UI 界面需要 “expose to network”。
2. 存储池：单机推荐 ZFS (见 [OpenZFS 笔记](../../open-source/openzfs.md))，但是吃很多 RAM；Btrfs 仅容器，VM 不推荐 (见 [Btrfs - Canonical](https://canonical.com/lxd/docs/latest/reference/storage_btrfs/))。池可以扩，不可以缩。loop 文件开销大。

```bash
lxd init
```

不建议重复执行。

### 访问 UI 界面

[How to access the LXD web UI - Canonical](https://canonical.com/lxd/docs/default/howto/access_ui/) | [canonical/lxd-ui - GitHub](https://github.com/canonical/lxd-ui)

先确保 LXD server 向网络开放。

> [How to expose LXD to the network - Canonical](https://canonical.com/lxd/docs/default/howto/server_expose/)
> 
> ```bash
> lxc config set core.https_address :8443
> ```

具体地址：`ip a` 拿 ip 地址，`lxc config get core.https_address` 拿端口号。

#### 通过初始链接访问

生成新的初始链接：

```bash
lxd init --ui-initial-access-link
```

有效期一天。生成新链接时，旧链接权限会被撤回。

#### 使用浏览器证书授予永久访问权限

跟随 Web UI 指引逐步操作即可。

访问 Web UI，信任“不安全的连接”。选 TLS 方法，生成证书+私钥。导入操作系统/浏览器，重启浏览器。打开 Web UI，给证书。在终端建身份，取 token。在 Web UI 填 token，激活。

原理: 带外传递建立信任, mTLS 认证.

> **删除身份**
> 
> ```bash
> lxc auth identity list  # 列出服务器上所有已注册的身份
> # 假设需要删除的身份是 tls/lxd-ui
> # 也可使用 identifier, 例如 tls/919108f7-52d1-4320-9bac-f847db4148a8
> lxc auth identity show tls/lxd-ui  # 确认目标身份
> lxc auth identity delete tls/lxd-ui  # 删除身份
> ```

> **第二次身份认证**
> 
> 给的命令中，有一步：
> 
> ```bash
> lxc auth identity create tls/lxd-ui --group admins
> ```
> 
> 它不是幂等的。若想给新证书做认证，同时保留第一个证书：换名字。
> 
> ```bash
> lxc auth identity create tls/lxd-ui-2 --group admins
> ```

### Proxy: core daemon
Web UI 中，在 `ui/settings` 页面配置 `core.proxy_https` 即可。

- 服务端配置更改: [How to configure the LXD server - Canonical](https://canonical.com/lxd/docs/default/howto/server_configure/)
- 服务端配置项总览: [Core configuration - Server configuration - Canonical LXD](https://canonical.com/lxd/docs/default/server/#server-options-core)

```bash
# 配置 HTTP/HTTPS Proxy
lxc config set core.proxy_http http://127.0.0.1:1080
lxc config set core.proxy_https http://127.0.0.1:1080
lxc config set core.proxy_ignore_hosts "localhost,127.0.0.1,::1"

lxc config show | grep proxy  # 查看生效规则
lxc config unset core.proxy_https  # 取消配置
```

> **关于 SOCKS5**
> 
> (写这一段时, LXD 版本 6.10.2)
> 
> 支持，但文档里没有。仅限 `socks5://`，不支持 `socks5h://`。
> 
> > 在 Go 中: "socks5" is treated the same as "socks5h".
> > 
> > [src/net/http/transport.go](https://github.com/golang/go/blob/master/src/net/http/transport.go) | [Commit c8e4f8c](https://github.com/golang/go/commit/c8e4f8c7756d67e27d2cfe4383cb90cf9f97d5a3)
> 
> [shared/proxy.go](https://github.com/canonical/lxd/blob/main/shared/proxy.go) | [Commit d9af620](https://github.com/canonical/lxd/commit/d9af6209e19f097459e24b1b6a23f231db043563)
> 
> 直接在 `core.proxy_http` / `core.proxy_https` 配置 `socks5://` 形式的地址即可。

## 容器使用

绝大部分操作都能在 Web UI 中完成。

### exec

在实例中执行命令

```bash
lxc exec <instance> -- <command>

# 示例
lxc exec <instance> -- su -  # 登陆 root 账户
lxc exec <instance> -- su - <user>  # 登陆特定账户
```

### GUI 窗口

主要参考: [Use Wayland and Xorg applications - ArchWiki LXD](https://wiki.archlinux.org/title/LXD#Use_Wayland_and_Xorg_applications)

[GUI inside Containers - Linux Containers](https://discuss.linuxcontainers.org/t/overview-gui-inside-containers/8767)

[Devices > Type: proxy - Canonical LXD](https://canonical.com/lxd/docs/default/reference/devices_proxy/)

以转发 Wayland 窗口为例。为了最大的兼容性，下面的流程会稍显繁琐。

<!-- ```bash
# 添加 proxy 设备:
lxc config device add <instance_name> <device_name> proxy listen=<type>:<addr>:<port> connect=<type>:<addr>:<port> bind=<host/instance_name>
``` -->

**1. 创建 Wayland socket**

使用 proxy 设备，在容器内放一个 socket，连接到宿主机 Wayland 服务。

假设宿主机用户 uid 为 1000，宿主机 Wayland 服务器位于 `/run/user/1000/wayland-0`；容器内用户 uid 为 1000。

```bash
lxc exec <instance_name> -- mkdir -p /mnt/wayland1
lxc config device add <instalce_name> wayland1 proxy bind=instance listen=unix:/mnt/wayland1/wayland-0 mode=0777 connect=unix:/run/user/1000/wayland-0 security.uid=1000 security.gid=1000
```

参数解释：
- listen: 容器内 fork 出的 socket 文件路径
- uid/gid: 控制容器内 socket 文件属主
- mode: 控制容器内 socket 文件权限
- connect: 连接到宿主的 socket 路径
- security.uid/gid: 控制连接宿主 socket 的进程身份

**2. 链接到 XDG_RUNTIME_DIR**

<details>
<summary>方法一：容器启动时创建软链接</summary><p></p>

写一个 systemd 服务：容器启动时，创建软链接到 socket 文件。

写容器内的 `/etc/systemd/system/lxd-wayland-link.service`：

```ini
[Unit]
Description=Wayland socket link
After=local-fs.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/bin/install -d -m 0700 -o 1000 -g 1000 /run/user/1000
ExecStart=/usr/bin/ln -sfn /mnt/wayland1/wayland-0 /run/user/1000/wayland-0

[Install]
WantedBy=multi-user.target
```

应用：

```console
user@host:~$ lxc exec <instance> -- su -
root@container:~# systemctl daemon-reload
root@container:~# systemctl enable --now lxd-wayland-link.service
```

</details><p></p>

方法一的弊端在于，systemd-logind 会将 `/run/user/1000` 做成一个独立 tmpfs，由 `user-runtime-dir@1000.service` 负责管理；用户会话结束后，整个目录会被移除。故推荐方法二。

<details>
<summary>方法二：建立用户会话时创建软链接</summary><p></p>

```console
lxc exec <instance> -- su -
root@container:~# mkdir -p /etc/systemd/system/user-runtime-dir@.service.d
root@container:~# cat > /etc/systemd/system/user-runtime-dir@.service.d/wayland-link.conf <<'EOF'
[Service]
ExecStartPost=-/usr/bin/ln -sfn /mnt/wayland1/wayland-0 /run/user/%i/wayland-0
EOF
root@container:~# systemctl daemon-reload
```

Note: 忽略失败, 作为 drop-in 加入 user-runtime-dir@.service

```ini
# /etc/systemd/system/user-runtime-dir@.service.d/wayland-link.conf
[Service]
ExecStartPost=-/usr/bin/ln -sfn /mnt/wayland1/wayland-0 /run/user/%i/wayland-0
```

</details><p></p>

方法二的弊端在于，没有用户会话就没有软链接。因此，直接使用 lxc exec 运行应用程序会受阻。

**3. Wayland 环境变量持久化**

可以写进 `~/.profile`，登陆时执行，但是直接 lxc exec 不会注入；也可以写进 instance options 中的 `environment.*`，exec 时执行，但是登陆后会清空。根据应用场景选择合适的即可，这里以 `~/.profile` 为例：

```console
user@host:~$ lxc exec <instance> -- su - <user>
user@container:~$ echo "export XDG_RUNTIME_DIR=/run/user/1000" >> ~/.profile
user@container:~$ echo "export WAYLAND_DISPLAY=wayland-0" >> ~/.profile
user@container:~$ echo "export QT_QPA_PLATFORM=wayland" >> ~/.profile
```

**4. 运行 GUI 应用程序**

```console
user@host:~$ lxc exec <instance> -- su - <user>
user@container:~$ firefox
```

中文显示成豆腐块，需要字体：

```console
root@container:~$ apt install fonts-noto-cjk
```

## 杂项

不知道放哪里的，或者暂时没写到那个阶段的，都放在这里。

**块设备扩容**

未实机验证。

LXD 不会监听底层块设备的大小变化。如使用块设备，分区扩容后需要显式向文件系统发出扩容命令。

```bash
# btrfs on LV
# 1. LVM 层扩容
lvextend -L +20G /dev/vg/lxdpool
# 2. 文件系统层扩容
btrfs filesystem resize max /var/snap/lxd/common/lxd/storage-pools/<pool>
# 3. 验证
lxc storage info <pool>

# ZFS on LV
# 1. LVM 层扩容
lvextend -L +20G /dev/vg/lxdpool
# 2. 文件系统层扩容
zpool online -e <zpool> /dev/vg/lxdpool
# 3. 验证
zpool list <zpool>
lxc storage info <pool>
```
