---
name: "便当网格 AI 工作流脉冲动效"
name_en: "Bento AI Workflow Node Pulse"
rounded: "full"
colors:
  deep_obsidian_void: "#070A10"
  bento_glass_surface: "#0F1623"
  aurora_emerald_pulse: "#10B981"
  electric_cyan_conduit: "#22D3EE"
  crisp_telemetry_white: "#F1F5F9"
  cool_slate_ink: "#94A3B8"
  glass_hairline_rim: "#1E293B"
  deep_aurora_wash: "#0D2B2A"
typography:
  modular_bento_node_titles_pipeline_heading_autonomous_ai_pipeline: { family: "Space Grotesk", weights: [500, 600, 700] }
  node_technical_sub_descriptions_controls_popover_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  live_latency_badges_12ms_48ms_190ms_200_ok_frame_counter_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 深邃黑曜石（#070A10）舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端 4 张模块化圆角玻璃 Bento 节点卡占约 88% 宽 × 66% 高并由发光曲线贝塞尔导管串联；9:16 与 390x844 竖屏移动端整齐纵排四节点（约 90% 宽 × 78% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "Bento 玻璃节点卡采用 16px 精密圆角；延迟胶囊徽章与右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与色板芯片采用 8px 圆角。"
---

# 便当网格 AI 工作流脉冲动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃黑曜虚空** `#070A10` — 全出血 100dvh SaaS 开发者基建画布，叠合精密径向微点阵背景
- **便当玻璃面板** `#0F1623` — 模块化圆角光学玻璃 Bento 节点卡底色，配顶部高光内棱与景深层次
- **极光翡翠脉冲** `#10B981` — 主贝塞尔数据脉冲核心、激活态 Bento 节点外晕、状态 LED 与 200 OK 徽章
- **电光青色导管** `#22D3EE` — 辅助极光渐变晕彩、曲线贝塞尔导管能量拖尾与实时遥测迷你波形
- **锐利遥测亮白** `#F1F5F9` — 高对比 Space Grotesk Bento 节点标题、流水线主标与脉冲彗核亮心
- **冷静青灰墨色** `#94A3B8` — 节点技术副标（POST /events、top_k=8 · cosine、stream tokens、global POPs）与待机导管轨道
- **玻璃细线描边** `#1E293B` — 利落 1px 结构 Bento 卡片边框与精密接口圆环
- **深渊极光晕底** `#0D2B2A` — 在 Bento 工作流节点群后方缓慢呼吸的柔和暗青翡翠极光云层

## 字体排版
- **模块化 Bento 节点标题与流水线主标（AUTONOMOUS AI PIPELINE）** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **节点技术说明、控制弹层与胶囊标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时延迟徽章（12ms、48ms、190ms、200 OK）、帧数计与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 深邃黑曜石（#070A10）舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端 4 张模块化圆角玻璃 Bento 节点卡占约 88% 宽 × 66% 高并由发光曲线贝塞尔导管串联；9:16 与 390x844 竖屏移动端整齐纵排四节点（约 90% 宽 × 78% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 深邃黑曜石（#070A10）SaaS AI Bento 工作流图示：柔和翡翠青极光、微点阵背景、4 张圆角玻璃 Bento 卡片配矢量图标、遥测微图、延迟徽章与发光三次贝塞尔彗星脉冲导管。零外部图片或商标。

## 形状与圆角
- 圆角规范：Bento 玻璃节点卡采用 16px 精密圆角；延迟胶囊徽章与右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与色板芯片采用 8px 圆角。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.2 秒无缝循环（432 帧，支持 0.5x–2.0x 变速），经由 renderBentoWorkflowFrame(ctx, w, h, t, config) 纯函数计算并对外暴露 window.__vfSeek(t)，保证首尾逐像素零接缝重合。
- 关键第 0 帧即刻点亮全链路（0.00s–1.20s）：四张 Bento 玻璃节点（Webhook Trigger、Vector Retrieve、Agent Synthesize、Edge Publish）、发光翡翠/青色贝塞尔导管及全部实时延迟徽章在 t = 0.00s 即清晰亮起。
- 顺序贝塞尔导管数据包级联脉冲（0.00s–5.80s）：亮白翡翠彗星数据包依次穿过三条贝塞尔导管，逐一点亮每张目标卡片的菲涅尔玻璃边框、遥测微图与实时延迟徽章（12ms → 48ms → 190ms → 200 OK）。
- 环境极光呼吸与全链路完成微光（5.80s–7.20s）：柔和翡翠青极光云层轻柔呼吸，端到端确认微光拂过四节点后无缝回环；遵循 prefers-reduced-motion: reduce 时确定性定格于 t = 2.60s。

## 品牌语气
外科手术级下一代开发者基建美学——深邃黑曜精确秩序、翡翠至电光青极光光学点缀、利落模块化 Bento 玻璃几何、等宽延迟数字严谨感与节奏清晰的触控反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bento-ai-workflow-node-pulse · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
