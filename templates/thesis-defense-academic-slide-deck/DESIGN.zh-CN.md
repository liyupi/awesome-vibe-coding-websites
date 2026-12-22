---
name: "论文答辩学术幻灯片模板"
name_en: "Thesis Defense Academic Slide Deck"
colors:
  warm_archival_paper: "#FAF9F5"
  studio_linen_matte: "#F1EFE8"
  oxford_navy: "#162447"
  scholarly_burgundy: "#9B2226"
  field_teal: "#1D6F63"
  ink_slate: "#2A3342"
  archival_rule: "#DCD8CC"
typography:
  slide_titles_theorem_statements_and_pull_quotes: { family: "Newsreader", weights: [500, 600, 700] }
  body_paragraphs_tables_and_committee_labels: { family: "Inter", weights: [400, 500, 600] }
  citations_1_p_values_equations_slide_folio_and_defense_timer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "标准 16:9 居中演示舞台稳妥嵌合在 1440×900 桌面视口之内，顶部配纤细学术页眉栏，底部配紧凑型讲者控制条（页码计数、进度细线、G 总览网格、N 备注/计时器、问答附录、F 全屏、打印 PDF）。在 390×844 移动端下自然纵向排布，提供舒适触控控件且零文字裁切。"
radius: "克制的出版级利落圆角：16:9 舞台卡片与数据图表面板为 8px，数据集切换标签与引文徽章为 4px。"
---

# 论文答辩学术幻灯片模板 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调典藏纸白** `#FAF9F5` — 幻灯片主舞台表面
- **亚麻画桌灰米** `#F1EFE8` — 外围演示桌面底色、淡雅表头与图示卡片底色
- **牛津深蓝** `#162447` — 主学术标题、结构分割线、对照组系列与主操作控件
- **学院酒红** `#9B2226` — 假设提示框、实验组高亮系列、图号标注与核心结论
- **田野黛青** `#1D6F63` — 协同混合方案柱条系列与统计显著性指示
- **石墨深灰** `#2A3342` — 高对比度正文与表格文字
- **典藏细线** `#DCD8CC` — 利落 1px 网格线、图表坐标轴与页眉页脚分隔线

## 字体排版
- **幻灯片标题、定理陈述与引用摘录** — Newsreader（OFL），字重 500/600/700。请自托管字体文件。
- **正文段落、数据表格与答辩委员会标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **文献编号 [1]、p 值、数学公式、幻灯片页码与答辩倒计时** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：标准 16:9 居中演示舞台稳妥嵌合在 1440×900 桌面视口之内，顶部配纤细学术页眉栏，底部配紧凑型讲者控制条（页码计数、进度细线、G 总览网格、N 备注/计时器、问答附录、F 全屏、打印 PDF）。在 390×844 移动端下自然纵向排布，提供舒适触控控件且零文字裁切。
- 圆角：克制的出版级利落圆角：16:9 舞台卡片与数据图表面板为 8px，数据集切换标签与引文徽章为 4px。

## 动效语言
- 幻灯片之间采用利落的水平交叉叠化过渡（200ms ease-out；在 prefers-reduced-motion 下瞬间切换）。
- 在第 6 页切换对照组、纯树冠组、纯高反照率组与协同混合组时，SVG 柱条与置信区间误差线平滑插值过渡。

## 视觉与图像风格
全部插图均渲染为出版级内联 SVG：第 1 页计算城市热岛网格可视化（按地块温差着色的等温轮廓与传感器叠加层）、第 5 页四阶段计算方法论流程图、第 6 页交互式实证柱状/误差须置信区间图，以及第 7 页消融敏感性瀑布图。

## 品牌语气
严谨学术、权威克制、证据为先，兼具温润典雅的文献归档质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/thesis-defense-academic-slide-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
