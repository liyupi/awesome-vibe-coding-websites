---
name: "复古航空跨洋飞行手册官网"
name_en: "Vintage Aviation Flight Manual"
rounded: "full"
colors:
  aged_cockpit_chart_ivory: "#F2ECD9"
  linen_flight_sheet: "#FAF6EA"
  instrument_panel_slate: "#1E242B"
  deep_gauge_dial: "#13181E"
  international_rescue_orange: "#E04F16"
  flight_suit_olive: "#4F5D46"
  chart_ink_charcoal: "#20252B"
  sectional_grid_rule: "#C8BFA6"
typography:
  industrial_cockpit_stencil_display: { family: "Barlow Condensed", weights: [600, 700] }
  technical_flight_manual_prose: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  navigation_tables_gauge_numerals: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 容器内遵循严谨航空活页手册秩序，配 24px–32px 表格纸内边距、1px 分区航图细线、铆钉石板仪表舱，以及 72px–88px 桌面端纵向节律（390px 移动端 44px）。"
radius: "精密仪器加工语言：利落 3px 技术手册卡片与表格纸、8px 倒角仪表盘石板外壳，以及 9999px 正圆驾驶舱表圈。"
---

# 复古航空跨洋飞行手册官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **泛黄航图象牙白** `#F2ECD9` — 主典藏航空图底面，唤起日光下牛皮纸飞行手册的温润纸感
- **暖亚麻飞行表格纸** `#FAF6EA` — 抬升领航表格、技术示意卡、航前检查面板与语法铭牌表面
- **仪表盘石板灰** `#1E242B` — 下沉驾驶舱仪表外壳、首屏计时展板、暗调技术页脚与高对比标识面板
- **深邃表盘黑** `#13181E` — 计时表盘底面、罗盘凹槽与高对比姿态仪内部表腔
- **国际救援橙** `#E04F16` — 关键驾驶舱航向基准线、人工地平线机翼标、主行动按钮填充（配 #FAF6EA 浅字）与活跃遥测读数
- **飞行服橄榄绿** `#4F5D46` — 次级航空徽章色、航前已检定印章、姿态仪上天幕色与航线高度剖面填充
- **航图炭黑墨** `#20252B` — 锐利主标题、手册规格正文与等宽领航数字（在 #F2ECD9 与 #FAF6EA 上达 WCAG AAA）
- **分区航图格线** `#C8BFA6` — 1px 蓝图坐标网格线、表格分隔线、活页索引标签与示意图描边

## 字体排版
- **工业驾驶舱窄体展示字体** — Barlow Condensed（OFL），字重 600/700。请自托管字体文件。
- **技术飞行手册正文体** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **领航表格与仪表等宽数字体** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内遵循严谨航空活页手册秩序，配 24px–32px 表格纸内边距、1px 分区航图细线、铆钉石板仪表舱，以及 72px–88px 桌面端纵向节律（390px 移动端 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的航空仪器视觉：真实 HTML5 Canvas 人工地平线姿态指示器、可交互旋转内联 SVG 磁罗盘表盘、定制 SVG 黄金时代 GMT 飞行计时表与跨洋高度剖面图、4 幅飞机技术工程线稿 SVG 以及 3 幅复古航空语法图解——零外部照片或付费位图生成。

## 形状与圆角
- 圆角规范：精密仪器加工语言：利落 3px 技术手册卡片与表格纸、8px 倒角仪表盘石板外壳，以及 9999px 正圆驾驶舱表圈。（规范档位：`full`）

## 动效语言
- 实时 60fps HTML5 Canvas 人工地平线俯仰平移与滚转倾斜，配阻尼指针回稳（prefers-reduced-motion 下干脆即时落位）。
- 可交互旋转的内联 SVG 磁罗盘刻度盘，带清脆 15° 棘轮步进并同步刷新实时领航数据读数。
- 每当转动表盘、切换机动预设、换算单位或勾选航前检查项时，通过 Web Audio API 触发清脆的机械高度计黄铜棘轮咔嗒声。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并优雅尊重 prefers-reduced-motion。

## 品牌语气
严谨、利落、权威且富有机械阻尼感——立足航空推算领航、驾驶舱人机工效与典藏印刷排版，严禁出现任何公历年份或带日期的飞行记录。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/vintage-aviation-flight-manual · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
