# Simple Shuyue for Mac 0.4.3（构建 171，预发布）

[下载 Mac 安装镜像 / Mac disk image](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.3-rc.171/Simple-Shuyue-0.4.3-build171-Apple-Silicon.dmg) · [完整对应源码 ZIP / Corresponding source ZIP](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.3-rc.171/Shuyue-Mac-0.4.3-build171-source.zip) · [课件创作 Skill / AI skill](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.3-rc.171/shuyue-qmd-Mac-0.4.3-build171.zip) · [SHA-256 校验清单 / SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.3-rc.171/SHA256SUMS)

适用于 **Apple 芯片 Mac，macOS 15 或更高版本**。采用本地临时签名，未经 Developer ID 签名和 Apple 公证。macOS 可能阻止打开，请勿关闭系统安全保护。

## 本次更新

- **分屏编辑** 切回源码时保留光标和选区。保存后仍可撤销刚才的编辑。
- **文献库** 导入 BibTeX、RIS 或 CSL JSON，搜索文献并选择引用样式。
- **公式与定理** 给行间公式设置标识，点击引用跳到对应公式。定理名称和引用简称可分别设置。
- **互动演示** 把项目里的 HTML 拖到插入线即可添加 Vizzy 组件。组件状态可以联动同页的分步内容。
- **本地视频** 试播 MP4 或 WebM 选段，保留原片并设置播放范围，或将片段另存后插入。

## What's new

- **Split editing** Keep the caret and selection when returning to the source. Undo an edit even after saving.
- **Reference library** Import BibTeX, RIS or CSL JSON, search your library and choose a citation style.
- **Equations and theorems** Label a display equation and follow its cross-reference. Customize theorem headings and reference names separately.
- **Interactive slides** Drag a local HTML file to the insertion line to add a Vizzy component. Link its state to a fragment on the same slide.
- **Local video** Preview a range of an MP4 or WebM video. Keep the full file with playback limits or save and insert a separate clip.

## 试用新版

在「帮助 → 快速入门」点按「亚历山大角球」。在第 4 页切换构造步骤，在第 13 页左右拖动红圈。应用只附带这份课件的 QMD、样式、插图和互动组件，使用时在本机编译。三维图形需要 WebGL 2。

在 QMD 或分屏正文输入 `@` 查找交叉引用，输入 `[@` 查找文献。将文字和公式绑定到同一个演示步骤时，在本地 Vizzy 的「更多设置 → 联动本页内容」为两项选择同一个状态。组件须提供可识别的步骤。

只设置播放范围时，导出的课件仍含完整视频。只分享选段时，请用「另存片段并插入」，核对导出内容后再分享。另存取决于本机编解码支持。

## 安装与校验

备份现有应用和课件，保存文稿后退出术曰。在下载目录执行 `shasum -a 256 Simple-Shuyue-0.4.3-build171-Apple-Silicon.dmg`，与 `SHA256SUMS` 中的同名文件比对。打开 DMG，把应用拖入「应用程序」，推出镜像后启动。首次运行按需下载并校验 Deno、Pandoc 和 TikZJax。组件就绪后可离线编辑、编译和演示。

已在 Apple 芯片 Mac 验证原生编辑窗口、挂载镜像、课件编译和离线演示。助手可连接本机 Codex 和 OpenCode。模型和思考强度按实际连接结果显示。助手测试使用隔离的模拟服务，未验证个人账号的网络速度。另一台实体 Mac 上的下载和首次安装待验证。

原有 QMD、相对资源路径、页面 ID 和笔迹可继续使用。已有 HTML 可照常放映。要应用新版排版，请重新编译并导出。在「软件更新」可离线回看本版要点，检查新版需手动点击。

安装应用无需另下源码。上方的完整对应源码 ZIP 含构建脚本、许可和第三方声明。GitHub 自动生成的 Source code 归档只含下载中心资料。单独复制安装的 Skill 请更新整个目录。

如需回退，请先备份文稿，再安装 [Mac 0.4.3 构建 154](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.4.3-rc.154)。旧版对联动、选段和新增引用格式的支持有限。

## Try this build

Choose **Help → Getting Started → The Alexander Horned Sphere**. Try the three construction steps on slide 4, then drag the red loop left or right on slide 13. The app compiles the bundled QMD, styles, illustrations and interactive components locally. The 3D models need WebGL 2.

In QMD or Split view, type `@` for a cross-reference or `[@` for a citation. To reveal text and an equation together, open **More Settings → Sync Slide Content** on a local Vizzy widget that exposes steps. Choose the same state for both items.

Playback limits leave the original video in the exported deck. To share just an excerpt, save and insert a separate clip and check the export. Encoding support depends on the device.

## Installation and verification

Apple Silicon, macOS 15 or later. This build is ad hoc signed and has not been notarized by Apple. Keep macOS security protections enabled.

Save your work, back up the app and your decks, then quit Simple Shuyue. Run `shasum -a 256 Simple-Shuyue-0.4.3-build171-Apple-Silicon.dmg` in your download folder and compare the result with `SHA256SUMS`. Open the disk image, drag Simple Shuyue to Applications and eject the disk image. The app downloads Deno, Pandoc and TikZJax as needed. Once the components are ready, local decks work offline.

We tested the native editor, disk image, compilation and offline playback on an Apple Silicon Mac. First installation on a second Mac and response times with personal AI accounts remain unverified.

Existing QMD files, relative paths, slide IDs and ink remain compatible. Previous HTML presentations still play. Compile and export again to use the new layouts. The installed release notes work offline. Checking for updates is manual.

The separate corresponding source ZIP above includes the build scripts, licenses and third-party notices. GitHub’s automatic source archives contain only the download center files. Replace the whole skill directory if you installed it separately.

To roll back, back up your work before installing [Mac 0.4.3 build 154](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.4.3-rc.154). Older versions may not reproduce fragment links, playback ranges or citation styles.
