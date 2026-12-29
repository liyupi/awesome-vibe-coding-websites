---
name: "新拟态柔光音频控制台标本"
name_en: "Neumorphism Soft Audio Console Specimen"
rounded: "full"
colors:
  cool_porcelain_ground: "#E8ECF2"
  specular_rim_highlight: "#FFFFFF"
  cast_porcelain_shadow: "#C5CDD9"
  recessed_groove_well: "#DCE2EC"
  deep_slate_charcoal: "#1E293B"
  muted_graphite_ink: "#475569"
  recessed_emerald_led: "#10B981"
  warm_amber_led: "#D97706"
  acoustic_cobalt_trace: "#3B82F6"
typography:
  soft_geometric_display_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  calm_tactile_ui_body: { family: "DM Sans", weights: [400, 500, 600] }
  decibel_climate_css_token_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 居中容器内保持宽裕的陶瓷工作室节奏，为双投影留足呼吸空间（最小 20px–28px 间距，防止对向阴影裁剪或碰撞），控制台卡片内边距 24px–36px，桌面端区块间距 64px–88px（390px 移动端 44px）。"
radius: "柔润模塑工业几何：28px–32px 外层控制台机身（rounded-[28px]）、20px 微凹模块槽腔、9999px 圆形旋钮与柔凹开关胶囊。"
---

# 新拟态柔光音频控制台标本 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冷瓷哑光底** `#E8ECF2` — 经过校准的单色哑光陶瓷基底，贯通画布、凸起面板与触感按键
- **镜面边缘高光** `#FFFFFF` — 锐利通透的左上角方向光挤出高光，塑造实体凸起倒角与凹槽边缘反光
- **柔瓷投影灰** `#C5CDD9` — 经精准校准的右下角柔和环境阴影，界定挤出高度与雕刻内凹腔体
- **微凹槽腔灰** `#DCE2EC` — 略深的哑光内腔色，用于雕刻旋钮槽、推子滑道与按下态胶囊内部
- **深石板墨炭** `#1E293B` — 高对比度主展示标题、激活态旋钮数字与硬件刻度标记（在 #E8ECF2 上达 WCAG AAA）
- **静谧石墨字** `#475569` — 次级遥测注释、角度刻度与规格说明正文（在 #E8ECF2 上达 WCAG AA）
- **微凹祖母绿 LED** `#10B981` — 针尖级激活通道指示灯、实时音频开启状态与声学平衡确认点
- **暖琥珀指示 LED** `#D97706` — 针尖级暖光灯指示点、待机热力微光与方向光源太阳标记
- **声学钴蓝轨** `#3B82F6` — 精密旋钮 SVG 进度弧线、实时示波器波形线条与推子激活电平轨迹

## 字体排版
- **柔润几何展示与标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **沉静触感界面正文** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **分贝、温控与 CSS 令牌遥测** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中容器内保持宽裕的陶瓷工作室节奏，为双投影留足呼吸空间（最小 20px–28px 间距，防止对向阴影裁剪或碰撞），控制台卡片内边距 24px–36px，桌面端区块间距 64px–88px（390px 移动端 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的触感工业美学：精密 CSS 双投影挤出陶瓷面板、带雕刻指示凹点的径向 SVG 刻度旋钮、实时 HTML5 Canvas 声学波形显示器、可交互 360° SVG 方向光罗盘，以及三幅原创模块化声学控制器正交内联 SVG 立面图——零外部图片 URL、图库照片或付费位图。

## 形状与圆角
- 圆角规范：柔润模塑工业几何：28px–32px 外层控制台机身（rounded-[28px]）、20px 微凹模块槽腔、9999px 圆形旋钮与柔凹开关胶囊。（规范档位：`full`）

## 动效语言
- 沉稳物理段落阻尼（180ms–260ms cubic-bezier(0.22, 1, 0.36, 1)）：按键在激活或按压时由凸起双阴影丝滑反转为内凹阴刻阴影，并伴随 1px 微微下陷。
- 旋钮流畅响应指针拖拽、滚轮、弧面点击与键盘方向键，同步更新径向 SVG 进度弧线，并在开启音频时发出柔和的 Web Audio 刻度轻响。
- 首屏 HTML5 Canvas 示波器绘制随实时氛围混音器能量缩放的柔和多谐波声学正弦带，并在开启 prefers-reduced-motion 时平稳暂停。
- 所有区块在首屏绘制即完整可见（零 opacity: 0 或 clip-path 隐藏陷阱），所有过渡与 Canvas 循环均严格遵循 prefers-reduced-motion。

## 品牌语气
沉静、富有触感、精密铣削且从容——具体的分贝读数、摄氏温标刻度、光源仰角与克制的工业工程语言，杜绝营销空话与公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/neumorphism-soft-audio-console-specimen · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
