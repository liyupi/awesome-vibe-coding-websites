---
name: "吉他调音器与和弦陪练应用"
name_en: "Mobile Guitar Tuner Chord Coach App"
rounded: "full"
colors:
  anodized_carbon_chassis: "#0C0D10"
  machined_gunmetal_plate: "#15171C"
  recessed_dial_well: "#1D2027"
  signal_strobe_orange: "#FF5A1F"
  lock_in_emerald_led: "#22C55E"
  tungsten_brass_amber: "#F59E0B"
  brushed_silver_ink: "#F3F4F6"
  machined_pewter_ink: "#9CA3AF"
  beveled_seam_border: "#2A2E38"
typography:
  engraved_faceplate_headers_chord_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_presets_drill_guidance: { family: "Inter", weights: [400, 500, 600] }
  pitch_hz_cent_offsets_bpm_counters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "<=640px 移动端采用紧凑硬件操控密度，面板左右内距 14px、模块间距 12px、踩钉与弦钮触控热区 >=44px、阳极底栏高 68px。>640px 桌面端居中排布双栏音频工作台展台（max-w-1160px，栏间距 48px），在 1440x900 视口内完整呈现 396px x 812px 移动端仪器与 420px 场景控制台。"
radius: "倒角工业硬件几何：表盘面板与指板模块 18px、触感踩钉开关与和弦块 12px、滚花调音弦钮与 LED 指示灯 9999px、无品牌桌面展台视口 36px。"
---

# 吉他调音器与和弦陪练应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极碳黑机身** `#0C0D10` — 移动端主仪器外壳与哑光录音室工作台底色
- **铣削枪灰面板** `#15171C` — 抬升调音表盘面板、和弦指板舞台与桌面场景控制台
- **凹陷仪表槽** `#1D2027` — 模拟指针凹槽、未按下实体按键与指板底托
- **信号频闪橙** `#FF5A1F` — 核心触感强调色、模拟音分指针、选中弦钮与按弦指位圆点
- **准音锁定翠绿 LED** `#22C55E` — 零音分准音锁定发光、重拍首拍 LED 与已掌握标记
- **钨丝黄铜琥珀** `#F59E0B` — 缠绕琴弦金属光泽、A4 校准标签与微刻度标注
- **拉丝银白墨** `#F3F4F6` — 镌刻音名大字、BPM 读数与高对比度面板标题
- **机加工锡灰墨** `#9CA3AF` — 音分刻度数值、频率单位后缀与次级指法提示
- **倒角接缝细边** `#2A2E38` — 清晰 1px 工业硬件拼缝、面板倒角与桌面视口框边缘

## 字体排版
- **镌刻面板标题与和弦名** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控件、预设与陪练指引** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **频率 Hz、音分偏差与 BPM 计数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端采用紧凑硬件操控密度，面板左右内距 14px、模块间距 12px、踩钉与弦钮触控热区 >=44px、阳极底栏高 68px。>640px 桌面端居中排布双栏音频工作台展台（max-w-1160px，栏间距 48px），在 1440x900 视口内完整呈现 396px x 812px 移动端仪器与 420px 场景控制台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制视觉且零外部请求：带频闪 LED 的高精度半圆形 SVG 模拟音分表盘、对称非商标几何 3+3 工业吉他琴头 SVG（含震动琴弦与滚花弦钮）、带指位编号与横按弧线的交互式多品 SVG 和弦指板图，以及 Lucide 硬件图标。

## 形状与圆角
- 圆角规范：倒角工业硬件几何：表盘面板与指板模块 18px、触感踩钉开关与和弦块 12px、滚花调音弦钮与 LED 指示灯 9999px、无品牌桌面展台视口 36px。（规范档位：`full`）

## 动效语言
- SVG 模拟音分表盘指针采用弹簧阻尼旋转（cubic-bezier(0.22, 1, 0.36, 1)），顺滑追踪音高偏移并在 ±3 音分内触发 #22C55E 翠绿准音锁定光晕
- 在 6 弦琴头拨弦或在和弦指板扫弦时，被拨动的 SVG 琴弦呈现真实的阻尼横向震动波纹
- LED 节拍频闪条与 Web Audio 节拍器毫秒级同步闪烁（第一拍翠绿重音，其余拍信号橙）
- 弦钮、打拍测速垫与踩钉主开关均具备扎实机械按压反馈（active:translate-y-[1px] active:scale-[0.98]）

## 品牌语气
工业质感、富于机械触感、精确且充满乐感——如同一台 CNC 精密铣削的录音室频闪调音效果器浓缩进掌中硬件仪器。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-guitar-tuner-chord-coach-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
