---
name: "热成像红外热浪揭示转场动效"
name_en: "Thermal Heatwave Reveal Transition"
rounded: "none"
colors:
  deep_ultraviolet_void: "#07061A"
  ultraviolet_indigo_base: "#2E1065"
  ironbow_plasma_magenta: "#C026D3"
  thermal_ember_orange: "#F97316"
  incandescent_peak_yellow: "#FEF08A"
  optical_chalk_white: "#F8FAFC"
  reticle_dark_scrim: "#0F0C24"
  sensor_lavender_gray: "#A5A3C6"
typography:
  centered_display_lettering_thermal_lock_342_6_k: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_labels_palette_chips_capsule_controls: { family: "Inter", weights: [400, 500, 600] }
  calibrated_kelvin_scale_readouts_290_k_360_k_mode_pill_scan_mode_peak_signal_reticle_telemetry_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 深紫外（#07061A）画布，零滚动与常驻工具栏。1440x900 桌面端核心 Ironbow 热晕托举居中主标与模式胶囊，右侧留白设 18px 宽纵置开尔文温标柱（远离右下角胶囊）；390x844 竖屏移动端主标折行并配下方横置开尔文条（胶囊上方预留 >= 76px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "0px 锐利光学瞄准角括号与温标刻度条；模式状态胶囊与右下角悬浮胶囊 999px；控制/导出弹层 14px；预设与输入框 8px。"
---

# 热成像红外热浪揭示转场动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深紫外虚空底** `#07061A` — 全出血 100dvh 低温红外传感器底幕，烘托绚丽炽热的伪彩色热晕
- **紫外靛蓝冷晕** `#2E1065` — Ironbow 外圈低温热谱晕层与深邃外围等温轮廓带
- **铁红等离子洋红** `#C026D3` — 中温段伪彩色红外谱带与向外涟漪扩散的同心热浪轮廓
- **炽热余烬橙** `#F97316` — 高能中核红外热羽与右侧开尔文温标动态游标指针
- **白炽峰值暖黄** `#FEF08A` — 最高温热晕核心、峰值等温线微闪高光与激活胶囊填充
- **光学粉白字墨** `#F8FAFC` — 锐利 THERMAL LOCK · 342.6 K 展示大字、光学瞄准角括号与温标刻度
- **瞄准框暗幕玻璃** `#0F0C24` — 高对比状态胶囊与右下角悬浮操作胶囊背后的半透明深紫磨砂层
- **传感器薰衣灰** `#A5A3C6` — 次级瞄准轴刻度、发射率遥测与弹层标签文字

## 字体排版
- **居中展示主字标（THERMAL LOCK · 342.6 K）** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控制弹层标签、色板芯片与胶囊控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **校准开尔文温标读数、模式胶囊、瞄准遥测与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 深紫外（#07061A）画布，零滚动与常驻工具栏。1440x900 桌面端核心 Ironbow 热晕托举居中主标与模式胶囊，右侧留白设 18px 宽纵置开尔文温标柱（远离右下角胶囊）；390x844 竖屏移动端主标折行并配下方横置开尔文条（胶囊上方预留 >= 76px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D FLIR Ironbow 伪彩色红外热场：多谐波热晕、发光等温轮廓波纹、瞄准角括号、纵置开尔文温标柱与微扫描线。零外部视频或仪器商标。

## 形状与圆角
- 圆角规范：0px 锐利光学瞄准角括号与温标刻度条；模式状态胶囊与右下角悬浮胶囊 999px；控制/导出弹层 14px；预设与输入框 8px。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 renderThermalFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)。
- 关键第 0 帧即刻炽热绽放（0.00s–1.20s）：t = 0.00s 时 Ironbow 热晕、等温轮廓、THERMAL LOCK · 342.6 K 字标、SCAN MODE 与开尔文温标柱均已清晰醒目。
- 扫描热波扩散（0.00s–2.80s）：水平红外扫描线扫过瞄准框，6 道发光等温波纹向外扩散并带动温标游标攀升至 342.6 K。
- 热浪达峰与信号锁相（2.80s–5.30s）：t = 3.00s 遥测胶囊闪锁切换为 PEAK SIGNAL，白炽热冲击波峰扩散并同步可选声呐脉冲音效。
- 平衡呼气与无痕回环（5.30s–7.50s）：外圈等温波散入边际后平滑回归 t = 0.00s；遵循 prefers-reduced-motion: reduce 时静停于 t = 3.80s。

## 品牌语气
高精密红外光学仪器美学——深邃紫外虚空、炽烈 Ironbow 紫红/炽橙/白炽黄热羽、清晰等温轮廓波纹以及严谨克制的科学遥测排印。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/thermal-heatwave-reveal-transition · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
