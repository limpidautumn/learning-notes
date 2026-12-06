# Debian

## APT

### 下载源

#### 传统方法

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo vim /etc/apt/sources.list
```

安装器一般写到这里。

#### 片段文件 (deb822, Debian 6.0+)

`.sources` 是 deb822 格式软件源文件。由多个段落组成，段落之间用空行分隔。每个段落用若干 `字段: 值` 描述一个软件源。多值字段用空格分隔。

停用旧源，避免重复。

```bash
sudo mv /etc/apt/sourecs.list{,.disabled}
```

确认版本：

```bash
cat /etc/os-release
```

下面以 Debian 13 (trixie) 为例

**官方源**

```bash
sudo vim /etc/apt/sources.list.d/debian.sources
```

```text
Types: deb
URIs: https://deb.debian.org/debian
Suites: trixie trixie-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: https://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

**镜像源**

```bash
sudo vim /etc/apt/sources.list.d/debian.sources
```

```text
Types: deb
URIs: https://mirrors.ustc.edu.cn/debian
Suites: trixie trixie-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: https://mirrors.ustc.edu.cn/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

### 清理

```bash
sudo apt clean  # 清空 /var/cache/apt/archives/ 下的软件包缓存
sudo apt autoremove --purge  # 清理不再需要的依赖
```

### Debian Backports

[backports.debian.org](https://backports.debian.org/)

[Instructions - Debian Backports](https://backports.debian.org/Instructions/)

```bash
sudo vim /etc/apt/sources.list.d/backports.sources
```

```text
Types: deb deb-src
URIs: http://deb.debian.org/debian
Suites: trixie-backports
Components: main
Enabled: yes
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

若使用镜像, 将 `URIs` 字段的值替换为 `https://mirrors.ustc.edu.cn/debian` 即可。

```bash
sudo apt update
```

### APT 偏好

[apt_preferences - Debian Manpages](https://manpages.debian.org/trixie/apt/apt_preferences.5.en.html)

APT 偏好文件用于控制软件包版本的选择。比较复杂，下面只记常用的。

优先级数字越大，优先级越高。默认优先级为：已安装版本 100，普通未安装版本 500；指定目标发行版后，其版本为 990。选择版本时取优先级最高者，同级取版本号更高者，仅当可用版本优先级超过 1000 时才允许降级。

#### 偏好文件

配置文件为 `/etc/apt/preferences`，以及 `/etc/apt/preferences.d/` 目录下的片段文件。

偏好文件由一条或多条多行记录组成，记录之间用空行分隔。

A. 特定形式:

```text
Package: <包名> [<包名> ...]
Pin: <版本条件/仓库条件>
Pin-Priority: <优先级数字>
```

B. 一般形式:

```text
Package: *
Pin: <仓库条件>
Pin-Priority: <优先级数字>
```

参数:
- 包名: 二进制包名 `nginx`, 或源包名 `src:nginx`.
- 版本条件: `version x.x.x`, 可用通配符.
- 仓库条件: `release 字段=值`.

源包会被展开成一组二进制包。查看源包会展开成什么：

```bash
apt list '?source-package(^nginx$)'
```
