---
name: "开发者年度代码回顾工作室"
name_en: "Developer Year in Code Wrapped Studio"
rounded: "none"
colors:
  obsidian_void: "#06090F"
  telemetry_slate: "#0D131F"
  graphite_well: "#141D2E"
  electric_volt: "#C8FF2E"
  signal_cyan: "#22E4FF"
  emerald_pulse: "#10E896"
  amber_surge: "#FFB020"
  telemetry_ink: "#F3F7FF"
  muted_slate_ink: "#94A3B8"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_story_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_numerals_coordinates_handles: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "精密 8px 空间韵律；56px 吸顶工作室顶栏；桌面端主首屏占据约 calc(100vh - 56px)（最小高度 640px），采用 1fr 流体交互舞台 + 可折叠 360px 右侧实时编辑抽屉；首屏下方拆解区块限宽 max-w-[1380px]，桌面端 24px / 移动端 16px 边距，48px 垂直区块间距。"
radius: "利落工程几何风格：首屏舞台容器与展示卡画框 16px，Bento 遥测卡片与抽屉 12px，控件与输入井 8px，分段模式切换器与状态徽章 9999px，统一搭配 1px rgba(148, 163, 184, 0.16) 极细描边。"
---

# 开发者年度代码回顾工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜虚空** `#06090F` — 主视口全幅背景与 3D WebGL 舞台深空底色
- **遥测深岩** `#0D131F` — 抬升面板、实时编辑抽屉、统计 Bento 卡片与弹窗表面
- **石墨控件井** `#141D2E` — 交互胶囊按钮、分段切换 tab、滑块轨道与悬停高亮底色
- **伏特霓虹绿** `#C8FF2E` — 核心视觉强调色、高提交摩天塔顶盖、主行动按钮与滚动数字高亮
- **信号青蓝** `#22E4FF` — 次级能量强调色、等距遥测网格线、TypeScript 弧光与首屏边缘光晕
- **翡翠脉冲** `#10E896` — 中高海拔贡献柱体、连续提交山脊指示器与正向增速标识
- **琥珀浪涌** `#FFB020` — 深夜编码雷达时钟峰值指针、Rust 语言强调色与单周冲刺纪录标注
- **遥测亮白** `#F3F7FF` — 高对比度主标题正文与等宽数字文本
- **柔灰岩墨** `#94A3B8` — 满足 WCAG AA 对比度的次级遥测说明、坐标轴刻度与辅助标签

## 字体排版
- **展示与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面与故事正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **遥测数字、坐标与账号** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：精密 8px 空间韵律；56px 吸顶工作室顶栏；桌面端主首屏占据约 calc(100vh - 56px)（最小高度 640px），采用 1fr 流体交互舞台 + 可折叠 360px 右侧实时编辑抽屉；首屏下方拆解区块限宽 max-w-[1380px]，桌面端 24px / 移动端 16px 边距，48px 垂直区块间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化代码绘制视觉资产：Three.js WebGL 3D 等距代码贡献城市（斜切实例化摩天柱体、发光顶面、标定坐标底座、氛围轮廓光）、程序化 HTML5 Canvas 2D 展示卡合成器以及精密 SVG 趋势折线、极坐标雷达时钟与几何品牌徽标。全程零外部位图与图库照片。

## 形状与圆角
- 圆角规范：利落工程几何风格：首屏舞台容器与展示卡画框 16px，Bento 遥测卡片与抽屉 12px，控件与输入井 8px，分段模式切换器与状态徽章 9999px，统一搭配 1px rgba(148, 163, 184, 0.16) 极细描边。（规范档位：`none`）

## 动效语言
- 持续阻尼感的 Three.js 3D 镜头环绕，并在等距俯瞰、低空天际线、顶部热力图与连击山脊机位间以 420ms cubic-bezier(0.22, 1, 0.36, 1) 平滑过渡。
- 编辑抽屉滑块、预设画像或连续提交天数变更时，全部 364 根立体贡献柱体同步触发弹性高度插值。
- 核心 KPI 数值与故事翻页切换时触发 480ms 等宽数字里程表滚动过渡。
- 最长连续提交山脊沿线呈现柔和发光脉冲波，24 小时深夜编码时钟附带径向扫描光效。
- 按钮与分段标签具备 150ms 触感按压回弹（scale 0.98），搭配可选 Web Audio 机械按键音效。
- 完整遵循 prefers-reduced-motion：暂停自动旋转、关闭粒子漂移，并将柱体高度与切页转为瞬时状态。

## 品牌语气
精密工程遥测仪表盘与发光暗黑庆典美学相融合：锐利克制、信息高密而不拥挤、富有仪式感而无浮夸营销腔。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/developer-year-in-code-wrapped-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
