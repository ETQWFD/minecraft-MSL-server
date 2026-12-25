# Minecraft Server Launcher Pro Max · 发布与更新仓库

**by ET** · Windows / Linux / macOS 三平台 Minecraft 服务器桌面启动器 + HTTPS 网页面板。

## v1.6.3 重点

- **修复 3D 地图不显示**：适配 Minecraft 26.2 新世界格式（`dimensions/minecraft/<dimension>/region`、出生点 `Data.spawn.pos`、玩家数据 `players/data/<uuid>.dat` + NBT `Dimension`），继续兼容旧版 `region`/`DIM-1`/`DIM1` 与 Bukkit 多世界目录
- **地图自动定位与跟随**：出生点附近没有完整地形时，自动定位到在线玩家或最近的已生成区域；玩家走出当前视野时地图自动跟随；手动点「回到出生点」不会被自动拉走
- **更快更省资源**：玩家位置刷新只重读实体文件，不再每次重建整张地形；自适应 8/16/30 秒刷新
- **更稳的区块读取**：支持外部 `.mcc` 区块、LZ4 压缩区块；单个损坏区块不会拖垮整张地图
- **真实世界验证**：官方 Minecraft 26.2 完整生成世界（1024 区块 / 13456 列有效地形）实测渲染地形、水域、洞穴、生物与玩家 3D 皮肤，115 项测试全部通过

## 下载

前往 [Releases](https://github.com/ETQWFD/minecraft-MSL-server/releases/tag/v1.6.3)：

- `Minecraft-Server-Launcher-Pro-Max-1.6.3-Windows-Setup.exe` — Windows 安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.3-Windows-Portable.exe` — Windows 便携版（自动更新资产，已 Authenticode 签名）
- `minecraft-server-launcher-pro-max_1.6.3_amd64.deb` — Linux Debian/Ubuntu 安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.3-Linux-x86_64.tar.gz` — Linux 便携版
- `Minecraft-Server-Launcher-Pro-Max-1.6.3-macOS-Universal.dmg` — macOS Apple Silicon + Intel 通用安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.3-src.zip` — 完整源码

## 3D 地图说明

打开网页面板「3D 地图」即可查看服务器世界地形、生物与玩家。支持主世界 / 下界 / 末地切换；未生成的维度会明确提示“该维度还没有生成地形”，不会显示假地形。支持定位玩家并聚焦查看 3D 皮肤、回到出生点、显示/隐藏生物与离线玩家。若自动定位没有对准你的位置，可在「定位玩家…」下拉框直接选择在线玩家。

by ET
