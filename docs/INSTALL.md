# 安装指南

## 运行环境

- Windows 10/11 或 macOS 13+（桌面客户端）；Linux 可使用服务端单文件程序。
- ADB（Android Debug Bridge）可用；部分桌面安装包会使用内置或随包提供的 ADB。
- Android 设备已开启「开发者选项 → USB 调试」，或已通过无线调试连接。
- 浏览器访问需要 Chrome 94+ 或 Edge 94+（支持 WebCodecs）；非 localhost 的局域网/公网访问需要 HTTPS。

## Windows 桌面版

1. 在 [Releases](https://github.com/ssaiym/Farm-Releases/releases/latest) 下载 `farm-<版本>-windows-x86_64-gui-setup.exe`。
2. 运行安装程序并按向导完成安装，首次启动如出现 Windows SmartScreen 提示，请确认文件来源后选择「更多信息 → 仍要运行」。
3. 将 Android 设备通过 USB 连接电脑，在手机上允许 USB 调试授权。
4. 打开 Farm，等待设备出现在列表中；点击设备卡片即可投屏和操作。

## Windows 服务端单文件程序

下载 `farm-windows-cli-amd64.exe`，在目标目录运行：

```powershell
.\farm-windows-cli-amd64.exe
```

默认监听本地地址；需要局域网访问时请按应用启动日志给出的地址访问。可用 `--help` 查看监听地址、数据目录等参数。

## Linux 服务端

```bash
chmod +x farm-linux-amd64-cli
./farm-linux-amd64-cli
```

ARM64 设备使用 `farm-linux-arm64-cli`。需要系统已配置可用的 ADB 与设备访问权限。

## macOS 桌面版

1. 从 Releases 下载对应芯片架构的 `farm-<版本>-macos-<架构>-gui.dmg`：
   - Apple Silicon 选择 `macos-arm64`
   - Intel 选择 `macos-amd64`
2. 打开 DMG，将 Farm 拖入「应用程序」。
3. 首次打开若被系统拦截，请右键应用选择「打开」，或按 DMG 内附带的说明处理。
4. 连接 Android 设备并在手机上允许 USB 调试授权。

## 无线 ADB

在 Android 11+ 上可使用「无线调试」配对并连接。也可以先通过 USB 连接，待设备出现后再由 Farm 或 ADB 工具切换到网络地址。

## 数据目录与配置

- Windows 桌面版的数据通常位于用户应用数据目录下的 `com.farm.desktop`。
- 服务端单文件程序默认使用当前工作目录下的 `data/`、`configs/` 保存配置与数据。
- 涉及中心节点、FRP 或管理员登录的凭据只保存在本机配置中，不会写入本文档仓库。
