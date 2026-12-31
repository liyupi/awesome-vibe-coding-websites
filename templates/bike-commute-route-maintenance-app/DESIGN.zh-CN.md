---
name: "城市骑行通勤与保养追踪应用"
name_en: "Bike Commute & Maintenance Tracker App"
rounded: "full"
colors:
  anodized_carbon: "#0B0D10"
  machined_slate: "#14181F"
  recessed_graphite: "#1C222C"
  hairline_steel: "#27303E"
  signal_lime: "#B8FF2C"
  cyan_mist: "#38D9F5"
  safety_amber: "#FF9F1C"
  brake_crimson: "#FF4D5A"
  titanium_ink: "#F2F5F9"
  alloy_muted: "#93A0B4"
typography:
  display_headings_route_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_labels_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_readouts_psi_km_axis_ticks: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "8px 基准网格；移动端视口外边距 16px、卡片垂直间距 16px，底部固定标签栏上方预留 80px 安全留白；平板与桌面端采用固定 248px 左侧导航栏搭配 24px–32px 内边距的 max-w-[1280px] 流式主工作区，网格槽距 20px。"
radius: "主仪表卡片与抽屉 16px，嵌套指标瓷砖与按钮 12px，分段控件按钮 8px，路线胶囊、状态圆点与滑块采用 9999px 全圆角。"
---

# 城市骑行通勤与保养追踪应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极碳黑** `#0B0D10` — 全视口应用主画布背景色
- **精加工深灰** `#14181F` — 抬升仪表卡片、左侧导航栏与底部标签栏表面色
- **凹槽石墨** `#1C222C` — 内嵌控件槽、分段切换器、滑块轨道与悬停态背景
- **细线钢灰** `#27303E` — 1px 精密卡片描边、分隔线、SVG 网格线及未激活磨损环底轨
- **信号青柠** `#B8FF2C` — 核心遥测折线、激活导航高亮、健康状态磨损环（<70%）及记录通勤主按钮填充
- **雾青蓝** `#38D9F5` — 海拔面积渐变填充、巡航速度区间、湿地抓地力徽章及减碳量指标强调色
- **警示琥珀** `#FF9F1C` — 需留意磨损环（70%-89%）、高速区间峰值及节省交通费强调色
- **制动绯红** `#FF4D5A` — 待保养磨损环（>=90%）、陡坡坡度标记（>5%）及防蛇咬最低胎压预警
- **钛白墨色** `#F2F5F9` — 主标题、激活标签与大号等宽遥测数字（暗色背景达 WCAG AAA 对比度）
- **合金柔灰** `#93A0B4` — 次级说明文字、单位标签、坐标刻度与未激活标签图标（WCAG AA 对比度 >= 6.5:1）

## 字体排版
- **展示标题与路线名** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文、界面标签与控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **遥测读数、胎压、里程与坐标刻度** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：8px 基准网格；移动端视口外边距 16px、卡片垂直间距 16px，底部固定标签栏上方预留 80px 安全留白；平板与桌面端采用固定 248px 左侧导航栏搭配 24px–32px 内边距的 max-w-[1280px] 流式主工作区，网格槽距 20px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的精密 SVG 仪表图形与 Lucide 线性图标——无摄影图片、无外部位图、无假手机硬件外壳。核心视觉锚点包括带渐变填充的交互式多层 SVG 通勤海拔与速度区间图、四个发光圆形 SVG 零件磨损环、带可点击热点的技术线框通勤单车示意图、双半圆 SVG 胎压 PSI/BAR 仪表盘，以及 7 天 SVG 减碳与省费柱状图。

## 形状与圆角
- 圆角规范：主仪表卡片与抽屉 16px，嵌套指标瓷砖与按钮 12px，分段控件按钮 8px，路线胶囊、状态圆点与滑块采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 全部主按钮与分段开关配备触觉按压反馈（按下 scale(0.98)，120ms cubic-bezier(0.2, 0.8, 0.2, 1) 回弹）。
- 每当新增骑行里程或拖动胎压滑块时，四个零件磨损寿命环与双轮半圆 PSI 压力表均以 480ms cubic-bezier(0.22, 1, 0.36, 1) 平滑过渡 stroke-dashoffset。
- SVG 海拔与速度区间图支持零延迟鼠标/触控拖动探测，附带垂直激光十字准线与实时同步悬浮遥测徽标。
- 记录通勤面板与新增零件弹窗在移动端采用底部上滑抽屉、在桌面端采用右侧滑入抽屉（240ms ease-out）。
- 全部入场与数据过渡默认可见（绝不使用 clip-path 隐藏内容），并在 prefers-reduced-motion: reduce 下退化为即时状态切换。

## 品牌语气
专业、沉静、触觉化、实用主义——克制的仪表盘标签、等宽表格数字精度，无社交信息流干扰，无浮夸营销话术。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bike-commute-route-maintenance-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
