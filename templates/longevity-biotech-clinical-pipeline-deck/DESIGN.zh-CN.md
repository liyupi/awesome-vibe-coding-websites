---
name: "长寿生物科技临床管线路演 Deck"
name_en: "Longevity Biotech Clinical Pipeline Deck"
colors:
  sterile_porcelain: "#F8FAFC"
  lab_cobalt_navy: "#0F294A"
  cellular_teal: "#0D9488"
  clinical_coral: "#E11D48"
  microscope_slate: "#334155"
  clinical_grid_rule: "#CBD5E1"
typography:
  authoritative_monograph_slide_titles: { family: "Instrument Serif", weights: [400] }
  clinical_tables_mechanism_narrative_ui: { family: "Inter", weights: [400, 500, 600, 700] }
  p_values_ic50_nm_cohort_sizes_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口居中的 16:9 临床演示主舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整无裁切呈现；在 390x844 移动端提供清晰响应式舞台与滑动切换控件。"
radius: "利落临床精度：6px 数据外框、4px 剂量队列胶囊以及 1px 精密细线。"
---

# 长寿生物科技临床管线路演 Deck — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **无菌瓷白** `#F8FAFC` — 瑞士临床风格日间幻灯片主表面
- **实验室钴深蓝** `#0F294A` — 科研权威主色调、封面底色与表格表头
- **细胞青绿** `#0D9488` — 最优剂量队列曲线、激活受体节点与正向临床终点
- **临床珊瑚红** `#E11D48` — 炎症/安慰剂风险曲线、病理高亮与关键警示标注
- **显微板岩灰** `#334155` — 正文临床叙事与坐标轴刻度文字
- **临床网格细线** `#CBD5E1` — 1px 瑞士精密科研图表网格线与表格边框

## 字体排版
- **权威医学专著风幻灯片大标题** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **临床数据表格、机制阐述与交互界面** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **p 值、IC50 nM、队列样本量与页码计数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：视口居中的 16:9 临床演示主舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整无裁切呈现；在 390x844 移动端提供清晰响应式舞台与滑动切换控件。
- 圆角：利落临床精度：6px 数据外框、4px 剂量队列胶囊以及 1px 精密细线。

## 动效语言
- 沉稳的 240ms ease-out 翻页过渡（在 prefers-reduced-motion 下瞬时切换）。
- 第 04 页切换不同剂量队列时，SVG 临床曲线路径平滑插值过渡。

## 视觉与图像风格
纯科研矢量视觉语言：细胞膜分子机制 SVG 图解、平滑临床生物标志物趋势曲线、Kaplan-Meier 生存阶梯图以及结构化管线甘特进度条。

## 品牌语气
转化医学专著格调——清晰克制、经得起同行评审的科学严谨度与权威沉稳感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/longevity-biotech-clinical-pipeline-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
