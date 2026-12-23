# 术曰 0.3.1 的第三方组件

适用于 Mac 构建 63、82 与 Windows x64 Beta 1。两端发行包均附对应桌面源码和构建脚本。原创程序、文档和技能按 GPL-3.0-or-later 提供，第三方组件保留各自的许可与版权声明。完整清单见随包源码根目录的 THIRD_PARTY_NOTICES.md。

- 两端共用 [Deno 2.9.9](https://github.com/denoland/deno/tree/v2.9.9)（MIT）。Windows 自带 Deno，Mac 首次启动获取 Deno。
- Windows 附带 .NET 8 桌面运行库及 WebView2 SDK 1.0.3650.58，相关许可和声明见安装目录 Notices。安装程序使用 [NSIS](https://nsis.sourceforge.io/License)。需另有 Microsoft Edge WebView2 Runtime。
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
