---
name: "酸性设计动态锐舞海报工坊"
name_en: "Acid Graphics Kinetic Rave Poster"
rounded: "none"
colors:
  pitch_black: "#070709"
  acid_lime: "#CCFF00"
  hyper_violet: "#8B5CF6"
  liquid_chrome_silver: "#E4E4E7"
  raw_zinc_surface: "#121217"
  hairline_gunmetal: "#27272A"
  muted_chrome_gray: "#A1A1AA"
  signal_cyan: "#22D3EE"
typography:
  oversized_brutalist_acid_display: { family: "Unbounded", weights: [600, 700, 800, 900] }
  experimental_poster_subheads: { family: "Syne", weights: [700, 800] }
  sharp_foundry_ui_copy: { family: "Space Grotesk", weights: [400, 500, 700] }
  registration_marks_hertz_telemetry: { family: "Space Mono", weights: [400, 700] }
spacing: "在 max-w-[1360px] 容器内执行严苛 1px 硬边框野兽派网格，摒弃悬浮投影，采用利落 16px–24px 格内边距、四角对位十字准星（+）以及紧凑高压的 56px–80px 桌面端区块节律（390px 移动端 40px）。"
radius: "所有面板、画框与按钮统一使用剃刀般锐利的 0px–2px 直角（rounded-none / rounded-[2px]），仅与圆形液态铬银贴纸印章（9999px）形成几何对比。"
---

# 酸性设计动态锐舞海报工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **极致深黑** `#070709` — 原始曜黑底布，将酸性霓虹对比度与线框锐度推向极致
- **酸性荧光绿** `#CCFF00` — 标志性高电压黄绿荧光，用于激活野兽派主按钮、线框波峰与警示色带
- **超维电紫** `#8B5CF6` — 迷幻酸性次级高光，用于双轴网格波谷干涉、贴纸偏光与切换配色
- **液态铬银** `#E4E4E7` — 高对比超大展示标题、金属铬银贴纸渐变与主文字（在 #070709 上达 WCAG AAA）
- **原始锌灰面** `#121217` — 硬朗直角控台机架、海报档案格与动态字体工作台底面
- **枪灰细丝线** `#27272A` — 1px–2px 建筑感网格分割线、对位十字准星与技术规格表框
- **哑光铬灰** `#A1A1AA` — 清晰易读的等宽坐标、滑杆遥测数值与版次说明（在 #070709 上达 WCAG AA）
- **信号青蓝** `#22D3EE` — 第三套高能锐舞配色强调色与模块化重音激活环

## 字体排版
- **巨幅野兽派酸性展示体** — Unbounded（OFL），字重 600/700/800/900。请自托管字体文件。
- **实验海报副标题体** — Syne（OFL），字重 700/800。请自托管字体文件。
- **锐利印社界面与正文体** — Space Grotesk（OFL），字重 400/500/700。请自托管字体文件。
- **对位坐标与赫兹遥测等宽体** — Space Mono（OFL），字重 400/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1360px] 容器内执行严苛 1px 硬边框野兽派网格，摒弃悬浮投影，采用利落 16px–24px 格内边距、四角对位十字准星（+）以及紧凑高压的 56px–80px 桌面端区块节律（390px 移动端 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的酸性设计视觉：实时 60fps HTML5 Canvas 扭曲透视线框网格首屏与交互海报舞台、定制液态铬银与酸性荧光绿内联 SVG 矢量贴纸（部落铬星、生化双环、线框地球、酸性笑脸、条码规格）、动态字形矩阵以及离线 2x PNG Canvas 海报导出——零外部图片或付费位图生成。

## 形状与圆角
- 圆角规范：所有面板、画框与按钮统一使用剃刀般锐利的 0px–2px 直角（rounded-none / rounded-[2px]），仅与圆形液态铬银贴纸印章（9999px）形成几何对比。（规范档位：`none`）

## 动效语言
- 实时 60fps HTML5 Canvas 扭曲透视线框网格实时解算三角曲面折叠与酸性荧光绿/超维电紫高程线条，顺滑响应光标坐标与扭曲频率变化。
- 干脆零拖泥带水的 140ms 野兽派切变过渡（cubic-bezier(0.16, 1, 0.3, 1)），悬停即刻执行黑/酸绿反色切换并伴随清脆模块化点击音效。
- 动态字体实验台实时驱动 CSS 水平拉伸、倾斜与字距遥测，且零布局抖动。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），在 prefers-reduced-motion 下定格为锐利静态几何图形。

## 品牌语气
生猛、高压、手术刀般精准且富有动能——等宽对位坐标、印刷版次编号、赫兹频率读数与零冗余野兽派工程感，严禁出现任何公历年份或日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/acid-graphics-kinetic-rave-poster · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
