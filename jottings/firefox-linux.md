# 随记：在 Linux 上安装 Firefox

[Install Firefox on Linux - Mozilla Support](https://support.mozilla.org/en-US/kb/install-firefox-linux)

## Debian

### Firefox ESR

```bash
sudo apt install firefox-esr  # 安装
sudo apt remove --purge firefox-esr  # 卸载
```

Debian 的 firefox-esr 由 Debian 维护，通过 Debian 安全仓库获得安全更新。

### Firefox

```bash
# 导入 Mozilla APT 仓库签名密钥
# sudo install -d -m 0755 /etc/apt/keyrings
# sudo apt install wget
wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null

# 校验 fingerprint, 应为 35BAA0B33E9EB396F59CA838C0BA5CE6DC6315A3
# sudo apt install gnupg
# mkdir -m 700 -p ~/.gnupg
gpg --show-keys --with-fingerprint /etc/apt/keyrings/packages.mozilla.org.asc

# 将 Mozilla APT 仓库添加至 sources.list, deb822 形式
sudo tee -a /etc/apt/sources.list.d/mozilla.sources > /dev/null << EOF
Types: deb
URIs: https://packages.mozilla.org/apt
Suites: mozilla
Components: main
Signed-By: /etc/apt/keyrings/packages.mozilla.org.asc
EOF

# 配置 APT Pin, 使其优先选用来自 Mozilla 源的软件包
sudo tee -a /etc/apt/preferences.d/mozilla > /dev/null << EOF
Package: *
Pin: origin packages.mozilla.org
Pin-Priority: 1000
EOF

# 安装 Firefox
sudo apt update
sudo apt install firefox
```

## Ubuntu

### snap

使用 Snap 包安装：

```bash
sudo snap install firefox
```

Snap 包由 Mozilla 直接维护和更新，与 Ubuntu 的系统更新解耦。

### apt

与 Debian 步骤基本一致，只在 apt update / install 之前多两步。

```bash
# 配置 APT, 评比 Ubuntu 官方源的 snap 过渡包
sudo tee -a /etc/apt/preferences.d/mozilla > /dev/null << EOF
Package: firefox
Pin: release o=Ubuntu
Pin-Priority: -1
EOF

# 移除 snap 版 Firefox
sudo snap remove firefox
```
