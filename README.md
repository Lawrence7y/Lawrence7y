# Lawrence7y

**正在求职 · 北京**　AI 产品经理 / 产品助理、AI 应用评测

2026 届信息与计算科学本科毕业生。我喜欢把自己遇到的麻烦做成工具，尤其关注自动化出错时，用户怎么发现问题、怎么改。下面是我独立开发的三款作品，其中两款已上架 Microsoft Store。

欢迎联系我聊岗位或项目：[16630785277@163.com](mailto:16630785277@163.com)

## 作品一览

| 项目 | 解决的问题 | 体验 |
| --- | --- | --- |
| [LSC](https://github.com/Lawrence7y/LSC) | 剪辑同一回合时，怎样让四路直播画面对齐？ | [动态预览](https://github.com/Lawrence7y/LSC#一个回合四路视角) · [微软商店](https://apps.microsoft.com/detail/9NQWM5KPRWF1) |
| [BrickKit](https://github.com/Lawrence7y/brickkit) | 照片还原的积木模型看起来很像，零件真的连得上吗？ | [旋转模型](https://lawrence7y.github.io/brickkit/) · [翻看图纸](https://lawrence7y.github.io/brickkit/#view=book) |
| [BtBatteryBar](https://github.com/Lawrence7y/bt-battery-bar) | 耳机、键盘和鼠标还剩多少电？ | [微软商店](https://apps.microsoft.com/detail/9P6547H7G37P) |

## LSC · 多视角直播切片

比赛直播经常相差几秒。LSC 用音频计算时间差，只在主视角识别《无畏契约》的回合边界，再同步到其他视角。剪辑师可以逐条确认、微调，最后批量导出视频或剪映草稿。

[![LSC 多房间工作台](assets/lsc.png)](https://github.com/Lawrence7y/LSC#一个回合四路视角)

[查看源码与演示](https://github.com/Lawrence7y/LSC)　`Electron` `React` `Python` `FFmpeg`

## BrickKit · 积木重建与评测

我把“还原得像不像”拆成了几个能分别验证的问题：零件选对了吗？位置对吗？连接关系对吗？工具会检查碰撞与悬空，也可以在浏览器里逐层查看模型和拼装步骤。

[![BrickKit 模型、爆炸图与拼装步骤](assets/brickkit.png)](https://lawrence7y.github.io/brickkit/)

[查看评测方法](https://github.com/Lawrence7y/brickkit#如何判断还原效果)　`Node.js` `MCP` `LDraw`

## BtBatteryBar · 任务栏外设电量

把常用设备的电量放在 Windows 任务栏里。空间紧张时可以只显示电池图标，悬停查看设备名称。程序在本地运行，单文件约 533 KB。

[![任务栏中的耳机和手柄电量](assets/btbatterybar.png)](https://github.com/Lawrence7y/bt-battery-bar)

[查看设备兼容性](https://github.com/Lawrence7y/bt-battery-bar#设备兼容性)　`Rust` `Win32` `WinRT`

<details>
<summary>其他工具与早期项目</summary>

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

</details>
