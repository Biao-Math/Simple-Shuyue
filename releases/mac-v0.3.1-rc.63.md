[**下载 Mac 安装镜像**](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.63/Simple-Shuyue-0.3.1-build63-Apple-Silicon.dmg) · [AI 创作技能与示例](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.63/shuyue-qmd-Mac-0.3.1.zip) · [SHA-256 校验清单](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.3.1-rc.63/SHA256SUMS)

适用于 Apple 芯片 Mac，要求 macOS 15 或更高版本。此为 **0.3.1 构建 63 预发布版**，采用临时签名，尚未经过 Apple 公证。macOS 可能阻止首次启动。建议先备份旧版和课件，在课件副本上试用。

打开 DMG，将 Simple Shuyue 拖到「应用程序」后启动。首次打开时确认联网获取 Deno、Pandoc 和 TikZ 组件，约 64 MB。完成后可离线编辑、编译和试讲本地课件。在线视频仍需联网。

### 本版变化

编辑画布现在显示课件的静态背景。悬停时出现的编辑工具不占用课件空间，也不会进入放映。支持主题继承的本地 Vizzy 组件可以使用透明背景，跟随课件的文字色和链接色。

在「设置」里可手动检查更新或导出 AI 创作技能。已有 QMD 可继续使用，换机时请带上相对路径引用的图片、CSS 和互动组件。已有 HTML 可继续放映，如需应用新样式，请从 QMD 重新导出。两端共用 0.3.1 的编辑器和课件格式。

### 验证与源码

已检查镜像、签名、首次安装流程、离线重启、保存与恢复、主题、分步和两种导出。下载镜像和校验清单后，在下载目录运行 `shasum -a 256 Simple-Shuyue-0.3.1-build63-Apple-Silicon.dmg`，对照清单中同名文件的值。

镜像附有两端对应的桌面源码、构建脚本和许可。原创程序采用 GPL-3.0-or-later。技能包与 Windows 版共用。

[第三方说明](https://github.com/Biao-Math/Simple-Shuyue/blob/mac-v0.3.1-rc.63/THIRD_PARTY_NOTICES.md) · [上一版 Mac 0.3.0 构建 58](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.3.0-rc.58)
