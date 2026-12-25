# curlftpfs

提示：FTP 是明文协议，生产环境请使用 FTPS 或 SFTP。

## 安装

```bash
sudo apt update
sudo apt install curlftpfs
```

## 挂载 FTP

将位于 ftp://ftp.example.com 的匿名 FTP 挂载到本机 ~/mnt/ftp 目录。

```console
$ mkdir -p ~/mnt/ftp
$ curlftpfs ftp://ftp.example.com ~/mnt/ftp
```

取消挂载:

```console
$ fusermount -u ~/mnt/ftp
```

## 杂项

**Windows IIS**

1. 服务器 > FTP Firewall Support: 配置数据端口
2. wf.msc 配置入站规则: 放行 21 和数据端口
