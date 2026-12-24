# Simple Shuyue for Windows 0.4.0 Beta 1（x64，预发布）

[下载 Windows 轻量安装包](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.0-beta.1/Simple-Shuyue-0.4.0-Windows-x64-Light-Setup.exe) · [完整对应源码与构建脚本](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.0-beta.1/Shuyue-Windows-0.4.0-beta.1-source.zip) · [SHA-256](https://github.com/Biao-Math/Simple-Shuyue/releases/download/windows-v0.4.0-beta.1/SHA256SUMS)

适用于 **Windows 10 / 11 x64**。此安装包尚未签名，Windows 可能显示安全提示。请核对下载来源和校验值。

## 本次更新

- 右上角依次是保存、预览和课件助手，三个按钮等宽。文件名显示在窗口标题栏，可从「文件」菜单打开或导出课件。左上角改用灰底镂空标志。
- 课件助手标题栏与编辑工具栏等高。拖动分隔线可调整右栏宽度，双击可复位。在「编辑 → 偏好设置 → 通用」切换默认、松墨、灰雾、朱砂和银河，编辑器和助手会同步预览。按 Esc 恢复，保存后记住选择。课件配色保持原样。
- 「编辑 → 离线资源映射」支持将网址映射到专用静态资源目录。映射仅在当前电脑生效，换机前请检查所需资源。

助手可连接已启动的本机模型服务或 ACP WebSocket 服务。请先核对服务的工具权限和数据去向，消息与文稿摘录可能发送给远程模型。应用修改前请检查差异。无需连接助手即可编辑和放映。

## 安装与校验

先备份课件并退出术曰。下载 EXE 和校验清单，在下载目录用 PowerShell 执行 `Get-FileHash .\Simple-Shuyue-0.4.0-Windows-x64-Light-Setup.exe -Algorithm SHA256`，与 `SHA256SUMS` 中的同名文件比对。运行安装程序，按需联网补齐 .NET 8 桌面运行库 x64、WebView2 和 Deno。首次启动按需获取约 23 MB 的 Pandoc 和 TikZJax 组件，之后可离线编辑、编译和演示。

已在 Windows Server 2022 验证本安装包的版本信息、安装、QMD 关联、WebView2 首次启动、离线重启、助手配色、保存重开、演示、导出、卸载及用户文件保留。Windows 10 和 11 的实机安装、升级与卸载仍待人工验收。

沿用 0.3.2 的 QMD、相对资源路径、页面 ID 和笔迹格式。已有 HTML 可继续放映，修改后请重新导出。可在「设置」中导出本版 AI 技能和示例，复制安装的用户可用完整目录更新。安装应用无需下载源码。GitHub 自动生成的 Source code 压缩包只含下载中心资料。

如需回退，备份课件后安装[上一版 Windows 0.3.2 Beta 1](https://github.com/Biao-Math/Simple-Shuyue/releases/tag/windows-v0.3.2-beta.1)。
