---
name: "3D 建筑百叶凉亭与庭院定制工坊"
name_en: "3D Architectural Pergola Patio Builder"
rounded: "full"
colors:
  warm_drafting_paper: "#F4EFE6"
  sunlit_plaster_surface: "#FAF7F1"
  limestone_hairline: "#D9D0C1"
  espresso_architectural_ink: "#1F1D1A"
  muted_stone_slate: "#5E584F"
  terracotta_kiln_clay: "#C25732"
  mediterranean_olive_sage: "#3A5A44"
  solar_gold: "#D4952A"
typography:
  architectural_display: { family: "Fraunces", weights: [400, 500, 600] }
  ui_editorial_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dimensions_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "3D 定制工坊采用 1380px 最大宽度编辑网格，下方专著内容区采用 1200px 容器；桌面端区块垂直留白 80px–104px，移动端 48px；控制分组以清晰的 1px 建筑细线分隔，内部留白 16px–24px。"
radius: "利落建筑几何体系：工坊视口框、技术面板与规格表采用 2px–4px 微圆角；999px 胶囊圆角严格限定于日光预设芯片、机位切换胶囊与状态徽章。"
---

# 3D 建筑百叶凉亭与庭院定制工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **建筑暖制图纸** `#F4EFE6` — 页面主底色，呈现厚实棉质建筑制图纸质感
- **日光灰泥浮层** `#FAF7F1` — 抬升卡片、参数控制抽屉与规格报价单表面色
- **洞石细描边** `#D9D0C1` — 1px 建筑制图边框、表格分割线与技术标尺线
- **深烘建筑墨** `#1F1D1A` — 主标题、正文与实时工程读数主色（暖纸底 WCAG AAA 对比度）
- **沉静岩灰** `#5E584F` — 副标签、工程注解与单位说明辅助文字色
- **窑烧赤陶** `#C25732` — 标志性建筑强调色，用于主行动按钮、百叶激活指示与太阳轨迹高亮
- **地中海橄榄绿** `#3A5A44` — 植栽次强调色，用于防水密封徽章、遮阳效率仪与 3D 庭院绿植盆栽
- **日光暖金** `#D4952A` — 太阳时间滑块轨道、暖光 LED 灯槽状态指示与黄金时刻高亮

## 字体排版
- **建筑展示标题** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **界面与专著正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **尺寸与工程遥测** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：3D 定制工坊采用 1380px 最大宽度编辑网格，下方专著内容区采用 1200px 容器；桌面端区块垂直留白 80px–104px，移动端 48px；控制分组以清晰的 1px 建筑细线分隔，内部留白 16px–24px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 实时 Three.js 建筑三维可视化与本地程序化 CanvasTexture（暖色洞石地砖、油面柚木甲板、拉丝粉末喷涂铝、暖色石灰灰泥墙），搭配极简 3D 庭院沙发茶几、赤陶橄榄盆栽及技术 SVG 正交剖面图。零外部图库照片。

## 形状与圆角
- 圆角规范：利落建筑几何体系：工坊视口框、技术面板与规格表采用 2px–4px 微圆角；999px 胶囊圆角严格限定于日光预设芯片、机位切换胶囊与状态徽章。（规范档位：`full`）

## 动效语言
- 拖动百叶倾角滑块或点击防雨/遮阳/全开预设时，3D 屋顶所有挤压铝合金百叶片通过弹簧插值（每帧 lerp 约 0.12）同步平滑旋转并联动扭力杆
- 连续插值太阳运行轨迹的方向光方位与仰角，平滑更新阴影矩阵、天空渐变背景、环境补光色温与暮色暖光 LED 灯槽亮度
- 开启电动防风卷帘时沿立柱导轨垂直平滑降下（0% 至 85% 垂落高度），雪松格栅隐私墙自然滑入就位
- 饰面色板、预设按钮与工程热点采用 220ms cubic-bezier(0.22, 1, 0.36, 1) 细腻悬停反馈，全面支持 prefers-reduced-motion

## 品牌语气
克制、精确、沐浴日光的建筑专著气质——以扎实的结构载荷数据、可触摸的材质肌理与坦诚价格为根基，杜绝浮夸推销腔。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-architectural-pergola-patio-builder · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
