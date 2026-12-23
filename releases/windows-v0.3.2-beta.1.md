# Simple Shuyue for Windows 0.3.2 Beta 1（x64，测试版）

[下载安装包](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.2-beta.1/Simple-Shuyue-0.3.2-Windows-x64-Light-Setup.exe) · [对应源码与构建脚本](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.2-beta.1/Shuyue-Windows-0.3.2-beta.1-source.zip) · [SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.2-beta.1/SHA256SUMS)

适用于 Windows 10 / 11 x64。轻量安装包约 3.92 MiB，尚未签名，系统可能显示安全提示。退出术曰后运行安装程序。它会检查并按需下载 .NET 8 桌面运行库 x64、WebView2 和 Deno。首次启动按需获取 Pandoc 和 TikZJax，约 23 MB。网络中断后可重试。

放映时点左下角的 1、2、3 切换透明板。每页只显示一张，切回该页会恢复上次选择，重新打开时默认显示第一张。导出笔迹包含全部三张板。旧 HTML 仍可放映，需重新编译才能换板。

本页 EXE 已在 Windows Server 2022 自动验证安装、QMD 关联、WebView2 启动、保存重开、交互放映、离线重启、导出和卸载。Windows 10 / 11 实机安装、升级和卸载仍待人工验收。

在 PowerShell 下载目录执行 `Get-FileHash .\Simple-Shuyue-0.3.2-Windows-x64-Light-Setup.exe -Algorithm SHA256`，对照 SHA256SUMS 中的同名文件。只需下载安装包。完整源码另附，GitHub 自动生成的 Source code 归档仅含下载中心资料。

安装前请备份应用和课件。组件准备完成后可以离线编辑、编译和放映。首次使用可打开《直线的斜率》，到第二页拖动滑块。内置 AI 技能可以导出。沿用 0.3.1 的 QMD、资源路径、页面 ID 和笔迹格式，已有 HTML 可继续放映。修改课件后请重新导出。

如需回退，请先备份应用和课件，再安装[上一版](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.3.1-beta.5)。
