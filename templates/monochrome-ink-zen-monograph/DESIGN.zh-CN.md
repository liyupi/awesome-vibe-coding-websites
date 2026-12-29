---
name: "零色相极简黑白建筑摄影专著社"
name_en: "Monochrome Ink Zen Monograph"
rounded: "none"
colors:
  zone_x_pure_gallery_white: "#FFFFFF"
  zone_ix_archival_mist: "#F4F4F4"
  zone_viii_hairline_silver: "#E5E5E5"
  zone_v_calibrated_mid_gray: "#737373"
  zone_iii_graphite_ink: "#525252"
  zone_ii_deep_charcoal: "#262626"
  zone_0_obsidian_ink: "#0A0A0A"
  zone_viii_platinum_mat: "#EBEBEB"
typography:
  editorial_monograph_display_serif: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  swiss_grid_headings_body_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  zone_telemetry_plate_indices: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 max-w-[1280px] 容器内恪守严格的瑞士编排 12 列数学网格，以锐利 1px #E5E5E5 发丝线区隔，配 24px–36px 克制图版内边距与 72px–96px 桌面端纵向节律（390px 移动端 48px）。"
radius: "纯粹建筑极零圆角几何：利落 0px 展陈图版与发丝网格框架、锐利 2px 控制按钮与印相版本标签，严禁膨松圆角或柔和投影。"
---

# 零色相极简黑白建筑摄影专著社 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **X 区纯画廊白** `#FFFFFF` — 主极净纸基画廊画布，放大呼吸留白与锐利光学对比
- **IX 区典藏薄雾灰** `#F4F4F4` — 暗房工作台底面、图版装裱卡纸与收尾专著尾注带
- **VIII 区发丝银灰** `#E5E5E5` — 精密 1px 瑞士建筑网格线、图版画框与直方图坐标轴
- **V 区校准中灰** `#737373` — 18% 标准中灰光学标尺、区域刻度注记与沉静建筑图注
- **III 区石墨墨灰** `#525252` — 易读次级编排随笔、暗房曝光笔记与印相说明（在 #FFFFFF 上达 WCAG AA+）
- **II 区深炭黑** `#262626` — 次按钮填充、下沉影调曲线画台与副标题墨色
- **0 区曜石纯墨** `#0A0A0A` — 最高对比展示排版、主实心按钮填充、激活区指示与锐利 D-max 暗影（在 #FFFFFF 上达 WCAG AAA）
- **VIII+ 区铂金卡纸** `#EBEBEB` — 克制悬停表面抬升与印相版本切换凹槽

## 字体排版
- **编排专著展示衬线体** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **瑞士网格标题与正文体** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **区域遥测与图版索引等宽体** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内恪守严格的瑞士编排 12 列数学网格，以锐利 1px #E5E5E5 发丝线区隔，配 24px–36px 克制图版内边距与 72px–96px 桌面端纵向节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的零色相建筑摄影：4 幅程序化 HTML5 Canvas 单色光影建筑图版（悬挑采光井、巨构柱廊、螺旋楼梯明暗、禅意障子庭院）带像素级区域曝光重映射、确定性银盐颗粒、实时 SVG 感光曲线与直方图以及 3 幅瑞士网格单色设计图解——零外部照片、零彩色像素、零付费生图。

## 形状与圆角
- 圆角规范：纯粹建筑极零圆角几何：利落 0px 展陈图版与发丝网格框架、锐利 2px 控制按钮与印相版本标签，严禁膨松圆角或柔和投影。（规范档位：`none`）

## 动效语言
- 精准克制的 240ms cubic-bezier(0.2, 0, 0, 1) 影调切换，驱动区域色阶选择、相纸表面切换与图版重绘。
- 访客调节曝光 EV、相纸反差号数与银盐颗粒时，实时执行 Canvas 像素影调重映射，并同步刷新锐利 SVG 贝塞尔特性曲线与十区明度直方图。
- 开启快门音效后，切换图版或导出印样时通过 Web Audio API 响起克制静谧的机械旁轴快门轻响。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并严格尊重 prefers-reduced-motion。

## 品牌语气
克制、禅静、光学精确且如美术馆阅览室般沉着——立足暗房感光测定、Zone 0–X 明度刻度、建筑采光几何与瑞士网格静默美感，严禁出现任何公历年份或日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/monochrome-ink-zen-monograph · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
