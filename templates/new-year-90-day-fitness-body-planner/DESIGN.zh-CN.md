---
name: "新年 90 天健身塑形计划器"
name_en: "New Year 90-Day Fitness Body Planner"
rounded: "full"
colors:
  iron_obsidian: "#0B0C0E"
  machined_charcoal: "#14161A"
  knurled_steel: "#1C1F25"
  signal_orange: "#FF5A1F"
  tactical_teal: "#14B8A6"
  tungsten_amber: "#EAB308"
  titanium_white: "#F3F4F6"
  alloy_muted: "#9CA3AF"
  steel_hairline: "#262A32"
typography:
  athletic_display_headings_uppercase_module_titles_and_large_kpi_figures: { family: "Barlow Condensed", weights: [600, 700, 800] }
  interface_controls_exercise_lists_nutrition_cues_and_body_copy: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  telemetry_readouts_kcal_macro_grams_load_rep_inputs_week_tags_and_chart_axes: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "紧凑的战术仪器网格：最大内容宽度 1360px，桌面端左右内边距 24px（移动端 16px），面板内边距 20px–24px，模块栅格间距 16px，核心训练仪表区块间垂直间距 28px–36px。"
radius: "利落的机加工工业倒角：主仪表卡片 10px，输入框、训练日标签与操作按钮 6px，组次打卡印章与中周期标签 4px，仅状态圆点与滑块圆柄使用 9999px。"
---

# 新年 90 天健身塑形计划器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜铁基底** `#0B0C0E` — 全屏哑光暗色工业风应用主画布
- **精工炭灰** `#14161A` — 模块化仪表盘面板、计算器卡片、训练执行舱与图表外壳
- **滚花枪钢** `#1C1F25` — 内凹数值输入槽、未激活分化/训练日标签、未打卡组次方章与表格条纹
- **信号橙** `#FF5A1F` — 主战术 CTA 按钮、已打卡组次印章、体重变化曲线与脂肪/热量环（实心橙底搭配 #0B0C0E 深色文字）
- **战术青** `#14B8A6` — 首屏辅助强色、蛋白质宏量分配、腰围变化趋势曲线与渐进超负荷角标
- **钨金琥珀** `#EAB308` — 碳水化合物宏量色带、计划减载周标识（W04/W08/W12）与突破里程碑高亮
- **钛白主字** `#F3F4F6` — 压缩工业风大标题、核心等宽指标数字与激活标签
- **合金次灰** `#9CA3AF` — 辅助标签、动作要领提示、图表刻度与表单说明
- **钢丝细线** `#262A32` — 1px 精加工面板边框、十字准星网格线与台账分割线

## 字体排版
- **运动压缩大标题、大写模块标头与大号 KPI 数字** — Barlow Condensed（OFL），字重 600/700/800。请自托管字体文件。
- **界面控件、动作列表、营养说明与常规文案** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **遥测读数、热量/宏量克数、负重/次数输入、周次标签与图表坐标轴** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：紧凑的战术仪器网格：最大内容宽度 1360px，桌面端左右内边距 24px（移动端 16px），面板内边距 20px–24px，模块栅格间距 16px，核心训练仪表区块间垂直间距 28px–36px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的精密运动仪表与矢量图标：自定义几何 [BRAND] 六角杠铃片 SVG 徽标、首屏同心 SVG 宏量与周期就绪度仪表、分段式 SVG 宏量分配条、双纵轴 SVG 体重与腰围趋势曲线图、微妙的面板边角对准刻度与工程网格线以及 Lucide 图标，零外部位图。

## 形状与圆角
- 圆角规范：利落的机加工工业倒角：主仪表卡片 10px，输入框、训练日标签与操作按钮 6px，组次打卡印章与中周期标签 4px，仅状态圆点与滑块圆柄使用 9999px。（规范档位：`full`）

## 动效语言
- 组次打卡印章盖章、切换上/下肢或推/拉/腿分化、切换公制/英制单位或选择减脂/重塑/精益增肌预设时，提供干脆的机械触感回弹（140ms–200ms cubic-bezier(0.2, 0.9, 0.3, 1)）。
- 当 TDEE 参数变动时，首屏宏量与就绪度同心圆仪表及水平宏量比例条以 420ms ease-out 平滑插值过渡。
- 悬停或点击双纵轴体重与腰围趋势曲线图时，纵向战术准星与激活数据节点外环平滑跟随。
- 全部区块在初始加载即完整可见，严禁设置隐藏内容的滚动触发透明度门槛；全局遵循 prefers-reduced-motion: reduce。

## 品牌语气
工业感、战术化、循证科学、自律克制、实用至上——摒弃浮夸健身口号，每一项数字皆源于真实运动生理与营养学公式。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-90-day-fitness-body-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
