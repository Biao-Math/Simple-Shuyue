**[下载 Windows 轻量安装包 · 98.8 MiB（推荐）](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.0-beta.1/Simple-Shuyue-0.3.0-Windows-x64-Light-Setup.exe)**　[下载离线安装包 · 378.4 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.0-beta.1/Simple-Shuyue-0.3.0-Windows-x64-Setup.exe)

适用于 Windows 10 / 11 x64。两个安装包的应用功能相同，任选一个即可。轻量包先检测电脑已有的 WebView2，缺少时才联网下载安装。离线包包含完整的 WebView2 运行库安装程序，适合无法联网的教室或机房。

### 开始试用

运行安装程序，按照提示完成安装。安装程序尚未进行代码签名，Windows 可能显示安全提示。建议先使用课件副本。

- 按 **Ctrl+Enter** 试讲内置的 Rauch 样课。按 **Ctrl+O** 打开 QMD，按 **Ctrl+E** 导出源码包或演示包。
- 可以从 QMD 文件的“打开方式”中选择 Simple Shuyue，安装不会覆盖已有的默认应用。如需卸载，请打开 Windows“设置”中的“应用”，找到 Simple Shuyue 并选择“卸载”。
- 已内置 .NET、Node.js 和数学排版资源，无需另装 Quarto 或 TeX。可以离线编辑、编译和演示本地课件，播放在线视频仍需联网。

### 校验与测试

在下载目录打开 PowerShell，运行对应命令，将 Hash 与校验文件内的 SHA-256 比对，忽略字母大小写。

| 校验文件 | PowerShell 命令 |
| --- | --- |
| [轻量包](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.0-beta.1/Simple-Shuyue-0.3.0-Windows-x64-Light-Setup.exe.sha256) | `Get-FileHash .\Simple-Shuyue-0.3.0-Windows-x64-Light-Setup.exe -Algorithm SHA256` |
| [离线包](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.0-beta.1/Simple-Shuyue-0.3.0-Windows-x64-Setup.exe.sha256) | `Get-FileHash .\Simple-Shuyue-0.3.0-Windows-x64-Setup.exe -Algorithm SHA256` |

两个安装包均通过 GitHub Actions 的 Windows Server 2022 自动化验证，覆盖安装、启动、课件预览与保存、导出、QMD 打开方式和卸载。Windows 10 / 11 桌面端人工验收尚未完成。

这是下载中心首次发布 Windows 测试版，暂无上一版下载。[第三方组件与许可](https://github.com/Biao-Math/Simple-Shuyue/blob/windows-v0.3.0-beta.1/THIRD_PARTY_NOTICES.md)
