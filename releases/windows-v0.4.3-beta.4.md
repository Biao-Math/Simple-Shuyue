# Simple Shuyue for Windows 0.4.3 Beta 4（x64，预发布）

[下载 Windows x64 轻量安装包 / Windows x64 light installer](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.3-beta.4/Simple-Shuyue-0.4.3-Windows-x64-Light-Setup.exe) · [完整对应源码 ZIP / Corresponding source ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.3-beta.4/Shuyue-Windows-0.4.3-beta.4-source.zip) · [SHA-256 校验清单 / SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.3-beta.4/SHA256SUMS)

适用于 **Windows 10 / 11 x64**。安装包未签名，Windows 可能会提示。请核对来源与校验值。

## 本次更新

- **分屏编辑** 切回源码时保留光标和选区。保存后仍可撤销刚才的编辑。
- **文献库** 导入 BibTeX、RIS 或 CSL JSON，搜索文献并选择引用样式。
- **公式与定理** 给行间公式设置标识，点击引用跳到对应公式。定理名称和引用简称可分别设置。
- **互动演示** 把项目里的 HTML 拖到插入线即可添加 Vizzy 组件。组件状态可以联动同页的分步内容。
- **本地视频** 试播 MP4 或 WebM 选段，保留原片并设置播放范围，或将片段另存后插入。

## What's new

- **Split editing** Keep the caret and selection when returning to the source. Undo an edit even after saving.
- **Reference library** Import BibTeX, RIS or CSL JSON, search your library and choose a citation style.
- **Equations and theorems** Label a display equation and follow its cross-reference. Customize theorem headings and reference names separately.
- **Interactive slides** Drag a local HTML file to the insertion line to add a Vizzy component. Link its state to a fragment on the same slide.
- **Local video** Preview a range of an MP4 or WebM video. Keep the full file with playback limits or save and insert a separate clip.

## 试用新版

从「帮助 → 亚历山大角球」打开英文课件。在第 4 页切换构造步骤，在第 13 页左右拖动红圈。应用只附带这份课件的 QMD、样式、插图和互动组件，使用时在本机编译。三维图形需要 WebGL 2。

在 QMD 或分屏正文输入 `@` 查找交叉引用，输入 `[@` 查找文献。将文字和公式绑定到同一个演示步骤时，在本地 Vizzy 的「更多设置 → 联动本页内容」为两项选择同一个状态。组件须提供可识别的步骤。

只设置播放范围时，导出的课件仍含完整视频。只分享选段时，请用「另存片段并插入」，核对导出内容后再分享。另存取决于本机编解码支持。

## 安装与校验

备份课件，保存文稿后退出术曰。在下载目录用 PowerShell 执行 `Get-FileHash .\Simple-Shuyue-0.4.3-Windows-x64-Light-Setup.exe -Algorithm SHA256`，与 `SHA256SUMS` 中的同名文件比对。运行安装程序，按需联网补齐 .NET 8 桌面运行库 x64、WebView2 和 Deno。首次运行按需获取并校验 Pandoc 和 TikZJax，之后可离线编辑、编译和演示。

已在 Windows Server 2022 验证安装与卸载、文件关联、离线重开，以及 WebView2 的分屏编辑、撤销与导出。助手可连接本机 OpenAI 兼容服务或 ACP WebSocket。服务端负责模型和工具权限，听写可用 Win+H。此版不含 Mac 的本机程序检测和登录管理。Windows 10 和 11 实机安装、升级、多屏缩放和中文输入法仍待人工验证。

原有 QMD、相对资源路径、页面 ID 和笔迹可继续使用。已有 HTML 可照常放映。要应用新版排版，请重新编译并导出。在「软件更新」可离线回看本版要点，检查新版需手动点击。

安装应用无需另下源码。上方的完整对应源码 ZIP 含构建脚本、许可和第三方声明。GitHub 自动生成的 Source code 归档只含下载中心资料。单独复制安装的 Skill 请更新整个目录。

如需回退，请先备份文稿，再安装 [Windows 0.4.3 Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.3-beta.1)。旧版对联动、选段和新增引用格式的支持有限。

## Try this build

Choose **Help → The Alexander Horned Sphere**. Try the three construction steps on slide 4, then drag the red loop left or right on slide 13. The app compiles the bundled QMD, styles, illustrations and interactive components locally. The 3D models need WebGL 2.

In QMD or Split view, type `@` for a cross-reference or `[@` for a citation. To reveal text and an equation together, open **More Settings → Sync Slide Content** on a local Vizzy widget that exposes steps. Choose the same state for both items.

Playback limits leave the original video in the exported deck. To share just an excerpt, save and insert a separate clip and check the export. Encoding support depends on the device.

## Installation and verification

Windows 10 or 11 on x64. The installer is unsigned. Check its source and checksum before you run it.

Save your work, back up the app and your decks, then quit Simple Shuyue. In PowerShell, run `Get-FileHash .\Simple-Shuyue-0.4.3-Windows-x64-Light-Setup.exe -Algorithm SHA256` in your download folder and compare the result with `SHA256SUMS`. Run the installer. Setup and first launch may download .NET 8 Desktop Runtime, WebView2, Deno, Pandoc and TikZJax. Once the components are ready, local decks work offline.

We tested the installer and WebView2 on Windows Server 2022. Installation, upgrades and removal on physical Windows 10 and 11 PCs still need verification. The assistant connects to OpenAI-compatible local services or ACP WebSocket endpoints.

Existing QMD files, relative paths, slide IDs and ink remain compatible. Previous HTML presentations still play. Compile and export again to use the new layouts. The installed release notes work offline. Checking for updates is manual.

The separate corresponding source ZIP above includes the build scripts, licenses and third-party notices. GitHub’s automatic source archives contain only the download center files. Replace the whole skill directory if you installed it separately.

To roll back, back up your work before installing [Windows 0.4.3 Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.3-beta.1). Older versions may not reproduce fragment links, playback ranges or citation styles.
