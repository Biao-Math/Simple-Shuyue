# Simple Shuyue for Mac 0.4.3（构建 154，预发布）

[下载 Mac 安装镜像 / Mac disk image](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.3-rc.154/Simple-Shuyue-0.4.3-build154-Apple-Silicon.dmg) · [完整对应源码 ZIP / Corresponding source ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.3-rc.154/Shuyue-Mac-0.4.3-build154-source.zip) · [课件创作 Skill / AI skill](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.3-rc.154/shuyue-qmd-Mac-0.4.3-build154.zip) · [SHA-256 校验清单 / SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.3-rc.154/SHA256SUMS)

适用于 **Apple 芯片 Mac，macOS 15 或更高版本**。采用本地临时签名，未经 Developer ID 签名和 Apple 公证。macOS 可能阻止打开，请勿关闭系统安全保护。

## 本次更新

- **示范课件** 随附英文课件《亚历山大角球》。旋转三维模型，追踪红圈在分叉口的变化。
- **英文帮助** 操作手册和快速入门均可离线阅读，切换语言时保留当前章节。
- **拖动引用** 从资源管理器拖入另一份 QMD，在插入线处引用子课件。
- **内容排列** 选中相邻内容块，统一设置横排、竖排、对齐和间距。
- **快捷设置** 选中图片、行间公式或互动组件即可调整大小，或打开「边框与底纹」。

## What's new

- **Example deck** Explore The Alexander Horned Sphere. Rotate the 3D model and follow the red loop to either fork.
- **English help** Read the manual and quick start offline. Switch languages without losing your chapter.
- **Include a deck** Drag a QMD file from Explorer to the insertion line to include its slides.
- **Block layout** Select adjacent blocks to arrange them in a row or column and adjust alignment and spacing.
- **Quick settings** Select an image, display equation or interactive figure to resize it or open Borders and Shading.

## 试用示范课件

从「帮助 → 亚历山大角球」打开英文课件。在第 4 页切换构造步骤，在第 13 页左右拖动红圈。应用只附带这份课件的 QMD、样式、插图和互动组件，使用时在本机编译。三维图形需要 WebGL 2。

## 安装与校验

备份现有应用和课件，保存文稿后退出术曰。在下载目录执行 `shasum -a 256 Simple-Shuyue-0.4.3-build154-Apple-Silicon.dmg`，与 `SHA256SUMS` 中的同名文件比对。打开 DMG，把应用拖入「应用程序」，推出镜像后启动。首次运行按需下载并校验 Deno、Pandoc 和 TikZJax。组件就绪后可离线编辑、编译和演示。

已在 Apple 芯片 Mac 验证原生编辑窗口、挂载镜像、课件编译和离线演示。助手可连接本机 Codex 和 OpenCode。模型和思考强度按实际连接结果显示。助手测试使用隔离的模拟服务，未验证个人账号的网络速度。另一台实体 Mac 上的下载和首次安装待验证。

原有 QMD、相对资源路径、页面 ID 和笔迹可继续使用。已有 HTML 可照常放映。要应用新版排版，请重新编译并导出。在「软件更新」可离线回看本版要点，检查新版需手动点击。

安装应用无需另下源码。上方的完整对应源码 ZIP 含构建脚本、许可和第三方声明。GitHub 自动生成的 Source code 归档只含下载中心资料。单独复制安装的 Skill 请更新整个目录。

如需回退，请先备份文稿，再安装 [Mac 0.4.2 构建 151](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.4.2-rc.151)。旧版可能无法显示新的排版效果。

## Try the example

Choose **Help → The Alexander Horned Sphere**. Try the three construction steps on slide 4, then drag the red loop left or right on slide 13. The app compiles the bundled QMD, styles, illustrations and interactive components locally. The 3D models need WebGL 2.

## Installation and verification

Apple Silicon, macOS 15 or later. This build is ad hoc signed and has not been notarized by Apple. Keep macOS security protections enabled.

Save your work, back up the app and your decks, then quit Simple Shuyue. Run `shasum -a 256 Simple-Shuyue-0.4.3-build154-Apple-Silicon.dmg` in your download folder and compare the result with `SHA256SUMS`. Open the disk image, drag Simple Shuyue to Applications and eject the disk image. The app downloads Deno, Pandoc and TikZJax as needed. Once the components are ready, local decks work offline.

We tested the native editor, disk image, compilation and offline playback on an Apple Silicon Mac. First installation on a second Mac and response times with personal AI accounts remain unverified.

Existing QMD files, relative paths, slide IDs and ink remain compatible. Previous HTML presentations still play. Compile and export again to use the new layouts. The installed release notes work offline. Checking for updates is manual.

The separate corresponding source ZIP above includes the build scripts, licenses and third-party notices. GitHub’s automatic source archives contain only the download center files. Replace the whole skill directory if you installed it separately.

To roll back, back up your work before installing [Mac 0.4.2 build 151](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.4.2-rc.151). Older versions may display new layouts differently.
