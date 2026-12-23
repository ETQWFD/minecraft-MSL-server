# Minecraft Server Launcher Pro Max · 发布与更新仓库

**by ET** · Windows / Linux / macOS 三平台 Minecraft 服务器桌面启动器 + HTTPS 网页面板。

## v1.6.2 重点

- **Windows 防火墙真实 UAC 授权**：非管理员运行点击「一键修复公网访问」/「放行防火墙端口」时，会真正弹出 Windows UAC 管理员授权窗口，不再静默调用 netsh 误报“已放行”
- **规则逐条校验**：通过 PowerShell `New-NetFirewallRule` 写入 TCP 8080、TCP 25565、UDP 25565、UDP 19132 入站放行规则，并用 `Get-NetFirewallRule` + `Get-NetFirewallPortFilter` 校验方向、动作、启用状态、协议与端口；全部通过才回报成功
- **失败不再假成功**：取消 UAC、等待超时、规则校验失败或缺少端口时明确提示“Windows 防火墙未放行”，写入警告日志；只放行 Minecraft 端口，不关闭整个 Windows 防火墙
- **网页端同步**：设置页提示 UAC 操作，修复按钮等待期间显示“等待 Windows 管理员授权（UAC 请点「是」）…”，等待超时从 60 秒延长到 180 秒
- 保留 v1.6.1 全部能力：矢量图标设置中心、核心市场 11 类图标卡片、Mod 市场真实 Modrinth 图标与简介、低 CPU 占用、检查更新弹窗与三平台安装包

## 下载

前往 [Releases](https://github.com/ETQWFD/minecraft-MSL-server/releases/tag/v1.6.2)：

- `Minecraft-Server-Launcher-Pro-Max-1.6.2-Windows-Setup.exe` — Windows 安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.2-Windows-Portable.exe` — Windows 便携版（自动更新资产，已 Authenticode 签名）
- `minecraft-server-launcher-pro-max_1.6.2_amd64.deb` — Linux Debian/Ubuntu 安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.2-Linux-x86_64.tar.gz` — Linux 便携版
- `Minecraft-Server-Launcher-Pro-Max-1.6.2-macOS-Universal.dmg` — macOS Apple Silicon + Intel 通用安装包
- `Minecraft-Server-Launcher-Pro-Max-1.6.2-src.zip` — 完整源码

## Windows 防火墙使用说明

点击「一键修复公网访问」后，请在**运行启动器的 Windows 电脑**上弹出的 UAC 窗口点击「是」。如果取消或关闭 UAC，日志会明确提示“Windows 防火墙未放行”，不会再显示“已放行”。放行后外网 IPv4 仍无法访问时，请检查路由器端口转发/UPnP、运营商 CGNAT 与云服务器安全组。
