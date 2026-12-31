# Simple Shuyue for Windows 0.4.4 Beta 11（x64，预发布）

[下载 Windows x64 轻量安装包 / Windows x64 light installer](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.11/Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe) · [完整对应源码 ZIP / Corresponding source](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.11/Shuyue-Windows-0.4.4-beta.11-source.zip) · [SHA256SUMS](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.11/SHA256SUMS) · [签名更新清单 / Signed update feed](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.11/Simple-Shuyue-Windows-update.json)

适用于 **Windows 10 / 11 x64**。安装包未使用 Authenticode 签名，Windows 可能会提示。请核对来源和校验值，保留系统安全保护。

**2026-12-31 补充**　已添加签名更新清单，原安装文件和源码保持不变。

**升级方式**　Mac 177 和 Windows 轻量版 Beta 8 可在「设置 → 软件更新」中检查新版。看到「立即更新」或「保存并更新」后点按即可。更早的版本请手动安装。Windows 便携版仍需手动升级。轻量版请保留安装时登记的目录。

**试用范围**　搜图能力取决于所选 Agent、账号与连接。请核对图源和使用许可。支持部分可跨域下载的 HTTPS 图片直链，单图最多 16 MiB。下载后请保存课件和同目录的 assets 文件夹。反馈暂时只能保存本机草稿。Windows 听写需启用麦克风和对应语言的系统识别器。真实麦克风及 Windows 上的 Agent 搜图尚待实机验证。

**2026-12-31 update**　Signed update feeds are now available. The original installers and source archives are unchanged.

**Upgrading**　On Mac build 177 or Windows light Beta 8, check Settings → Software updates. Choose Update now or Save and update when offered. Earlier versions require a manual install. Keep the light edition in its registered folder. Portable copies still require manual upgrades.

Search depends on the connected Agent, account and tools. Check image rights. Direct imports support selected HTTPS hosts that allow cross-origin downloads, up to 16 MiB per image. Keep the assets folder with your saved lesson. Feedback is limited to local drafts. Windows dictation requires a microphone and a matching Windows recognizer. Physical microphone input and live Agent image search on Windows still need testing.

[中文操作手册](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.md) · [English user guide](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.en.md)

以下为两端 0.4.4 系列累计更新。 / Cumulative changes for both desktops in 0.4.4.

## 本次更新

1. 课件助手可请所选 Agent 自行搜图。确认改稿后，术曰会导入 Wikimedia Commons 等支持的图片直链。保存后可离线看图，旧稿可点「下载图片到课件」。
2. Windows 课件助手增加语音输入。需要麦克风和系统语音识别支持，转写后可修改再发送。
3. 可视化画布改进了行内样式和配色显示。最终效果请在试讲中核对。
4. 帮助菜单增加意见反馈，可保留本机草稿。本次预发布暂未开通收件。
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

1. The selected Agent can search for pictures. Approve an edit to import supported direct images from Wikimedia Commons and other supported sites. Save for offline use. In existing lessons, choose Import image into lesson.
2. On Windows, dictate a message using a microphone and an installed speech recognizer. Review and edit the transcript before sending.
3. The visual editor now displays more inline styles and colors. Check the final layout in presentation mode.
4. The Help menu now offers Feedback. You can keep a local draft. Delivery is not enabled in this prerelease.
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

旧 QMD、相对资源、页面 ID、Vizzy、笔迹和已导出的 HTML 可继续使用。旧课件需要新版放映功能时再重新编译。可从设置导出配套的中英文 AI 技能和示例。安装软件无需下载源码，重建请用本页的对应源码 ZIP。GitHub 自动生成的归档仅含下载中心资料。如需回退，先备份，再安装[上一版 Windows Beta 8](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.8)。

## Installation and checksums

Save your work, back up the app, decks and media, then quit Shuyue. This unsigned light installer is for Windows 10/11 x64. In PowerShell run `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256` and compare the result with `SHA256SUMS`. Run Setup in the existing folder. Setup and first launch may download .NET 8 Desktop x64, WebView2, Deno, Pandoc and TikZJax. Once set up, you can edit, render and present locally while offline. Windows Server 2022 tests covered Setup, QMD registration, editing in WebView2, export and uninstall. Updates on physical Windows 10/11 PCs still need testing.

Existing QMD files, relative media paths, slide IDs, Vizzy, ink and exported HTML remain compatible. Rebuild older decks to use newer presentation features. Export the bilingual AI skill and examples from Settings. The app runs without the source ZIP. To rebuild, use the corresponding source link above. GitHub’s automatic archives only contain download-center materials. To roll back, back up your files and reinstall [the previous Windows Beta 8 release](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.8).
