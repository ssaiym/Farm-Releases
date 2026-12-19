# 常见问题与排障

## 能看到设备卡片但没有画面

1. 确认设备已开启 USB 调试并已允许本机授权；可用 ADB 检查：

   ```bash
   adb devices
   ```

2. 确认浏览器为 Chrome / Edge 94+，并通过 `localhost`、`127.0.0.1` 或 HTTPS 访问（WebCodecs 需要安全上下文）。
3. 部分厂商 ROM 在 Android 12 及以上会对 `app_process` 启动的编码器崩溃；新版本会自动尝试系统录屏等回退通道。若仍无画面，请更新到最新 Releases，并记录设备型号、Android 版本与日志。
4. 确认没有其它 ADB 工具或手机助手占用 USB 设备；同一台设备同时只能被一个 ADB 服务器持有。

## 能看画面但无法操作

1. 确认当前账号对设备有「可操作」权限，而不是只读权限。
2. 确认浏览器页面处于安全上下文，且投屏会话未处于错误/只读状态。
3. 若使用远程访问或 FRP 转发，确认转发通道工作正常且会话未被切换为只读。

## 浏览器提示不支持或没有画面

- 请使用 Chrome 或 Edge 94 以上版本。
- 局域网访问默认使用 HTTPS；如果使用自签证书，需要先在浏览器中信任该证书。
- 请勿使用过旧的 WebView 或嵌入式浏览器。

## Windows 安装时被 SmartScreen 拦截

请确认安装包来自本仓库的 Releases 页面，然后在提示中选择「更多信息 → 仍要运行」。不要运行来源不明的安装包。

## 检查更新提示未配置更新源

- v2.0.76 起官方版本默认使用 `https://ssaiym.github.io/Farm-Releases/updates`，不需要手工填写。
- 旧版本请在管理后台「更新源」填写 `https://ssaiym.github.io/Farm-Releases/updates` 并保存，或手动下载一次新版本安装包。
- 如果手动填写了自建更新源且已经关闭「从服务器更新」，显式关闭会禁用在线更新，需要重新开启。

## 更新源检查失败或提示下载地址无效

- 确认更新源填写到 `/updates` 层级，例如 `https://ssaiym.github.io/Farm-Releases/updates`，不要直接填单个 `latest.json`。
- GitHub Pages 暂不可达时，可改用 `https://raw.githubusercontent.com/ssaiym/Farm-Releases/main/updates`。
- 服务端单文件自更新只会接受与配置更新源同源的下载地址，或公开更新源对应 GitHub 仓库当前版本的 Release 附件；下载前还会校验 SHA-256 和 `--version`。
- 更新源不可用时不会影响本地已安装版本；可手动从 Releases 下载安装包。

## 下载更新失败

- 确认网络能访问 `github.com` 与 GitHub Release 的下载跳转地址；代理环境请允许应用访问。
- 可手动打开 Releases 页面下载对应版本安装包，校验失败时不要运行。
- Windows 桌面版请保留数据目录，重新安装完整安装包不会删除已有配置与数据。

## 源代码在哪里

本仓库只存放说明文档、更新清单与编译后的发布包，不公开源代码。如需反馈问题，请提供运行版本、操作系统、Android 版本、设备型号、复现步骤与相关日志。
