# Lawrence7y

Windows 原生轻量工具、AI Agent 工程与音视频自动化方向的开发者。
偏好小而快的原生程序，以及能把重复劳动真正省掉的自动化管线。
邮箱：16630785277@163.com

## 主力项目

### [LSC · Live Stream Clipper](https://github.com/Lawrence7y/LSC)

多直播间同时录制与切片：多视角同步预览、一键标记对齐、批量导出。

`Electron + React + TypeScript` · `Python` · `FFmpeg` · Windows 桌面端

[![LSC 动态预览，点击下载《一个回合，四路视角》](https://raw.githubusercontent.com/Lawrence7y/LSC/main/docs/images/lsc-four-views.webp)](https://github.com/Lawrence7y/LSC/releases/download/v1.5.3/LSC-Four-Views-1080p60.mp4)

[**下载演示片《一个回合，四路视角》**](https://github.com/Lawrence7y/LSC/releases/download/v1.5.3/LSC-Four-Views-1080p60.mp4) · 45 秒 · 1080p 60 帧 · 160 MiB

[GitHub Releases](https://github.com/Lawrence7y/LSC/releases) · [源码](https://github.com/Lawrence7y/LSC) · [工作台截图](assets/lsc.png) · [演示说明与素材来源](https://github.com/Lawrence7y/LSC#一个回合四路视角)

### [BrickKit](https://github.com/Lawrence7y/brickkit)

把乐高实物模型的多角度照片，整理成可交互的 3D 拼装演示、爆炸图与乐高风格拼装图纸。

`TypeScript / Node` · 单文件 Web 查看器 · 39 工具 MCP Server

<img src="assets/brickkit.png" width="820" alt="BrickKit：完整模型、分层爆炸图与屋顶安装图纸">

[在线演示](https://lawrence7y.github.io/brickkit/) · [拼装图纸](https://lawrence7y.github.io/brickkit/#view=book) · [示例：60239 警车](https://lawrence7y.github.io/brickkit/60239.html)

### [BtBatteryBar](https://github.com/Lawrence7y/bt-battery-bar)

在 Windows 任务栏直接查看蓝牙 / 2.4G 设备的剩余电量，单文件约 0.5 MB（533 KB），无运行时依赖。

`Rust` · `Win32` · `WinRT GATT`

<img src="assets/btbatterybar.png" width="660" alt="BtBatteryBar：任务栏内的设备电量条（EDIFIER W820NB 5% / Xbox 手柄）">

[Microsoft Store](https://apps.microsoft.com/detail/9P6547H7G37P) · [源码](https://github.com/Lawrence7y/bt-battery-bar)

## 其他可用工具

| 项目 | 说明 |
|---|---|
| [bilibili-downloader](https://github.com/Lawrence7y/bilibili-downloader) | Rust 并发下载引擎 + Vue3 Web UI 的视频嗅探下载器：HLS / DASH 并发拉流、通用网页媒体嗅探 |
| [quota-bar](https://github.com/Lawrence7y/quota-bar) | 任务栏显示 AI 编程套餐的三窗口用量与余额（Rust / 原生 Win32） |
| [Execution-Memory-Engine-Skills](https://github.com/Lawrence7y/Execution-Memory-Engine-Skills) | 面向 Agent 的执行记忆架构技能包：架构、实现、测试与验证 |

## 归档：Agent 生态探索记录

- **[dsh-harness-pilot](https://github.com/Lawrence7y/dsh-harness-pilot)** — 早期为 DeepSeek Harness 补齐外部 Agent Harness 编排能力；DSH 0.2.2+ 原生支持 Claude Code / Codex / ACP 子代理后，完成阶段性验证并归档。
- **[dsh-harness-leader-preset](https://github.com/Lawrence7y/dsh-harness-leader-preset)** — 上述项目的配套编排预设。
- **[jianying](https://github.com/Lawrence7y/jianying)** · **[buddy-Qoder-Switch](https://github.com/Lawrence7y/buddy-Qoder-Switch)** — 早期剪辑工作台与账号切换工具原型。
