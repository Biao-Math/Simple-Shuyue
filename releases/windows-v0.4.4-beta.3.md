# Simple Shuyue for Windows 0.4.4 Beta 3（x64，预发布）

[下载 Windows x64 轻量安装包 / Windows x64 light installer](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.3/Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe) · [完整对应源码 ZIP / Corresponding source ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.3/Shuyue-Windows-0.4.4-beta.3-source.zip) · [SHA-256 校验清单 / SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.3/SHA256SUMS)

适用于 **Windows 10 / 11 x64**。安装包未签名，Windows 可能会提示。请核对来源与校验值。

[中文操作手册](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.md) · [English user guide](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.en.md)

## 本次更新

1. 标题可以只显示在大纲和放映菜单中，页面上不留空位。
2. 新建文件时可以为文稿和素材创建独立文件夹。
3. 在资源管理器里双击本地 HTML 文件即可静态预览。
4. 开启自动保存后，已命名的文稿会在停笔 10 秒后或主动编译、试讲前保存。
5. 关闭或切换文稿时，术曰会检查未保存的修改，并保留保存期间的新编辑。
6. 图片可以裁成圆形、翻转、旋转或调色，原图保持不变。
7. 本地视频移动或改名后，可以重新定位文件并保留播放设置。
8. 正文视频可以按原比例填满页面剩余高度。
9. 导出时可选择只打包本地视频选段，默认仍包含原片。
10. 修复了其他一些已知问题。

## What's new

1. Show a title in the outline and slide menu without taking up space on the slide.
2. Create a separate folder for a new document and its media.
3. Double-click a local HTML file in Explorer to preview it without running scripts.
4. With autosave on, named documents save after ten seconds of inactivity or before you start a render or presentation.
5. When you close or switch documents, Shuyue checks for unsaved changes and keeps edits made during a save.
6. Crop an image to a circle, flip it, rotate it or adjust its colors without changing the original.
7. Relink a moved or renamed video without losing its playback settings.
8. Fit a video to the remaining slide height while keeping its aspect ratio.
9. Export only selected video clips or keep the full videos included by default.
10. Fixed several other known issues.

## 使用提示

在「格式 → 页面设置 → 基础设置」里勾选「标题仅在大纲显示」，填写大纲名称。取消勾选并应用即可恢复页面标题。

视频起止时间只控制播放范围。若要排除原片，请在「文件 → 导出」勾选「只导出选段，排除原片」。每次可导出一份文稿中的 1 至 4 个本地正文视频选段。含子稿或整段视频引用、文件不可读或设备不支持编码时，先另存片段并核对资源。分享前请解压检查。

## 安装与校验

保存文稿，退出术曰，备份课件与配套资源。在下载目录用 PowerShell 执行 `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256`，与 `SHA256SUMS` 中的同名记录核对。在自己的 Windows 账户下运行轻量安装包。安装程序会按需下载 .NET 8 桌面运行库 x64、WebView2 和 Deno。首次打开时请联网获取 Pandoc 和 TikZJax。组件就绪后可离线编辑、编译和演示本地课件。

原有 QMD、相对资源路径、页面标识和笔迹可继续使用。要让已导出的 HTML 使用新版放映功能，请重新编译并导出。「软件更新」里可以离线回看本版变化，需要时点「检查更新」。课件助手连接已启动的 OpenAI 兼容服务或 ACP WebSocket，模型与工具权限由服务端管理。可在设置中导出创作 Skill。

安装应用无需另下源码。对应源码含构建脚本及许可，请使用本页顶部的「完整对应源码 ZIP」。GitHub 自动生成的 Source code 归档只含下载中心资料。如需回退，请先备份，再安装[上一版 Windows 0.4.3](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.3-beta.4)。

## Using the new options

In **Format → Page Settings → General**, select **Show title only in outline** and enter a name. Clear the option and apply to put the title back on the slide.

Start and end times control playback. To leave out the original video, choose **File → Export** and select **Export clips only, exclude originals**. Export one to four ranges from local videos in the body of a single document. If it includes other documents or references a full video, or if the encoder or source is unavailable, check the files and save the clips separately. Unzip the package and review its contents before sharing.

## Installation and checksums

This prerelease requires Windows 10 or 11 on x64. The installer is unsigned. Check the source and checksum before running it. Save your work, quit Shuyue and back up your documents and their resources. In the download folder, run `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256` in PowerShell and compare the result with the matching line in `SHA256SUMS`. Run the light installer under your Windows account. It downloads the .NET 8 Desktop Runtime for x64, WebView2 and Deno as needed. Keep the PC online during initial setup to download Pandoc and TikZJax. Once setup finishes, local editing, rendering and presenting work offline.

You can keep your QMD files, relative paths, slide IDs and ink. Render and export again to update an existing HTML presentation. Review these changes offline in **Software updates**, or select **Check for updates** when online. Connect the assistant to a running OpenAI-compatible service or ACP WebSocket. The service manages models and tool permissions. Export the authoring skill from Settings.

You only need the installer to use the app. For build scripts and licenses, choose **Corresponding source ZIP** at the top. GitHub’s automatic Source code archives contain only the download site. To revert, back up your files and install the [previous Windows 0.4.3 release](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.3-beta.4).
