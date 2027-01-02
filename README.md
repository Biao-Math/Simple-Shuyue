# 术曰 · Simple Shuyue

[English](README.en.md) · [下载安装包](#下载安装包) · [首次使用](#首次使用) · [配套文件](#配套文件) · [中文操作手册](manual/mac-guide.md) · [快速入门](manual/mac-tutorial.md)

术曰是一款面向数学教学和学术报告的可视化课件编辑器。

它以 Markdown 和 LaTeX 为基础，将数学写作、公式排版、交互图形和幻灯片演示结合在一起，提供一个可以在本地运行的数学课件创作环境。

## 基本理念

数学课件的创作，应当尽可能接近数学本身的写作过程。

我们希望作者能够把主要精力放在数学内容的组织、推导过程和讲解方式上，减少在排版、对象定位和动画设置上花费的时间。同时，一份精心制作的数学课件，应当能够在不同的设备和教学环境中使用，并具有长期保存和反复利用的价值。

术曰的设计基于以下几个考虑。

- **数学写作。** 沿用数学工作者熟悉的 LaTeX 公式、定理、定义、证明、编号和交叉引用等写作方式。
- **内容与排版分离。** 使用纯文本保存数学内容，通过样式和模板控制呈现形式，使课件易于修改、复用和长期保存。
- **推导过程的呈现。** 支持逐步显示、原位替换和跨页动画，使数学推导能够按照讲解的节奏展开。
- **数学对象可视化和交互。** 将动态几何、函数图像、数值实验等交互内容嵌入课件，允许图形与演示步骤同步变化，实现组件的可交互性和复用性。
- **开放的文件格式。** 课件可以通过术曰的可视化编辑器修改，也可以使用普通文本编辑器或 AI 工具进行创作。可互动组件一般采用 HTML 格式，方便 AI 工具制作。
- **通用性。** 采用 HTML 作为幻灯片的输出格式，使课件可以在不同操作系统和设备上通过现代浏览器播放，无需安装专用的演示软件。同一份课件既可以用于教室授课和学术报告，也可以部署在个人网站、课程主页或在线教学平台上，供学生阅读、复习和操作其中的交互图形。
- **本地运行。** 数学写作、课件编译和演示均可在本地完成，尽可能减少对网络环境和外部服务的依赖。

## 希望实现的效果

以讲解导数的几何意义为例。

在抛物线 $y=x^2$ 上固定一点 $P=(1,1)$，取另一点 $Q=(1+h,(1+h)^2)$。割线 $PQ$ 的斜率为

$$
m(h)=\frac{(1+h)^2-1}{h}.
$$

在术曰中，可以将上述公式与一个可交互的图形放在同一页课件中。通过拖动滑块改变 $h$ 的值，观察割线的位置及其斜率的变化。

演示过程中，也可以通过翻页操作依次改变参数，使图形与下方的计算同步展开。

$$
\begin{aligned}
m(h)
&=\frac{(1+h)^2-1}{h}\\
&=\frac{2h+h^2}{h}\\
&=2+h.
\end{aligned}
$$

最后得到

$$
f'(1)=\lim_{h\to0}m(h)=2.
$$

文字、公式、动态演示和手写批注可以在同一个教学环境中配合使用。作者还可以根据课堂上的实际情况，随时调整参数、回退演示步骤或放大局部内容。

## 基本实现方式

术曰采用 Quarto Markdown（QMD）作为课件源文件格式，以 HTML 作为演示输出格式。

作者可以在可视化编辑器中直接编辑课件，也可以切换到源码模式，使用 Markdown、LaTeX 和 QMD 语法进行写作。两种编辑方式共用同一份源文件。

课件的基本编译过程如下。

```mermaid
flowchart TD
    A[可视化编辑器] --> C[QMD 源文件]
    B[源码编辑器 / AI 创作] --> C
    C --> D[术曰课件编译器]
    D --> E[文档解析与数学排版]
    D --> F[图形与交互组件]
    E --> G[HTML 课件]
    F --> G
    G --> H[本地预览与演示]
    G --> I[离线课件分发]
```

术曰内置轻量化编译环境，支持常用的 Quarto 课件语法。一般使用无需另外安装 Quarto 或完整的 TeX 发行版。

## 使用的引擎与组件

术曰建立在多个已有的开源项目之上。

| 引擎与组件 | 主要用途 |
|---|---|
| [Quarto](https://quarto.org/) | 课件源文件格式、写作语法及编译兼容性参考 |
| [Pandoc](https://pandoc.org/) | 文档解析、文档结构处理与格式转换 |
| [MathJax](https://www.mathjax.org/) | LaTeX 数学公式排版 |
| [TikZJax](https://github.com/maker-jr/tikzjax) | TikZ 数学绘图及 SVG 生成 |
| [Reveal.js](https://revealjs.com/) | 幻灯片演示、分步显示及跨页动画 |
| [Vizzy](https://github.com/Khlick/Vizzy) | 交互图形与幻灯片演示步骤之间的联动 |
| [Reveal Ink](https://github.com/AndreWeiner/reveal-ink) | 演示过程中的手写批注 |
| [Small Reveal](https://github.com/samplereality/small-reveal) | 可视化课件编辑器的开发基础 |
| [WebAssembly](https://webassembly.org/) | 在本地运行 Pandoc 和 TeX 相关编译引擎 |

在这些组件的基础上，术曰实现了面向数学课件的可视化编辑、定理环境、公式编辑、交叉引用、版面控制、交互组件管理、分步演示、笔迹管理及离线打包等功能。

Mac 版使用 AppKit 和 WebKit，Windows 版使用 .NET 和 WebView2。两个平台都使用 Deno 提供本地服务，共用课件格式、编辑器和编译机制。

## 与 AI 协同创作

由于课件采用纯文本源文件，AI 可以直接参与课件的编写和修改。

术曰提供配套的 AI 创作技能 **`shuyue-qmd`**，其中包含课件语法、排版规范、交互组件接口和示例文件。

通过该技能，AI 可以协助完成：

- 将数学讲义转换为演示课件。
- 编写和修改 LaTeX 公式及数学环境。
- 设计分步推导和演示过程。
- 制作可交互的数学图形与数值实验。
- 调整课件结构、排版和讲者备注。

AI 生成的课件仍然是普通的 QMD 文件，可以在术曰中继续进行可视化编辑。

## 课件的保存与分发

术曰提供两种主要的课件交付方式。

| 格式 | 用途 |
|---|---|
| QMD 源码包 | 保存、修改、共同创作及后续课程复用 |
| HTML 演示包 | 课堂演示、课后分享及离线阅读 |

导出的 HTML 演示包包含必要的公式排版引擎、演示脚本、样式及本地资源。接收者可以通过浏览器观看课件，无需安装术曰。

## 下载安装包

**0.4.4 预发布版**同时提供 Mac 构建 190 和 Windows Beta 20。试用前请备份现有应用和课件。

| 电脑 | 安装包 | 对应源码 | 版本说明 |
| --- | --- | --- | --- |
| Apple 芯片 Mac · macOS 15 或更高版本 | [**Mac 安装镜像** · 22.49 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/Simple-Shuyue-0.4.4-build190-Apple-Silicon.dmg) | [源码和构建脚本](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/Shuyue-Mac-0.4.4-build190-source.zip) | [构建 190](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.4.4-rc.190) |
| Windows 10 / 11 x64 | [**轻量安装包** · 15.31 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/Simple-Shuyue-0.4.4-Windows-x64-Light-Setup.exe) | [源码和构建脚本](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/Shuyue-Windows-0.4.4-beta.20-source.zip) | [Beta 20](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.4.4-beta.20) |

**从旧版升级**　Mac 构建 177 起、Windows 轻量安装版 Beta 8 起，可打开「设置 → 软件更新」，点击「检查更新」，再选「立即更新」或「保存并更新」。Windows 轻量版请保留原安装目录。更早版本、便携版和自含目录请手动安装。

**Mac 190 和 Windows Beta 20 新增功能**　在「帮助 → 意见反馈」按 ⌘V 或 Ctrl+V 粘贴截图，最多可保存 9 张图片和文字草稿。在资源管理器选中文件按空格，可查看文本、PDF 和静态 HTML 课件。画布改进表格列宽和分栏图文显示。Windows 启动时显示等待步骤，停止听写后保留识别文字。各平台的测试范围见上方版本说明。

### 0.4.4 更新要点

1. 课件助手可请所选 Agent 自行搜图。点「预览图片」查看候选，点「选用此图」将请求放入输入框。确认改稿后，术曰会导入 Wikimedia Commons 等支持的图片直链。保存后可离线看图，旧稿可点「下载图片到课件」。
2. Windows 课件助手增加语音输入。需要麦克风和系统语音识别支持，转写后可修改再发送。
3. 可视化画布改进了行内样式和配色显示。最终效果请在试讲中核对。
4. Mac 190 和 Windows Beta 20 的「意见反馈」每条可附 9 张图。可连续粘贴截图或点「选择文件」多选。在问题框内点缩略图放大，点 × 移除。点「保存」将文字和图片一起保存在本机。点「提交」后确认「上传到表单」，核对图片再提交。Windows 10/11 设备上的系统截图和反馈实收待验证。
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


设置播放范围后，导出包默认仍包含原片。若只想分享片段，请参阅[只导出选段](manual/mac-guide.md#part-5)。

Mac 和 Windows 都可连接另行安装的 Codex 和 OpenCode 命令行程序。Windows 在「视图 → 课件助手 → Agent 设置」中检测或选择程序，仍支持本机 OpenAI 兼容服务和 ACP WebSocket。使用前请确认所选服务的权限和数据去向，文稿和附件可能发往远程模型。

添加扫描 PDF 后，助手自动保留文字并把需要看图的页面作为图片发送。点文件名可以核对页码。Windows 请点回形针选文件。默认沿用当前模型，只有模型明确不接收图片时才会提示另选。

[WorkBuddy 和 Kimi Work 配对](manual/mac-guide.md#part-6-7)为试用功能。登录同一台电脑的工作对话，首次发送配对指令，**每轮提问后都要将领取指令发到原对话**。回到术曰核对改稿，再决定是否应用。Mac 已用两款登录后的客户端实测。Windows 已用受控客户端验证本机收发、图片和改稿审阅，两款 Windows 产品仍待登录实测。

## 首次使用

- **Mac**　打开 DMG，把 Simple Shuyue 拖到「应用程序」，推出镜像后启动。全新安装需联网下载约 64 MB 的运行组件，升级时会复用已通过校验的组件。应用使用临时签名，未经 Apple 公证，macOS 可能阻止打开。
- **Windows**　退出术曰，运行轻量安装包。输入安装位置或点「浏览…」，升级默认沿用已记录的位置。从 Beta 3 升级且曾自选目录时，第一次请手动选回原目录。安装程序会按需下载 .NET 8 桌面运行库 x64、WebView2 和 Deno。首次启动按需下载约 23 MB 的 Pandoc 和 TikZJax 组件。安装包尚未签名，运行前请对照 SHA-256 清单核对文件。

两端均从 npm 获取组件并校验，完成后可离线编辑、编译和演示本地课件。使用在线视频仍需联网。打开「设置」可导出 AI 创作技能或手动检查更新。沿用现有 QMD、相对资源路径、页面 ID 和笔迹格式。旧版导出的 HTML 可继续放映。

**试用内置示例。** 在 Mac 上从「帮助 → 快速入门」打开「亚历山大角球」，Windows 上从「帮助」直接打开。试讲第 4 页，逐步查看构造，再到第 13 页左右拖动红圈。三维模型需要 WebGL 2。应用在本机编译随附的 QMD、样式、插图和互动组件。中英文手册与快速入门均可离线阅读。

## 配套文件

- **Mac 构建 190** · [对应源码和构建脚本](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/Shuyue-Mac-0.4.4-build190-source.zip) · [AI 技能和示例](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/shuyue-qmd-Mac-0.4.4-build190.zip) · [SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.4-rc.190/SHA256SUMS)
- **Windows Beta 20** · [对应源码和构建脚本](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/Shuyue-Windows-0.4.4-beta.20-source.zip) · [从设置导出随附的 AI 技能和示例](manual/mac-guide.md#part-6) · [SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.4-beta.20/SHA256SUMS)

这里是术曰的官方下载中心。GitHub 自动生成的 “Source code” 压缩包只含本站说明、帮助文档、版本记录和许可文件。请从上方链接获取应用及对应源码。原创程序采用 GPL-3.0-or-later。

[全部版本](https://github.com/Biao-Math/Simple-Shuyue/releases) · [第三方组件与许可](THIRD_PARTY_NOTICES.md)
