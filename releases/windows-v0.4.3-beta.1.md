# Simple Shuyue for Windows 0.4.3 Beta 1（x64，预发布）

[下载 Windows x64 轻量安装包 / Windows x64 light installer](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.3-beta.1/Simple-Shuyue-0.4.3-Windows-x64-Light-Setup.exe) · [完整对应源码 ZIP / Corresponding source ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.3-beta.1/Shuyue-Windows-0.4.3-beta.1-source.zip) · [SHA-256 校验清单 / SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.3-beta.1/SHA256SUMS)

适用于 **Windows 10 / 11 x64**。安装包未签名，Windows 可能会提示。请核对来源与校验值。

## 本次更新

- **示范课件** 随附英文课件《亚历山大角球》。旋转三维模型，追踪红圈在分叉口的变化。
- **英文帮助** 操作手册和快速入门均可离线阅读，切换语言时保留当前章节。
- **拖动引用** 从资源管理器拖入另一份 QMD，在插入线处引用子课件。
- **内容排列** 选中相邻内容块，统一设置横排、竖排、对齐和间距。
- **快捷设置** 选中图片、行间公式或互动组件即可调整大小，或打开「边框与底纹」。

## What's new

- **Example deck** Explore The Alexander Horned Sphere. Rotate the 3D model and follow the red loop to either fork.
- **English help** Read the manual and quick start offline. Switch languages without losing your chapter.
- **Include a deck** Drag a QMD file from Explorer to the insertion line to include its slides.
- **Block layout** Select adjacent blocks to arrange them in a row or column and adjust alignment and spacing.
- **Quick settings** Select an image, display equation or interactive figure to resize it or open Borders and Shading.

## 试用示范课件

从「帮助 → 亚历山大角球」打开英文课件。在第 4 页切换构造步骤，在第 13 页左右拖动红圈。应用只附带这份课件的 QMD、样式、插图和互动组件，使用时在本机编译。三维图形需要 WebGL 2。

## 安装与校验

备份课件，保存文稿后退出术曰。在下载目录用 PowerShell 执行 `Get-FileHash .\Simple-Shuyue-0.4.3-Windows-x64-Light-Setup.exe -Algorithm SHA256`，与 `SHA256SUMS` 中的同名文件比对。运行安装程序，按需联网补齐 .NET 8 桌面运行库 x64、WebView2 和 Deno。首次运行按需获取并校验 Pandoc 和 TikZJax，之后可离线编辑、编译和演示。

已检查 WebView2 的课件编辑、编译和示例加载。助手可连接本机 OpenAI 兼容服务或 ACP WebSocket。服务端负责模型和工具权限，听写可用 Win+H。此版不含 Mac 的本机程序检测和登录管理。原生测试环境为 Windows Server 2022，Windows 10 和 11 实机安装、升级和卸载待人工验证。

原有 QMD、相对资源路径、页面 ID 和笔迹可继续使用。已有 HTML 可照常放映。要应用新版排版，请重新编译并导出。在「软件更新」可离线回看本版要点，检查新版需手动点击。

安装应用无需另下源码。上方的完整对应源码 ZIP 含构建脚本、许可和第三方声明。GitHub 自动生成的 Source code 归档只含下载中心资料。单独复制安装的 Skill 请更新整个目录。

如需回退，请先备份文稿，再安装 [Windows 0.4.2 Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.2-beta.1)。旧版可能无法显示新的排版效果。

## Try the example

Choose **Help → The Alexander Horned Sphere**. Try the three construction steps on slide 4, then drag the red loop left or right on slide 13. The app compiles the bundled QMD, styles, illustrations and interactive components locally. The 3D models need WebGL 2.

## Installation and verification

Windows 10 or 11 on x64. The installer is unsigned. Check its source and checksum before you run it.

Save your work, back up the app and your decks, then quit Simple Shuyue. In PowerShell, run `Get-FileHash .\Simple-Shuyue-0.4.3-Windows-x64-Light-Setup.exe -Algorithm SHA256` in your download folder and compare the result with `SHA256SUMS`. Run the installer. Setup and first launch may download .NET 8 Desktop Runtime, WebView2, Deno, Pandoc and TikZJax. Once the components are ready, local decks work offline.

We tested the installer and WebView2 on Windows Server 2022. Installation, upgrades and removal on physical Windows 10 and 11 PCs still need verification. The assistant connects to OpenAI-compatible local services or ACP WebSocket endpoints.

Existing QMD files, relative paths, slide IDs and ink remain compatible. Previous HTML presentations still play. Compile and export again to use the new layouts. The installed release notes work offline. Checking for updates is manual.

The separate corresponding source ZIP above includes the build scripts, licenses and third-party notices. GitHub’s automatic source archives contain only the download center files. Replace the whole skill directory if you installed it separately.

To roll back, back up your work before installing [Windows 0.4.2 Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.2-beta.1). Older versions may display new layouts differently.
