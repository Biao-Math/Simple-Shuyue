# Simple Shuyue for Windows 0.4.2 Beta 1（x64，预发布）

[下载 Windows x64 轻量安装包](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.2-beta.1/Simple-Shuyue-0.4.2-Windows-x64-Light-Setup.exe) · [完整对应源码 ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.2-beta.1/Shuyue-Windows-0.4.2-beta.1-source.zip) · [SHA-256 校验清单](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.2-beta.1/SHA256SUMS)

适用于 **Windows 10 / 11 x64**。安装包未签名，Windows 可能会提示。请核对来源与校验值。

## 本次更新

- **文件与项目** 新建、打开和最近使用都区分项目和文件。可以预览图片，拖入图片或互动组件。
- **编辑与检查** QMD 可折叠、查找替换，也能只搜公式。分屏里的编译提示可以定位多写或漏写的冒号。
- **主题与排版** 统一设置标题、底图和小标题。内容块可以加边框和底纹，行间公式默认与正文同大，也能单独调。
- **引用与汇总** 从「插入」添加脚注或尾注、文献引用和书目页。子课件保留局部样式和纵向翻页。
- **课件助手** 可以生成、试用三维互动图形。回答期间能准备下一条消息，连续五分钟没有进展才询问是否继续等待。

## What's new

- **Files and projects** Create, open or return to a project or a single file. Preview images and drag images or interactive widgets onto a slide.
- **Editing and checks** Fold QMD, find and replace text, or search only in math. Open a warning in Split view to locate a missing or extra colon fence.
- **Design and layout** Set heading sizes, a background and a subtitle across slides. Add borders and shading to blocks. Display equations match the body text by default and can be resized individually.
- **Notes and references** Use Insert to add footnotes or endnotes, citations and a bibliography. Included slides keep their styles and vertical navigation.
- **Assistant** Generate and try interactive 3D figures. Prepare the next message during a reply. After five minutes without progress, choose whether to keep waiting.

## 使用提示

在正文放好光标，从「插入」选择「注释（脚注或尾注）…」。注释位置对整份课件生效。选「文献引用…」读取本地 `.bib` 或 CSL JSON，选「参考文献列表…」添加书目页。仅供编辑时查看的说明可用「源码注释…」，导出的 HTML 源码中可能仍有这段文字。

助手可连接本机 OpenAI 兼容服务或 ACP WebSocket。服务端负责模型和工具权限，听写可用 Win+H。此版不含 Mac 的本机程序检测和登录管理。原生测试环境为 Windows Server 2022，Windows 10 和 11 实机安装、升级和卸载待人工验证。

## 安装与校验

备份课件，保存文稿后退出术曰。在下载目录用 PowerShell 执行 `Get-FileHash .\Simple-Shuyue-0.4.2-Windows-x64-Light-Setup.exe -Algorithm SHA256`，与 `SHA256SUMS` 中的同名文件比对。运行安装程序，按需联网补齐 .NET 8 桌面运行库 x64、WebView2 和 Deno。首次运行按需获取并校验 Pandoc 和 TikZJax，之后可离线编辑、编译和演示。

沿用原有 QMD、相对资源路径、页面 ID 和笔迹。已有 HTML 可继续放映。要使用新排版，请重新编译并导出。可以在「软件更新」中离线回看本版要点。查找新版须手动检查。

安装应用无需下载源码。完整对应源码见上方独立 ZIP，包含构建脚本、许可和第三方声明。GitHub 自动生成的 Source code 归档只含下载中心资料。复制安装的 Skill 请整目录更新。

如需回退，请先备份文稿，再安装[Windows 0.4.0 Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.0-beta.1)。旧版不一定能显示新版的全部排版效果。
