# Simple Shuyue for Mac 0.4.4（构建 176，预发布）

[下载 Mac 安装镜像 / Mac disk image](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.176/Simple-Shuyue-0.4.4-build176-Apple-Silicon.dmg) · [完整对应源码 ZIP / Corresponding source ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.176/Shuyue-Mac-0.4.4-build176-source.zip) · [课件创作 Skill / AI skill](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.176/shuyue-qmd-Mac-0.4.4-build176.zip) · [SHA-256 校验清单 / SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.176/SHA256SUMS)

适用于 **Apple 芯片 Mac，macOS 15 或更高版本**。采用本地临时签名，未经 Developer ID 签名和 Apple 公证。macOS 可能阻止打开，请勿关闭系统安全保护。

[中文操作手册](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.md) · [English user guide](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.en.md)

## 本次更新

1. 课件助手可读取 PDF、Word、PowerPoint 和表格。扫描 PDF 可按页发给支持图片的模型，无需先做 OCR。点文件名查看发送内容或选择页码。
2. 可与本机 WorkBuddy 或 Kimi Work 配对。在客户端领取任务，回到术曰核对答复、确认改稿或撤销。
3. Windows 可连接本机 Codex 和 OpenCode，支持自动检测和手动选择程序。
4. Windows 安装程序修复了中文乱码，可浏览或输入安装位置，升级时沿用上次记录的目录。
5. 标题可以只显示在大纲和放映菜单中，页面上不留空位。
6. 新建文件时可以为文稿和素材创建独立文件夹。
7. 在资源管理器里双击本地 HTML 文件即可静态预览。
8. 开启自动保存后，已命名的文稿会在停笔 10 秒后或主动编译、试讲前保存。
9. 关闭或切换文稿时，术曰会检查未保存的修改，并保留保存期间的新编辑。
10. 图片可以裁成圆形、翻转、旋转或调色，原图保持不变。
11. 本地视频移动或改名后，可以重新定位文件并保留播放设置。
12. 正文视频可以按原比例填满页面剩余高度。
13. 导出时可选择只打包本地视频选段，默认仍包含原片。
14. 修复了其他一些已知问题。

## What's new

1. Attach PDFs, Word files, presentations and spreadsheets. Send scanned pages to models that accept images without running OCR. Click a filename to preview the content or select pages.
2. Pair with WorkBuddy or Kimi Work on this computer. Retrieve a task in the client, then review the reply, approve edits or undo them in Shuyue.
3. Windows can find local Codex and OpenCode programs or let you choose their paths.
4. Windows Setup now displays Chinese correctly. Browse or enter an installation folder and reuse it for upgrades.
5. Show a title in the outline and slide menu without taking up space on the slide.
6. Create a separate folder for a new document and its media.
7. Double-click a local HTML file in Explorer to preview it without running scripts.
8. With autosave on, named documents save after ten seconds of inactivity or before you start a render or presentation.
9. When you close or switch documents, Shuyue checks for unsaved changes and keeps edits made during a save.
10. Crop an image to a circle, flip it, rotate it or adjust its colors without changing the original.
11. Relink a moved or renamed video without losing its playback settings.
12. Fit a video to the remaining slide height while keeping its aspect ratio.
13. Export only selected video clips or keep the full videos included by default.
14. Fixed several other known issues.

## 课件助手

用回形针选取文件，也可以直接拖入对话。按内容读取材料，自动保留可提取的文字，把需要看图的扫描页发成图片，无需先做 OCR。文件名可点开预览。术曰沿用当前模型，只有模型明确不收图片时才提示从原有菜单另选。请先解锁加密文件，核对公式、表格和页码。每轮最多 5 份文件，单份文档最多 32 MiB，单次最多 32 张图片，图片合计另有大小限制。

Codex 和 OpenCode 需要单独安装命令行程序并按需登录。「测试连接」不发送文稿。绿点表示本机会话已建立，可单发 `hello` 检查回复。课件、讲者备注和附件可能发给远程模型。

[WorkBuddy 或 Kimi Work 配对](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.md#part-6-7)为试用功能。在「课件助手 → Agent 设置」选择客户端，点「开始配对」，把配对指令发到同机已登录的工作对话。**每轮发送后，需把「领取指令」发到原工作对话**。指令含临时代码，仅发给可信客户端。回到术曰核对差异，确认后再应用。改稿可以撤销。

本版也修复了打开助手时首次点击失效、历史记录切换和连续行内格式撤销的问题。

## 安装和升级

先保存文稿，备份课件和资源，退出术曰。在下载目录打开终端，运行 `shasum -a 256 Simple-Shuyue-0.4.4-build176-Apple-Silicon.dmg`，核对 `SHA256SUMS` 的同名记录。打开镜像，把 Simple Shuyue 拖进「应用程序」，推出镜像后启动。首次按提示联网下载 Deno、Pandoc 和 TikZJax。组件准备好后可离线编辑、编译和放映。若单独安装了创作 Skill，请用本页新版替换整个目录。

在 Apple 芯片 Mac 上验证了镜像、应用、编辑、编译、导出和恢复。在本机登录的 WorkBuddy 与 Kimi Work 工作对话中，用测试课件和扫描页验证了收发、改稿确认和撤销。Codex 和 OpenCode 使用本机命令行程序与本地测试模型。未经另一台新 Mac 的首次安装验证。

原有 QMD、相对资源、页面 ID、Vizzy 和笔迹可继续使用。想让旧 HTML 使用新版放映功能时，重新编译导出。安装应用无需下载源码。重建请使用本页顶部的对应源码 ZIP，GitHub 自动生成的归档只有下载中心资料。回退前请备份，再安装[上一版 Mac 174](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.4.4-rc.174)。

## Installation and checksums

This prerelease requires Apple silicon and macOS 15 or later. Its ad hoc signature lacks Apple notarization. Keep system protections enabled. Save your work, back up your files and quit Shuyue. Run `shasum -a 256 Simple-Shuyue-0.4.4-build176-Apple-Silicon.dmg` and compare it with `SHA256SUMS`. Drag Simple Shuyue to Applications, eject the disk image and launch the app. Initial setup downloads Deno, Pandoc and TikZJax. Replace the whole skill folder if you installed it separately.

The image, app, editing, rendering, export and recovery were checked on Apple silicon. Signed-in WorkBuddy and Kimi Work sessions returned edits based on a sample document and a scanned page. Review and undo were tested. Codex and OpenCode ran against local test models. First launch on a second, clean Mac remains unverified.

## Working with the assistant

Choose files with the paperclip or drag them into the conversation. Shuyue reads the contents, keeps extractable text and sends scanned pages as images automatically. No OCR step is required. Click a filename to check formulas, tables and page ranges. Unlock encrypted files first. Keep the current model unless it explicitly rejects images, then use the existing model menu. A turn supports up to five files, 32 MiB per document and up to 32 images within the combined image size limit.

Install Codex or OpenCode separately and sign in as needed. The connection test sends no document. A green light confirms a local session. Send `hello` alone to check for a reply. The provider may receive your document, notes and attachments.

[WorkBuddy and Kimi Work pairing](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.en.md#part-6-7) is experimental. Choose a client under **Assistant → Agent settings**. Start pairing and send the pairing instructions to a trusted, signed-in Work chat on the same computer. **For every turn, copy the retrieval instructions into that same chat and send them.** These instructions contain temporary credentials. Return to Shuyue to review the proposed changes before applying them. You can undo them.

This build also fixes the first click when opening the assistant, switching between saved conversations and undoing successive inline formatting changes. Existing QMD, relative paths, slide IDs, Vizzy and ink remain compatible. Render and export again to refresh old HTML presentations. The source download is optional. To rebuild, use the corresponding source ZIP above. GitHub’s automatic archives only contain download-center materials. Back up before reverting to [Mac 174](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.4.4-rc.174).
