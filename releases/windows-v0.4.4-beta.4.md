# Simple Shuyue for Windows 0.4.4 Beta 4（x64，预发布）

[下载 Windows x64 轻量安装包 / Windows x64 light installer](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.4/Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe) · [完整对应源码 ZIP / Corresponding source ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.4/Shuyue-Windows-0.4.4-beta.4-source.zip) · [SHA-256 校验清单 / SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.4/SHA256SUMS)

适用于 **Windows 10 / 11 x64**。安装包未签名，Windows 可能会提示。请核对来源与校验值。

[中文操作手册](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.md) · [English user guide](https://github.com/Biao-Math/Simple-Shuyue/blob/main/manual/mac-guide.en.md)

## 本次更新

1. Windows Beta 4 可连接本机 Codex 和 OpenCode，支持自动检测和手动选择程序。
2. Windows 安装程序修复了中文乱码，可浏览或输入安装位置，升级时沿用上次记录的目录。
3. 标题可以只显示在大纲和放映菜单中，页面上不留空位。
4. 新建文件时可以为文稿和素材创建独立文件夹。
5. 在资源管理器里双击本地 HTML 文件即可静态预览。
6. 开启自动保存后，已命名的文稿会在停笔 10 秒后或主动编译、试讲前保存。
7. 关闭或切换文稿时，术曰会检查未保存的修改，并保留保存期间的新编辑。
8. 图片可以裁成圆形、翻转、旋转或调色，原图保持不变。
9. 本地视频移动或改名后，可以重新定位文件并保留播放设置。
10. 正文视频可以按原比例填满页面剩余高度。
11. 导出时可选择只打包本地视频选段，默认仍包含原片。
12. 修复了其他一些已知问题。

## What's new

1. Windows Beta 4 can find local Codex and OpenCode programs or let you choose their paths.
2. Windows Setup now displays Chinese correctly. Browse or enter an installation folder and reuse it for upgrades.
3. Show a title in the outline and slide menu without taking up space on the slide.
4. Create a separate folder for a new document and its media.
5. Double-click a local HTML file in Explorer to preview it without running scripts.
6. With autosave on, named documents save after ten seconds of inactivity or before you start a render or presentation.
7. When you close or switch documents, Shuyue checks for unsaved changes and keeps edits made during a save.
8. Crop an image to a circle, flip it, rotate it or adjust its colors without changing the original.
9. Relink a moved or renamed video without losing its playback settings.
10. Fit a video to the remaining slide height while keeping its aspect ratio.
11. Export only selected video clips or keep the full videos included by default.
12. Fixed several other known issues.

## 从 Beta 3 升级

保存文稿并退出术曰，备份课件和资源。在 PowerShell 中运行 `Get-FileHash .\Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe -Algorithm SHA256`，与本页清单中的同名记录核对。安装程序沿用上次记录的位置，也可以输入路径或点「浏览…」选择可写的空文件夹。换位置不会自动删除旧目录。

安装时按需联网获取 .NET 8 桌面运行库 x64、WebView2 和 Deno。首次启动还可能下载 Pandoc 和 TikZJax。准备好后可以离线编辑和演示。原有 QMD、相对资源路径、页面标识和笔迹继续适用。可从设置导出随附的双语创作 Skill 和示例。

## 连接本机助手

1. 另行安装 Codex 或 OpenCode 命令行程序。需要登录时先在终端运行 `codex login` 或 `opencode auth login`。
2. 在「视图 → 课件助手 → Agent 设置」选择程序。若未找到，点「选择路径…」指定可信的 `codex.exe` 或 `opencode.exe`。无需填写服务地址。原有本机 HTTP 和 ACP WebSocket 入口保留。
3. 点「测试连接」并核对路径。程序以当前用户权限运行。「是」通过硬链接共享同卷的登录文件 `auth.json`，OpenCode 文件可能含多家服务的凭据。「否」使用空白配置。「取消」不启动。测试不会发送课件。绿点表示本机会话已建立，选好模型后单发 `hello` 核实回复。
4. 请求处理课件时，远程模型可能收到文稿、讲者备注和附件。请先确认服务商和权限。改稿经你核对后才应用，可撤销。

Windows Server 2022 自动测试覆盖中文目录页、自定义安装、升级路径回显、WebView2 编辑与卸载。两种 Windows CLI 使用临时测试凭据和本机模拟模型验证。个人账号、实际云端模型及 Windows 10/11 实机仍待验证。

安装无需另下源码。请使用顶部的完整对应源码 ZIP，GitHub 自动生成的归档仅含下载中心资料。[上一版 Beta 3](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.3) 仅能连接已启动的本机服务，安装界面有中文乱码且无法自选目录。回退前请备份。

## Upgrading from Beta 3

Save your work, quit Shuyue and back up your files. The Windows 10/11 x64 installer is unsigned. Check its SHA-256 with the PowerShell command above. Keep the remembered folder or enter a path or click Browse to choose a writable empty folder. Changing the location leaves the old folder in place.

Setup may download .NET 8 Desktop x64, WebView2 and Deno. First launch may also download Pandoc and TikZJax. You can then edit and present offline. Existing QMD files, relative paths, slide IDs and ink remain compatible. Export the bilingual authoring skill and examples from Settings.

## Connecting a local assistant

1. Install the Codex or OpenCode CLI separately and sign in if needed with `codex login` or `opencode auth login`.
2. In **View → Assistant → Agent settings**, select a program. Use **Choose path…** to locate a trusted `codex.exe` or `opencode.exe` if needed. No URL is required. Local HTTP and ACP WebSocket services remain available.
3. Choose **Test** and check the path. The program runs as your Windows user. Yes shares the same-volume `auth.json` through a hard link. OpenCode may store multiple providers’ credentials there. No uses a fresh profile. Cancel stops the launch. Testing sends no lesson. The green dot confirms a local session. Choose a model and send `hello` alone to check for a reply.
4. When working on a deck, check the provider and permissions first. A remote model may receive the document, speaker notes and attachments. Review edits before applying them. You can undo them.

Automated checks on Windows Server 2022 covered the Chinese folder page, custom installation, remembered location, WebView2 editing and uninstall. Both Windows CLIs were tested with disposable credentials and a local mock model. Personal accounts, live cloud models and physical Windows 10/11 PCs remain unverified.

Installation does not require the source ZIP. For a rebuild use the corresponding source linked above. GitHub’s automatic archives contain download-center materials only. Back up your files before reverting to [Beta 3](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.3), which requires a running local service and has garbled installer text and a fixed folder.
