---
name: "移动端 AI 闪光灯与胶片滤镜修图应用"
name_en: "Mobile AI Flash Photo Editor App"
rounded: "none"
colors:
  darkroom_obsidian: "#08090B"
  matte_chassis_black: "#0B0C0E"
  anodized_graphite: "#15171C"
  precision_steel: "#242830"
  tungsten_amber: "#F5A524"
  optical_white: "#F4F5F7"
  silver_ash_ink: "#8A909E"
  halation_crimson: "#E84855"
  spectral_cyan: "#38BDF8"
typography:
  app_wordmark_preset_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  tool_labels_sheet_copy: { family: "Inter", weights: [400, 500, 600] }
  ev_readouts_optical_telemetry_recipes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "移动端暗房内部采用 4px 精密栅格（左右外边距 14px、控件间距 10px，所有标签页、预设缩略卡、刻度尺轨道与操作按钮热区不小于 44px）；桌面端工作室舞台采用 48px 留白，双栏排布左侧 360px 场景控制台与居中 402x812px 移动视口画框。"
radius: "桌面端建筑感外框圆角 32px（移动端 <= 640px 下为 0px 全屏贴边），Canvas 画布视口与配方卡 16px，LUT 胶片条缩略图与按钮 10px，胶囊开关 9999px。"
---

# 移动端 AI 闪光灯与胶片滤镜修图应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗房深曜黑** `#08090B` — 桌面端暗房外部背景与画布最深层凹槽
- **哑光机身黑** `#0B0C0E` — 移动端应用主外壳底色与内嵌控制托盘
- **阳极氧化石墨** `#15171C` — 抬升预设卡片、配方列表卡、直方图视窗与底部抽屉表面
- **精密钢灰线** `#242830` — 1px 细边框、刻度尺细线与未激活开关轨道
- **钨丝琥珀黄** `#F5A524` — 刻度尺中心指针、选中 LUT 边框、AI 闪光灯指示与主强调色
- **光学纯白** `#F4F5F7` — 主操作标签、当前参数读数与高对比度导出按钮
- **银灰次字色** `#8A909E` — 辅助光学参数、非激活刻度与次级工具标签
- **光晕绯红** `#E84855` — RGB 直方图红色通道曲线、高光溢出告警点与光晕点缀
- **光谱冰青** `#38BDF8` — RGB 直方图蓝色通道曲线与冷色温钨丝平衡标记

## 字体排版
- **应用标志与胶卷标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **工具标签与抽屉说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **曝光读数、光学遥测与配方代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：移动端暗房内部采用 4px 精密栅格（左右外边距 14px、控件间距 10px，所有标签页、预设缩略卡、刻度尺轨道与操作按钮热区不小于 44px）；桌面端工作室舞台采用 48px 留白，双栏排布左侧 360px 场景控制台与居中 402x812px 移动视口画框。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 离线 HTML5 Canvas 与内联 SVG 渲染，零外部图片文件：三套程序化绘制的 4:5 摄影构图（「粗野中庭」「夜雨闪光」「陶影静物」），搭配实时生成的 LUT 胶片缩略图与实时 RGB/亮度直方图可视化。

## 形状与圆角
- 圆角规范：桌面端建筑感外框圆角 32px（移动端 <= 640px 下为 0px 全屏贴边），Canvas 画布视口与配方卡 16px，LUT 胶片条缩略图与按钮 10px，胶囊开关 9999px。（规范档位：`none`）

## 动效语言
- 拖拽刻度尺滑杆时通过 requestAnimationFrame 合并渲染实现 60fps 实时 Canvas 像素重算
- 横向可拖动精密刻度轨道配合固定的钨丝琥珀中心指针，每跨过整数步进触发 Web Audio 轻脆机械咔哒声
- 零延迟长按原图对比（按住指针或空格键瞬间切换至未调色源画布并显示「RAW 原图」标牌）
- 可在 Canvas 视口上顺滑拖动的垂直分屏对比分割线与圆柄
- 实时 RGB 直方图曲线随像素变化同步流畅刷新，无掉帧卡顿
- 上滑式配方与导出底部抽屉（240ms cubic-bezier(0.22, 1, 0.36, 1)）限制在移动视口内展开，遵守 prefers-reduced-motion

## 品牌语气
充满触感的工业光学仪器精密感——哑光暗房克制美学、锐利细刻度线、简明摄影术语，杜绝营销空话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-ai-flash-photo-editor-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
