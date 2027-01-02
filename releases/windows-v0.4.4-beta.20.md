# Simple Shuyue for Windows 0.4.4 Beta 20（x64，预发布）

[下载 Windows x64 轻量安装包 / Windows x64 light installer](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe) · [完整对应源码 ZIP / Corresponding source](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/Shuyue-Windows-0.4.4-beta.20-source.zip) · [SHA256SUMS](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/SHA256SUMS) · [签名更新清单 / Signed update feed](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/Simple-Shuyue-Windows-update.json)

适用于 **Windows 10 / 11 x64**。安装程序未经 Authenticode 签名，Windows 可能提示未知发布者。请先核对来源和校验值，保留系统安全保护。

**这一版的变化**

- 「帮助 → 意见反馈」可用 **Ctrl+V** 粘贴截图，或点「选择文件」多选 PNG、JPEG，最多 9 张，每张不超过 16 MB。点缩略图放大。点「保存」后，下次打开可继续编辑图文草稿。点「提交」并确认上传后，在飞书表单核对内容并提交。Windows 10/11 设备上的麦克风输入、系统截图粘贴和反馈实收仍待验证。
- 在资源管理器选中文件按空格，可逐页查看 HTML 课件、PDF 或阅读文本。HTML 预览不运行脚本，互动效果请打开原 QMD 试讲。
- 试排后，可视化画布更准确地显示表格列宽、边线和分栏中的图文位置。启动时一边检查本地组件，一边启动 WebView2。窗口会显示正在等待的步骤。停止听写时会保留已识别的文字。

本次修复了 Windows 打开意见反馈时可能出现的白屏。已在 Windows Server 2022 的原生窗口验证系统剪贴板、Ctrl+V、多选文件、图片预览和重启后恢复 9 张图片与文字。测试使用本地图片，未提交在线表单。

**升级方式**　从轻量版 Beta 8 起，可在原安装目录使用应用内更新。便携版及更早版本请手动安装。打开「设置 → 软件更新」并点「检查更新」。看到「立即更新」或「保存并更新」后再点击。签名清单用于校验更新包。

**Highlights**

- In **Help → Send Feedback**, paste screenshots with **Ctrl+V** or select up to nine PNG or JPEG files, each up to 16 MB. Review thumbnails and save the draft with its images locally. Confirm uploads and review the Feishu form before submitting. Avoid sensitive information.
- Press Space in Explorer to read text or page through a PDF or static HTML deck. Use the original QMD for interactive playback. The visual editor follows rendered table widths, borders and nested pictures more closely.
- Windows checks local components while starting WebView2, shows progress and keeps recognized text when you stop dictation. Microphone input, system screenshot pasting and feedback delivery on Windows 10/11 devices still need testing.

This build fixes a blank feedback window on Windows. In the native window on Windows Server 2022, we tested clipboard images, Ctrl+V, multi-file selection, image previews and restoration of text and nine images after a restart. The test used local images and did not submit the online form.

**Upgrading**　Light editions from Beta 8 support in-app updates in the original installation folder. Portable and older copies require a manual installation. Open **Settings → Software updates**, check for updates and choose **Update now** or **Save and update** when offered. The signed feed verifies the update package.

[中文操作手册](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.md) · [English user guide](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.en.md)

以下为两端 0.4.4 系列累计更新。 / Cumulative changes for both desktops in 0.4.4.

## 本次更新

1. 课件助手可请所选 Agent 自行搜图。点「预览图片」查看候选，点「选用此图」将请求放入输入框。确认改稿后，术曰会导入 Wikimedia Commons 等支持的图片直链。保存后可离线看图，旧稿可点「下载图片到课件」。
2. Windows 课件助手增加语音输入。需要麦克风和系统语音识别支持，转写后可修改再发送。
3. 可视化画布改进了行内样式和配色显示。最终效果请在试讲中核对。
4. Mac 190 和 Windows Beta 20 的「意见反馈」每条可附 9 张图。可连续粘贴截图或点「选择文件」多选。在问题框内点缩略图放大，点 × 移除。点「保存」将文字和图片一起保存在本机。点「提交」后确认「上传到表单」，核对图片再提交。Windows 10/11 设备上的系统截图和反馈实收待验证。
5. 在「软件更新」检查新版。看到「立即更新」或「保存并更新」时，点一次即可下载、校验、安装并重启。保存失败时会保留草稿并停止更新。
6. Windows Beta 7 修复了用向下键打开菜单会跳过首项的问题。聚焦「视图」后按 ↓ 即可选中「课件助手」，按 ↑ 可从末项开始。
7. Windows 在源码和分屏中停用「段落排版」。切回可视化并点选正文段落即可使用。「页面设置」在三种视图中均可用。
8. 课件助手取消了单张图片和每轮图片总大小的限制。所选客户端或模型仍可能限制图片大小。课件助手可读取 PDF、Word、PowerPoint 和表格。扫描 PDF 可按页发给支持图片的模型，无需先做 OCR。点文件名查看发送内容或选择页码。
9. 可与本机 WorkBuddy 或 Kimi Work 配对。在客户端领取任务，回到术曰核对答复、确认改稿或撤销。
10. Windows 可连接本机 Codex 和 OpenCode，支持自动检测和手动选择程序。
11. Windows 安装程序修复了中文乱码，可浏览或输入安装位置，升级时沿用上次记录的目录。
12. 标题可以只显示在大纲和放映菜单中，页面上不留空位。
13. 新建文件时可以为文稿和素材创建独立文件夹。
14. 在资源管理器里双击本地 HTML 文件即可静态预览。
15. 开启自动保存后，已命名的文稿会在停笔 10 秒后或主动编译、试讲前保存。
16. 关闭或切换文稿时，术曰会检查未保存的修改，并保留保存期间的新编辑。
17. 图片可以裁成圆形、翻转、旋转或调色，原图保持不变。
18. 本地视频移动或改名后，可以重新定位文件并保留播放设置。
19. 正文视频可以按原比例填满页面剩余高度。
20. 导出时可选择只打包本地视频选段，默认仍包含原片。
21. 修复了其他一些已知问题。

## What's new

1. The selected Agent can search for pictures. Preview an image and choose Use this image to add a request to your draft. Approve an edit to import supported direct images from Wikimedia Commons and other supported sites. Save for offline use. In existing lessons, choose Import image into lesson.
2. On Windows, dictate a message using a microphone and an installed speech recognizer. Review and edit the transcript before sending.
3. The visual editor now displays more inline styles and colors. Check the final layout in presentation mode.
4. Mac 190 and Windows Beta 20 support up to 9 images per response in Send Feedback. Paste screenshots or select several with Choose File. Click a thumbnail to enlarge it or × to remove it. Save keeps text and images together on this device. Choose Submit, confirm the upload and review the form before submitting. Snipping Tool and delivery on physical Windows 10/11 devices still need verification.
5. Check for a new version in Software updates. When offered, click Update now or Save and update once to download, verify, install and reopen Shuyue. If saving fails, the update stops and your draft stays open.
6. Windows Beta 7 fixes a skipped command when opening a menu with ↓. Focus View and press ↓ to select Assistant, or press ↑ to start at the last available command.
7. On Windows, Paragraph is disabled in Source and Split views. Select a paragraph in Visual to use it. Page Settings works in all three views.
8. Shuyue Assistant no longer limits image sizes individually or per turn. Client and model limits may still apply. Attach PDFs, Word files, presentations and spreadsheets. Send scanned pages to models that accept images without running OCR. Click a filename to preview the content or select pages.
9. Pair with WorkBuddy or Kimi Work on this computer. Retrieve a task in the client, then review the reply, approve edits or undo them in Shuyue.
10. Windows can find local Codex and OpenCode programs or let you choose their paths.
11. Windows Setup now displays Chinese correctly. Browse or enter an installation folder and reuse it for upgrades.
12. Show a title in the outline and slide menu without taking up space on the slide.
13. Create a separate folder for a new document and its media.
14. Double-click a local HTML file in Explorer to preview it without running scripts.
15. With autosave on, named documents save after ten seconds of inactivity or before you start a render or presentation.
16. When you close or switch documents, Shuyue checks for unsaved changes and keeps edits made during a save.
17. Crop an image to a circle, flip it, rotate it or adjust its colors without changing the original.
18. Relink a moved or renamed video without losing its playback settings.
19. Fit a video to the remaining slide height while keeping its aspect ratio.
20. Export only selected video clips or keep the full videos included by default.
21. Fixed several other known issues.

## 安装和升级

保存文稿，备份现有应用、课件和资源，退出术曰。在下载目录的 PowerShell 中运行 `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256`，核对 `SHA256SUMS` 中的同名记录。运行轻量安装包，升级时沿用原目录。安装和首次启动可能需要联网下载 .NET 8 Desktop x64、WebView2、Deno、Pandoc 和 TikZJax。组件就绪后可离线编辑、编译和放映。在 Windows Server 2022 验证了安装、QMD 关联、WebView2 编辑、导出和卸载。Windows 10/11 实体机上的更新仍待验证。签名清单用于校验更新包，系统签名状态见上文。

旧 QMD、相对资源、页面 ID、Vizzy、笔迹和已导出的 HTML 可继续使用。旧课件需要新版放映功能时再重新编译。可从设置导出配套的中英文 AI 技能和示例。安装软件无需下载源码，重建请用本页的对应源码 ZIP。GitHub 自动生成的归档仅含下载中心资料。如需回退，先备份，再安装[上一版 Windows Beta 11](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.11)。

## Installation and checksums

Save your work, back up the app, decks and media, then quit Shuyue. This unsigned light installer is for Windows 10/11 x64. In PowerShell run `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256` and compare the result with `SHA256SUMS`. Run Setup in the existing folder. Setup and first launch may download .NET 8 Desktop x64, WebView2, Deno, Pandoc and TikZJax. Once set up, you can edit, render and present locally while offline. Windows Server 2022 tests covered Setup, QMD registration, editing in WebView2, export and uninstall. Updates on physical Windows 10/11 PCs still need testing.

Existing QMD files, relative media paths, slide IDs, Vizzy, ink and exported HTML remain compatible. Rebuild older decks to use newer presentation features. Export the bilingual AI skill and examples from Settings. The app runs without the source ZIP. To rebuild, use the corresponding source link above. GitHub’s automatic archives only contain download-center materials. To roll back, back up your files and reinstall [the previous Windows Beta 11 release](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.11).
