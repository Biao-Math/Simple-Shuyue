# Simple Shuyue for Mac 0.4.0（构建 112，预发布）

[下载 Mac 安装镜像](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.0-rc.112/Simple-Shuyue-0.4.0-build112-Apple-Silicon.dmg) · [完整对应源码与构建脚本](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.0-rc.112/Shuyue-Mac-0.4.0-build112-source.zip) · [AI 技能与示例](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.0-rc.112/shuyue-qmd-Mac-0.4.0-build112.zip) · [SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/mac-v0.4.0-rc.112/SHA256SUMS)

适用于 **Apple 芯片 Mac，macOS 15 或更高版本**。本次为候选构建 112，采用本地临时签名，未经 Developer ID 签名和 Apple 公证。macOS 可能阻止打开，请勿关闭系统安全保护。

## 本次更新

- 在「视图 → 课件助手」打开右栏。可以结合当前草稿讨论公式、文字和图形，定位改动并撤销。点击发送键旁的麦克风可在本机转写，核对后再发送。
- 在「设置 → 偏好设置 → 通用」试用默认、松墨、灰雾、朱砂和银河。点色卡或切换深浅外观时，助手和编辑器一起预览。按 Esc 恢复，保存后记住选择。切换界面主题不会修改课件配色。
- 可将交互组件用到的网址映射到本机静态资源目录。映射仅在当前电脑生效，换机前请检查所需资源。

助手需要另行配置可信的 ACP 程序。消息、文稿摘录和附件可能发送给远程模型。无需连接助手即可编辑和放映。

## 安装与校验

先备份现有应用和课件。下载 DMG 和校验清单，在下载目录运行 `shasum -a 256 Simple-Shuyue-0.4.0-build112-Apple-Silicon.dmg`，与 `SHA256SUMS` 中的同名文件比对。打开 DMG，将应用拖入「应用程序」，推出镜像后启动。首次安装按需获取并校验 Deno、Pandoc 和 TikZJax，约 64 MB。建议预留 500 MB。组件就绪后可离线编辑、编译和演示。

已验证原生窗口、助手主题与对话、镜像签名、运行组件恢复，以及旧版样课的保存重开、离线放映、分步、滑块和笔迹。对话测试使用本机模拟模型。另一台 Mac 的下载和首次启动仍待验证。

沿用 0.3.2 的 QMD、相对资源路径、页面 ID 和笔迹格式。已有 HTML 可继续放映，修改后请重新导出。内置技能与上方独立技能包一致，复制安装的用户可用本版完整目录更新。安装应用无需下载源码。GitHub 自动生成的 Source code 压缩包只含下载中心资料。

如需回退，备份课件后安装[上一版 Mac 0.3.2 构建 85](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/mac-v0.3.2-rc.85)。
