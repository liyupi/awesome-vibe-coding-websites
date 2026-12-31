---
name: "浏览器正则铁路图可视化调试器"
name_en: "Browser Regex Railroad Visual Debugger"
rounded: "full"
colors:
  obsidian_void: "#06080D"
  instrument_surface: "#0B1018"
  control_slate: "#111927"
  hairline_grid: "#1C2738"
  alabaster_ink: "#EDF2FA"
  steel_slate: "#8B9BB4"
  photonic_cyan: "#22D3EE"
  phosphor_emerald: "#34D399"
  solar_amber: "#F59E0B"
  pulse_magenta: "#F43F8E"
  prism_violet: "#A78BFA"
typography:
  display_headings_modal_titles_and_brand_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_descriptions_badges_and_tables: { family: "Inter", weights: [400, 500, 600] }
  regex_pattern_editor_svg_railroad_node_labels_match_corpus_trace_steps_and_exported_code: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "基于 4px 网格的高密度精密工作台比例：56px 顶部命令栏、52px 正则输入栏、12px 面板间距、14px 卡片内边距、带微弱顶部高光的 1px 极细分隔线。"
radius: "利落的仪器几何圆角：主工作台面板与抽屉 10px，SVG 铁路图字面量/字符类胶囊与按钮 8px，标志位开关与捕获组徽标 6px，状态指示胶囊与起止端点 999px。"
---

# 浏览器正则铁路图可视化调试器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜虚空** `#06080D` — 全视口主背景与 SVG 铁路图画布底色
- **仪器面板** `#0B1018` — 停靠工作台面板、配方抽屉与代码导出弹窗背景
- **控键石板** `#111927` — 交互输入框、分段标签页、悬停态表面与铁路图节点填充色
- **极细格线** `#1C2738` — 1px 结构边框、微点阵画布网格与未激活轨道线
- **雪花墨白** `#EDF2FA` — 主排版文字、正则词元与高对比度节点标签
- **钢青次墨** `#8B9BB4` — 次级标签、遥测计数、行号与元信息
- **光子青** `#22D3EE` — 品牌主强调色、激活贝塞尔轨道流、主 CTA 按钮及捕获组 1
- **磷光翠** `#34D399` — 字面量字符节点、匹配文本高亮、安全 O(n) ReDoS 结论及捕获组 2
- **曜琥珀** `#F59E0B` — 量词回环弧线、字符类徽标、警惕 O(n^2) 提示及捕获组 3
- **脉冲品红** `#F43F8E` — 捕获组虚线框、高危 ReDoS 风险节点、语法错误提示及捕获组 4
- **棱镜紫** `#A78BFA` — 环视断言、边界锚点、反向引用及捕获组 5

## 字体排版
- **展示标题、弹窗标题与品牌标识** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件、说明文字、徽标与表格** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **正则表达式编辑器、SVG 铁路图节点标签、匹配语料、执行轨迹与导出代码** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：基于 4px 网格的高密度精密工作台比例：56px 顶部命令栏、52px 正则输入栏、12px 面板间距、14px 卡片内边距、带微弱顶部高光的 1px 极细分隔线。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制矢量工艺：自定义内联 SVG 双轨交汇品牌徽标、基于精密微点阵坐标网动态计算的交互式 SVG 铁路语法图、实时 SVG ReDoS 径向风险仪表盘与步数增长折线迷你图，以及 Lucide 矢量图标。零位图照片或外部资源。

## 形状与圆角
- 圆角规范：利落的仪器几何圆角：主工作台面板与抽屉 10px，SVG 铁路图字面量/字符类胶囊与按钮 8px，标志位开关与捕获组徽标 6px，状态指示胶囊与起止端点 999px。（规范档位：`full`）

## 动效语言
- 悬停节点或步进执行轨迹时，激活的 SVG 铁路轨道播放细腻的光子青流动虚线脉冲。
- 双向词元高亮、抽屉滑出与 ReDoS 仪表弧线插值采用流畅的 cubic-bezier(0.22, 1, 0.36, 1) 180ms 过渡。
- 工具栏胶囊、标志位开关与轨迹步进按钮具备 98% 缩放按压阻尼感，并可搭配柔和的 Web Audio 机械滴答音效。
- 完整响应 prefers-reduced-motion，开启后关闭轨道脉冲动画并将过渡收敛为干脆的即时状态切换。

## 品牌语气
精密光学仪器风格——利落、工程化、专注，在高信息密度下依然沉稳克制，杜绝营销空话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-regex-visual-railroad-debugger · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
