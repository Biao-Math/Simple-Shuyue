# 术曰 · Simple Shuyue

[English](README.en.md) · [下载安装包](#下载安装包) · [首次使用](#首次使用) · [配套文件](#配套文件)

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

**0.3.1 预发布版**的 Mac 和 Windows 安装包分别更新。试用前请备份现有应用和课件。

| 电脑 | 直接下载 | 版本说明 |
|---|---|---|
| Apple 芯片 Mac · macOS 15 或更高版本 | [**Mac 安装镜像** · 10.3 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/Simple-Shuyue-0.3.1-build82-Apple-Silicon.dmg) | [构建 82](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.3.1-rc.82) |
| Windows 10 / 11 x64 | [**安装包** · 115.2 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/Simple-Shuyue-0.3.1-Windows-x64-Setup.exe) | [Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.3.1-beta.1) |
| Windows 10 / 11 x64 | [**便携 ZIP** · 115.8 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/Simple-Shuyue-0.3.1-Windows-x64-Preview.zip) | [Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.3.1-beta.1) |

### Mac 构建 82

可视化、源码和分屏共用文字大纲。按 **⌘F** 查找正文或公式，按 **⌥⌘F** 查找与替换。表格可直接编辑单元格。在「插入 → 图片」添加图片，在「设置 → 工具栏」选择常用按钮或恢复默认方案。

「设置 → 偏好设置 → 外观」提供跟随系统、浅色和深色。编辑纸面保持浅色，分屏预览和放映显示课件原有的配色和背景。

## 首次使用

- **Mac**　打开 DMG，把 Simple Shuyue 拖到「应用程序」，推出镜像后启动。全新安装需联网下载约 64 MB 的运行组件，升级时会复用已通过校验的组件。应用使用临时签名，未经 Apple 公证，macOS 可能阻止打开。
- **Windows**　安装版和便携版任选一种。运行安装包，或将便携 ZIP 完整解压到新文件夹后打开 `Windows-x64\SimpleShuyue.exe`。两版均需 [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)，首次启动下载约 23 MB 的编译组件。应用尚未签名，Windows 可能显示安全提示。

两端均从 npm 获取组件并校验，完成后可离线编辑、编译和演示本地课件。使用在线视频仍需联网。打开「设置」可导出 AI 创作技能或手动检查更新。仍在使用 0.3.0 的用户可以从本页下载新版。

**试用内置示例。** 打开 `index.qmd` 并另存为副本。预览第二页，拖动滑块改变直线的斜率，再用左右方向键切换演示步骤，观察图形和文字如何同步变化。

## 配套文件

- **Mac 构建 82**　[AI 创作技能与课件示例](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/shuyue-qmd-Mac-0.3.1.zip) · [校验清单](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.82/SHA256SUMS)。对应的应用源码和构建脚本在 DMG 内的 `Shuyue-0.3.1-build82-source.zip` 中。
- **Windows Beta 1**　[AI 创作技能与课件示例](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.63/shuyue-qmd-Mac-0.3.1.zip) · [应用源码与构建脚本](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/Shuyue-0.3.1-build63-source.zip) · [校验清单](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.3.1-beta.1/SHA256SUMS)。技能包与 Mac 构建 63 共用，沿用原文件名，见[技能包校验清单](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.63/SHA256SUMS)。

这里是术曰的官方下载中心。GitHub 自动生成的 “Source code” 压缩包只含本站说明、版本记录和许可文件。请从上方链接获取应用及对应源码。原创程序采用 GPL-3.0-or-later。

[全部版本](https://github.com/Biao-Math/Simple-Shuyue/releases) · [第三方组件与许可](THIRD_PARTY_NOTICES.md)
