# 更新说明

## 更新源与下载

- 版本发布在 [GitHub Releases](https://github.com/ssaiym/Farm-Releases/releases)。
- 每个版本包含 Windows 桌面安装包、Windows 服务端单文件、Linux 服务端、macOS 命令行程序及 macOS DMG（按实际构建结果为准）。
- 官方更新清单：`https://ssaiym.github.io/Farm-Releases/updates/latest.json`。
- GitHub Pages 暂不可达时可使用原始文件地址：`https://raw.githubusercontent.com/ssaiym/Farm-Releases/main/updates`。

从 v2.0.76 起，公开发布的官方程序默认使用上述公开更新清单，无需手工配置即可在应用内检查更新。公开清单里的每个平台条目都带版本号、文件大小、SHA-256 与 GitHub Release 下载地址。

如果部署方使用自建更新源，可在管理后台「更新源」显式填写并保存，或写入 `configs/updater.json`。显式配置优先于官方默认源；关闭在线更新也会同时停用所有回退源。

## 在应用内更新

1. 打开应用中的「检查更新」或「软件更新」入口。
2. 发现新版本后，下载并安装：
   - **Windows 桌面版**：下载完整安装包并校验 SHA-256，进入维护状态后启动安装器，安装完成自动重启。
   - **独立服务端单文件程序**（standalone）：下载当前平台的程序，校验 SHA-256 与 `--version` 后受控重启；启动失败会回滚旧程序与数据库文件。
   - **systemd / Docker / 桌面安装版服务端**：应用内只提示对应的更新方式，不直接替换正在运行的文件。
   - **macOS 桌面版**：当前提供 DMG 手动下载安装；应用内会提示新版本并给出下载入口。
3. 安装前应用会校验安装包的 SHA-256；校验失败会拒绝安装。

也可以随时手动打开 Releases 页面下载最新安装包覆盖安装。Windows 桌面安装包、服务端单文件程序与 macOS DMG 都是完整包，手动安装不会依赖旧版本残留文件。

## 旧版本升级

v2.0.75 及更早的官方构建没有内置公开更新源，或者仍会优先跟随旧中心地址。若这些版本检查不到新版本：

- 在管理后台「更新源」把地址设置为 `https://ssaiym.github.io/Farm-Releases/updates` 并保存；或
- 手动下载一次 v2.0.76 或更新版本的安装包。之后的版本会自动使用公开更新源。

跟随自建中心更新的旧客户端：发布工作流会把同一版安装包同步到中心的自托管更新源，在应用内检查更新即可升级；升级到 v2.0.76 及之后版本会自动改用公开更新源。

## 版本说明

每个 Release 的正文与 `updates/latest.json` 中的 `notes` 字段记录该版本的变更说明和验证范围。未在真机或特定系统上验证的内容会在说明中明确标注。

## 回滚

- 桌面客户端：重新下载并安装上一个版本的安装包即可。
- 服务端单文件程序：停止服务，替换为上一版本的可执行文件，保留原数据目录与配置后重启。
- 更新前建议备份数据目录与配置目录。

## 维护者发布流程

1. 在私有源码仓库修改代码，执行 `node scripts/bump-version.mjs` 与 `node scripts/sync-version.mjs`，并运行 `node scripts/sync-version.mjs --check`。
2. 更新对应版本的版本文档 `docs/versions/v<版本>-fix/version.md`（或 `-feature`）。
3. 提交并推送 `main`，运行相关测试。
4. 创建并推送与 `VERSION` 一致的 tag，例如 `v2.0.76`。
5. 公开仓库 Actions 通过只读 deploy key 检出私有源码的对应 tag，校验 `VERSION`、同步版本与 tag 一致，构建各平台产物，发布到本仓库的 Releases，并更新 `updates/latest.json` 与 `docs/`。
6. 公开工作流会校验 Release 的版本、说明、附件数量，以及清单里的全部平台、版本、SHA-256、大小与下载地址；校验失败则发布失败。配置了自托管更新源凭据时，还会把同一批产物同步到自托管更新源并校验版本、大小与摘要。

本仓库不包含源代码，也不接受直接提交构建产物；请通过 Releases 下载正式版本。
