---
name: "复古黄铜滚筒地震仪实验室"
name_en: "Analog Seismograph Drum Recorder Lab"
rounded: "full"
colors:
  cast_iron_bench: "#151311"
  anodized_chassis: "#211D19"
  brushed_brass: "#C89A4B"
  burnished_brass_highlight: "#E8C97E"
  archival_drum_paper: "#F5ECDC"
  millimeter_grid_ochre: "#D8B998"
  capillary_crimson_ink: "#B91C1C"
  ivory_engraving: "#EFE7D8"
typography:
  engraved_brass_nameplate_archival_headings: { family: "Playfair Display", weights: [600, 700] }
  control_labels_mercalli_descriptions_guide_notes: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  telemetry_counters_arrival_deltas_calibration_scales: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "桌面端（1440×900）居中排布最大宽度 1360px、外边距 20px–28px 的完整仪器机箱，首屏完整呈现铭牌、旋转滚筒与主控旋钮；移动端（390×844）紧凑堆叠为 12px–16px 间距功能舱，触控目标 >=44px 且零横向溢出。"
radius: "精密机加工圆角：凹陷铸铁舱室 4px，外层黄铜边框 8px，圆形旋钮、铆钉与状态指示灯采用 9999px。"
---

# 复古黄铜滚筒地震仪实验室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **铸铁实验台黑** `#151311` — 主深色实验室底座与凹陷机械外框底色
- **阳极氧化机箱棕黑** `#211D19` — 仪器控制舱、麦加利烈度台账槽与旋钮凹座表面
- **拉丝古董黄铜** `#C89A4B` — 核心金属强调色，用于滚花旋钮、铆接铭牌、滚筒端盖与仪表外圈
- **抛光黄铜高光** `#E8C97E` — 旋钮倒角高光、精刻刻度线与激活态机械指示环
- **档案滚筒米纸** `#F5ECDC` — 明亮温润的旋转记录纸筒表面，叠加顶部与底部柱面明暗渐变
- **毫米刻度赭石** `#D8B998` — 直接绘制在旋转滚筒画布上的 1mm 与 5mm 精密时间格栅线
- **毛细猩红墨水** `#B91C1C` — 实时记录笔波形墨迹、工作红宝石指示灯、电木冲击柱塞与峰值标记
- **象牙铭刻白** `#EFE7D8` — 高对比度衬线主标题、面板铭刻说明与等宽遥测数字

## 字体排版
- **铭刻黄铜铭牌与档案标题** — Playfair Display（OFL），字重 600/700。请自托管字体文件。
- **控制台标签、麦加利说明与操作指南** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **遥测计数器、波至时差与校准标尺** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端（1440×900）居中排布最大宽度 1360px、外边距 20px–28px 的完整仪器机箱，首屏完整呈现铭牌、旋转滚筒与主控旋钮；移动端（390×844）紧凑堆叠为 12px–16px 间距功能舱，触控目标 >=44px 且零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的博物馆级科学仪器：采用 HTML5 Canvas2D 绘制旋转档案纸筒、柱面光影、猩红毛细墨水曲线及高 DPI PNG 导出器，辅以自定义 SVG 滚花黄铜旋钮、六角螺钉、检流计指针、地壳断层剖面与 Lucide 图标。

## 形状与圆角
- 圆角规范：精密机加工圆角：凹陷铸铁舱室 4px，外层黄铜边框 8px，圆形旋钮、铆钉与状态指示灯采用 9999px。（规范档位：`full`）

## 动效语言
- 60fps Canvas2D 旋转滚筒走纸动画，搭配连续阻尼谐振记录笔偏转与旋转黄铜端盖齿轮高光掠动。
- 物理级弹簧阻尼反馈（cubic-bezier(0.34, 1.56, 0.64, 1)），应用于电木冲击柱塞按压、机械拨杆与旋钮棘轮定位。
- 点击纸筒触发微震产生径向震波涟漪，地壳剖面同步扩散 P/S 波前弧线，在 prefers-reduced-motion 下平滑降级为清晰静态步进。

## 品牌语气
博物馆级机电精密感、温润触感交互、档案级清晰度与科学权威性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/analog-seismograph-drum-recorder-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
