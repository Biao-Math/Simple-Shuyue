# Simple Shuyue for Mac 0.3.2（构建 85，预发布）

[下载安装包](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.2-rc.85/Simple-Shuyue-0.3.2-build85-Apple-Silicon.dmg) · [对应源码与构建脚本](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.2-rc.85/Shuyue-Mac-0.3.2-build85-source.zip) · [AI 技能和示例](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.2-rc.85/shuyue-qmd-Mac-0.3.2-build85.zip) · [SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.2-rc.85/SHA256SUMS)

适用于 Apple 芯片 Mac，需 macOS 15 或更高版本。镜像约 6.23 MiB，采用临时签名，未经 Developer ID 签名和 Apple 公证。macOS 可能阻止打开，请勿关闭系统安全保护。

打开 DMG，将应用拖入“应用程序”，推出镜像后启动。首次启动按需下载并校验 Deno、Pandoc 和 TikZJax。全新安装约需下载 64 MB，建议预留 500 MB。已有完整组件可以复用。

放映时点左下角的 1、2、3 切换透明板。每页只显示一张，切回该页会恢复上次选择，重新打开时默认显示第一张。导出笔迹包含全部三张板。旧 HTML 仍可放映，需重新编译才能换板。

已在 Apple 芯片 Mac 验证 Quarto 构建、编辑器、窗口、镜像、组件修复和离线演示。尚未在第二台 Mac 验收。

在下载目录执行 `shasum -a 256 Simple-Shuyue-0.3.2-build85-Apple-Silicon.dmg`，对照 SHA256SUMS 中的同名文件。只需下载安装包。完整源码另附，GitHub 自动生成的 Source code 归档仅含下载中心资料。

安装前请备份应用和课件。组件准备完成后可以离线编辑、编译和放映。首次使用可打开《直线的斜率》，到第二页拖动滑块。内置 AI 技能可以导出。沿用 0.3.1 的 QMD、资源路径、页面 ID 和笔迹格式，已有 HTML 可继续放映。修改课件后请重新导出。

如需回退，请先备份应用和课件，再安装[上一版](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.3.1-rc.83)。
