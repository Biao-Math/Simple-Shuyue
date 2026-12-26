# Simple Shuyue for Mac 0.4.2（构建 151，预发布）

[下载 Mac 安装镜像](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.2-rc.151/Simple-Shuyue-0.4.2-build151-Apple-Silicon.dmg) · [完整对应源码 ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.2-rc.151/Shuyue-Mac-0.4.2-build151-source.zip) · [课件创作 Skill](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.2-rc.151/shuyue-qmd-Mac-0.4.2-build151.zip) · [SHA-256 校验清单](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.2-rc.151/SHA256SUMS)

适用于 **Apple 芯片 Mac，macOS 15 或更高版本**。采用本地临时签名，未经 Developer ID 签名和 Apple 公证。macOS 可能阻止打开，请勿关闭系统安全保护。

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

助手可连接本机 Codex 和 OpenCode。模型和思考强度按实际连接结果显示。助手测试使用隔离的模拟服务，未验证个人账号的网络速度。另一台实体 Mac 上的下载和首次安装待验证。

## 安装与校验

备份现有应用和课件，保存文稿后退出术曰。在下载目录执行 `shasum -a 256 Simple-Shuyue-0.4.2-build151-Apple-Silicon.dmg`，与 `SHA256SUMS` 中的同名文件比对。打开 DMG，把应用拖入「应用程序」，推出镜像后启动。首次运行按需下载并校验 Deno、Pandoc 和 TikZJax。组件就绪后可离线编辑、编译和演示。

沿用原有 QMD、相对资源路径、页面 ID 和笔迹。已有 HTML 可继续放映。要使用新排版，请重新编译并导出。可以在「软件更新」中离线回看本版要点。查找新版须手动检查。

安装应用无需下载源码。完整对应源码见上方独立 ZIP，包含构建脚本、许可和第三方声明。GitHub 自动生成的 Source code 归档只含下载中心资料。复制安装的 Skill 请整目录更新。

如需回退，请先备份文稿，再安装[Mac 0.4.0 构建 112](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.4.0-rc.112)。旧版不一定能显示新版的全部排版效果。
