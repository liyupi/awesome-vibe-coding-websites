---
name: "键盘优先看板与迭代速率工作台"
name_en: "Kanban Sprint Velocity Studio"
rounded: "full"
colors:
  obsidian_void: "#06080E"
  frosted_slate_glass: "#0D111C"
  elevated_card_glass: "#131929"
  luminous_hairline: "#212B42"
  polar_white: "#F1F5F9"
  steel_muted: "#94A3B8"
  electric_cyan: "#22D3EE"
  luminous_violet: "#8B5CF6"
  signal_emerald: "#10B981"
  amber_guardrail: "#F59E0B"
  crimson_alert: "#F43F5E"
typography:
  display_headings_kpi_figures_and_modal_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  board_ui_card_titles_filters_and_inspector_prose: { family: "Inter", weights: [400, 500, 600, 700] }
  ticket_ids_story_points_wip_counters_keyboard_hints_and_chart_axes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "精密的 4px 工程网格：52px 顶部指令栏、40px 筛选与护栏条、184px 紧凑实时分析遥测条（支持一键折叠）、4 列等宽看板（12px 列间距、10px 卡片间距）以及 30px 底部锁定状态与快捷键条，在 1440x900 内一屏完整容纳且零外层滚动。"
radius: "精炼的黑曜石玻璃几何圆角：列容器与图表卡片 12px，任务卡片 9px，按钮与筛选胶囊 7px，Cmd+K 指令面板 14px，优先级/WIP/负责人标签 999px。"
---

# 键盘优先看板与迭代速率工作台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜深空** `#06080E` — 全视口主背景底色，叠映极柔和的青紫角落环境光晕
- **磨砂玄岩玻璃** `#0D111C` — 半透明背景虚化的顶部指令栏、看板列容器与分析图表卡片（74% 不透明度配 backdrop-filter: blur(16px)）
- **悬浮玻璃卡片** `#131929` — 可拖拽任务卡片、指令面板弹窗与右侧任务详情抽屉底面
- **微光细描边** `#212B42` — 锐利的 1px 玻璃容器边框、列分割线与 SVG 图表网格线
- **极地纯白** `#F1F5F9` — 主标题、任务卡标题、KPI 数值与高对比度命令输入文字
- **冷静钢灰** `#94A3B8` — 工单编号、周期耗时、坐标轴刻度、次级标签与快捷键徽章
- **电光青** `#22D3EE` — 首屏主强调色（[ACCENT_COLOR]）：实时燃尽曲线、键盘聚焦光环、P50 基准线与当前周期标识
- **流光紫** `#8B5CF6` — 首屏第二主强调色：新建任务主 CTA 按钮、P85 散点百分位线、评审列标识与指令面板高亮
- **信号翠绿** `#10B981` — 已交付列强调色、健康 WIP 徽章与已完成故事点进度条
- **琥珀护栏** `#F59E0B` — 达限 WIP 警示胶囊（如 3/3）与 P1 高优先级标识
- **绯红警报** `#F43F5E` — 超限 WIP 护栏边框/横幅（如 4/3 超限）以及 P0 紧急优先级徽章

## 字体排版
- **展示标题、KPI 核心数字与弹窗标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **看板界面、任务卡标题、筛选器与详情正文** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **工单编号、故事点数、WIP 计数器、快捷键键帽与图表坐标轴** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：精密的 4px 工程网格：52px 顶部指令栏、40px 筛选与护栏条、184px 紧凑实时分析遥测条（支持一键折叠）、4 列等宽看板（12px 列间距、10px 卡片间距）以及 30px 底部锁定状态与快捷键条，在 1440x900 内一屏完整容纳且零外层滚动。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零照片或外部位图。通过磨砂黑曜石玻璃面板、微弱青紫角落径向氛围光、内联 SVG 几何棱镜徽章、两幅实时联动的 SVG 燃尽面积曲线与周期散点图表、Lucide 线性图标以及工程师彩色几何徽章塑造工程视觉深度。

## 形状与圆角
- 圆角规范：精炼的黑曜石玻璃几何圆角：列容器与图表卡片 12px，任务卡片 9px，按钮与筛选胶囊 7px，Cmd+K 指令面板 14px，优先级/WIP/负责人标签 999px。（规范档位：`full`）

## 动效语言
- 任务卡片与筛选胶囊采用 150ms cubic-bezier(0.2, 0.8, 0.2, 1) 触感微抬升与 1px 电光青描边高亮
- 卡片跨列或修改故事点时，SVG 燃尽曲线与周期散点及百分位线以 280ms ease-out 平滑过渡重算
- Cmd+K 指令面板以 140ms 缩放淡入，右侧任务详情抽屉以 200ms 侧滑展开
- 全部过渡均遵循 prefers-reduced-motion: reduce 并降级为干脆的即时状态

## 品牌语气
专注、凌厉、工程化且沉静——将黑曜石暗色磨砂玻璃的克制美学与荧光青、流光紫遥测强调色融合，摒弃一切营销干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-kanban-sprint-velocity-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
