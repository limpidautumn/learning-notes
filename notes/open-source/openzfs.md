# OpenZFS

安装: [Getting Started - OpenZFS](https://openzfs.github.io/openzfs-docs/Getting%20Started/index.html)

手册: [Man Pages - OpenZFS](https://openzfs.github.io/openzfs-docs/man/index.html)

## Linux

[The ZFS a Linux Developer Sent to FreeBSD - Vivian Voss](https://vivianvoss.net/blog/zfs-integration)

[Switch to FreeBSD](https://lkml.iu.edu/hypermail/linux/kernel/1901.1/07337.html) | [Don't use ZFS. It's that simple.](https://www.realworldtech.com/forum/?threadid=189711&curpostid=189841)

由于许可证不兼容，OpenZFS 无法合入 Linux 内核主线，OpenZFS 只能以树外模块的方式加载到系统内核。

## 安装

不建议在 Linux 系统使用 Root on ZFS。

### Debian

[Installation](https://openzfs.github.io/openzfs-docs/Getting%20Started/Debian/index.html#installation)

推荐使用 backport。配置过程见 [Debian Backports](../linux/distro/debian.md#debian-backports)，此处略。

```bash
sudo vim /etc/apt/preferences.d/zfs
```

```text
Package: src:zfs-linux
Pin: release n=trixie-backports
Pin-Priority: 990
```

安装 [DKMS](../linux/dkms.md) 所需的内核头文件。

```bash
sudo apt install linux-headers-$(dpkg --print-architecture)
```

安装 ZFS 内核模块源码及用户态命令。

```bash
sudo apt install zfs-dkms zfsutils-linux
```
