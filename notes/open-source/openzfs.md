# OpenZFS

[openzfs/zfs - GitHub](https://github.com/openzfs/zfs)

[OpenZFS Documentation](https://openzfs.github.io/openzfs-docs/index.html) | [openzfs/openzfs-docs - GitHub](https://github.com/openzfs/openzfs-docs)

## Linux

由于许可证不兼容，OpenZFS 无法合入 Linux 内核主线，OpenZFS 只能以树外模块的方式加载到系统内核。

[The ZFS a Linux Developer Sent to FreeBSD - Vivian Voss](https://vivianvoss.net/blog/zfs-integration)

[Switch to FreeBSD](https://lkml.iu.edu/hypermail/linux/kernel/1901.1/07337.html) | [Don't use ZFS. It's that simple.](https://www.realworldtech.com/forum/?threadid=189711&curpostid=189841)

在安装以及每次内核更新时，系统需要现场编译 318,424 行 (216,121 代码行)，共计 8.96 MiB 的内核模块源代码 (zfs-2.4.4, 不计头文件)。说实话不算最多，但已经很多了。

## 安装

不建议在 Linux 系统使用 Root on ZFS。

不建议将 swap 放置在 ZFS 中。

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

### 数据集 Dataset

[Datasets and Properties - OpenZFS](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Datasets/Datasets%20and%20Properties.html)

一个池 (pool) 是一堆空间，数据集 (dataset) 是这些空间被划分的方式。

创建数据集的成本很低，推荐为每一个负载创建数据集。

数据集有以下几种类型:
- file system 文件系统 (默认): 一个 POSIX 文件系统，挂载到某个位置。
- volume (zvol) 卷: 一个块设备，导出在 `/dev/zvol/<pool>/<name>` 下。
- snapshot 快照: 某个文件系统或卷在某一时间点的只读副本。
- bookmarks 书签: 不留存数据的标记，用于发送增量复制流。

数据集按名称形成层级，属性沿层级继承。行为由属性控制。

子数据集是独立的 ZFS 数据集，只有普通子目录/文件属于父数据集本身。

## 使用

工具很多，参数很多。这里只记我用过的，剩下的去翻 [Man Pages](https://openzfs.github.io/openzfs-docs/man/index.html)。

### 写在前面

**vdev 需要用标识符指定 (★ 非常重要)**

[Selecting /dev/ names when creating a pool (Linux) - Community FAQ - OpenZFS](https://openzfs.github.io/openzfs-docs/Project%20and%20Community/FAQ.html#selecting-dev-names-when-creating-a-pool-linux)

[openzfs/zfs Issue #18388 - GitHub](https://github.com/openzfs/zfs/issues/18388)

若使用整个块设备作为 vdev，请使用 `/dev/disk/by-id/` 中的标识符引入；若使用已有的某个分区作为 vdev，请使用 `/dev/disk/by-partuuid/` 中的标识符引入，并记好所属设备。不要使用系统内核分配的块设备名称：它们依赖系统启动时设备探测完成的顺序。

> 对于配置好的 pool，按新路径重新导入：
> 
> ```bash
> zpool status -P <pool>  # 查看当前设备路径
> sudo zpool export <pool>  # 卸载所有数据集, 导出池
> 
> # 如果 vdev 里只有整盘, 最好了. 指定 by-id 目录, 重新导入:
> sudo zpool import -d /dev/disk/by-id <pool>
> # 如果只有分区, 指定 by-partuuid 目录, 重新导入:
> sudo zpool import -d /dev/disk/by-partuuid <pool>
> # 如果又有整盘又有分区, 那么你是个人物. 注意顺序:
> sudo zpool import -d /dev/disk/by-partuuid -d /dev/disk/by-id <pool>
> 
> zpool status -P POOL  # 验证设备路径
> ```

### vdev

在命令行中，虚拟设备需逐个指定，并以空格分隔。通过 mirror 和 raidz 等关键字，可以明确区分不同设备组的边界。例如：`mirror sda sdb raidz1 sdc sdd sde`

### ZFS 命名空间, ZFS Namespace

指 ZFS 数据集的逻辑命名空间。

ZFS 中的每个数据集都有一个唯一名称：按树状层级组织，用 `/` 分割。

```text
pool
pool/home
pool/home/alice
pool/data
```

### 挂载

[Mount Points - zfsconcepts.7 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/7/zfsconcepts.7.html#Mount_Points)

ZFS 会自动创建所需目录，并在启动时自动挂载由它管理的文件系统。不需要写 `/etc/fstab`。

如果不设置 mountpoint，ZFS 默认按文件系统在 ZFS 命名空间中的路径挂载。例如：`zfs create tank/data` 会自动挂载至 `/tank/data`。

也可以手动配置 mountpoint。例如：`zfs set mountpoint=/mnt/tank/data tank/data` 会将 `tank/data` 挂载至 `/mnt/tank/data`。

mountpoint 属性继承，子文件系统位于子目录。

[mount.zfs.8 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/mount.zfs.8.html)

> 若父数据集的目录下已有文件，则 ZFS 会拒绝在该目录上挂载子数据集。
> 
> 不过我没有找到出处。该行为在 [Oracle Solaris ZFS Administration Guide](https://docs.oracle.com/cd/E19253-01/819-5461/gamns/index.html) 及 [mount.zfs.8 (openzfs-docs v0.8)](https://openzfs.github.io/openzfs-docs/man/v0.8/8/mount.zfs.8.html) 中被描述过。

### 池属性

[zpoolprops.7 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/7/zpoolprops.7.html)

#### ashift

ashift=ashift

池扇区大小指数，即以 2 为底的幂，有效值为 9,...,16。默认自动检测。为获得最佳性能，池扇区大小应大于或等于底层磁盘的扇区大小。

较新的 SATA HDD 扇区大小一般为 4 KiB。NVMe SSD 主控只提供逻辑扇区大小，不暴露底层物理扇区。

通常设置为 12 即可。

```bash
lsblk -o NAME,SIZE,LOG-SEC,PHY-SEC,TYPE,MODEL  # 查看磁盘信息
# 如果磁盘谎报，这条命令也没办法 (需要你自己知道)
```

### 数据集属性

[zfsprops.7 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/7/zfsprops.7.html)

#### compression

compression=on|off|gzip|gzip-N|lz4|lzjb|zle|zstd|zstd-N|zstd-fast|zstd-fast-N

控制用于此数据集的压缩算法。

默认为 lzjb。若 lz4_compress 启用，则默认为 lz4。

一般用 lz4，此外还有 gzip-9, zstd-19 等可供选择。

#### atime

atime=on|off

控制文件被读取时是否更新其访问时间。

默认值为 on。取值 on 和 off 分别等价于 atime 和 noatime 挂载选项。

#### relatime

relatime=on|off

控制当 atime=on 时访问时间的更新方式。仅当先前的访问时间早于当前的修改时间或变更时间，或者现有访问时间在过去 24 小时内尚未被更新时，才会更新访问时间。

默认值为 on。取值 on 和 off 分别等价于 relatime 和 norelatime 挂载选项。

#### checksum

on|off|fletcher2|fletcher4|sha256|noparity|sha512|skein|edonr|blake3

控制用于验证数据完整性的校验和算法。

默认值为 on：选择最合适的 (当前为 fletcher4)。

Fletcher4 是 ZFS 内部轻量校验，不属于密码学哈希，最快且 CPU 开销最低；SHA-256 兼容性最好；Skein 和 Edon-R 是 SHA-3 历史候选；BLAKE3 较新。

off 禁用数据完整性检查，noparity 额外禁用奇偶校验，不推荐。

sha512, skein, edonr 和 blake3 校验和算法需要在池上启用相应的特性。

#### readonly

readonly=on|off

控制此数据集是否可被修改。

默认值为 off。取值 on 和 off 分别 ro 和 rw 挂载选项。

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

### 命令: zpool-list, zpool-get, zpool-set

[zpool-list - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/zpool-list.8.html)

```bash
zpool list  # 查看所有存储池
```

[zpool-get - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/zpool-get.8.html)

查看 / 编辑存储池属性

```bash
zpool get all|<property> <pool>
sudo zpool set <property>=<value> <pool>
```

### 命令: zfs-create

创建数据集。

```bash
sudo zfs create [-o <property>=<value>]... <filesystem>  # 创建 ZFS 文件系统
sudo zfs create [-b blocksize] [-o <property>=<value>]... -V <size> <volume>  # 创建指定大小的卷
```

文件系统：如果文件系统本身及全部父数据集均未显式配置挂载点，文件系统会默认挂载至 `/<filesystem>`，其中 `<filesystem>` 为 ZFS 命名空间中文件系统的名称。本质继承父数据集的挂载点，并将新名称拼到父挂载点后面。

卷：会挂载至 `/dev/zvol/<volume>`，其中 `<volume>` 为 ZFS 命名空间中卷的名称。

### 命令: zfs-list, zfs-set, zfs-get

[zfs-list.8 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/zfs-list.8.html)

```bash
zfs list  # 列出所有文件系统和卷 (不显式快照和书签)
zfs list -t all  # 列出所有数据集
zfs list -r -t all <filesystem>  # 递归列出子数据集
```

[zfs-set.8 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/zfs-set.8.html)

查看 / 编辑数据集属性。

```bash
zfs get all|<property> [<filesystem>|<volume>|<snapshot>|<bookmark>]...
sudo zfs set <property>=<value> <filesystem>|<volume>|<snapshot>...
```

### 命令: zfs-snapshot

[zfs-snapshot.8 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/zfs-snapshot.8.html)

```bash
sudo zfs snapshot <filesystem>|<volume>@<snapname>  # 创建快照
sudo zfs snapshot -r <filesystem>|<volume>@<snapname>  # 递归对子数据集创建快照
```

### 命令: zfs-destroy

[zfs-destroy.8 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/zfs-destroy.8.html)

用于删除 ZFS 数据集 (文件系统, 卷, 快照, 书签)。

```bash
sudo zfs destroy <dataset>  # 删除数据集
sudo zfs destroy -n -v <dataset>  # dry-run, 确认影响范围

# 删除文件系统或卷, 同时移除快照和书签
sudo zfs destroy <filesystem>|<volume>

# 递归删除子数据集
sudo zfs destroy -r <filesystem>|<volume>

# 删除快照
sudo zfs destroy <filesystem>|<volume>@<snap>

# 单独删除 snap1, snap2 快照
# 另外按创建时间顺序，删除 snap3 到 snap5 范围的快照
sudo zfs destroy <filesystem>|<volume>@snap1,snap2,snap3%snap5

# 递归删除子数据集的快照
sudo zfs destroy -r <filesystem>|<volume>@<snap>

# 删除 snap3 以及更旧的快照
sudo zfs destroy <filesystem>|<volume>@%snap3

# 删除书签
sudo zfs destroy <filesystem>|<volume>@<bookmark>
```

### 命令: zfs-rename

[zfs-rename.8 - OpenZFS](https://openzfs.github.io/openzfs-docs/man/master/8/zfs-rename.8.html)

```bash
# 重命名数据集
sudo zfs rename <filesystem>|<volume>|<snapshot> <filesystem>|<volume>|<snapshot>

# 递归重命名快照
sudo zfs rename -r <snapshot> <snapshot>
```
