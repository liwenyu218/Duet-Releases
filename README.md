# Duet 和唱 · 部署包

一个可以单独听伴奏、男声和女声的合唱练习播放器。

[下载最新部署包 dist.zip](https://github.com/liwenyu218/Duet-Releases/releases/latest/download/dist.zip) · [下载 SHA-256 校验文件](https://github.com/liwenyu218/Duet-Releases/releases/latest/download/dist.zip.sha256) · [查看发布记录](https://github.com/liwenyu218/Duet-Releases/releases)

## 部署到 Nginx

1. 下载同一版本的 dist.zip 和 dist.zip.sha256，在文件所在目录运行 `sha256sum -c dist.zip.sha256` 核对完整性。
2. 将 ZIP 解压至新的静态站点目录，确保 index.html 和 assets 位于同一级。请保留歌曲目录中的 .bin 文件。
3. 将 Nginx 站点根目录指向解压后的目录，检查配置并重载。缺失的音频文件应返回 404。

本仓库仅用于分发部署包。请下载 Releases 下的 dist.zip，GitHub 自动生成的 Source code 压缩包不包含播放器。
