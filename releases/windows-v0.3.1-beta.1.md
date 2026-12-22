[**下载安装包**](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/Simple-Shuyue-0.3.1-Windows-x64-Setup.exe) · [**下载便携 ZIP**](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/Simple-Shuyue-0.3.1-Windows-x64-Preview.zip) · [两端对应源码](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/Shuyue-0.3.1-build63-source.zip) · [SHA-256 校验清单](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/SHA256SUMS)

适用于 Windows 10 / 11 x64。此为 **0.3.1 Beta 1**，尚未签名，Windows 可能显示安全提示。建议先备份旧版和课件，在课件副本上试用。

- **安装版**运行 Setup.exe，按当前用户安装。可从 QMD 文件的「打开方式」中选择 Simple Shuyue。卸载请使用 Windows 设置中的应用列表。
- **便携版**完整解压到新文件夹，再打开 `Windows-x64\SimpleShuyue.exe`。保留同目录下的 DLL、runtime 和 Studio。程序仍使用当前用户的数据目录。

两种方式都需要 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。首次打开需联网下载约 23 MB 的 Pandoc 和 TikZ 组件。完成后可离线编辑、编译和试讲本地课件。在线视频仍需联网。

### 本版变化

Windows 桌面服务已改用随包提供的 Deno 2.9.9 x64。程序包含 .NET 8，无需另装 Node.js、Deno 或 Quarto。

编辑画布现在显示课件的静态背景。悬停时出现的编辑工具不占用课件空间，也不会进入放映。支持主题继承的本地 Vizzy 组件可以使用透明背景，跟随课件的文字色和链接色。

在「设置」里可手动检查更新或导出 AI 创作技能。已有 QMD 可继续使用，换机时请带上相对路径引用的图片、CSS 和互动组件。已有 HTML 可继续放映，如需应用新样式，请从 QMD 重新导出。两端共用 0.3.1 的编辑器和课件格式。

### 验证与源码

已在 Windows Server 2022 x64 上自动验证安装和卸载、QMD 文件关联、便携版解压启动、WebView2 编辑与试讲、离线重启和导出。Windows 10 / 11 的手动操作、旧版覆盖升级和高 DPI 显示仍待实机验收。

在 PowerShell 中运行 `Get-FileHash .\Simple-Shuyue-0.3.1-Windows-x64-Setup.exe -Algorithm SHA256`，与校验清单核对。验证便携版时替换文件名即可。安装目录和便携包均附对应源码。单独下载的源码 ZIP 与 Mac 构建 63 共用，原创程序采用 GPL-3.0-or-later。

[第三方说明](https://github.com/Biao-Math/Simple-Shuyue/blob/windows-v0.3.1-beta.1/THIRD_PARTY_NOTICES.md) · [上一版 Windows 0.3.0 Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.3.0-beta.1)
