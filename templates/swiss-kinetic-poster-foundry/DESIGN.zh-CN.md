---
name: "瑞士动态海报排印工坊"
name_en: "Swiss Kinetic Poster Foundry"
rounded: "none"
colors:
  stark_gallery_white: "#FAFAFA"
  exhibition_paper_mist: "#F0F0EE"
  carbon_black_ink: "#0A0A0A"
  klein_cobalt: "#1D4ED8"
  electric_vermilion_orange: "#FF4F00"
  modular_hairline_concrete: "#D4D4D8"
  curatorial_graphite: "#4A4A52"
typography:
  monumental_kinetic_poster_grotesque: { family: "Space Grotesk", weights: [500, 600, 700] }
  swiss_international_grid_headings_body: { family: "Inter", weights: [400, 500, 600, 700, 800, 900] }
  grid_coordinates_schedule_telemetry_mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1320px] 容器内显性展开严格的 12 列瑞士模数网格，以锐利 1px #0A0A0A 与 #D4D4D8 边线区隔，配 20px–32px 模数格内边距与 64px–88px 清晰区块节奏（390px 移动端 44px）。"
radius: "全站所有海报画框、网格单元、排期行、色票与按钮绝对恪守 0px 瑞士国际主义直角几何——零圆润胶囊或柔光模糊。"
---

# 瑞士动态海报排印工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊极净白** `#FAFAFA` — 主高明度建筑展墙画布，最大化凸显动态高饱和色彩冲击与网格清晰度
- **展陈薄雾纸** `#F0F0EE` — 排期表交替底面、编排台控制托盘与页脚收束带
- **炭黑纯墨** `#0A0A0A` — 巨构无衬线海报字体、1px 显性瑞士网格线、主结构色块与 WCAG AAA 标题正文墨色
- **克莱因钴蓝** `#1D4ED8` — 标志性瑞士文化展厅钴蓝，锚定主海报条带、激活网格模块与聚焦标识
- **电光朱红橙** `#FF4F00` — 高能动态强调色，驱动对比海报条带、速度峰值读数与主交互行动块
- **模数发丝灰** `#D4D4D8` — 细腻内层 12 列瑞士参考网格线、海报格分隔线与表格发丝线
- **策展石墨灰** `#4A4A52` — 易读次级策展随笔、展厅排期详情与等宽元数据（在 #FAFAFA 上达 WCAG AA+）

## 字体排版
- **巨构动态海报无衬线体** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **瑞士国际网格标题与正文体** — Inter（OFL），字重 400/500/600/700/800/900。请自托管字体文件。
- **网格坐标与排期遥测等宽体** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 容器内显性展开严格的 12 列瑞士模数网格，以锐利 1px #0A0A0A 与 #D4D4D8 边线区隔，配 20px–32px 模数格内边距与 64px–88px 清晰区块节奏（390px 移动端 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码打造的瑞士动态平面视觉：首屏 6 条带速度响应巨幅模数海报墙、多画幅交互式实时海报网格编排台（含 2x 离线 Canvas PNG 导出）、瑞士四角印刷裁切标记以及 3 幅瑞士动态设计语法 SVG 图解——零外部照片、零付费生图。

## 形状与圆角
- 圆角规范：全站所有海报画框、网格单元、排期行、色票与按钮绝对恪守 0px 瑞士国际主义直角几何——零圆润胶囊或柔光模糊。（规范档位：`none`）

## 动效语言
- 在严格裁切的模数格轨内，持续运行阻尼指针速度与滚动节律驱动的字体条带水平错移及 scaleX 光学拉伸。
- 海报编排台内的配色切换与模数切分采用干脆利落的 180ms cubic-bezier(0.2, 0, 0, 1) 卡位过渡。
- 开启顶栏「动态音效」后，通过 Web Audio API 响起清脆瑞士机械排字节拍轻响。
- 所有区块在首屏加载即完整可见（严禁 opacity: 0 或 clip-path 隐藏陷阱），并在 prefers-reduced-motion 下干脆定格为标志性静态瑞士海报布局。

## 品牌语气
先锋、锐利、建筑感十足且具当代文化格调——立足苏黎世国际主义平面设计清晰秩序、动态空间韵律与克制画廊精准度，严禁出现任何公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/swiss-kinetic-poster-foundry · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
