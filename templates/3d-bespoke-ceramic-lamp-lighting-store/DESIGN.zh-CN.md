---
name: "3D 定制雕塑陶瓷台灯照明工坊"
name_en: "3D Bespoke Ceramic Lamp Lighting Store"
rounded: "full"
colors:
  warm_alabaster_paper: "#F6F1E9"
  limewash_linen: "#FCF9F3"
  kiln_charcoal_ink: "#211D1A"
  smoked_terracotta: "#A65B3E"
  burnished_brass_glow: "#C49A52"
  raw_travertine_sand: "#D6C9B5"
  plaster_hairline_rule: "#E2D9CB"
  warm_umber_muted: "#6F665D"
typography:
  editorial_display_headlines_monograph_titles: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  configurator_controls_craft_copy_collector_drawer: { family: "Inter", weights: [400, 500, 600] }
  kelvin_temperature_lumens_dimensions_pricing: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "沉静的画廊专刊版式居中约束在 max-w-[1380px]，桌面端左右留白 24px–32px，配精致 1px 石膏细分割线（#E2D9CB）与充裕编辑纵向留白（桌面端 80px–104px、移动端 52px）。桌面端首屏采用均衡 60%/40% 左右分栏 3D 台灯定制区，在 390x844 移动端优雅堆叠（顶部 ~390px 交互式 3D 雕塑台灯舞台，下方定制面板），零水平溢出。"
radius: "14px 3D 画廊舞台画框与编辑表面、10px 釉面色块与灯罩选择器、9999px 色温氛围胶囊、机位预设与藏家购物袋徽章。"
---

# 3D 定制雕塑陶瓷台灯照明工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石纸** `#F6F1E9` — 带有温润矿物质感的侘寂暖纸画廊主背景底色
- **石灰亚麻白** `#FCF9F3` — 抬升态定制侧栏、光度实验室表面、釉面研究卡与滑出式藏家购物袋抽屉
- **窑炭深墨** `#211D1A` — 主编辑衬线展示标题、深沉画廊文字与高对比主按钮底色
- **烟熏赤陶** `#A65B3E` — 标志性侘寂窑土强调色，用于激活态调光标记、赤陶釉色块与精致点缀
- **温润黄铜辉** `#C49A52` — 无漆实心黄铜调光旋钮色调与 2200K–2700K 烛光暖域指示高光
- **原石洞石沙** `#D6C9B5` — 天然石材基座呼应色、柔和卡片高亮与洞石釉色基调
- **石膏细分割线** `#E2D9CB` — 细腻 1px 编辑分割线、画廊描边与技术图纸框线
- **暖棕灰弱字** `#6F665D` — 次级画廊图注、Kelvin 遥测单位与克制工艺注解

## 字体排版
- **编辑展示主标题与专刊章名** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **定制器控件、工艺正文与藏家购物袋** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **色温 Kelvin、流明、尺寸与价格数字** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：沉静的画廊专刊版式居中约束在 max-w-[1380px]，桌面端左右留白 24px–32px，配精致 1px 石膏细分割线（#E2D9CB）与充裕编辑纵向留白（桌面端 80px–104px、移动端 52px）。桌面端首屏采用均衡 60%/40% 左右分栏 3D 台灯定制区，在 390x844 移动端优雅堆叠（顶部 ~390px 交互式 3D 雕塑台灯舞台，下方定制面板），零水平溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js WebGL PBR 雕塑陶瓶与发光磨砂玻璃台灯渲染 + 程序化 HTML5 Canvas 微距炻陶釉面样本 + 精致建筑 SVG 光度室内剪影与台灯剖面图纸。零外部摄影图、零图库外链、零外部 HDRI/GLTF 文件。

## 形状与圆角
- 圆角规范：14px 3D 画廊舞台画框与编辑表面、10px 釉面色块与灯罩选择器、9999px 色温氛围胶囊、机位预设与藏家购物袋徽章。（规范档位：`full`）

## 动效语言
- 连续 60fps 实时 Three.js 光照插值：拖动 Kelvin 色温滑块（2200K 至 4000K）或 Dimmer 调光滑块（0% 至 100%），内部 PointLight 暖度、桌面投射 SpotLight 光斑、半透磨砂玻璃自发光辉度与柔和石灰墙反射光晕丝滑演变，零掉帧卡顿。
- 4 组精选画廊机位（3/4 Atelier、Glaze Macro、Brass Dimmer、Top Shade Glow）间采用 540ms 三次贝塞尔平滑过渡，指针拖拽时无缝交还阻尼 OrbitControls。
- 3D 陶瓶肩部滚花旋钮调光器随 Dimmer 百分比滑块同步实时旋转，取消静音后伴随清脆克制的 Web Audio 黄铜微刻度声。
- 双向同步的光度室内剪影 SVG：调节色温或亮度时，室内立面图中的柔和光锥渐变与墙面光晕实时随之换色并缩放强弱。
- 遵循 prefers-reduced-motion，关闭微幅镜头呼吸动效并收敛机位切换过渡，同时完整保留实时色温调光与 3D 环绕交互。

## 品牌语气
静谧侘寂温润质感、手拉坯原生炻陶诚实肌理、克制法式与日式编辑衬线排印、温柔烛光呼吸感与画廊专刊格调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-bespoke-ceramic-lamp-lighting-store · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
