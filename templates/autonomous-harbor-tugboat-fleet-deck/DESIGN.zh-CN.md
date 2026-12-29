---
name: "自动驾驶电动港作拖轮演示文稿"
name_en: "Autonomous Harbor Tugboat Fleet Deck"
rounded: "full"
colors:
  baltic_hull_slate: "#0B141D"
  bridge_deck_panel: "#12202E"
  bulkhead_gridline: "#24384C"
  signal_orange: "#FF5A1F"
  sonar_cyan: "#22D3EE"
  frost_chalk: "#F1F5F9"
  sea_mist: "#94A3B8"
  safety_emerald: "#10B981"
typography:
  display_headings_oversized_slide_kpis: { family: "Barlow Condensed", weights: [600, 700] }
  body_copy_slide_takeaways_speaker_notes: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  telemetry_readouts_coordinates_financial_tables: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端（1440×900）居中呈现严格 16:9 演示舞台（aspect-video，最大宽度 1320px，内部留白 40px–56px，网格间距 24px）；移动端（<768px）切换为纵向卡片排布，内边距 16px–20px 且零横向溢出。"
radius: "利落工业倒角：数据面板与标注标签 2px，按钮与滑块 4px，仅状态指示 LED 与雷达同心圆采用 9999px。"
---

# 自动驾驶电动港作拖轮演示文稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **波罗的海船体深岩灰** `#0B141D` — 16:9 主幻灯片画布背景与深色视口底衬
- **驾驶台甲板青灰** `#12202E` — 浮起遥测卡片、交互式仿真画框与 ROI 测算器面板
- **舱壁工程网格线** `#24384C` — 1px 建筑蓝图细线、航海方位刻度与卡片描边
- **海事信号橙** `#FF5A1F` — 高辨识度主强调色，用于推力矢量箭头、当前进度条、轮次徽章与核心 KPI 标注
- **声呐雷达青** `#22D3EE` — 次级遥测强调色，用于雷达扫描光束、电池充电曲线与安全自主航道
- **霜白粉笔灰** `#F1F5F9` — 主展示标题、等宽大号数据与高对比度正文文案
- **海雾浅灰** `#94A3B8` — 次级标签、工程脚注、坐标轴刻度与低干扰 HUD 控件
- **安全航道翠绿** `#10B981` — 自主系统正常状态灯、回本节省高亮与零排放标识

## 字体排版
- **展示标题与超大号演示页 KPI** — Barlow Condensed（OFL），字重 600/700。请自托管字体文件。
- **正文文案、核心结论与演讲者备注** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **遥测读数、航海坐标与财务数据表** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端（1440×900）居中呈现严格 16:9 演示舞台（aspect-video，最大宽度 1320px，内部留白 40px–56px，网格间距 24px）；移动端（<768px）切换为纵向卡片排布，内边距 16px–20px 且零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的船舶工程视觉，采用精细 SVG 船体蓝图、Canvas2D 雷达与推进器物理仿真图、数据图表与 Lucide 图标，背景铺设 24px 航海工程网格线，无外部位图素材。

## 形状与圆角
- 圆角规范：利落工业倒角：数据面板与标注标签 2px，按钮与滑块 4px，仅状态指示 LED 与雷达同心圆采用 9999px。（规范档位：`full`）

## 动效语言
- 克制的横向切页过渡（220ms cubic-bezier(0.22, 1, 0.36, 1) translateX 位移叠加淡入），绝不遮挡内容默认可见性。
- 激活交互页时 Canvas2D 雷达旋转扫描与推进器尾流粒子动画以 60fps 运行，在 prefers-reduced-motion 模式下平滑暂停或切换为静态帧。
- 交互式蓝图标注点、雷达目标与总览网格卡片采用 150ms 海事信号橙（#FF5A1F）悬停与聚焦描边高亮。

## 品牌语气
北欧工业编辑风，克制严谨、量化精准、具备船舶工程质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/autonomous-harbor-tugboat-fleet-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
