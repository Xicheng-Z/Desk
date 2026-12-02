# Desk

**Windows x64 浏览器工作台** · 作者：**zxc** · **v0.2.0-beta**

Desk 把多个网页窗口集中到一个总览里。每个实例独立保存登录状态和站点数据，可关闭后再打开，也支持网页预览和本地用户脚本。

[下载测试版](https://github.com/zhangxichengcz/Desk/releases) · [反馈问题或建议](https://github.com/zhangxichengcz/Desk/issues)

## 下载与运行

1. 打开 [Releases](https://github.com/zhangxichengcz/Desk/releases)，在 `v0.2.0-beta` 的 **Assets（附件）** 中下载 `Desk-Windows-x64-v0.2.0-beta.zip`。不要下载 GitHub 自动生成的 `Source code (zip)`。
2. 完整解压，再双击 `Desk.exe`。请保留同目录下的 DLL 和配置文件，不要在 ZIP 里直接运行。
3. 在工作台顶部输入网址，点击「新建窗口」。点击运行中的卡片可定位窗口，点击已关闭的卡片可重新打开原实例。

**运行环境：** Windows 10/11 x64、[.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) 或兼容的更新版本，以及 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。本测试包不附运行时安装器，也不会自动安装缺失依赖。

本版未做 Windows 代码签名，首次运行可能显示「未知发布者」或 SmartScreen 提示。`zxc` 是作者名，不是 Windows 验证的签名发布者。请从本仓库的 Releases 下载，并可对照下方校验值确认文件是否一致；无需关闭系统安全保护。

## v0.2.0-beta 更新

- **共享引擎，资料独立。** 新建实例共享 WebView2 浏览器引擎，但各用独立的浏览器配置，不共享 Cookie 或站点存储。已有实例继续使用原资料目录，不自动迁移。
- **最小化仍有预览。** 浏览器窗口最小化后，总览仍可刷新截图。关闭窗口后保留本次运行的最后一张成功截图；退出 Desk 或关闭实时截图会清空预览缓存。预览图不写盘、不上传。
- **关闭不删除。** 可以在总览里重命名、关闭和重开实例。删除卡片只移除记录，不自动清除磁盘上的浏览器资料。能否免登录取决于网站会话是否仍有效。

**性能实测：** 在同一台 Windows 电脑上，四个窗口播放同一段本地 1080p 测试视频，WebView2 私有内存中位数从约 **946 MiB** 降到 **393 MiB**，约少 **58%**（不含 Desk 主界面）。另完成 50 次窗口开关测试和 1 小时四窗口播放测试。这些是本机测试结果，实际用量随网站和环境变化。共享引擎异常时，多个新窗口可能同时受影响。

## 本地脚本

Desk 保留本地脚本配置和默认模板功能。随包提供的 3.3 版模板只匹配其预设站点，不代表所有网站兼容。可在设置中更换默认脚本；仅启用你信任且目标网站允许的脚本。网站要求人工验证时请自行处理。Desk 只提供部分用户脚本接口，不是 ScriptCat 或 Tampermonkey 的完整替代品。

## 升级与回退

先退出旧版，再从新解压的目录启动。建议保留旧包，并在换版前备份现有工作台资料。不要同时运行新旧版本；旧版不能直接读取新版新建实例的共享引擎资料，不要用旧版编辑这些实例记录。

## 参与贡献

欢迎在 [Issues](https://github.com/zhangxichengcz/Desk/issues) 提交问题、功能建议或兼容性测试结果。请附 Desk 版本、Windows 版本和复现步骤，不要附账号、Cookie 或验证码。也欢迎通过 Fork 和 Pull Request 改进仓库中的文档。公开测试包不等同于开源源码；Microsoft WebView2 的许可与说明请见包内 `LICENSE.txt` 和 `NOTICE.txt`。

## SHA-256 校验

`Desk-Windows-x64-v0.2.0-beta.zip`：

```text
342a55f1638e5a555782cb60f6596972c4058ad16c31da6617ddf51101ae57df
```

包内 `SHA256SUMS.txt` 提供解压后各文件的校验值，`QA-NOTES.md` 记录测试范围。
