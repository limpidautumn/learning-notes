# OpenZFS

[OpenZFS Documentation](https://openzfs.github.io/openzfs-docs/index.html)

## Linux

由于许可证不兼容，OpenZFS 无法合入 Linux 内核主线，OpenZFS 只能以树外模块的方式加载到系统内核。

[The ZFS a Linux Developer Sent to FreeBSD - Vivian Voss](https://vivianvoss.net/blog/zfs-integration)

[Switch to FreeBSD](https://lkml.iu.edu/hypermail/linux/kernel/1901.1/07337.html) | [Don't use ZFS. It's that simple.](https://www.realworldtech.com/forum/?threadid=189711&curpostid=189841)

在安装以及每次内核更新时，系统需要现场编译 318,424 行 (216,121 代码行)，共计 8.96 MiB 的内核模块源代码 (zfs-2.4.4, 不计头文件)。说实话不算最多，但已经很多了。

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

## 概念

[Basic Concepts - OpenZFS](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/index.html)

### 写时复制 Copy-on-Write

[Copy-on-Write - OpenZFS](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Copy-on-write.html)

- 原理：ZFS 修改数据时，先把新数据写入空闲空间，并沿父链逐级写入新的父块直到 uberblock (根超级块)，最后切换到新树。事务组 (txg) 整体原子提交。磁盘上由当前 uberblock 可达的树始终是一致快照。
- 优势：旧树被原样保留下来，快照、克隆和增量复制几乎零成本。校验和存放在父块中，损坏可被发现、有冗余时可被修复。
- 劣势：每改一个块都要沿树向上重写整条路径。新块散落在空闲处造成碎片与写放大，池越满越严重，需要预留空间并调优 recordsize。

### 虚拟设备 Virtual Device, VDEV

这里只讲普通数据 vdev，不涉及 spare, cache, log, special, dedup 等特殊 top-level vdev。

[VDEVs - OpenZFS](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Pool%20Structure/VDEVs.html)

vdev 是 ZFS 中把物理存储设备按逻辑组织起来的基本构建块。leaf vdev 对应物理设备端点，top-level vdev 是承载数据、提供冗余并参与池级条带化 (striping) 的单元，root vdev 则把所有 top-level vdev 聚合为存储池 (storage pool)。

top-level vdev 内部做冗余；top-level vdev 之间做动态条带化。

> 条带化发生在存储池级别，跨所有 top-level vdev 进行。条带化类似 RAID0，指将逻辑上连续的数据切分成条带 (stripe)，轮流分布到多个并行的存储组件上，以增加容量和吞吐量。所以，丢失一个 top-level vdev 意味着丢失整个池。

[Virtual Devices (vdevs) - zpoolconcepts.7 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/7/zpoolconcepts.7.html#Virtual_Devices_(vdevs))

ZFS 的普通数据 vdev 树是扁平的三层结构:

```text
leaf vdev → top-level vdev → root vdev (pool)
# 在 single device 时, leaf vdev 作为 top-level vdev.
```

top-level vdev 可以是:
- Single device 单个设备: 块设备或文件.
- Mirror 镜像.
- RAIDZ 阵列: raidz1, raidz2, raidz3.
- dRAID 分布式阵列: draid1, draid2, draid3, 自定义.

leaf-level vdev 可以是:
- Single device 单个设备: 块设备或文件.

vdev 不能任意嵌套，冗余 vdev (mirror, raidz, draid) 只能由磁盘或文件创建。(如果需要，可以使用逻辑块设备。生产环境不推荐。)

## 使用

工具很多，参数很多。这里只记我用过的，剩下的去翻 [Man Pages](https://openzfs.github.io/openzfs-docs/man/index.html)。

### vdev

在命令行中，虚拟设备需逐个指定，并以空格分隔。通过 mirror 和 raidz 等关键字，可以明确区分不同设备组的边界。例如：`mirror sda sdb raidz1 sdc sdd sde`

### 挂载

[Mount Points - zfsconcepts.7 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/7/zfsconcepts.7.html#Mount_Points)

ZFS 会自动创建所需目录，并在启动时自动挂载由它管理的文件系统。不需要写 `/etc/fstab`。

如果不设置 mountpoint，ZFS 默认按文件系统在 ZFS 命名空间中的路径挂载。例如：`zfs create tank/data` 会自动挂载至 `/tank/data`。

也可以手动配置 mountpoint。例如：`zfs set mountpoint=/mnt/tank/data tank/data` 会将 `tank/data` 挂载至 `/mnt/tank/data`。

mountpoint 属性继承，子文件系统位于子目录。

### 池属性

[zpoolprops.7 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/7/zpoolprops.7.html)

#### ashift

池扇区大小指数，即以 2 为底的幂，有效值为 9,...,16。默认自动检测。为获得最佳性能，池扇区大小应大于或等于底层磁盘的扇区大小。

新硬盘扇区大小一般为 4 KiB，设置为 12 即可。

```bash
lsblk -o NAME,SIZE,LOG-SEC,PHY-SEC,TYPE,MODEL  # 查看磁盘信息
# 如果磁盘谎报，这条命令也没办法。联网搜索确认。
```

### 文件系统属性

[zfsprops.7 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/7/zfsprops.7.html)

#### compression

控制用于此数据集的压缩算法。

默认为 lzjb。若 lz4_compress 启用，则默认为 lz4。

一般用 lz4，此外还有 gzip-9, zstd-19 等可供选择。

### 命令: zpool-create

[zpool-create.8 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/zpool-create.8.html)

一个 zpool 和它的首批 top-level vdev 是一起初始化的。

```bash
sudo zpool create [<options>...] <mypool> <vdevs>...
```

常用参数:
- `-m <mountpoint>` 指定挂载点
- `-o <property>=<value>` 指定池属性
- `-o feature@<feature>=<value>` 指定池特性
- `-O <property>=<value>` 指定根文件系统属性

### 命令: zpool-add

[zpool-add.8 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/zpool-add.8.html)

向已有 ZFS 存储池添加 top-level vdev。

```bash
sudo zpool add <mypool> <vdevs>...
```
