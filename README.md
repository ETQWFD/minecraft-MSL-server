# Minecraft Server Launcher Pro Max · 发布与更新仓库

**by ET** · Windows / Linux / macOS 三平台 Minecraft 服务器桌面启动器 + HTTPS 网页面板。

## v1.6.1 重点

- 设置中心全部使用现代线性矢量图标，左下角 `by ET`
- 核心市场 11 类核心图标卡片与用途说明；Mod 市场显示 Modrinth 真实图标、简介、下载量与分类
- 冻结安装包修复 Pillow Tk 图像模块打包，Mod 图标不再退化为占位符
- 真实检查更新：就近节点测速、进度弹窗、SHA-256 校验、自动替换并重启
- 核心市场：Vanilla / Paper / Purpur / Fabric / Forge / NeoForge / Quilt / Folia / Velocity / Waterfall / BungeeCord 全版本，替换前风险提醒与备份
- 服务器 Mod / 插件市场（Modrinth，自动解析前置依赖与备份）
- 修复现代 Forge 26.x `unix_args.txt` / `win_args.txt` 启动识别
- 高玩家数量与启动器 CPU 占用优化；网页面板 SSE 实时状态与实时终端

## 下载

前往 [Releases](https://github.com/ETQWFD/minecraft-MSL-server/releases/tag/v1.6.1)：

- `Minecraft-Server-Launcher-Pro-Max-1.6.1-Windows-Setup.exe` — Windows 安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.1-Windows-Portable.exe` — Windows 便携版（自动更新资产）
- `minecraft-server-launcher-pro-max_1.6.1_amd64.deb` — Linux Debian/Ubuntu 安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.1-Linux-x86_64.tar.gz` — Linux 便携版
- `Minecraft-Server-Launcher-Pro-Max-1.6.1-macOS-Universal.dmg` — macOS Apple Silicon + Intel 通用安装包

软件内「检查更新」读取本仓库 `update.json`，并自动从 Release 资产或镜像节点下载对应平台更新包。
