# 系统资源监控

## htop

```bash
sudo apt install htop

htop  # 查看各进程的 CPU 使用率
```

## sysstat

```bash
sudo apt install sysstat  # mpstat, iostat, pidstat

mpstat -P ALL 1  # 报告最近 1 秒内 CPU 各核心平均占用
free -h  # 查看RAM 及 Swap 使用情况
iostat  # 查看磁盘 I/O
```

## iftop

```bash
sudo apt install iftop

sudo iftop  # 按连接显示实时带宽
```

## 其他

**Filelight**: KDE 生态的图形化磁盘分析工具。
