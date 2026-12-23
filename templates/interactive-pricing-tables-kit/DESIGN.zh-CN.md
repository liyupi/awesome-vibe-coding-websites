---
name: "交互式定价表 UI 套件"
name_en: "Interactive Pricing Tables Kit"
rounded: "full"
colors:
  porcelain_paper: "#F8FAFC"
  deep_ink: "#0B1120"
  slate_text: "#0F172A"
  emerald_trust: "#059669"
  warm_gold: "#D97706"
typography:
  display: { family: "Plus Jakarta Sans", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "不同定价模式间保持 32px 区块间距，方案卡片内边距 28px，搭配简洁的单行控制工具栏。"
radius: "18px 定价卡片圆角，10px 主操作（CTA）按钮圆角，999px 计费周期切换开关圆角。"
---

# 交互式定价表 UI 套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **素瓷纸白** `#F8FAFC` — 浅色模式展厅页面背景
- **深邃墨蓝** `#0B1120` — 深色模式背景与高对比度主推方案卡片底色
- **石板深墨** `#0F172A` — 核心价格数字与方案标题文字色
- **信任翠绿** `#059669` — 推荐方案边框、勾选图标与年付优惠徽章色
- **暖熔琥珀** `#D97706` — 企业版与买断制高亮强调色

## 字体排版
- **展示标题** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：不同定价模式间保持 32px 区块间距，方案卡片内边距 28px，搭配简洁的单行控制工具栏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯锐利矢量图标、勾选标记与主推方案背后的细腻径向聚光光晕；零外部图片依赖。

## 形状与圆角
- 圆角规范：18px 定价卡片圆角，10px 主操作（CTA）按钮圆角，999px 计费周期切换开关圆角。（规范档位：`full`）

## 动效语言
- 月付 / 年付切换开关采用弹簧动效胶囊指示器
- 切换币种与计费周期时，价格数字呈现平滑纵向滚轮翻动效果

## 品牌语气
高信任度转化美学：清晰的视觉层级、零廉价噱头、对主推方案给予毫不含糊的视觉聚焦。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-pricing-tables-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
