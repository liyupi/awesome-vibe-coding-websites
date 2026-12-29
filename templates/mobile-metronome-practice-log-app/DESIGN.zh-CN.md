---
name: "移动端节拍器与练琴日志应用"
name_en: "Mobile Metronome & Practice Log App"
rounded: "full"
colors:
  anodized_obsidian_chassis: "#0B0D11"
  machined_graphite_panel: "#141820"
  knurled_steel_bevel: "#252D3D"
  matte_chalk_ink: "#F3F5F8"
  brushed_titanium_muted: "#8B95A8"
  signal_amber_pulse: "#FF9F1C"
  oscilloscope_cyan: "#22D3EE"
  downbeat_crimson_flash: "#F43F5E"
typography:
  app_headings_drill_titles_and_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_helper_captions_and_filter_pills: { family: "Inter", weights: [400, 500, 600] }
  large_bpm_readout_time_signatures_step_counters_ramp_telemetry_and_chart_numbers: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "在 390px 移动端视口内遵循严谨的 4px 工业栅格：16px 屏幕左右边距、12px 模块间距、14px 卡片内边距、可按压硬件键配 2px 内凹底影，每个 BPM 步进键、重音按键、点按测速键与底部标签均满足 >=44px 触控面积。桌面端（>640px）采用舒展 40px 视口留白，410px 暗色遥测侧栏与 390px 极简建筑感移动端展示壳之间间隔 52px。"
radius: "硬件模块卡片 20px，音序器步进按键与拍号胶囊 12px，播放控制与细分芯片 9999px，练琴图表柱条与快速记账抽屉 16px，桌面端移动端展示壳外圆角 36px。"
---

# 移动端节拍器与练琴日志应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极氧化黑曜机身** `#0B0D11` — 移动端外壳与桌面端工作台的主暗色工业基底
- **精加工石墨面板** `#141820` — 悬浮硬件模块卡片、音序器按键与底部标签栏表面
- **滚花精钢倒角** `#252D3D` — 精密 1px 硬件接缝、刻度盘细线、内凹按键边框与建筑感展示外框
- **哑光粉笔白** `#F3F5F8` — 高对比等宽 BPM 读数、主标题与激活态控件图标
- **拉丝钛灰** `#8B95A8` — 次级标签、速度术语标注、小节计数器与未激活底部图标
- **信号琥珀脉冲** `#FF9F1C` — 核心发光主色，用于节拍脉冲光环、重音 LED、激活主开关与提速阶梯曲线
- **示波器青** `#22D3EE` — 次级仪器亮色，用于复节奏副声部轨道、细分指示灯与达标练琴柱条
- **强拍绯红闪灯** `#F43F5E` — 第一拍峰值闪烁指示、停止按键激活态与强重音步进按键

## 字体排版
- **应用标题、训练项目名与区块标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文说明、辅助提示与筛选胶囊** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **大号 BPM 读数、拍号、步进计数、提速遥测与图表数据** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 390px 移动端视口内遵循严谨的 4px 工业栅格：16px 屏幕左右边距、12px 模块间距、14px 卡片内边距、可按压硬件键配 2px 内凹底影，每个 BPM 步进键、重音按键、点按测速键与底部标签均满足 >=44px 触控面积。桌面端（>640px）采用舒展 40px 视口留白，410px 暗色遥测侧栏与 390px 极简建筑感移动端展示壳之间间隔 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的工业矢量仪器与 Lucide 图标，零外部图片请求。包含 60 刻度精密圆形 SVG 节拍脉冲盘、连接主副声部节点的双轨 SVG 复节奏几何转盘、SVG 阶梯式 BPM 提速进度曲线图，以及带虚线目标基准线的 7 日练琴时长 SVG 柱状图。

## 形状与圆角
- 圆角规范：硬件模块卡片 20px，音序器步进按键与拍号胶囊 12px，播放控制与细分芯片 9999px，练琴图表柱条与快速记账抽屉 16px，桌面端移动端展示壳外圆角 36px。（规范档位：`full`）

## 动效语言
- 每一次节拍触发都会在 SVG 节拍脉冲环上激发利落的 160ms 径向光晕扩散（第一拍呈绯红/琥珀峰值，常规拍呈琥珀光，细分拍呈青色微闪）。
- 按压音序器按键、点按测速键或 BPM 步进键时，在 110ms 内呈现 1.5px 下沉位移与内凹投影压缩的机械段落触感。
- 复节奏页面中双层同心 SVG 相位指针以 60fps 与 Web Audio 引擎同步匀速扫掠，每次主副节拍击中时点亮对应几何多边形顶点。
- 切换底部标签页时以 180ms cubic-bezier(0.22, 1, 0.36, 1) 柔和交叉淡入切换，零布局抖动。
- 所有视觉脉冲与连续扫掠动画均遵循 prefers-reduced-motion: reduce，降级为利落清晰的即时状态高亮。

## 品牌语气
精密、切削感、工业美学、录音棚级专业气质，宛如一台阳极氧化哑光质感的掌上硬件节奏机。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-metronome-practice-log-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
