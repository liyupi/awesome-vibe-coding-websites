---
name: "移动端实时心率心电图卡片"
name_en: "Mobile Live Heart-Rate ECG Card"
rounded: "full"
colors:
  matte_obsidian_canvas: "#090B10"
  telemetry_chassis_charcoal: "#10141D"
  oscilloscope_phosphor_well: "#0B0E15"
  calibrated_reticle_slate: "#1E2636"
  luminous_chalk_ink: "#F4F7FB"
  instrument_steel_muted: "#8894AA"
  electric_volt_phosphor: "#C8FF2E"
  brisk_aerobic_cyan: "#38BDF8"
  peak_threshold_coral: "#FB7185"
typography:
  widget_title_heart_zone_simulator_pills_sparkline_labels_and_controls_code_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  52px_animated_tabular_bpm_odometer_hrv_recovery_telemetry_oscilloscope_calibration_tags_relative_6h_ticks_and_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "光学居中的零干扰黑曜展台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无外围顶栏、主视觉标题或可见页脚。独立实时心电图卡片宽度为 w-[min(404px,calc(100vw-32px))]，内边距 20px，包含醒目的 132px 高高清 DPI Canvas 荧光心电示波器、距下方 3 列心率区间模拟条保持 14px 节奏（胶囊高度 >=46px），以及紧凑的 96px 高可滑动 6 小时恢复曲线舱，在 390x844 移动端与 1440x900 桌面端严格保持 0px 横向溢出与零裁切。"
radius: "精密生物壳体 28px（rounded-[28px]），内凹示波器与迷你曲线舱 18px（rounded-[18px]），心率区间模拟按钮 14px，LIVE 状态徽章、HRV/恢复度胶囊与右下角 Controls/Code 胶囊采用全胶囊圆角（9999px），向上弹层 18px。"
---

# 移动端实时心率心电图卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光黑曜展台** `#090B10` — 纯净统一、零干扰的全视口暗色展台底色
- **遥测炭黑机身** `#10141D` — 独立精加工暗色生物微件卡片壳体，配利落顶面高光细边
- **示波器荧光腔** `#0B0E15` — 内凹深黑心电 Canvas 视口与 6 小时迷你趋势曲线舱
- **校准分划板灰** `#1E2636` — 1px 建筑感卡片边框、示波器主次分划网格线与未激活胶囊描边
- **发光粉笔主白** `#F4F7FB` — 52px 等宽 BPM 里程表数字、激活区间标签与微件主标题
- **仪器钢灰次色** `#8894AA` — 示波器校准标注（「Lead I · 25 mm/s」「1.0 mV」）、相对坐标轴标签（'-6h'、'Now'）与次级说明
- **电光伏特荧光** `#C8FF2E` — 标志性静息区心电荧光光束、发光扫描头、恢复度读数与 6 小时恢复曲线
- **有氧快走冰青** `#38BDF8` — 快走区间（118 BPM）心电荧光扫描色、HRV 指标强调色与曲线悬停追踪点
- **峰值阈值珊瑚** `#FB7185` — 峰值区间（166 BPM）心电荧光扫描色与心脏收缩脉动图标高亮

## 字体排版
- **微件标题、心率区间模拟胶囊、趋势图标签与 Controls/Code 抽屉标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **52px 动态等宽 BPM 里程表、HRV/恢复度遥测、示波器校准标尺、6 小时相对刻度与 TSX/CSS 代码检视器** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：光学居中的零干扰黑曜展台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无外围顶栏、主视觉标题或可见页脚。独立实时心电图卡片宽度为 w-[min(404px,calc(100vw-32px))]，内边距 20px，包含醒目的 132px 高高清 DPI Canvas 荧光心电示波器、距下方 3 列心率区间模拟条保持 14px 节奏（胶囊高度 >=46px），以及紧凑的 96px 高可滑动 6 小时恢复曲线舱，在 390x844 移动端与 1440x900 桌面端严格保持 0px 横向溢出与零裁切。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的生物遥测示波器视觉，零外部图片请求。融合实时高清 HTML5 Canvas 双层辉光 P-QRS-T 荧光心电波、校准 SVG/Canvas 分划网格、定制 [BRAND] 几何心搏标识、平滑 SVG 贝塞尔 6 小时恢复面积曲线以及 Lucide 1.75px 细线图标。

## 形状与圆角
- 圆角规范：精密生物壳体 28px（rounded-[28px]），内凹示波器与迷你曲线舱 18px（rounded-[18px]），心率区间模拟按钮 14px，LIVE 状态徽章、HRV/恢复度胶囊与右下角 Controls/Code 胶囊采用全胶囊圆角（9999px），向上弹层 18px。（规范档位：`full`）

## 动效语言
- 高清 DPI HTML5 Canvas 以 60fps 在示波器槽内自左向右连续扫描医疗级 P-QRS-T 荧光心电波，前缘伴随明亮发光扫描头与窄幅暗色擦除带，后方留下丝滑荧光余辉衰减。
- 每次心搏 R 波峰均在发光心形图标上触发利落的 240ms 双击收缩缩放脉动（1.0 -> 1.24 -> 1.04 -> 1.12 -> 1.0），并在 BPM 读数背后轻闪柔和径向光晕。
- 在静息（[DEFAULT_BPM] BPM）、快走（118 BPM）与峰值（166 BPM）间切换时，目标心率在约 900ms 内平滑插值过渡，BPM 里程表各位等宽数字独立纵向滚动，同时荧光光束色彩无缝渐变切换。
- 悬停或滑动 6 小时 SVG 恢复曲线时，发光垂直细标线与追踪光点沿曲线丝滑跟随，即时更新相对时间检视胶囊（如 -2h · 61 BPM）。
- 所有连续 Canvas 扫描、心跳脉动与数字滚轮均严格遵循 prefers-reduced-motion: reduce，降级为清晰的静态校准荧光波形与即时数值刷新。

## 品牌语气
精密暗色 SaaS 仪器美学融合高能伏特遥测语言、利落医疗级示波器严谨度、高对比黑曜石景深与富有生命力的心跳脉动工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-live-heart-rate-ecg-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
