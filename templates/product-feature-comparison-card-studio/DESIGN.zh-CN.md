---
name: "产品功能对比卡片工作室"
name_en: "Product Feature Comparison Card Studio"
colors:
  studio_slate_alabaster: "#F4F5F7"
  pure_inspector_white: "#FFFFFF"
  drafting_ink_black: "#111318"
  precision_cobalt: "#2563EB"
  signal_check_emerald: "#059669"
  drafting_hairline: "#E2E6EC"
typography:
  geometric_display_headlines_on_exported_cards: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_inspector_ui_feature_row_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  pixel_dimensions_metric_comparison_cells_badges: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "双栏工作室布局（390px 结构化行/皮肤检查器 + 居中制图舞台），在 1440x900 桌面端工整呈现；在 390x844 移动端转为整洁的上下堆叠编辑器。"
radius: "利落的 8px 工作室面板圆角与 12px 导出卡片外框圆角。"
---

# 产品功能对比卡片工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室雪花石板灰** `#F4F5F7` — 主日光制图工作台画布
- **纯净检查器白** `#FFFFFF` — 左侧对比行编辑栏与皮肤切换卡片
- **制图墨黑** `#111318` — UI 标签、激活尺寸标签与瑞士纸面卡片墨色
- **精密钴蓝** `#2563EB` — 主「导出 2x PNG」行动按钮与激活列高亮
- **信号通过翡翠绿** `#059669` — 正向功能勾选标记与加速指标徽章
- **制图发丝灰** `#E2E6EC` — 1px 瑞士风工作区分割线

## 字体排版
- **导出卡片上的几何感展示主标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **工作室检查器界面与功能行标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **像素尺寸、指标对比单元格与徽章** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：双栏工作室布局（390px 结构化行/皮肤检查器 + 居中制图舞台），在 1440x900 桌面端工整呈现；在 390x844 移动端转为整洁的上下堆叠编辑器。
- 圆角：利落的 8px 工作室面板圆角与 12px 导出卡片外框圆角。

## 动效语言
- 用户编辑行内容、重排功能项、切换双列/三列或更换皮肤时，实时 Canvas 零延迟即时重绘
- 导出 2x PNG、1x PNG 与 SVG 时弹出利落的下载确认轻提示

## 视觉与图像风格
纯确定性 HTML5 Canvas 与独立 SVG 渲染的产品功能对比矩阵卡片，配备锐利矢量勾选/叉号图标、胜出列光晕高亮与细腻几何网格底纹。

## 品牌语气
日光瑞士风编辑级清晰美学——干净的制图舞台、利落的勾选与指标徽章，拒绝廉价庸俗的套模板渐变。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/product-feature-comparison-card-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
