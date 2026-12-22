---
name: "企业集团官网"
name_en: "Corporate Company Website"
colors:
  deep_navy: "#0A1A3A"
  signal_teal: "#00B3A6"
  warm_white: "#F8F7F4"
  architectural_stone: "#ECEAE4"
  oxidized_copper: "#C27A47"
  slate_body: "#3A4760"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_corporate_copy: { family: "Inter", weights: [400, 500, 600] }
  financial_figures_tickers: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "严谨的建筑感网格：68px 吸顶深蓝或半透明顶栏、1240px 最大宽度容器、舒展的 64px–88px 区块垂直节奏与 24px 卡片网格间距。"
radius: "结构化表格、输入框与按钮采用 4px；摄影画框、投资者卡片与进度圆环面板采用 8px。"
---

# 企业集团官网 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深海军蓝** `#0A1A3A` — 主深色建筑色带、首屏渐变遮罩、页眉页脚锚点以及浅底上的主文字色
- **信号青绿** `#00B3A6` — 主强调色、激活导航底线、图表曲线、地图枢纽标记与进度圆环高亮（在浅色背景文字标签上加深至 #007A71 以满足 AA 级对比度）
- **暖调象牙白** `#F8F7F4` — 主浅色编采页面画布
- **建筑浅石灰** `#ECEAE4` — 柔和交替色带、卡片边框及表格表头表面
- **氧化古铜** `#C27A47` — 次级暖调工业强调色，用于事业部标签、关键 KPI 高亮与报告徽章
- **板岩正文灰** `#3A4760` — 暖调象牙白表面上的高对比度正文色

## 字体排版
- **展示与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文与企业文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **财务数字与股票代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：严谨的建筑感网格：68px 吸顶深蓝或半透明顶栏、1240px 最大宽度容器、舒展的 64px–88px 区块垂直节奏与 24px 卡片网格间距。
- 圆角：结构化表格、输入框与按钮采用 4px；摄影画框、投资者卡片与进度圆环面板采用 8px。

## 动效语言
- 「核心数据」指标色带采用平滑递增计数入场动效（在 prefers-reduced-motion 下直接显示最终数值）。
- SVG 股价图表节点、全球布局地图枢纽及可持续发展进度圆环均支持交互式悬停聚焦。
- 绝不使用 clip-path 在滚动前隐藏区块；所有区块默认即刻可见。

## 视觉与图像风格
六张风格统一的暮色建筑摄影，由 VibeFather (qwen-image-3.0-pro) 生成于 https://media.vibefather.ai/assets/3b47ee67-e76b-42bf-b4d4-654f538b9e6b/：hero-rail-dusk.webp、division-materials.webp、division-battery-lab.webp、division-wind-storage.webp、division-rail-depot.webp 与 newsroom-pavilion.webp。深海军蓝蓝调时刻光线搭配室内暖铜辉光与信号青绿点缀；无面部特写、无可读标牌文字。

## 品牌语气
沉稳、权威、以工程实力为核心的企业叙事——具体到产能吨位、兆瓦时储能规模与事业部指标，同时在每项财务数据上明确标注「示意样本数据」提示。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/corporate-company-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
