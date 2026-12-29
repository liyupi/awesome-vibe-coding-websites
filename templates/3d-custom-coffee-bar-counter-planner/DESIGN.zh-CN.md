---
name: "3D 定制精品咖啡吧台空间规划器"
name_en: "3D Custom Coffee Bar Counter Planner"
rounded: "full"
colors:
  warm_architectural_paper: "#F4EFE6"
  travertine_limestone_card: "#EBE3D5"
  cast_iron_graphite: "#1E1D1B"
  roasted_umber_slate: "#5C574F"
  burnished_copper_accent: "#B86B35"
  botanical_espresso_sage: "#3A5A40"
  industrial_millwork_dark: "#262320"
  drafting_hairline_rule: "#D6CCC0"
typography:
  editorial_headings_brand_serif: { family: "Fraunces", weights: [500, 600, 700] }
  configurator_controls_body_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dimensions_kelvin_pricing_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "舒展的建筑制图布局，最大容器宽度 1440px，顶部导航栏高 64px；桌面端（>= 1024px）采用 66%/34% 左右分栏交互 3D 工作室首屏，390x844 移动端干净堆叠为通栏 380px 3D 视口加下方分栏配置抽屉；其下依次展开 64px–88px 纵向节奏编辑内容带与锐利 1px 制图分隔线。"
radius: "4px 硬朗工业制图卡片与规格表、8px 配置面板与材质色块按钮、9999px 机位胶囊与状态徽章。"
---

# 3D 定制精品咖啡吧台空间规划器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **建筑暖纸底色** `#F4EFE6` — 页面主编辑画布与日光工作室视口外围底色
- **洞石灰岩卡片** `#EBE3D5` — 次级规格卡片、材质标本卡片与核心指标面板底色
- **铸铁石墨深墨** `#1E1D1B` — 杂志感衬线主标题、主要界面文字与激活态分段胶囊底色
- **烘焙棕灰板岩** `#5C574F` — 技术批注、正文说明、平面图标注与次级元信息文字
- **抛光古铜强调** `#B86B35` — 主报价 CTA 按钮、激活材质环边与 3D 咖啡师动线路径指示色
- **植萃鼠尾草绿** `#3A5A40` — 工效净空校验通过徽章、水电就绪标签与产能确认提示
- **工业木作深褐** `#262320` — 商业报价摘要卡片、夜间氛围对照控件与深色编辑页脚底色
- **制图细线灰** `#D6CCC0` — 锐利 1px 建筑网格线、规格表格分割线与克制控件描边

## 字体排版
- **编辑主标题与品牌衬线体** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **配置器控件与正文无衬线** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **尺寸、色温与报价等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：舒展的建筑制图布局，最大容器宽度 1440px，顶部导航栏高 64px；桌面端（>= 1024px）采用 66%/34% 左右分栏交互 3D 工作室首屏，390x844 移动端干净堆叠为通栏 380px 3D 视口加下方分栏配置抽屉；其下依次展开 64px–88px 纵向节奏编辑内容带与锐利 1px 制图分隔线。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 实时程序化 Three.js WebGL 建筑建模与 Canvas 2D PBR 贴图：商用双头浓缩咖啡机、精密锥刀磨豆机、嵌入式敲渣桶、弧面玻璃冷藏甜品柜、车削吊灯组、实时 3D 尺寸标注线以及同步 2D SVG 建筑平面图，零外部图片或 GLB 文件。

## 形状与圆角
- 圆角规范：4px 硬朗工业制图卡片与规格表、8px 配置面板与材质色块按钮、9999px 机位胶囊与状态徽章。（规范档位：`full`）

## 动效语言
- 平滑阻尼 Three.js OrbitControls 并锁定极角范围（12°–82°），防止镜头穿入水磨石展台底部。
- 在 3/4 主视角、咖啡师操作侧、顶视平面蓝图与浓缩咖啡特写四个预设机位间以 650ms 三次缓出平滑滑移过渡。
- 切换磨豆机站位、移动弧面甜品柜方向或调整吧台总长时，3D 空间内以 320ms 柔和弹性插值平滑移位。
- 双头浓缩咖啡机持续飘出细腻程序化蒸汽微缕，配合实时聚光灯强度与色温切换（2400K / 2700K / 3200K 与夜间氛围开关），开启 prefers-reduced-motion 时优雅暂停或简化。

## 品牌语气
暖纸建筑工作室编辑感融合工业精密手感——日光洞石暖纸、铸铁石墨排版、古铜制图强调色与沉稳的机械工艺克制美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-custom-coffee-bar-counter-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
