---
name: "气候电网电池储能路演材料"
name_en: "Climate Grid Battery Storage Pitch Deck"
colors:
  glacier_paper: "#F3F5F4"
  baltic_slate: "#0D1F22"
  grid_muted: "#526366"
  volt_lime: "#84CC16"
  substation_teal: "#0F766E"
  peak_amber: "#D97706"
typography:
  slide_titles_cover_typography_megawatt_callouts: { family: "Space Grotesk", weights: [600, 700] }
  infrastructure_narrative_utility_specs_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_01_10_mwh_mw_units_mwh_spreads_irr: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中 16:9 宽屏工业演示画布，在 1440x900 桌面端完整适配且零纵向裁切；在 390x844 移动端流式纵向堆叠；支持 @media print 横向一页一帧 PDF 导出。"
radius: "图表与遥测框采用利落 4px 电力工程线框圆角，悬浮演示 HUD 采用 8px 圆角。"
---

# 气候电网电池储能路演材料 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冰川工程纸白** `#F3F5F4` — 清爽北欧工业浅色幻灯片画布
- **波罗的海深石板** `#0D1F22` — 深邃工业青黑深色幻灯片背景与主墨色文字
- **电网静谧灰** `#526366` — 次级工程说明、计量单位与页脚
- **伏特荧光青柠** `#84CC16` — 绿电盈余充电、实时荷电状态（SOC）曲线与进度细线
- **变电站青绿** `#0F766E` — 主交互标签页、放电收益与电网节点
- **尖峰琥珀黄** `#D97706` — 晚高峰电价尖峰与调频备用告警

## 字体排版
- **幻灯片标题、封面排版与兆瓦数据标示** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **基础设施论述、电网规格与演讲者备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **页码索引（01 / 10）、MWh/MW 单位、$/MWh 价差与 IRR 百分比** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：居中 16:9 宽屏工业演示画布，在 1440x900 桌面端完整适配且零纵向裁切；在 390x844 移动端流式纵向堆叠；支持 @media print 横向一页一帧 PDF 导出。
- 圆角：图表与遥测框采用利落 4px 电力工程线框圆角，悬浮演示 HUD 采用 8px 圆角。

## 动效语言
- 利落的 280ms 幻灯片淡入淡出切换，并尊重 prefers-reduced-motion
- 在第 04 页切换不同电网气象情景时，24 小时电池荷电状态（SOC）曲线与 MW 充放电柱状图平滑过渡

## 视觉与图像风格
100% 代码绘制精密工业矢量图形：封面模块化储能集装箱立面几何 SVG、交互式 24 小时电网调度 SVG 曲线、清爽的变电站并网拓扑 SVG，以及实时单位经济性可视化分解图。零外部图片或图表 CDN。

## 品牌语气
北欧工业精密风范——沉稳、具可融资性、数学般严谨，扎根于兆瓦容量、毫秒级调频响应与合同现金流。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/climate-grid-battery-storage-pitch-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
