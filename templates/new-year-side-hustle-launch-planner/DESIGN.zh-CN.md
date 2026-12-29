---
name: "新年副业启动计划器"
name_en: "New Year Side Hustle Launch Planner"
rounded: "full"
colors:
  obsidian_base: "#07090D"
  carbon_panel: "#0E121A"
  graphite_recessed: "#151B26"
  volt_lime: "#C8FF2E"
  signal_cyan: "#22D3EE"
  warm_amber: "#F59E0B"
  chalk_primary: "#F1F5F9"
  steel_secondary: "#94A3B8"
  hairline_border: "#1E2736"
typography:
  display_headings_and_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_copy_checklists_and_labels: { family: "Inter", weights: [400, 500, 600] }
  kpi_numbers_week_indices_funnel_math_and_code_markdown_preview: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "紧凑的建筑级 SaaS 网格：最大内容宽度 1360px，桌面端左右内边距 24px（移动端 16px），卡片内边距 20px–24px，Bento 栅格间距 16px，核心功能模块间垂直间距 28px–36px。"
radius: "利落的工程几何圆角：主工作区卡片 12px，输入框、甘特条与按钮 8px，状态徽章与筛选胶囊 6px，仅微型状态圆点与滑块手柄使用 9999px 全圆角。"
---

# 新年副业启动计划器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石基底** `#07090D` — 应用全屏主画布背景
- **碳素面板** `#0E121A` — 抬升式 Bento 卡片、甘特容器、计算器控制台与台账面板
- **石墨凹槽** `#151B26` — 输入框底槽、未激活胶囊轨道、表格斑马纹与弹窗内嵌区
- **电光青柠** `#C8FF2E` — 主操作 CTA 按钮、已完成里程碑条、MRR 增长曲线与主遥测环（搭配 #07090D 深色文字）
- **信号青** `#22D3EE` — 首屏辅助强色、进行中甘特条、当前冲刺周标线、漏斗流转连线与新增客户柱状序列
- **暖琥珀** `#F59E0B` — 受阻/高风险里程碑预警、流失率拖拽提示与高杠杆标签徽章
- **粉笔白** `#F1F5F9` — 主标题、等宽 KPI 核心数字与激活导航文字
- **钢灰次文** `#94A3B8` — 辅助标签、说明提示、坐标轴刻度与表格元信息
- **细线边框** `#1E2736` — 利落的 1px 建筑感卡片边框、甘特网格线与区块分隔线

## 字体排版
- **展示标题与区块大标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面文案、任务清单与常规标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **KPI 数字、周次编号、漏斗算式与 Markdown 预览** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：紧凑的建筑级 SaaS 网格：最大内容宽度 1360px，桌面端左右内边距 24px（移动端 16px），卡片内边距 20px–24px，Bento 栅格间距 16px，核心功能模块间垂直间距 28px–36px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的精密矢量图形与图标：自定义几何 [BRAND] SVG 徽标、双环 SVG 启动就绪度仪表盘、4 阶段渐收式 SVG 逆向 MRR 漏斗图、响应式双序列 SVG 营收与客户趋势图、微妙的点阵遥测背景纹理与清晰 Lucide 图标。不使用外部位图照片或图库素材。

## 形状与圆角
- 圆角规范：利落的工程几何圆角：主工作区卡片 12px，输入框、甘特条与按钮 8px，状态徽章与筛选胶囊 6px，仅微型状态圆点与滑块手柄使用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 里程碑状态切换、复选框勾选、预设切换与滑块调节采用清脆的触感微交互（150ms–220ms cubic-bezier(0.22, 1, 0.36, 1)）。
- 每当数据发生变化时，首屏双环就绪度仪表盘与 SVG 累计 MRR 曲线执行顺滑的 stroke-dashoffset 过渡动画（450ms ease-out）。
- 12 周甘特时间线内当前冲刺周的纵向标线附带细腻的脉冲光晕提示。
- 所有内容在挂载时即刻可见，严禁任何导致区域空白的滚动隐藏透明度陷阱；严格遵循 prefers-reduced-motion: reduce，开启减少动态效果时关闭过渡动画与脉冲光晕。

## 品牌语气
建筑感、克制利落、务实高效、遥测数据驱动、贴近实战创始人视角——零鸡汤口号、零空洞修辞，每一项数字皆可执行。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-side-hustle-launch-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
