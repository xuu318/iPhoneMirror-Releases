# iPhone Windows 下载与更新

本仓库专门存放 iPhone 的 Windows 安装包和更新版本。应用源码位于 [xuu318/iPhoneMirror](https://github.com/xuu318/iPhoneMirror)。

**[下载最新版本](https://github.com/xuu318/iPhoneMirror-Releases/releases/latest)**

每个正式版本提供：

- `iPhone-Setup-v*-x64.exe`：Windows x64 安装版。
- `iPhone-v*-win-x64.zip`：Windows x64 便携版。
- `iPhone-UxPlay-v*-win-x64.zip`：可选无线接收组件。
- `SHA256SUMS.txt`：安装包与组件的 SHA-256 校验值。
- `*-sbom.spdx.json`：软件物料清单。

从 v1.8.22 起，安装版和便携版均附带对应源码。安装或解压后，打开程序目录中的 `Source/iPhoneMirror-source.zip` 即可查看源码、构建脚本和许可文件。v1.8.20 和 v1.8.21 的源码归档保留在历史版本附件中。

## 从旧版本迁移

v1.8.20 及更早客户端内置旧服务器更新地址。请手动下载安装 v1.8.21 或更新版本一次；迁移后，客户端通过本仓库的 GitHub Releases API 检查版本，并校验下载文件大小和 SHA-256，不再请求旧服务器。

v1.8.20 为迁移保留的历史原始安装包，其自动更新功能仍使用旧地址。

## 完整性验证

可在 PowerShell 中执行 `Get-FileHash .\iPhone-Setup-v<版本>-x64.exe -Algorithm SHA256`，将结果与该版本的 `SHA256SUMS.txt` 比较。正式发布先上传为草稿，核对 GitHub 资产大小与 digest 后才公开。

本仓库不保存构建凭据或服务器密钥，也不将大型安装包提交进 Git 历史。问题反馈请前往 [源码仓库 Issues](https://github.com/xuu318/iPhoneMirror/issues)。
