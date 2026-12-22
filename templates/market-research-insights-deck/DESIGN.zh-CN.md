---
name: "市场调研洞察演示文稿"
name_en: "Market Research Insights Deck"
colors:
  editorial_paper: "#FBF9F5"
  deep_pine: "#102A24"
  forest_teal: "#0D9488"
  burnt_ochre: "#D97706"
  warm_parchment: "#E7E2D8"
  pine_muted: "#475E58"
typography:
  editorial_serif_headlines_and_giant_stat_numerals: { family: "Fraunces", weights: [600, 700] }
  body_prose_and_tables: { family: "Inter", weights: [400, 500, 600, 700] }
  figures_chart_ticks_and_citations: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "桌面端采用 16:9 杂志画板（最大宽度 1320px，内边距 44px），搭配利落的 1px 羊皮纸分隔线，下方为 56px 底部控制栏。移动端（<768px）清晰堆叠为单列可滚动报告卡片，保持 0px 水平溢出。"
radius: "图表框与重点提示卡为 8px，交互式细分切换器为 6px，期号徽章为 999px。"
---

# 市场调研洞察演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **杂志纸白** `#FBF9F5` — 杂志页面主背景
- **深松墨绿** `#102A24` — 主标题、深色核心统计区块与高对比度排版
- **森林青绿** `#0D9488` — 主数据系列、激活态细分切换与正向渗透曲线
- **焦赭橙** `#D97706` — 辅助对比系列、区域标注与重点趋势标识
- **暖羊皮线** `#E7E2D8` — 细线编排分隔符与图表网格轨道
- **柔松灰绿** `#475E58` — 数据来源注记、图注与坐标轴标签

## 字体排版
- **杂志衬线主标题与超大统计数字** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **正文与数据表格** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **数值、图表刻度与引用文献** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：桌面端采用 16:9 杂志画板（最大宽度 1320px，内边距 44px），搭配利落的 1px 羊皮纸分隔线，下方为 56px 底部控制栏。移动端（<768px）清晰堆叠为单列可滚动报告卡片，保持 0px 水平溢出。
- 圆角：图表框与重点提示卡为 8px，交互式细分切换器为 6px，期号徽章为 999px。

## 动效语言
- 平滑的 220ms 方向性幻灯片切换动画，尊重 prefers-reduced-motion。
- SVG 多系列折线图与柱状图支持交互式悬停提示与细分系列高亮切换。
- 所有内容立即完整渲染可见，无 clip-path 遮挡陷阱。

## 视觉与图像风格
纯代码绘制的杂志级 SVG 数据可视化：多系列渗透率折线图、分组平价成本柱状图、风格化区域渗透网格图与条形图、高管策略矩阵，以及 Lucide 图标。

## 品牌语气
权威、清晰、实证导向、新闻杂志风格；明确标注为说明性研究模型测算数据。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/market-research-insights-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
