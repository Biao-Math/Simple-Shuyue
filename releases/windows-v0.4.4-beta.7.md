# Simple Shuyue for Windows 0.4.4 Beta 7（x64，预发布）

[下载 Windows x64 轻量安装包 / Windows x64 light installer](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.7/Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe) · [完整对应源码 ZIP / Corresponding source ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.7/Shuyue-Windows-0.4.4-beta.7-source.zip) · [SHA-256 校验清单 / SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.7/SHA256SUMS)

适用于 **Windows 10 / 11 x64**。安装包未签名，Windows 可能会提示。请核对来源与校验值。

[中文操作手册](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.md) · [English user guide](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.en.md)

相对 Beta 6，本次修复了菜单的方向键操作和「段落排版」的可用状态。下方前两项是这次修复，其余为 0.4.4 已有功能。

The first two items describe the changes since Beta 6. The remaining items are included from earlier 0.4.4 builds.

## 本次更新

1. Windows Beta 7 修复了用向下键打开菜单会跳过首项的问题。聚焦「视图」后按 ↓ 即可选中「课件助手」，按 ↑ 可从末项开始。
2. Windows 在源码和分屏中停用「段落排版」。切回可视化并点选正文段落即可使用。「页面设置」在三种视图中均可用。
3. 课件助手可读取 PDF、Word、PowerPoint 和表格。扫描 PDF 可按页发给支持图片的模型，无需先做 OCR。点文件名查看发送内容或选择页码。
4. 可与本机 WorkBuddy 或 Kimi Work 配对。在客户端领取任务，回到术曰核对答复、确认改稿或撤销。
5. Windows 可连接本机 Codex 和 OpenCode，支持自动检测和手动选择程序。
6. Windows 安装程序修复了中文乱码，可浏览或输入安装位置，升级时沿用上次记录的目录。
7. 标题可以只显示在大纲和放映菜单中，页面上不留空位。
8. 新建文件时可以为文稿和素材创建独立文件夹。
9. 在资源管理器里双击本地 HTML 文件即可静态预览。
10. 开启自动保存后，已命名的文稿会在停笔 10 秒后或主动编译、试讲前保存。
11. 关闭或切换文稿时，术曰会检查未保存的修改，并保留保存期间的新编辑。
12. 图片可以裁成圆形、翻转、旋转或调色，原图保持不变。
13. 本地视频移动或改名后，可以重新定位文件并保留播放设置。
14. 正文视频可以按原比例填满页面剩余高度。
15. 导出时可选择只打包本地视频选段，默认仍包含原片。
16. 修复了其他一些已知问题。

## What's new

1. Windows Beta 7 fixes a skipped command when opening a menu with ↓. Focus View and press ↓ to select Assistant, or press ↑ to start at the last available command.
2. On Windows, Paragraph is disabled in Source and Split views. Select a paragraph in Visual to use it. Page Settings works in all three views.
3. Attach PDFs, Word files, presentations and spreadsheets. Send scanned pages to models that accept images without running OCR. Click a filename to preview the content or select pages.
4. Pair with WorkBuddy or Kimi Work on this computer. Retrieve a task in the client, then review the reply, approve edits or undo them in Shuyue.
5. Windows can find local Codex and OpenCode programs or let you choose their paths.
6. Windows Setup now displays Chinese correctly. Browse or enter an installation folder and reuse it for upgrades.
7. Show a title in the outline and slide menu without taking up space on the slide.
8. Create a separate folder for a new document and its media.
9. Double-click a local HTML file in Explorer to preview it without running scripts.
10. With autosave on, named documents save after ten seconds of inactivity or before you start a render or presentation.
11. When you close or switch documents, Shuyue checks for unsaved changes and keeps edits made during a save.
12. Crop an image to a circle, flip it, rotate it or adjust its colors without changing the original.
13. Relink a moved or renamed video without losing its playback settings.
14. Fit a video to the remaining slide height while keeping its aspect ratio.
15. Export only selected video clips or keep the full videos included by default.
16. Fixed several other known issues.

## 课件助手

在 Windows 上用回形针选取文件。按内容读取材料，自动保留可提取的文字，把需要看图的扫描页发成图片，无需先做 OCR。文件名可点开预览。术曰沿用当前模型，只有模型明确不收图片时才提示从原有菜单另选。请先解锁加密文件，核对公式、表格和页码。每轮最多 5 份文件，单份文档最多 32 MiB，单次最多 32 张图片，图片合计另有大小限制。

Codex 和 OpenCode 需要单独安装命令行程序并按需登录。「测试连接」不发送文稿。绿点表示本机会话已建立，可单发 `hello` 检查回复。课件、讲者备注和附件可能发给远程模型。

[WorkBuddy 或 Kimi Work 配对](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.md#part-6-7)为试用功能。在「课件助手 → Agent 设置」选择客户端，点「开始配对」，把配对指令发到同机已登录的工作对话。**每轮发送后，需把「领取指令」发到原工作对话**。指令含临时代码，仅发给可信客户端。回到术曰核对差异，确认后再应用。改稿可以撤销。

本版保留了 Beta 6 对打开助手时首次点击失效、历史记录切换和连续行内格式撤销问题的修复。

## 安装和升级

先保存文稿，备份课件和资源，退出术曰。在下载目录打开 PowerShell，运行 `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256`，核对 `SHA256SUMS` 的同名记录。运行安装包，输入安装位置或点「浏览…」。选择可写的空文件夹或原安装目录。升级默认沿用已记住的路径。从 Beta 3 升级且曾自选位置时，需手动选择原目录。更换位置会保留旧目录。

轻量安装和首次启动可能联网下载 .NET 8 Desktop x64、WebView2、Deno、Pandoc 和 TikZJax。准备好组件后可离线编辑、编译和放映。通过设置导出新版双语 Skill 和示例。

若没有检测到 Codex 或 OpenCode，请在「视图 → 课件助手 → Agent 设置」中点「选择路径…」，定位可信的 `codex.exe` 或 `opencode.exe`。点「测试连接」并核对程序路径。选「是」会用硬链接共享同卷已有的 `auth.json`，OpenCode 的文件可能含多个服务商凭据。选「否」使用空白配置，选「取消」不启动。

Windows Server 2022 自动测试覆盖安装、QMD 关联、WebView2 编辑和卸载。两款命令行程序用隔离配置和本地测试模型验证。工作助手已用受控客户端验证本机收发、看图、改稿与撤销。两款工作助手的 Windows 真实账号以及 Windows 10/11 实体机仍待验证。

原有 QMD、相对资源、页面 ID、Vizzy 和笔迹可继续使用。想让旧 HTML 使用新版放映功能时，重新编译导出。安装应用无需下载源码。重建请使用本页顶部的对应源码 ZIP，GitHub 自动生成的归档只有下载中心资料。回退前请备份，再安装[上一版 Windows Beta 6](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.6)。

## Installation and checksums

This unsigned prerelease is for Windows 10/11 x64. Save your work, back up your files and quit Shuyue. In PowerShell, run `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256` and compare it with `SHA256SUMS`. Enter a writable empty folder, choose Browse or reuse the previous installation folder. For a custom Beta 3 location, select it manually. Changing folders leaves the previous copy in place. Setup and first launch may download .NET 8 Desktop x64, WebView2, Deno, Pandoc and TikZJax. Export the bilingual authoring skill from Settings.

In Agent settings, choose a trusted `codex.exe` or `opencode.exe` if needed. Check the path before testing. Yes shares the existing same-volume `auth.json` via a hard link. OpenCode may keep several providers’ credentials there. No starts a clean profile. Cancel stops the launch.

Windows Server 2022 tests covered installation, QMD association, editing in WebView2 and uninstall. Both CLIs ran with isolated profiles and a local test model. Controlled clients tested Work pairing, images, review and undo. Signed-in WorkBuddy and Kimi Work on Windows and physical Windows 10/11 machines remain unverified.

## Working with the assistant

Use the paperclip to select files on Windows. Shuyue reads the contents, keeps extractable text and sends scanned pages as images automatically. No OCR step is required. Click a filename to check formulas, tables and page ranges. Unlock encrypted files first. Keep the current model unless it explicitly rejects images, then use the existing model menu. A turn supports up to five files, 32 MiB per document and up to 32 images within the combined image size limit.

Install Codex or OpenCode separately and sign in as needed. The connection test sends no document. A green light confirms a local session. Send `hello` alone to check for a reply. The provider may receive your document, notes and attachments.

[WorkBuddy and Kimi Work pairing](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.en.md#part-6-7) is experimental. Choose a client under **Assistant → Agent settings**. Start pairing and send the pairing instructions to a trusted, signed-in Work chat on the same computer. **For every turn, copy the retrieval instructions into that same chat and send them.** These instructions contain temporary credentials. Return to Shuyue to review the proposed changes before applying them. You can undo them.

This build includes the Beta 6 fixes for the first click when opening the assistant, switching between saved conversations and undoing successive inline formatting changes. Existing QMD, relative paths, slide IDs, Vizzy and ink remain compatible. Render and export again to refresh old HTML presentations. The source download is optional. To rebuild, use the corresponding source ZIP above. GitHub’s automatic archives only contain download-center materials. Back up before reverting to [Windows Beta 6](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.6).
