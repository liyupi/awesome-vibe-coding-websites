---
name: "折纸几何折叠建筑工作室"
name_en: "Origami Fold Architectural Studio"
rounded: "none"
colors:
  faceted_alabaster_ground: "#F8F8F6"
  sunlit_paper_ridge: "#FFFFFF"
  limestone_shadow_plane: "#EEEEEA"
  soft_celadon_acoustic_felt: "#D8E2DC"
  celadon_cast_shadow_slate: "#9FB0A6"
  hairline_crease_mist: "#D4DBD7"
  structural_graphite_ink: "#4C5257"
  obsidian_architectural_ink: "#1A1C1E"
typography:
  geometric_architectural_display_sans: { family: "Outfit", weights: [300, 400, 500, 600] }
  clean_structural_documentation_sans: { family: "Inter", weights: [400, 500, 600] }
  fold_angle_acoustic_telemetry_mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 max-w-[1280px] 容器内遵循清晰的 12 列建筑制图网格，配充裕雪花白留白、1px 发丝折痕画框、24px–32px 立面卡内边距与舒缓的 72px–96px 区块节奏（390px 移动端 48px）。"
radius: "锐利切面平面几何：利落 0px–2px 建筑画框、多边形折叠徽标与干净发丝滑杆——零圆润泡泡或模糊玻璃投影。"
---

# 折纸几何折叠建筑工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **切面雪花白** `#F8F8F6` — 主受光建筑模型卡纸画布，呈现纯净静谧的漫反射底色
- **日光纸脊纯白** `#FFFFFF` — 正面受光的高耸多边形山脊、明朗建筑卡片与锐利折面高光
- **石灰岩影面** `#EEEEEA` — 次级内凹建筑工作台托盘、委托档案框底与工作室页脚带
- **柔和青瓷毛毡** `#D8E2DC` — 标志性青瓷建筑色，用于声学毛毡面板、斜向次级折面与克制徽标
- **青瓷落影板岩** `#9FB0A6` — 深背光折纸切面、谷折虚线强调色与结构折痕立面线
- **发丝折痕薄雾** `#D4DBD7` — 锐利 1px 结构建筑网格分隔线、表格发丝与立面定位刻度
- **结构石墨灰** `#4C5257` — 易读建筑规格说明、声学 NRC 参数叙述与技术图注（在 #F8F8F6 上达 WCAG AA+）
- **黑曜建筑墨** `#1A1C1E` — 高对比几何标题、山折脊线矢量、实心建筑按钮填充与 WCAG AAA 核心文字墨色

## 字体排版
- **几何建筑展示无衬线体** — Outfit（OFL），字重 300/400/500/600。请自托管字体文件。
- **清晰结构文档无衬线体** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **折角与声学遥测等宽体** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内遵循清晰的 12 列建筑制图网格，配充裕雪花白留白、1px 发丝折痕画框、24px–32px 立面卡内边距与舒缓的 72px–96px 区块节奏（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的几何折纸建筑视觉：首屏实时折叠华盖日光立面、交互式 3D 投影三浦折叠 / 吉村穹壳 / 水弹阵列 HTML5 Canvas 折痕与地面落影模拟器（含同步 2D 折痕图谱 SVG 与离线 PNG 立面导出）、4 幅定制多面内联 SVG 建筑委托立面图与 3 幅折纸建筑语法图解——零外部照片、零付费生图。

## 形状与圆角
- 圆角规范：锐利切面平面几何：利落 0px–2px 建筑画框、多边形折叠徽标与干净发丝滑杆——零圆润泡泡或模糊玻璃投影。（规范档位：`none`）

## 动效语言
- 访客拖拽折痕角或调节太阳方位角时，持续执行丝滑实时的三浦折叠、吉村穹壳与水弹阵列的 3D 顶点投影与朗伯日光着色形变。
- 加载委托案预设与切换材质饰面采用利落的 240ms cubic-bezier(0.22, 1, 0.36, 1) 建筑态过渡。
- 开启顶栏「折痕音效」后，通过 Web Audio API 触发细腻清脆的压纸折痕声提示。
- 所有区块在首屏绘制即完整可见（严禁 opacity: 0 或 clip-path 隐藏陷阱），并在 prefers-reduced-motion 下优雅停止自动呼吸折叠动画。

## 品牌语气
建筑感、数学静谧、具触感且克制内敛——立足刚体折叠运动学、声学 NRC 精度、日光几何与日瑞融合式建筑节制美学，严禁出现任何公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/origami-fold-architectural-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
