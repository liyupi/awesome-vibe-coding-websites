---
name: "地热基载电站路演 Deck"
name_en: "Geothermal Baseload Power Plant Deck"
colors:
  basalt_obsidian: "#0F1215"
  deep_strata_slate: "#171C21"
  geothermal_magma_orange: "#F05A24"
  turbine_teal: "#1FA6A0"
  steam_alabaster: "#F2F4F3"
  granite_hairline: "#2A323B"
typography:
  monumental_geometric_engineering_display_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  executive_narrative_project_finance_tables: { family: "Inter", weights: [400, 500, 600, 700] }
  depth_km_c_mwh_mw_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口居中的 16:9 工程演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现无裁切；在 390x844 移动端提供清晰堆叠可读舞台与滑动翻页。"
radius: "锐利技术感 4px 卡片与 2px 网格徽章。"
---

# 地热基载电站路演 Deck — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **玄武岩黑曜石** `#0F1215` — 主深色地质风 16:9 幻灯片底面
- **深地层石板灰** `#171C21` — 抬升原理图面板、遥测卡片与模拟器外壳
- **地热岩浆橙** `#F05A24` — 热核辉光、当前井深高亮与进度条
- **透平青** `#1FA6A0` — 闭环超临界 CO2 / 工质冷却回流管线与 24/7 基载出力曲线
- **蒸汽雪花白** `#F2F4F3` — 高对比度标题与表格数值主文字色
- **花岗岩细线** `#2A323B` — 1px 技术示意图网格线与边框

## 字体排版
- **纪念碑式几何工程展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **高管叙事与项目财务表格** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **井深 km、°C、$/MWh、MW 与页码计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：视口居中的 16:9 工程演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现无裁切；在 390x844 移动端提供清晰堆叠可读舞台与滑动翻页。
- 圆角：锐利技术感 4px 卡片与 2px 网格徽章。

## 动效语言
- 利落的 220ms ease-out 幻灯片切换动效（在 prefers-reduced-motion 下即时切换）
- 在第 4 页拖动井深滑块时平滑驱动 SVG 井筒深度与地温等温线动画

## 视觉与图像风格
定制内联 SVG 地质地层剖面图、闭环多分支 U 型井示意图、24 小时调度负荷曲线及 LCOE 瀑布图。

## 品牌语气
工业地球能源专著风格——沉稳权威的深玄武岩工程精度、炽热岩浆热能视觉焦点，以及可融资级项目财务严谨度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/geothermal-baseload-power-plant-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
