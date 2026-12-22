---
name: "动效 UI 组件库"
name_en: "Animated UI Components Gallery"
colors:
  obsidian_canvas: "#0A0A0B"
  carbon_surface: "#131317"
  neutral_hairline: "#27272F"
  studio_chalk: "#FAFAFB"
  electric_violet: "#7C5CFF"
typography:
  brand_wordmark_component_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  descriptions_filters_controls: { family: "Inter", weights: [400, 500, 600] }
  code_snippets_props_readouts_k_shortcuts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "顶部紧凑吸顶指令栏集成实时强调色选择器与 ⌘K 按钮，紧接首屏可见的交互式精选组件工作台，下方展开 30 项实时 Bento 组件画廊网格。"
radius: "14px 工作室组件槽位配 1px 中性细线边框；全胶囊形分类标签与强调色色点。"
---

# 动效 UI 组件库 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石画布** `#0A0A0B` — 主近黑工作室背景
- **碳黑表面** `#131317` — 组件展示槽、工作台舞台与 ⌘K 弹窗
- **中性细线** `#27272F` — 利落的 1px 暗色工作室边框与分割线
- **工作室粉笔白** `#FAFAFB` — 高对比度标题与浅色预览底面
- **电光紫罗兰** `#7C5CFF` — 覆盖全部 30 个实时演示的默认可切换强调色

## 字体排版
- **品牌字标与组件标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **描述文案、筛选标签与控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **代码片段、属性读数与 ⌘K 快捷键** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：顶部紧凑吸顶指令栏集成实时强调色选择器与 ⌘K 按钮，紧接首屏可见的交互式精选组件工作台，下方展开 30 项实时 Bento 组件画廊网格。
- 圆角：14px 工作室组件槽位配 1px 中性细线边框；全胶囊形分类标签与强调色色点。

## 动效语言
- 全部 30 个组件均运行各自真实的交互式 CSS/React 动画，实时响应指针悬停、点击、拖拽及速度/强度/强调色滑块。
- 借助实时 CSS 自定义属性瞬间同步强调色与速率变更，零卡顿。
- 遵循 prefers-reduced-motion，在保持交互状态切换的同时暂停持续性环境循环动画。

## 视觉与图像风格
100% 代码实时渲染的交互式 React、CSS 与 SVG 组件演示——零图库照片或外部资源。

## 品牌语气
刀锋般利落的开发者工作室气质——克制的近黑界面外壳，让每一枚流光交互组件成为绝对主角。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/animated-ui-components-gallery · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
