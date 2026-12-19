# 更新说明

## 发布与下载

- 版本发布在 [GitHub Releases](https://github.com/ssaiym/Farm-Releases/releases)。
- 每个版本包含 Windows 桌面安装包、Windows 服务端单文件、Linux 服务端、macOS 命令行程序及 macOS DMG（按实际构建结果为准）。
- 自动更新清单地址：`https://ssaiym.github.io/Farm-Releases/updates/latest.json`。
- 若页面暂未刷新，可直接使用原始文件地址：`https://raw.githubusercontent.com/ssaiym/Farm-Releases/main/updates/latest.json`。

## 在应用内更新

1. 打开管理后台或客户端中的「更新源」/「检查更新」入口。
2. 将更新源根地址设置为：

   ```text
   https://ssaiym.github.io/Farm-Releases/updates
   ```

3. 检查到新版本后，按提示下载并安装。
4. 安装前应用会校验安装包的 SHA-256；校验失败会拒绝安装。

也可以随时手动打开 Releases 页面下载最新安装包覆盖安装。Windows 桌面安装包、服务端单文件程序与 macOS DMG 都是完整包，手动安装不会依赖旧版本残留文件。

## 版本说明

每个 Release 的正文与 `updates/latest.json` 中的 `notes` 字段记录该版本的变更说明和验证范围。未在真机或特定系统上验证的内容会在说明中明确标注。

## 回滚

- 桌面客户端：重新下载并安装上一个版本的安装包即可。
- 服务端单文件程序：停止服务，替换为上一版本的可执行文件，保留原数据目录与配置后重启。
- 更新前建议备份数据目录与配置目录。

## 维护者发布流程

1. 在私有源码仓库修改代码并更新版本号与版本文档。
2. 提交并推送 `main`，运行相关测试。
3. 创建并推送与 `VERSION` 一致的 tag，例如 `v2.0.75`。
4. 公开仓库 Actions 通过只读 deploy key 检出私有源码的对应 tag，构建各平台产物，发布到本仓库的 Releases，并更新 `updates/latest.json` 与 `docs/`。
5. 在 Releases 与 `updates/latest.json` 核对版本、文件大小与 SHA-256。

本仓库不包含源代码，也不接受直接提交构建产物；请通过 Releases 下载正式版本。
