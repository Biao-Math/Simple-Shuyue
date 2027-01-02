# 术曰 0.4.4 的第三方组件 · Mac 190 与 Windows Beta 20

[Mac 构建 190](releases/mac-v0.4.4-rc.190.md) 和 [Windows x64 Beta 20](releases/windows-v0.4.4-beta.20.md) 继续使用下节列出的组件及许可。完整清单与许可随安装包和对应源码提供。

2027-01-02 勘误。Mac 构建 190 随包的 `THIRD_PARTY_NOTICES.md` 页首仍写有 Mac build 177 和 Windows Beta 8。Windows Beta 20 已修订页首。两端的组件版本与许可条款不变。

Correction, 2 January 2027. The heading in the notices bundled with Mac build 190 still refers to Mac build 177 and Windows Beta 8. Windows Beta 20 corrects the heading. Component versions and license terms are unchanged on both platforms.

# 术曰 0.4.4 的第三方组件 · Mac 180 与 Windows Beta 11

[Mac 构建 180](releases/mac-v0.4.4-rc.180.md)和 [Windows x64 Beta 11](releases/windows-v0.4.4-beta.11.md) 使用下列 0.4.4 组件。各自的对应源码附完整许可、依赖版本和构建脚本。

- Windows 听写使用 [System.Speech 8.0.0](https://www.nuget.org/packages/System.Speech/8.0.0)。MIT 许可和第三方声明位于安装目录 Notices/system.speech/8.0.0/。
- Mac 应用内更新使用 [Sparkle 2.11.2](https://github.com/sparkle-project/Sparkle/releases/tag/2.11.2)。参见 [MIT 许可证和随附的第三方声明](licenses/Sparkle.txt)。Windows 轻量版沿用 NSIS。

- 课件助手按需加载 PDF.js 4.10.38 和 SheetJS CE 0.20.3（Apache-2.0），以及 fflate 0.8.3（MIT）。参见[文档读取组件许可](licenses/Document-readers.txt)。
- 本机工作助手连接使用 Model Context Protocol TypeScript SDK 1.32.3（MIT）。参见[SDK 与所用依赖许可](licenses/MCP-SDK.txt)。

# 术曰 0.4.4 的第三方组件 · Mac 174 与 Windows Beta 3

[Mac 构建 174](releases/mac-v0.4.4-rc.174.md) 与 [Windows x64 Beta 3](releases/windows-v0.4.4-beta.3.md) 各自提供完整对应源码与构建脚本。原创程序、文档、技能和示例按 GPL-3.0-or-later 提供。各组件沿用原有的版权与许可，详细清单见对应源码中的 `THIRD_PARTY_NOTICES.md`。

- 课件助手的消息列表使用 [Deep Chat 2.5.1](https://github.com/OvidijusParsiunas/deep-chat)，附有 [MIT 及依赖许可](licenses/Deep-Chat.txt)。Agent 由用户另行配置。
- 文档设置使用 [yaml 2.9.1](https://github.com/eemeli/yaml) 的浏览器构建，附有 [ISC 许可](licenses/yaml.txt)。
- 两端按需获取 [Deno 2.9.9](https://github.com/denoland/deno/tree/v2.9.9)、pandoc-wasm 1.2.0 和 @planktimerr/tikzjax 1.0.7。对应源码含 Deno、Pandoc、TikZJax 和字体的许可。
- Windows 轻量安装包使用 [NSIS 及内置 LZMA 模块](https://nsis.sourceforge.io/License)（Igor Pavlov、Amir Szekely，CPL 1.0，含专用链接例外）。.NET 8 桌面运行库和 WebView2 Runtime 按需安装。WebView2 SDK 1.0.3650.58 的许可与通知见安装目录中的 `Notices`。
- QMD 源码区使用 [Monaco Editor](https://github.com/microsoft/monaco-editor) 与 [Shiki](https://github.com/shikijs/shiki)。参见[组件许可](licenses/Monaco.txt)和[第三方声明](licenses/Monaco-ThirdParty.txt)。
- 项目文件树使用 [monaco-vscode-api](https://github.com/CodinGame/monaco-vscode-api) 的资源管理器等服务，参见[组件及依赖许可](licenses/Explorer.txt)。
- 三维互动组件使用 [Three.js r180](https://github.com/mrdoob/three.js/tree/r180)，含 OrbitControls 和 ParametricGeometry，参见 [MIT 许可](licenses/Three.txt)。

- 文献样式选自 [Citation Style Language](https://github.com/citation-style-language/styles)。IEEE 样式由 Michael Berkowitz 等人编写，GB/T 7714—2015 顺序编码样式由牛耕田和 Zeping Lee 编写。两项保留原文件署名及 [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) 许可。样式检查使用 [@rgrove/parse-xml 5.2.0](https://github.com/rgrove/parse-xml)（Ryan Grove，ISC）。
- 演示使用 [Reveal.js 5.2.1](https://registry.npmjs.org/reveal.js/-/reveal.js-5.2.1.tgz)（MIT）。本地视频另存片段使用 [Mediabunny 1.66.8](https://github.com/Vanilagy/mediabunny)（© Vanilagy and contributors，MPL 2.0）。[上游源码包](https://registry.npmjs.org/mediabunny/-/mediabunny-1.66.8.tgz)含 `package/src` 中的源文件。两端对应源码收录重建脚本 `tools/build-video.mjs` 和许可说明。

---

# 术曰 0.4.3 的第三方组件 · Mac 171 与 Windows Beta 4

[Mac 构建 171](releases/mac-v0.4.3-rc.171.md) 与 [Windows x64 Beta 4](releases/windows-v0.4.3-beta.4.md) 各自提供完整对应源码与构建脚本。原创程序、文档、技能和示例按 GPL-3.0-or-later 提供。各组件沿用原有的版权与许可，详细清单见对应源码中的 `THIRD_PARTY_NOTICES.md`。

- 课件助手的消息列表使用 [Deep Chat 2.5.1](https://github.com/OvidijusParsiunas/deep-chat)，附有 [MIT 及依赖许可](licenses/Deep-Chat.txt)。Agent 由用户另行配置。
- 文档设置使用 [yaml 2.9.1](https://github.com/eemeli/yaml) 的浏览器构建，附有 [ISC 许可](licenses/yaml.txt)。
- 两端按需获取 [Deno 2.9.9](https://github.com/denoland/deno/tree/v2.9.9)、pandoc-wasm 1.2.0 和 @planktimerr/tikzjax 1.0.7。对应源码含 Deno、Pandoc、TikZJax 和字体的许可。
- Windows 轻量安装包使用 [NSIS 及内置 LZMA 模块](https://nsis.sourceforge.io/License)（Igor Pavlov、Amir Szekely，CPL 1.0，含专用链接例外）。.NET 8 桌面运行库和 WebView2 Runtime 按需安装。WebView2 SDK 1.0.3650.58 的许可与通知见安装目录中的 `Notices`。
- QMD 源码区使用 [Monaco Editor](https://github.com/microsoft/monaco-editor) 与 [Shiki](https://github.com/shikijs/shiki)。参见[组件许可](licenses/Monaco.txt)和[第三方声明](licenses/Monaco-ThirdParty.txt)。
- 项目文件树使用 [monaco-vscode-api](https://github.com/CodinGame/monaco-vscode-api) 的资源管理器等服务，参见[组件及依赖许可](licenses/Explorer.txt)。
- 三维互动组件使用 [Three.js r180](https://github.com/mrdoob/three.js/tree/r180)，含 OrbitControls 和 ParametricGeometry，参见 [MIT 许可](licenses/Three.txt)。

- 文献样式选自 [Citation Style Language](https://github.com/citation-style-language/styles)。IEEE 样式由 Michael Berkowitz 等人编写，GB/T 7714—2015 顺序编码样式由牛耕田和 Zeping Lee 编写。两项保留原文件署名及 [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) 许可。样式检查使用 [@rgrove/parse-xml 5.2.0](https://github.com/rgrove/parse-xml)（Ryan Grove，ISC）。
- 演示使用 [Reveal.js 5.2.1](https://registry.npmjs.org/reveal.js/-/reveal.js-5.2.1.tgz)（MIT）。本地视频另存片段使用 [Mediabunny 1.66.8](https://github.com/Vanilagy/mediabunny)（© Vanilagy and contributors，MPL 2.0）。[上游源码包](https://registry.npmjs.org/mediabunny/-/mediabunny-1.66.8.tgz)含 `package/src` 中的源文件。两端对应源码收录重建脚本 `tools/build-video.mjs` 和许可说明。

---

# 术曰 0.4.3 的第三方组件

[Mac 构建 154](releases/mac-v0.4.3-rc.154.md) 与 [Windows x64 Beta 1](releases/windows-v0.4.3-beta.1.md) 各自提供完整对应源码与构建脚本。原创程序、文档、技能和示例按 GPL-3.0-or-later 提供。各组件沿用原有的版权与许可，详细清单见对应源码中的 `THIRD_PARTY_NOTICES.md`。

- 课件助手的消息列表使用 [Deep Chat 2.5.1](https://github.com/OvidijusParsiunas/deep-chat)，附有 [MIT 及依赖许可](licenses/Deep-Chat.txt)。Agent 由用户另行配置。
- 文档设置使用 [yaml 2.9.1](https://github.com/eemeli/yaml) 的浏览器构建，附有 [ISC 许可](licenses/yaml.txt)。
- 两端按需获取 [Deno 2.9.9](https://github.com/denoland/deno/tree/v2.9.9)、pandoc-wasm 1.2.0 和 @planktimerr/tikzjax 1.0.7。对应源码含 Deno、Pandoc、TikZJax 和字体的许可。
- Windows 轻量安装包使用 [NSIS](https://nsis.sourceforge.io/License)。.NET 8 桌面运行库和 WebView2 Runtime 按需安装。WebView2 SDK 1.0.3650.58 的许可与通知见安装目录中的 `Notices`。
- QMD 源码区使用 [Monaco Editor](https://github.com/microsoft/monaco-editor) 与 [Shiki](https://github.com/shikijs/shiki)。参见[组件许可](licenses/Monaco.txt)和[第三方声明](licenses/Monaco-ThirdParty.txt)。
- 项目文件树使用 [monaco-vscode-api](https://github.com/CodinGame/monaco-vscode-api) 的资源管理器等服务，参见[组件及依赖许可](licenses/Explorer.txt)。
- 三维互动组件使用 [Three.js r180](https://github.com/mrdoob/three.js/tree/r180)，含 OrbitControls 和 ParametricGeometry，参见 [MIT 许可](licenses/Three.txt)。

---

# 术曰 0.4.2 的第三方组件

[Mac 构建 151](releases/mac-v0.4.2-rc.151.md) 与 [Windows x64 Beta 1](releases/windows-v0.4.2-beta.1.md) 各自提供完整对应源码与构建脚本。原创程序、文档、技能和示例按 GPL-3.0-or-later 提供。各组件沿用原有的版权与许可，详细清单见对应源码中的 `THIRD_PARTY_NOTICES.md`。

- 课件助手的消息列表使用 [Deep Chat 2.5.1](https://github.com/OvidijusParsiunas/deep-chat)，附有 [MIT 及依赖许可](licenses/Deep-Chat.txt)。Agent 由用户另行配置。
- 文档设置使用 [yaml 2.9.1](https://github.com/eemeli/yaml) 的浏览器构建，附有 [ISC 许可](licenses/yaml.txt)。
- 两端按需获取 [Deno 2.9.9](https://github.com/denoland/deno/tree/v2.9.9)、pandoc-wasm 1.2.0 和 @planktimerr/tikzjax 1.0.7。对应源码含 Deno、Pandoc、TikZJax 和字体的许可。
- Windows 轻量安装包使用 [NSIS](https://nsis.sourceforge.io/License)。.NET 8 桌面运行库和 WebView2 Runtime 按需安装。WebView2 SDK 1.0.3650.58 的许可与通知见安装目录中的 `Notices`。
- QMD 源码区使用 [Monaco Editor](https://github.com/microsoft/monaco-editor) 与 [Shiki](https://github.com/shikijs/shiki)。参见[组件许可](licenses/Monaco.txt)和[第三方声明](licenses/Monaco-ThirdParty.txt)。
- 项目文件树使用 [monaco-vscode-api](https://github.com/CodinGame/monaco-vscode-api) 的资源管理器等服务，参见[组件及依赖许可](licenses/Explorer.txt)。
- 三维互动组件使用 [Three.js r180](https://github.com/mrdoob/three.js/tree/r180)，含 OrbitControls 和 ParametricGeometry，参见 [MIT 许可](licenses/Three.txt)。

---

# 术曰 0.4.0 的第三方组件

[Mac 构建 112](releases/mac-v0.4.0-rc.112.md) 与 [Windows x64 Beta 1](releases/windows-v0.4.0-beta.1.md) 各自提供完整对应源码与构建脚本。原创程序、文档、技能和示例按 GPL-3.0-or-later 提供。各组件沿用原有的版权与许可，详细清单见对应源码中的 `THIRD_PARTY_NOTICES.md`。

- 课件助手的消息列表使用 [Deep Chat 2.5.1](https://github.com/OvidijusParsiunas/deep-chat)，附有 [MIT 及依赖许可](licenses/Deep-Chat.txt)。Agent 由用户另行配置。
- 文档设置使用 [yaml 2.9.1](https://github.com/eemeli/yaml) 的浏览器构建，附有 [ISC 许可](licenses/yaml.txt)。
- 两端按需获取 [Deno 2.9.9](https://github.com/denoland/deno/tree/v2.9.9)、pandoc-wasm 1.2.0 和 @planktimerr/tikzjax 1.0.7。对应源码含 Deno、Pandoc、TikZJax 和字体的许可。
- Windows 轻量安装包使用 [NSIS](https://nsis.sourceforge.io/License)。.NET 8 桌面运行库和 WebView2 Runtime 按需安装。WebView2 SDK 1.0.3650.58 的许可与通知见安装目录中的 `Notices`。

---

# 术曰 0.3.2 的第三方组件

Mac 构建 85 和 Windows Beta 1 的对应源码与构建脚本见各自发布页的独立附件。原创程序、文档和技能按 GPL-3.0-or-later 提供，第三方组件保留各自的许可与版权声明。完整清单见随包源码根目录的 THIRD_PARTY_NOTICES.md。

- 两端共用 [Deno 2.9.9](https://github.com/denoland/deno/tree/v2.9.9)（MIT）。Windows Beta 1 按需下载 Deno，Mac 首次启动获取 Deno。
- Windows Beta 1 按需安装 .NET 8 桌面运行库和 WebView2 Runtime，附带 WebView2 SDK 1.0.3650.58，相关许可和声明见安装目录 Notices。安装程序使用 [NSIS](https://nsis.sourceforge.io/License)。
- 首次启动从 npm 获取 pandoc-wasm 1.2.0 和 @planktimerr/tikzjax 1.0.7，校验后在本地准备编译组件。Pandoc、TikZJax 和字体的许可副本位于随包源码的 licenses 目录。
- 编辑器、Reveal.js、MathJax、Vizzy、Ink、语法高亮与 WASI 等组件的许可随源码保留。

---

# 术曰 0.3.0 的第三方组件

适用于 Mac 构建 58 和 Windows x64 Beta 1。以下许可分别适用于对应组件。安装目录中的 Studio 资源保留相关作者、版权及许可文件。

## 离线编译和演示

- [Pandoc 3.14 源码](https://github.com/jgm/pandoc/tree/3.14)（[源码包](https://hackage.haskell.org/package/pandoc-3.14/pandoc-3.14.tar.gz)，GPL-2.0-or-later）和 [pandoc-wasm 1.2.0 构建及封装源码](https://github.com/pandoc/pandoc-wasm/tree/57d2ccb781ab3d691a98225d2f327ab13d9df0a3)（封装采用 MIT）。引擎以 gzip 压缩存放，加载时解压。封装中的 WASI 导入路径改为本地相对路径。引擎版本为 3.14，随附许可文件中的版本占位符 X.Y.Z 对应此版本。
- [browser_wasi_shim 0.4.2](https://github.com/bjorn3/browser_wasi_shim/tree/4a55f2a519d0ddfa7e4609c42e0c9769c37c9ae8) 采用 MIT 或 Apache-2.0。
- [@planktimerr/tikzjax 1.0.7 源码](https://github.com/maker-jr/tikzjax/tree/9d827cedb206e9bf29039caeda7b844c149e865b) 声明 GPL-3.0-or-later。随附原始源码归档、适配后的运行脚本和许可文件。适配版本直接开放 load 与 texify 入口，通过宿主读取本地文件，移除缺少 TeX 文件时的网络回退。TeX 资源保留各自许可，BaKoMa 字体声明见 FONT-LICENSE。
- 上述组件的随附文件位于 `Studio/editor/compiler/vendor`。Small Reveal、Reveal.js、Bootstrap Icons、JSZip、Marked、Turndown、Vizzy、Ink 和 TikZ 扩展的许可见 `Studio/editor/small-reveal` 和 `Studio/_extensions`。主题字体各自附有字体授权。
- MathJax 使用 Apache-2.0，许可见 `Studio/vendor/mathjax`。编辑器语法高亮的 Quarto、VS Code、TextMate、Oniguruma 和语法文件声明见 `Studio/editor/highlight/licenses`。

## 桌面运行环境

- Mac 随附 [Deno 2.9.8](https://github.com/denoland/deno/tree/v2.9.8)，见 [MIT 许可](licenses/Deno.txt)。
- Windows 随附 [.NET 8](https://github.com/dotnet/runtime)（[许可](licenses/dotnet.txt) 和 [第三方声明](licenses/dotnet-third-party.txt)）、[Node.js 24.24.0](https://nodejs.org/dist/v24.24.0/)（含 runtime/LICENSE）和 [Microsoft.Web.WebView2 1.0.3650.58](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.3650.58)（[SDK 许可](licenses/WebView2.txt)）。浏览器运行库使用微软提供的 [WebView2 Evergreen](https://developer.microsoft.com/microsoft-edge/webview2/) 安装程序。Windows 安装包使用 [Inno Setup](https://jrsoftware.org/isinfo.php) 制作。
