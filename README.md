# Farm Releases

Farm 是一款基于 Go 与 WebCodecs 的 Android 设备投屏与控制工具，支持浏览器直接访问、桌面客户端、多设备监控、文件管理、ADB 终端与内网穿透。

本仓库**只发布使用说明、更新说明和编译后的安装包**，不包含源代码。源代码维护在私有仓库中；每次版本发布由公开仓库的 Actions 通过只读部署密钥拉取私有源码构建，并同步到这里的 Releases 与更新清单。

## 下载

- 最新版本：[GitHub Releases](https://github.com/ssaiym/Farm-Releases/releases/latest)
- 全部版本：[Releases](https://github.com/ssaiym/Farm-Releases/releases)
- 自动更新清单：[updates/latest.json](https://ssaiym.github.io/Farm-Releases/updates/latest.json)
- 在线使用文档：[https://ssaiym.github.io/Farm-Releases/](https://ssaiym.github.io/Farm-Releases/)

每个 Release 提供以下文件（按版本实际构建结果为准）：

| 文件 | 用途 |
| --- | --- |
| `farm-<版本>-windows-x86_64-gui-setup.exe` | Windows 桌面安装包（推荐） |
| `farm-windows-gui-amd64.exe` | Windows 桌面便携程序 |
| `farm-windows-cli-amd64.exe` | Windows 服务端单文件程序 |
| `farm-linux-amd64-cli` / `farm-linux-arm64-cli` | Linux 服务端单文件程序 |
| `farm-macos-amd64-cli` / `farm-macos-arm64-cli` | macOS 服务端单文件程序（命令行） |
| `farm-<版本>-macos-amd64-gui.dmg` / `farm-<版本>-macos-arm64-gui.dmg` | macOS 桌面安装包 |
| `desktop-latest.json` | Windows 桌面自动更新索引（兼容旧版 Tauri 更新器） |

## 快速开始

1. 在 Android 设备上开启「开发者选项 → USB 调试」，用 USB 连接电脑。
2. 在电脑上安装并启动 Farm；设备首次连接时在手机上允许 USB 调试授权。
3. 打开 Farm 的设备列表，点击设备卡片进入投屏页面即可查看画面并操作设备。
4. 浏览器访问需要 Chrome / Edge 94+（支持 WebCodecs）；局域网或公网访问时请使用 HTTPS 或 localhost。

详细说明：

- [安装指南](docs/INSTALL.md)
- [更新说明](docs/UPDATE.md)
- [常见问题与排障](docs/FAQ.md)

## 更新方式

- v2.0.76 起，官方发布版本默认从 `https://ssaiym.github.io/Farm-Releases/updates` 检查更新，无需手工配置；旧版本请在后台填写该更新源，或手动安装一次新版本。
- 桌面客户端：在应用内检查更新，或从 Releases 下载最新安装包覆盖安装。
- 自行部署的服务：在后台配置自建更新源，或替换对应的可执行文件；显式配置优先于官方默认源。
- 更新包均带 SHA-256 校验值，记录在 `updates/latest.json` 中；更新前建议备份正在使用的数据目录与配置。

## 说明

- 本仓库不公开源代码、内部部署配置或任何凭据。
- 版本构建由公开仓库的 Actions 通过只读权限拉取私有源码后执行；构建产物仅以 Release 附件与更新清单形式公开。
- 使用过程中遇到问题，请附上系统版本、Android 版本、设备型号、是否 USB 连接以及应用日志。
