---
name: "直接空气碳矿化路演 Deck"
name_en: "Direct Air Carbon Mineralization Deck"
colors:
  basalt_calcite_chalk: "#F5F4F0"
  deep_obsidian_rock: "#16181A"
  mineral_carbonate_teal: "#1A6B6B"
  calciner_kiln_copper: "#B85D2B"
  limestone_mist: "#E9E6DE"
  strata_hairline: "#D3CFC4"
typography:
  geological_monograph_serif_slide_titles: { family: "Instrument Serif", weights: [400] }
  climate_investment_narrative_offtake_tables: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tco2_kt_yr_kwh_t_permanence_yrs_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口居中的 16:9 建筑级演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现无裁切；在 390x844 移动端提供清爽响应式舞台与触控滑动。"
radius: "利落的 4px 地质示意图容器与 6px 财务面板。"
---

# 直接空气碳矿化路演 Deck — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **玄武岩方解石白** `#F5F4F0` — 主日光地质专著风 16:9 幻灯片底面
- **深黑曜岩黑** `#16181A` — 纪念碑式衬线主文字、地下岩层及收尾页底色
- **矿化碳酸盐青** `#1A6B6B` — 固态矿化 CO2 岩带、激活成本曲线与进度条
- **煅烧窑炉铜** `#B85D2B` — 热再生循环高亮、CapEx 柱条与能耗 KPI
- **石灰岩薄雾** `#E9E6DE` — 嵌入式化学档案卡与项目财务面板
- **地层细线** `#D3CFC4` — 1px 技术示意图分隔线与表格边框

## 字体排版
- **地质专著衬线幻灯片标题** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **气候投资叙事与承购表格** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **$/tCO2、kt/yr、kWh/t、封存年限与页码计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：视口居中的 16:9 建筑级演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现无裁切；在 390x844 移动端提供清爽响应式舞台与触控滑动。
- 圆角：利落的 4px 地质示意图容器与 6px 财务面板。

## 动效语言
- 沉稳的 220ms ease-out 幻灯片切换动效（在 prefers-reduced-motion 下即时切换）
- 在第 4 页调节电价与吸附剂循环次数时平滑重绘 SVG $/tCO2 学习曲线

## 视觉与图像风格
定制内联 SVG 玄武岩矿化循环示意图、$/tCO2 FOAK-to-NOAK 成本曲线、永久性对比柱图以及 45Q + 承购 IRR 瀑布图。

## 品牌语气
地质工程专著风格——清透的方解石雪花白画布、沉稳的深火山玄武岩气场、窑炉铜热再生点缀以及可融资级项目财务严谨度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/direct-air-carbon-mineralization-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
