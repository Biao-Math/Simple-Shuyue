# Simple Shuyue for Windows 0.4.4 Beta 8（x64，预发布）

**从旧版升级，请先手动安装本版一次。** 以后有带签名清单的新版时，打开「设置 → 软件更新」，点「检查更新」。看到「立即更新」或「保存并更新」后点一次，术曰会下载完整安装包，校验后安装并重启。Windows 便携版仍需手动升级。轻量版请保留安装时登记的目录。

**Install this version manually once.** For future signed updates, open **Settings → Software updates**, select **Check for updates**, then **Update now** or **Save and update**. Shuyue downloads and verifies the full package, installs it and restarts. Keep the light edition in its registered folder. Portable copies still require a manual upgrade.

[下载 Windows x64 轻量安装包 / Windows x64 light installer](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.8/Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe) · [完整对应源码 ZIP / Corresponding source](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.8/Shuyue-Windows-0.4.4-beta.8-source.zip) · [SHA256SUMS](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.8/SHA256SUMS) · [签名更新清单 / Signed update feed](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.8/Simple-Shuyue-Windows-update.json)

适用于 **Windows 10 / 11 x64**。安装包未使用 Authenticode 签名，Windows 可能会提示。请核对来源和校验值，保留系统安全保护。

[中文操作手册](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.md) · [English user guide](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.en.md)

以下是 0.4.4 系列两端的累计更新。本次新增应用内更新。 / These cumulative 0.4.4 notes cover both platforms. This build adds in-app updates.

## 本次更新

1. 在「软件更新」检查新版。看到「立即更新」或「保存并更新」时，点一次即可下载、校验、安装并重启。保存失败时会保留草稿并停止更新。
2. Windows Beta 7 修复了用向下键打开菜单会跳过首项的问题。聚焦「视图」后按 ↓ 即可选中「课件助手」，按 ↑ 可从末项开始。
3. Windows 在源码和分屏中停用「段落排版」。切回可视化并点选正文段落即可使用。「页面设置」在三种视图中均可用。
4. 课件助手可读取 PDF、Word、PowerPoint 和表格。扫描 PDF 可按页发给支持图片的模型，无需先做 OCR。点文件名查看发送内容或选择页码。
5. 可与本机 WorkBuddy 或 Kimi Work 配对。在客户端领取任务，回到术曰核对答复、确认改稿或撤销。
6. Windows 可连接本机 Codex 和 OpenCode，支持自动检测和手动选择程序。
7. Windows 安装程序修复了中文乱码，可浏览或输入安装位置，升级时沿用上次记录的目录。
8. 标题可以只显示在大纲和放映菜单中，页面上不留空位。
9. 新建文件时可以为文稿和素材创建独立文件夹。
10. 在资源管理器里双击本地 HTML 文件即可静态预览。
11. 开启自动保存后，已命名的文稿会在停笔 10 秒后或主动编译、试讲前保存。
12. 关闭或切换文稿时，术曰会检查未保存的修改，并保留保存期间的新编辑。
13. 图片可以裁成圆形、翻转、旋转或调色，原图保持不变。
14. 本地视频移动或改名后，可以重新定位文件并保留播放设置。
15. 正文视频可以按原比例填满页面剩余高度。
16. 导出时可选择只打包本地视频选段，默认仍包含原片。
17. 修复了其他一些已知问题。

## What's new

1. Check for a new version in Software updates. When offered, click Update now or Save and update once to download, verify, install and reopen Shuyue. If saving fails, the update stops and your draft stays open.
2. Windows Beta 7 fixes a skipped command when opening a menu with ↓. Focus View and press ↓ to select Assistant, or press ↑ to start at the last available command.
3. On Windows, Paragraph is disabled in Source and Split views. Select a paragraph in Visual to use it. Page Settings works in all three views.
4. Attach PDFs, Word files, presentations and spreadsheets. Send scanned pages to models that accept images without running OCR. Click a filename to preview the content or select pages.
5. Pair with WorkBuddy or Kimi Work on this computer. Retrieve a task in the client, then review the reply, approve edits or undo them in Shuyue.
6. Windows can find local Codex and OpenCode programs or let you choose their paths.
7. Windows Setup now displays Chinese correctly. Browse or enter an installation folder and reuse it for upgrades.
8. Show a title in the outline and slide menu without taking up space on the slide.
9. Create a separate folder for a new document and its media.
10. Double-click a local HTML file in Explorer to preview it without running scripts.
11. With autosave on, named documents save after ten seconds of inactivity or before you start a render or presentation.
12. When you close or switch documents, Shuyue checks for unsaved changes and keeps edits made during a save.
13. Crop an image to a circle, flip it, rotate it or adjust its colors without changing the original.
14. Relink a moved or renamed video without losing its playback settings.
15. Fit a video to the remaining slide height while keeping its aspect ratio.
16. Export only selected video clips or keep the full videos included by default.
17. Fixed several other known issues.

## 安装和升级

保存文稿，备份现有应用、课件和资源，退出术曰。在下载目录的 PowerShell 中运行 `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256`，核对 `SHA256SUMS` 中的同名记录。运行轻量安装包，升级时沿用原目录。安装和首次启动可能需要联网下载 .NET 8 Desktop x64、WebView2、Deno、Pandoc 和 TikZJax。组件就绪后可离线编辑、编译和放映。在 Windows Server 2022 验证了安装、QMD 关联、WebView2 编辑、导出和卸载。Windows 10/11 实体机上的更新仍待验证。这是首个包含更新器的版本，跨两个公开版本的自动升级要等下一版才能验证。签名清单用于校验更新包，系统签名状态见上文。

旧 QMD、相对资源、页面 ID、Vizzy、笔迹和已导出的 HTML 可继续使用。旧课件需要新版放映功能时再重新编译。可从设置导出配套的中英文 AI 技能和示例。安装软件无需下载源码，重建请用本页的对应源码 ZIP。GitHub 自动生成的归档仅含下载中心资料。如需回退，先备份，再安装[上一版 Windows Beta 7](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.7)。

## Installation and checksums

Save your work, back up the app, decks and media, then quit Shuyue. This unsigned light installer is for Windows 10/11 x64. In PowerShell run `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256` and compare the result with `SHA256SUMS`. Run Setup in the existing folder. Setup and first launch may download .NET 8 Desktop x64, WebView2, Deno, Pandoc and TikZJax. Once set up, you can edit, render and present locally while offline. Windows Server 2022 tests covered Setup, QMD registration, editing in WebView2, export and uninstall. Updates on physical Windows 10/11 PCs still need testing. This is the first version with the updater. A full upgrade between two public versions will be testable with the next release.

Existing QMD files, relative media paths, slide IDs, Vizzy, ink and exported HTML remain compatible. Rebuild older decks to use newer presentation features. Export the bilingual AI skill and examples from Settings. The app runs without the source ZIP. To rebuild, use the corresponding source link above. GitHub’s automatic archives only contain download-center materials. To roll back, back up your files and reinstall [the previous Windows Beta 7 release](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.7).
