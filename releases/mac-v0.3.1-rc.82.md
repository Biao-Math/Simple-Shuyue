[**下载 Mac 安装镜像 · Download DMG**](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/Simple-Shuyue-0.3.1-build82-Apple-Silicon.dmg) · [AI 创作技能与示例 · AI skill](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/shuyue-qmd-Mac-0.3.1.zip) · [SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/SHA256SUMS)

**Simple Shuyue 0.3.1 · 构建 82 · Apple 芯片 Mac · macOS 15 或更高版本**

这是预发布版，采用本地临时签名，尚未经 Apple 公证。macOS 可能阻止打开。请先备份现有应用和课件，用副本试用。

### 本版变化

- 可视化、源码与分屏共用文字大纲。大纲列出每页的页码和标题，纵向子页缩进显示。
- 用 **⌘F** 查找正文或公式，用 **⌥⌘F** 查找与替换。可直接编辑表格单元格和公式，增删行列。源码编辑增加 LaTeX 补全、括号匹配和问题定位。
- 从「插入 → 图片」或工具栏的「＋」添加图片。在「设置 → 工具栏」自选常用按钮，随时切回默认方案。切换查找栏或表格工具时，编辑区的位置更稳定。
- 在「设置 → 偏好设置 → 外观」选择跟随系统、浅色或深色。编辑纸面保持浅色，分屏预览和放映保留课件的背景和配色。

### 安装和兼容性

打开 DMG，将 Simple Shuyue 拖到「应用程序」，推出镜像后启动。全新安装需联网从 npm 获取约 64 MB 的 Deno、Pandoc 和 TikZJax 组件。升级时会校验并复用本地组件。准备完成后可离线编辑、编译和放映本地课件。

已有 QMD 和页面 ID 继续使用，移动文件时请保留图片、CSS 和交互组件的相对路径。已有 HTML 可以直接放映，修改课件后再从 QMD 导出。配套的 `shuyue-qmd` 技能也可从应用设置导出。

已在 Apple 芯片 Mac 上验证 Quarto 编译、67 项自动测试、原生窗口、保存重开、交互预览、离线导出、组件恢复和独立技能示例。已用旧版示例副本检查页面标识、随课笔迹和离线放映，并核对了只读镜像、应用签名和对应源码。校验命令见下方，终端输出应与清单中对应文件名的值一致。

[上一版 Mac 构建 63](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.3.1-rc.63) · [第三方组件与许可](https://github.com/Biao-Math/Simple-Shuyue/blob/mac-v0.3.1-rc.82/THIRD_PARTY_NOTICES.md)

---

## English

**Prerelease for Apple Silicon Macs running macOS 15 or later.** Build 82 is ad hoc signed and has not been notarized by Apple. macOS may block it. Back up your current app and decks and try the new build on a copy.

### What changed

- Navigate by slide number and title in the visual editor, QMD source, and split view. Indentation identifies vertical slides.
- Press **⌘F** to find text or formulas and **⌥⌘F** to find and replace. Edit cells, formulas, rows, and columns directly in tables. The source editor adds LaTeX completion, bracket matching, and diagnostics.
- Use **Insert → Image** or the **+** menu to add a picture. Choose your buttons in **Settings → Toolbar** and switch back to the default layout at any time. Opening search or table tools causes less movement in the editor.
- Choose **System**, **Light**, or **Dark** in **Settings → Preferences → Appearance**. The editing page stays light. Split preview and presentation use the colors and backgrounds from your deck.

### Installation and compatibility

Drag Simple Shuyue from the DMG into Applications. Eject the image and launch the app. A clean installation downloads about 64 MB of Deno, Pandoc, and TikZJax components from npm. Upgrades reuse verified components. You can then edit, compile, and present local decks offline.

Existing QMD files and page IDs remain compatible. Keep images, CSS, and interactive components at their original relative paths. Existing HTML presentations still work. Export again after editing the QMD. The matching `shuyue-qmd` skill is also available in Settings.

Checks on Apple Silicon included the Quarto build, 67 automated tests, native window behavior, saving and reopening decks, interactive preview, offline export, component recovery, and examples from the standalone skill. A deck from build 63 retained its slide IDs and test annotations and played offline. The read-only disk image, app signature, and source archive were also verified.

### 校验与源码 · Verification and source

在下载目录中运行以下命令。Run this command in your download folder and compare the result with [SHA256SUMS](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/SHA256SUMS).

```sh
shasum -a 256 Simple-Shuyue-0.3.1-build82-Apple-Silicon.dmg
```

若同时下载了 DMG、技能包和校验清单，可运行 `shasum -a 256 -c SHA256SUMS`。If you downloaded all three files, run `shasum -a 256 -c SHA256SUMS` to check both the DMG and the skill ZIP.

镜像内的 `Shuyue-0.3.1-build82-source.zip` 包含对应的应用源码和构建脚本。The DMG includes the corresponding application source and build scripts in this ZIP. GitHub’s automatic source archives contain the download site documentation and licenses.

[Previous Mac build 63](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.3.1-rc.63) · [Third-party components and licenses](https://github.com/Biao-Math/Simple-Shuyue/blob/mac-v0.3.1-rc.82/THIRD_PARTY_NOTICES.md)
