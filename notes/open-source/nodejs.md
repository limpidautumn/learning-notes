# NodeJS

## 安装

### nvm

**安装脚本**

[Download](https://nodejs.org/en/download)

选择 `LTS` for `Linux` using `nvm`。

**版本管理**

```bash
nvm install-latest-npm # 更新 npm
```

### NodeSource

NodeSource 是一家商业公司，维护第三方 Node.js APT / RPM 仓库。

[Node.js Distributions - NodeSource](https://nodesource.com/products/distributions)

使用 NodeSource 安装 NodeJS 及 npm 后，不建议使用 `sudo npm install -g npm@latest` 升级 npm。

## npm

### 配置用户级全局目录

避免权限问题。

```bash
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
```

需要手动调整 PATH：

```bash
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### 配置镜像/代理

```bash
# 默认写入 ~/.npmrc
npm config set registry https://registry.npmmirror.com  # 配置镜像
# npm config delete registry  # 取消配置镜像
npm config set proxy socks5h://127.0.0.1:7890  # 配置 HTTP 代理
npm config set https-proxy socks5h://127.0.0.1:7890  # 配置 HTTPS 代理
# npm config delete proxy  # 取消配置 HTTP 代理
# npm config delete https-proxy  # 取消配置 HTTPS 代理
```

### 清理缓存

```bash
npm cache verify  # 校验缓存完整性, 做垃圾回收, 打印统计信息
du -sh "$(npm config get cache)"  # 查看磁盘占用
npm cache clean --force  # 清空缓存
```

## 常见问题

### JavaScript heap out of memory

Node.js 默认堆上限较低，增加堆内存上限。

```bash
vim ~/.bashrc
```

```bash
export NODE_OPTIONS="--max-old-space-size=1024"
```
