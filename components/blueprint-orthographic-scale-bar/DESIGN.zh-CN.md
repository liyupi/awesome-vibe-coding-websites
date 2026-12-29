---
name: "建筑蓝图正投影比例尺"
name_en: "Blueprint Orthographic Scale Bar"
rounded: "full"
colors:
  cyanotype_prussian_blue: "#0A2540"
  deep_drafting_plate: "#0D2E50"
  recessed_grid_well: "#081E35"
  chalk_drafting_white: "#F0F7FF"
  cyanotype_line_mist: "#9CC2E5"
  blueprint_hairline_grid: "#1E4B78"
  drafting_mint_cyan: "#5EEAD4"
  caliper_amber_callout: "#FBBF24"
typography:
  drafting_plate_title_primary_span_numbers: { family: "Space Grotesk", weights: [500, 600, 700] }
  unit_toggle_quick_bay_labels_controls_ui: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  orthographic_ratios_1_20_1_250_tabular_mm_ft_dimensions_grid_bubbles_tsx_code: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一块宽 clamp(600px, 56vw, 760px) 的矩形建筑蓝图比例尺与平面图卡尺图板正中置于 #0A2540 普鲁士蓝留白中，含 22px 内边距、220px 平面图视窗与 68px 图解比例尺；390x844 手机端适配 calc(100vw - 24px) 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "2px 锐利建筑制图板转角配精密四角裁切细线；2px 正投影比例与单位切换格；9999px 右下角控制胶囊。"
---

# 建筑蓝图正投影比例尺 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **蓝晒普鲁士蓝** `#0A2540` — 100dvh 均匀纯色建筑蓝图画廊舞台画布
- **深蓝制图底板** `#0D2E50` — 带边框建筑蓝图组件内部图板底面
- **凹嵌网格视窗** `#081E35` — 平面图绘图视窗与比例尺凹槽底色
- **粉白工程细线** `#F0F7FF` — 1px 建筑墙线、可拖拽白色卡尺光标与主等宽尺寸读数（对比度 >12.5:1）
- **蓝晒雾蓝辅助** `#9CC2E5` — 次级标尺刻度、轴号泡文字与未激活比例按钮（对比度 >6.8:1）
- **蓝图坐标细网** `#1E4B78` — 严格局限于图板内部的 1px 正投影坐标细分网格
- **制图薄荷青光** `#5EEAD4` — 激活卡尺跨度高亮标注线、当前比例指示点与实时吸附标
- **基准琥珀标点** `#FBBF24` — 可选零点基准刻度与原点十字准星强调色

## 字体排版
- **图板工程标题与主跨度数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **单位切换、快捷柱跨标签与 Controls 界面** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **正投影比例（1:20-1:250）、等宽 mm/ft 读数、轴号泡与 TSX 代码** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一块宽 clamp(600px, 56vw, 760px) 的矩形建筑蓝图比例尺与平面图卡尺图板正中置于 #0A2540 普鲁士蓝留白中，含 22px 内边距、220px 平面图视窗与 68px 图解比例尺；390x844 手机端适配 calc(100vw - 24px) 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯内联 SVG 1px 正投影展厅平面图、建筑开门弧线、结构轴号泡、分格图解比例尺、工程尺寸标注箭头与 Lucide 矢量图标——零外部图片或 CDN 链接。

## 形状与圆角
- 圆角规范：2px 锐利建筑制图板转角配精密四角裁切细线；2px 正投影比例与单位切换格；9999px 右下角控制胶囊。（规范档位：`full`）

## 动效语言
- 实时卡尺滑动：60fps 零延迟指针跨平面图与标尺同步追踪，伴随动态伸展尺寸箭头与等宽数值实时刷新。
- 比例尺重校准：切换 1:20、1:50、1:100、1:250 时，260ms cubic-bezier(0.22, 1, 0.36, 1) 平滑插值刻度分格与高亮脉冲。
- 轴网快捷吸附：点击「入口柱跨」「主展厅跨度」「全轴贯通」在 280ms 内平滑滑移卡尺至对应结构轴线。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，卡尺吸附与比例刻度瞬时清晰落位。

## 品牌语气
普鲁士蓝晒工艺精密度、1px 粉白细线清晰度、正投影工程纪律与机械刻度触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/blueprint-orthographic-scale-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
