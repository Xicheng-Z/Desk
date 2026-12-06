# Desk

Windows x64 多窗口浏览器工作台 · 作者：zxc · **v0.3.0 正式版**

Desk 将多个网页窗口集中到一个总览里。各实例独立保存登录状态和站点数据，窗口关闭后可以重新打开。支持网页预览、快捷网址和本地用户脚本。

[下载 Windows 版](https://github.com/zhangxichengcz/Desk/releases) · [反馈与共创](https://github.com/zhangxichengcz/Desk/issues)

## 下载与运行

1. 打开 [Releases](https://github.com/zhangxichengcz/Desk/releases)，在 **v0.3.0 正式版 → Assets（附件）** 下载 `Desk-Windows-x64-v0.3.0-Stable.zip`，不要下载 GitHub 自动生成的 `Source code (zip)`。
2. 完整解压，双击**最外层的 Desk.exe**。请保留 `app` 文件夹和 DLL，不要在 ZIP 内直接运行。
3. 首次打开新版会弹出更新说明。勾选「下次有新版本再显示」再点击「打开 Desk」，本版以后不再提示。需要重看时，双击「查看更新说明.cmd」。

运行环境：Windows 10/11 x64、[.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) 或兼容的更新版本，以及 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。便携包不附运行时安装器，不自动安装依赖或更新程序。

## 这版改了什么

- **课内连播**：开局核对章节、排好清单；同一门课的章节之间不跳回学习记录。
- **进度补查**：整门播完回总课表；读不到百分比才核对这门课的所有学习记录。平台状态不能确认时暂停，不把播完当作已学。
- **选课范围**：全部（含翻页）、仅本页、手动选择一门或多门。
- **不挡网页**：将 Desk 提示栏与网页分开。内置课程脚本版本为 V3.5.16，也可为窗口选择本地脚本。
- **版本公告**：说明随包提供，按版本记住已读，无须联网获取。

## 升级与反馈

- 先停掉旧任务并关闭旧版，解压到新目录。保留旧包和原浏览器资料备份，以便需要时回退；不要混用两版文件。不保证所有历史版本的配置自动迁移。
- 仅在平台允许的范围内使用连播。验证码、测验与作业需要本人处理。
- 此包未做 Windows 代码签名。请从可信渠道下载，核对 Release 的 ZIP SHA-256；包内也有逐文件校验清单。不要为运行软件关闭 SmartScreen。
- 已验证 Windows 公告窗口、状态保存与 180 项脚本模拟用例。没有完成真实课程平台的登录后全流程测试，不承诺所有页面兼容。
- 欢迎在 Issues 提需求、报问题、参与共创。请附版本号、复现步骤和脱敏截图，不要附密码、Cookie 或验证码。
