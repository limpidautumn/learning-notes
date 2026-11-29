# libavcodec

问题描述：Debian 13 桌面环境使用 Firefox ESR 打开 [网易云音乐](https://music.163.com/st/webplayer) 时，部分歌曲报错：“播放失败，暂不支持此格式。”

原因：缺少音频编码器。AAC 等音频格式的编解码器有专利风险，所以 Debian 内置的 libavcodec.so 没有编译相应组件。

解决方案：

安装 libavcodec-extra 元包，替换为启用额外编解码器的 libavcodec 变体。

```bash
sudo apt update && sudo apt install libavcodec-extra
```

也可选择安装完整的 ffmpeg：

```bash
sudo apt update && sudo apt install ffmpeg
```

安装后，重启 Firefox。若问题未得到解决，重启计算机。
