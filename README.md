<div align="center">

# 祁烨 · Lawrence7y

**正在求职 · 北京** ｜ **AI 产品经理 / AI 评测与效果优化 / AI 应用落地**

[![求职状态](https://img.shields.io/badge/求职中-北京-2563EB?style=flat-square)](mailto:16630785277@163.com)
[![方向](https://img.shields.io/badge/方向-AI%20产品%20%2F%20评测%20%2F%20应用落地-0F766E?style=flat-square)](#核心作品一览)
[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-2%20款已上架%20·%205.0★-0078D4?style=flat-square&logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9P6547H7G37P)
[![Store 曝光](https://img.shields.io/badge/商店累计曝光-25K%2B-6366F1?style=flat-square)](#核心作品一览)
[![全渠道分发](https://img.shields.io/badge/全渠道分发-1%2C000%2B-16A34A?style=flat-square)](#核心作品一览)
[![Email](https://img.shields.io/badge/联系邮箱-16630785277%40163.com-EA4335?style=flat-square&logo=maildotru&logoColor=white)](mailto:16630785277@163.com)

</div>

> 2026 届信息与计算科学本科毕业生。我喜欢把自己遇到的高频麻烦做成可验证的完整产品，**尤其关注 AI 与自动化出错时，用户怎么发现问题、怎么低成本纠错、以及如何用确定性门禁收敛幻觉**。目前已独立完成 3 款产品从 0 到 1 上线，其中两款上架 Microsoft Store，累计获得 **25K+ 商店曝光、830+ 商店安装（全渠道 1,000+ 分发）**。

---

## 核心作品一览

| 项目 | 解决的核心问题 | 关键验证数据 / 亮点 | 立即体验 |
| :--- | :--- | :--- | :--- |
| **[BrickKit](https://github.com/Lawrence7y/brickkit)** | 照片还原的乐高模型“看起来像”，零件真的连得上吗？ | 39 个 MCP 原子工具 · 4,714 种零件校验 · 实拍飞行器 V5（106 件 / 7 处联动 · 六视角比对 **0.8914**） | [飞行器 3D](https://lawrence7y.github.io/brickkit/) · [86 步图纸](https://lawrence7y.github.io/brickkit/#view=book) · [四翼机甲 C3](https://lawrence7y.github.io/brickkit/mecha.html) |
| **[LSC](https://github.com/Lawrence7y/LSC)** | 剪辑多视角直播同一回合时，如何低成本对齐并批量切片？ | Store **21.5K 曝光 / 153 安装** · 近 30 天安装成功率 **100%** · 峰值周转化 **6.89%** | [微软商店](https://apps.microsoft.com/detail/9NQWM5KPRWF1) · [动态预览](https://github.com/Lawrence7y/LSC#一个回合四路视角) · [产品取舍](https://github.com/Lawrence7y/LSC#为什么这样设计产品取舍与分发验证) |
| **[BtBatteryBar](https://github.com/Lawrence7y/bt-battery-bar)** | 无线耳机、键鼠和手柄还剩多少电，能否无感常驻查看？ | Store **3.69K 曝光 / 678 安装** · **18.84%** 自然转化率 · **100%** 安装成功率 · 单文件 533 KB | [微软商店](https://apps.microsoft.com/detail/9P6547H7G37P) · [设备兼容](https://github.com/Lawrence7y/bt-battery-bar#设备兼容性) · [设计取舍](https://github.com/Lawrence7y/bt-battery-bar#设计取舍与商店表现) |

---

## 1. BrickKit · 乐高照片重建与 AI 评测门禁

![MCP](https://img.shields.io/badge/MCP-39%20Tools-7C3AED?style=flat-square)
![LDraw](https://img.shields.io/badge/LDraw-4%2C714%20Parts-D97706?style=flat-square)
![CI](https://github.com/Lawrence7y/brickkit/actions/workflows/ci.yml/badge.svg)

多模态模型看照片还原积木时，轮廓常看起来很像，但内部零件悬空、穿模、拼不起来。我把“还原得像不像”拆成**零件识别、位置与连接关系**三个可独立验证的维度，用确定性物理校验门禁 + 0.3 存疑零件审核向导收敛模型幻觉，并支持在浏览器里零配置查看 3D 爆炸图与乐高风格拼装图纸。

- **核心产品取舍**：评估消费级 3D/LiDAR 扫描后主动改用高清 RGB 视觉输入；承认端到端连接还原存在遮挡上界，通过**确定性碰撞/悬空门禁 + 人机协同真值锁**落地可用闭环。

[![BrickKit 红黄双翼飞行器 V5：实拍照片 → 3D 重建 → 爆炸拆解 → 拼装图纸](assets/brickkit.png)](https://lawrence7y.github.io/brickkit/)

🔗 [在线体验 · 红黄双翼飞行器 V5](https://lawrence7y.github.io/brickkit/) · [四翼机甲 C3](https://lawrence7y.github.io/brickkit/mecha.html) · [86 步拼装图纸](https://lawrence7y.github.io/brickkit/#view=book) · [查看评测方法](https://github.com/Lawrence7y/brickkit#如何判断还原效果)　`Node.js` `Three.js` `MCP` `LDraw` `Eval`

---

## 2. LSC · 多视角直播录制与自动切片工作台

![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-5.0★%20·%20153%20Installs-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Conversion](https://img.shields.io/badge/30天转化率-2.50%25%20(峰值%206.89%25)-16A34A?style=flat-square)
![CI](https://github.com/Lawrence7y/LSC/actions/workflows/ci.yml/badge.svg)

不同直播间通常有数秒延迟，剪辑师手动对齐多视角高光非常耗时。LSC 支持 12 路录制与 4 路低延迟预览，通过音频 FFT 互相关自动对齐多路时间轴，只在主视角用轻量 OCR 识别《无畏契约》回合边界并映射至其他视角，默认进入人工待确认队列，微调后一键批量导出视频或剪映草稿。

- **核心产品取舍**：放弃高延迟高成本的多模态大模型逐帧分析方案，采用 **音频对齐 + 轻量 OCR 锚点 + 人工确认** 混合链路；复盘早期在线安装失败痛点后，v1.5.3 改版为 Inno Setup 6 全离线包并恢复微软商店分发，近 30 天安装成功率达 **100%**。

[![LSC 多房间工作台](assets/lsc.png)](https://github.com/Lawrence7y/LSC#一个回合四路视角)

🔗 [Microsoft Store 安装](https://apps.microsoft.com/detail/9NQWM5KPRWF1) · [动态演示与产品复盘](https://github.com/Lawrence7y/LSC#一个回合四路视角) · [GitHub 仓库](https://github.com/Lawrence7y/LSC)　`Electron` `React` `TypeScript` `Python` `FFmpeg` `OCR`

---

## 3. BtBatteryBar · 任务栏外设电量轻量工具

![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-5.0★%20·%20678%20Installs-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Organic Conversion](https://img.shields.io/badge/自然转化率-18.84%25-16A34A?style=flat-square)
![Binary](https://img.shields.io/badge/单文件体积-533%20KB-0EA5E9?style=flat-square)
![CI](https://github.com/Lawrence7y/bt-battery-bar/actions/workflows/ci.yml/badge.svg)

把蓝牙与 2.4G 耳机、键鼠、手柄电量直接嵌入 Windows 任务栏内部（非悬浮遮挡窗）。空间紧张时可切换仅显示 40% 宽度的迷你电池图标并悬停看设备名，遵循“颜色只标异常”的克制设计。纯本地运行，单文件约 533 KB、私有内存约 5 MB，零运行库依赖。

- **商店自然验证**：上架微软商店零买量获得 **3.69K 曝光、678 次安装（自然转化率 18.84%、装后首启率 76.8%）**，叠加 GitHub Release 累计 **870+ 次分发**，覆盖中/美/德/俄/日等多国用户。

[![任务栏中的耳机和手柄电量](assets/btbatterybar.png)](https://github.com/Lawrence7y/bt-battery-bar)

🔗 [Microsoft Store 安装](https://apps.microsoft.com/detail/9P6547H7G37P) · [设备兼容性](https://github.com/Lawrence7y/bt-battery-bar#设备兼容性) · [GitHub 仓库](https://github.com/Lawrence7y/bt-battery-bar)　`Rust` `Win32` `WinRT GATT` `HID`

---

<details>
<summary><b>更多 AI Agent 生态工具与早期探索项目（点击展开）</b></summary>

### AI Agent 工具链与实用工具

| 项目 | 定位与说明 | 技术栈 |
| :--- | :--- | :--- |
| **[quota-bar](https://github.com/Lawrence7y/quota-bar)** | 任务栏多供应商 AI 编程套餐额度监控条（5h/周/月三窗口 + 余额，支持 10+ 家模型商与 OAuth 多账号） | `Rust` `Win32` |
| **[Execution-Memory-Engine-Skills](https://github.com/Lawrence7y/Execution-Memory-Engine-Skills)** | 模型无关的 Agent 执行记忆架构技能包：架构设计、实现、测试与验证规范 | `Agent Skills` |
| **[bilibili-downloader](https://github.com/Lawrence7y/bilibili-downloader)** | 高性能并发视频嗅探下载器：HLS / DASH 并发拉流、通用网页媒体嗅探 | `Rust` `Vue 3` `Python` |

### 阶段性验证归档

- **[dsh-harness-pilot](https://github.com/Lawrence7y/dsh-harness-pilot)** & **[dsh-harness-leader-preset](https://github.com/Lawrence7y/dsh-harness-leader-preset)** — 早期为 DeepSeek Harness 补齐外部 Coding Agent（Claude Code / Codex / OpenCode 等）统一派发与子代理验收能力；DSH 0.2.2+ 原生支持后完成阶段性验证并归档。
- **[jianying](https://github.com/Lawrence7y/jianying)** · **[buddy-Qoder-Switch](https://github.com/Lawrence7y/buddy-Qoder-Switch)** — 早期 AI 剪辑工作台与多账号切换工具原型。

</details>

---

<div align="center">

欢迎联系我交流 **AI 产品经理 / AI 评测 / AI 应用落地** 岗位与项目合作：[16630785277@163.com](mailto:16630785277@163.com)

</div>
