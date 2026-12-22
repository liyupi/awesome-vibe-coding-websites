---
name: "管理咨询战略演示文稿"
name_en: "Management Consulting Strategy Deck"
colors:
  slide_canvas: "#FFFFFF"
  deep_navy: "#0B1F3A"
  steel_blue: "#1D4ED8"
  emerald_signal: "#059669"
  amber_caution: "#D97706"
  ice_tint: "#F1F5F9"
  hairline_border: "#CBD5E1"
typography:
  cover_and_editorial_accent_serif: { family: "Newsreader", weights: [500, 600] }
  action_titles_and_body: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_financial_data_and_slide_counters: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "在 16:9 幻灯片舞台（max-w-[1200px]）内遵循严谨的瑞士咨询网格规范，内边距桌面端 40px / 移动端 20px，顶部设有配深海军蓝 2px 底线的清晰行动标题带，SVG 图表周围留有充裕呼吸空间，底部保持统一的数据来源与页码注脚行。"
radius: "克制利落的高管美学：图表与表格 0px–6px，外层幻灯画框与模态抽屉 12px，控制按钮 8px。"
---

# 管理咨询战略演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **幻灯画布白** `#FFFFFF` — 洁净白色 16:9 演示幻灯片底面
- **深海军蓝** `#0B1F3A` — 演示外框舞台、封面底色、核心标题与基准柱条
- **钢蓝** `#1D4ED8` — 核心分析高亮、激活控件与战略杠杆连接线
- **祖母绿信号** `#059669` — 正向 EBITDA 增益、目标标杆线与正常推进的 KPI 指示
- **琥珀警示** `#D97706` — 中等执行风险与过渡期成本标注
- **冰灰浅底** `#F1F5F9` — 精致表头填充、KPI 信息瓦片与网格面板底色
- **细线边框** `#CBD5E1` — 利落 1px 咨询图表坐标轴、分隔线与矩阵边框

## 字体排版
- **封面与编辑感衬线点缀** — Newsreader（OFL），字重 500/600。请自托管字体文件。
- **行动标题与正文内容** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽财务数据与页码计数器** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：在 16:9 幻灯片舞台（max-w-[1200px]）内遵循严谨的瑞士咨询网格规范，内边距桌面端 40px / 移动端 20px，顶部设有配深海军蓝 2px 底线的清晰行动标题带，SVG 图表周围留有充裕呼吸空间，底部保持统一的数据来源与页码注脚行。
- 圆角：克制利落的高管美学：图表与表格 0px–6px，外层幻灯画框与模态抽屉 12px，控制按钮 8px。

## 动效语言
- 幻灯片切换采用利落的 220ms 淡入淡出加微幅位移过渡。
- 在交互式 EBITDA 瀑布桥页切换「保守 / 基准 / 乐观」三种情景时，SVG 柱条高度与 y 坐标平滑插值过渡。
- 遵循 prefers-reduced-motion，开启后将所有过渡切换为瞬时切换。

## 视觉与图像风格
100% 精绘原创自定义 SVG 咨询图表（金字塔结构图、MECE 议题树、交互式瀑布桥图、2×2 战略优先级矩阵、分组水平标杆条形图、18 个月甘特路线图、治理 RACI 组织架构图）——零位图图片。

## 品牌语气
权威、利落、证据先行、严守金字塔原理，具备董事会汇报级的专业水准。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/management-consulting-strategy-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
