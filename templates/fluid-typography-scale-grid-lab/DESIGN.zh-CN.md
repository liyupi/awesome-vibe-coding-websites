---
name: "流体排版比例与网格实验室"
name_en: "Fluid Typography Scale & Grid Lab"
colors:
  warm_archival_paper: "#F7F6F2"
  crisp_specimen_sheet: "#FFFFFF"
  carbon_ink: "#141517"
  international_vermilion: "#E03E2D"
  baseline_cyan: "#0891B2"
  drafting_hairline: "#E2E0D8"
typography:
  editorial_serif_specimen_option: { family: "Instrument Serif", weights: [400] }
  swiss_grotesque_display_specimen_option_lab_header: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_body_copy_specimen_inspector_ui: { family: "Inter", weights: [400, 500, 600, 700] }
  generated_clamp_code_px_rem_values_ch_measure_wcag_ratios: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "均衡的双栏瑞士制图工作台（左侧 360px 模数比例检视器 + 宽阔的可拖拽实时样张画板与底部令牌导出坞），在 1440x900 桌面端完整入框；在 390x844 移动端切换为清爽的纵向堆叠编辑器。"
radius: "利落的 4px 瑞士制图边框与 2px 网格切换开关。"
---

# 流体排版比例与网格实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润档案纸** `#F7F6F2` — 主日光瑞士制图画布
- **澄净样张纸** `#FFFFFF` — 实时视口样张画板与令牌代码抽屉
- **碳黑油墨** `#141517` — 主样张排版文字、标尺与激活态开关
- **国际朱红** `#E03E2D` — 瑞士 12 列网格参考线、当前视口拖拽指示器与复制按钮主 CTA
- **基线青蓝** `#0891B2` — 4px/8px 水平基线韵律线与光学行宽标记
- **制图细线** `#E2E0D8` — 1px 瑞士排版网格分割线

## 字体排版
- **出版物衬线样张选项** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **瑞士无衬线展示样张选项与实验室标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **清晰正文样张与检视器界面** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **生成的 clamp() 代码、px/rem 数值、ch 行宽与 WCAG 对比度** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：均衡的双栏瑞士制图工作台（左侧 360px 模数比例检视器 + 宽阔的可拖拽实时样张画板与底部令牌导出坞），在 1440x900 桌面端完整入框；在 390x844 移动端切换为清爽的纵向堆叠编辑器。
- 圆角：利落的 4px 瑞士制图边框与 2px 网格切换开关。

## 动效语言
- 用户拖动“模拟视口宽度”滑块（360px ↔ 1440px）时，所有字号实时无延迟线性插值缩放
- 4px/8px 基线网格与 12 列瑞士朱红参考线的干脆显隐切换

## 视觉与图像风格
交互式模数比例谐波曲线 SVG、可视化 12 列 + 基线网格叠加标尺，以及实时 WCAG AA/AAA 亮度对比度徽章。

## 品牌语气
国际主义平面风格（瑞士包豪斯）——温润档案纸底色、醒目的朱红制图强调色、利落的网格几何感，以及零阻力的代码复制体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/fluid-typography-scale-grid-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
