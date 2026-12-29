---
name: "实时协作电子表格与 BI 建模 SaaS"
name_en: "Realtime Collaborative Spreadsheet SaaS"
rounded: "lg"
colors:
  frosted_daylight: "#F3F6FA"
  glacial_mist: "#DCEBFF"
  pure_pane: "#FFFFFF"
  midnight_slate: "#0F1B2D"
  calm_steel: "#4A5D75"
  electric_cobalt: "#1D5BFF"
  emerald_ledger: "#0D9473"
  amber_assumption: "#D97706"
  grid_hairline: "#D5DFEC"
typography:
  display_section_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  ui_labels_body_copy: { family: "Inter", weights: [400, 500, 600] }
  formulas_cell_coordinates_tabular_figures: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "通透舒展的沉静工作区节奏：1280px 最大内容容器，桌面端左右内边距 24px（移动端 16px），核心区块间保持 88px 垂直留白，磨砂玻璃卡片内部 24px–32px 内边距，首屏交互电子表格采用规整的 40px 行高。"
radius: "精致日光 SaaS 几何语言：首屏表格窗口外框与核心功能面板采用 16px 圆角，内层卡片与情景按钮采用 10px 圆角，单元格聚焦环与公式胶囊采用 6px 圆角。"
---

# 实时协作电子表格与 BI 建模 SaaS — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **霜雾日光** `#F3F6FA` — 明亮克制的工作区页面主底色，搭配柔和的大气日光渐变。
- **冰川薄雾** `#DCEBFF` — 首屏环境磨砂玻璃径向光晕与激活态公式栏底色。
- **纯净面板** `#FFFFFF` — 半透明磨砂卡片、电子表格网格主体与定价面板表面。
- **午夜石板** `#0F1B2D` — 主标题、等宽对齐的表格数字与高对比度正文墨色。
- **沉静钢灰** `#4A5D75` — 次级说明文字、表格列标题与精致技术注解。
- **电光钴蓝** `#1D5BFF` — 核心交互主按钮、当前单元格选中框、公式引用高亮与主趋势折线色。
- **祖母绿账本** `#0D9473` — 第二强对比色，用于正向增长差额、实时同步指示点与正向现金流迷你趋势图。
- **琥珀假设** `#D97706` — 可编辑输入单元格提示角点、情景假设徽章与第三位协作者在线标识。
- **网格发丝线** `#D5DFEC` — 锐利 1px 单元格分割线、磨砂卡片描边与轻盈区块边界。

## 字体排版
- **展示与区块标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **界面标签与正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **公式、单元格坐标与等宽数字** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：通透舒展的沉静工作区节奏：1280px 最大内容容器，桌面端左右内边距 24px（移动端 16px），核心区块间保持 88px 垂直留白，磨砂玻璃卡片内部 24px–32px 内边距，首屏交互电子表格采用规整的 40px 行高。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯高水准交互式产品界面与定制内联 SVG 可视化：首屏真正可编辑的磨砂玻璃电子表格配实时行内 SVG 迷你趋势图、模板库中的定制 SVG 迷你工作簿缩略图，以及交互式 SVG 单元格血缘依赖图。零外部图片或静态截图。

## 形状与圆角
- 圆角规范：精致日光 SaaS 几何语言：首屏表格窗口外框与核心功能面板采用 16px 圆角，内层卡片与情景按钮采用 10px 圆角，单元格聚焦环与公式胶囊采用 6px 圆角。（规范档位：`lg`）

## 动效语言
- 单元格点击呈现 120ms 即时选中高亮；任一输入参数变动时，所有关联公式单元格闪现 380ms 柔和祖母绿（#0D9473/15）重算脉冲。
- 修改输入或切换情景时，所有行内 SVG 迷你趋势图路径平滑插值（220ms），核心 KPI 摘要采用等宽数字（tabular-nums）平滑更新。
- 克制的协作者在线标识每 5 秒在示例单元格间轻柔切换（开启 prefers-reduced-motion 或用户正在输入时自动暂停）。
- 月付/年付计费切换与模板分类筛选胶囊采用 180ms 顺滑滑块过渡。

## 品牌语气
沉静、澄澈、理性分析且值得信赖——通透日光办公软件质感融合瑞士精密财务排版，零营销噪音。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/realtime-collaborative-spreadsheet-saas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
