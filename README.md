# Minecraft Server Launcher Pro Max · 发布与更新仓库

**by ET** · Windows / Linux / macOS 三平台 Minecraft 服务器桌面启动器 + HTTPS 网页面板。

## v1.6.5 重点

- **公网隧道**：内置免端口转发公网隧道，使用系统 OpenSSH 建立 localhost.run / pinggy 反向隧道并自动轮换，生成公网 HTTPS 网页面板与公网游戏地址
- **离线模式**：下载服务端与启动时均可勾选「禁用正版验证」，立即写入 `online-mode=false`，保留其它 `server.properties` 配置，关闭开关可恢复 true
- **设置窗口修复**：底部「取消 / 保存设置」栏固定，内容区可滚动并支持滚轮，保存按钮不再被遮挡
- **性能优化**：Java 服务端默认 G1GC 参数；离开 3D 地图自动释放地形/皮肤/WebGL 资源；降低轮询频率
- **多语言补齐**：English / 日本語 / 繁體中文 新增离线模式与隧道翻译，全量 142 项测试通过

## 下载

前往 [Releases v1.6.5](https://github.com/ETQWFD/minecraft-MSL-server/releases/tag/v1.6.5)：

- `Minecraft-Server-Launcher-Pro-Max-1.6.5-Windows-Setup.exe` — Windows 安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.5-Windows-Portable.exe` — Windows 便携版（自动更新资产）
- `minecraft-server-launcher-pro-max_1.6.5_amd64.deb` — Linux Debian/Ubuntu 安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.5-Linux-x86_64.tar.gz` — Linux 便携版
- `Minecraft-Server-Launcher-Pro-Max-1.6.5-Linux-x86_64` — Linux 单文件
- `Minecraft-Server-Launcher-Pro-Max-1.6.5-macOS-Universal.dmg` — macOS Apple Silicon + Intel 通用安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.5-macOS-Universal-app.zip` — macOS .app 压缩包
- `Minecraft-Server-Launcher-Pro-Max-1.6.5-src.zip` — 完整源码
- `使用说明.md` / `SHA256SUMS.txt`

## 使用说明

1. 打开启动器，选择服务器文件夹或从「核心市场」下载服务端；
2. 需要离线客户端加入时勾选「禁用正版验证」；
3. 启动服务器，分享主界面显示的公网隧道地址或本地控制面板地址。

by ET
