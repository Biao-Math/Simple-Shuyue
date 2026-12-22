**[下载 Mac 安装镜像 · 55.7 MiB](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.0-rc.58/Simple-Shuyue-0.3.0-Apple-Silicon.dmg)**　[可选的 AI 创作技能包](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.0-rc.58/shuyue-qmd-Mac-0.3.0.zip)　[SHA256SUMS](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.0-rc.58/SHA256SUMS)

适用于 macOS 15 或更高版本的 Apple 芯片 Mac。此预发布版使用本地临时签名，未经 Apple 公证，macOS 可能阻止首次打开。建议保留原应用和课件备份。

### 安装与校验

打开 DMG，把 Simple Shuyue 拖到“应用程序”。首次启动可以离线使用。需要 AI 辅助创作时，解压配套 ZIP 并导入 `shuyue-qmd` 文件夹。

在下载目录运行 `shasum -a 256 Simple-Shuyue-0.3.0-Apple-Silicon.dmg`，与清单首行比对。若下载了上述三个文件，可在同一目录运行 `shasum -a 256 -c SHA256SUMS`，两项都应显示 OK。

### 演示时局部放大

按住 Option 点击公式、定理或图片，或拖动框选区域。放大后仍能书写批注，松开 Option 可操作交互图形。分步演示期间保留缩放，按 Esc 或翻页恢复整页。

本版沿用术曰 0.3.0 的 QMD 格式、资源路径、页面 ID 和笔迹约定。局部放大不改写课件或笔迹。已有 HTML 可继续播放，要使用放大功能，请从原 QMD 重新编译。

### 已验证范围

已通过三份 Quarto 样课构建、46 项自动化测试、编辑器回归、Mac 文件保存与重开、原生窗口和只读镜像检查。配套技能包的示例已用镜像内应用编译验证。

这是下载中心首次发布 Mac 版，暂无上一版下载。如需回退，请使用自行保留的旧版。[第三方组件与许可](https://github.com/Biao-Math/Simple-Shuyue/blob/mac-v0.3.0-rc.58/THIRD_PARTY_NOTICES.md)
