---
name: "3D 产品材质色板卡片"
name_en: "3D Product Material Swatch Card"
rounded: "full"
colors:
  warm_travertine_gallery: "#F3F0E9"
  matte_limestone_card: "#FAF8F4"
  recessed_plaster_alcove: "#EDE8DF"
  chiseled_stone_hairline: "#DDD6C8"
  obsidian_gallery_ink: "#1B1A18"
  warm_bronze_secondary: "#6B655C"
  brushed_titanium_swatch: "#C6C9CE"
  kiln_terracotta_swatch: "#B85D43"
  anodized_moss_swatch: "#4C5D4F"
  obsidian_ceramic_swatch: "#1D1F24"
  champagne_brass_swatch: "#C8AE7D"
typography:
  product_display_title_editorial_luxury_numerals: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  material_swatch_names_surface_craft_notes_cta_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  edition_tag_weight_420g_680g_price_readout_light_coordinates_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚奢华工业材质配置卡片正中置于充裕的 #F3F0E9 洞石留白之中。桌面端宽 clamp(460px, 38vw, 540px)，内边距 22px，3D 影棚画布展龛高 280px，垂直间距 18px，触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、画布高 228px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "哑光石灰岩外壳 24px 圆角配 1px 凿石细线与静谧画廊柔和投影；凹嵌石膏 3D 展龛 18px 圆角；实体材质胶囊、微缩受光色板圆片、主预留按钮与右下角控制胶囊均为 9999px 全圆角。"
---

# 3D 产品材质色板卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖洞石画廊** `#F3F0E9` — 默认 100dvh 均匀纯色画廊舞台画布
- **哑光石灰岩卡** `#FAF8F4` — 居中奢华配置卡片外壳与角落控制胶囊
- **凹嵌石膏展龛** `#EDE8DF` — 3D 雕塑球体 Canvas 展位背景与未选中材质胶囊底面
- **凿石极细边线** `#DDD6C8` — 1px 卡片外框、内部分隔细线与色板胶囊边框
- **黑曜石画廊墨** `#1B1A18` — 产品主标题、激活材质文字、价格数字与主按钮填充（对比度 >14:1）
- **暖青铜次级墨** `#6B655C` — 工作室眉标、工艺质感说明、重量标签与规格元信息（对比度 >5.2:1）
- **拉丝钛金属色** `#C6C9CE` — 默认五级拉丝钛金属光泽的基础反照率
- **窑烧陶土本色** `#B85D43` — 注浆哑光粗陶工艺材质的基础反照率
- **阳极氧化苔绿** `#4C5D4F` — 微珠喷砂哑光阳极氧化苔绿铝材的基础反照率
- **黑曜石陶瓷釉** `#1D1F24` — 玻化高光清釉黑曜石陶瓷的基础反照率
- **香槟黄铜流光** `#C8AE7D` — 手工抛光建筑香槟黄铜基础反照率与静奢暖金强调

## 字体排版
- **产品展示标题与编排奢华数字** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **材质色板名称、工艺质感说明、CTA 与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **系列编号、重量（420g–680g）、价格读数、光源坐标与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚奢华工业材质配置卡片正中置于充裕的 #F3F0E9 洞石留白之中。桌面端宽 clamp(460px, 38vw, 540px)，内边距 22px，3D 影棚画布展龛高 280px，垂直间距 18px，触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、画布高 228px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码高 DPI HTML5 2D Canvas 程序化 3D 影棚光照渲染器（原创雕塑桌面石碑与声学共鸣球几何体、物理镜面/菲涅尔着色、程序化拉丝与矿物颗粒）及 Lucide 矢量图标——零外部图片、HDRI、3D 模型 URL 或 CDN 字体。

## 形状与圆角
- 圆角规范：哑光石灰岩外壳 24px 圆角配 1px 凿石细线与静谧画廊柔和投影；凹嵌石膏 3D 展龛 18px 圆角；实体材质胶囊、微缩受光色板圆片、主预留按钮与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 指针跟随 3D 影棚布光：60fps 阻尼 requestAnimationFrame 光源向量实时追踪雕塑球体与基座上的指针坐标，丝滑牵引主镜面高光、菲涅尔边缘光与投影偏移。
- 材质反射率平滑交叉渐变：切换 5 款实体工艺时，以 420ms cubic-bezier(0.22, 1, 0.36, 1) 连续插值反照率、粗糙度、金属度、清漆层与程序化表面微颗粒。
- 等宽规格数字滚动：280ms 平滑数字过渡更新重量（420g–680g）与价格（$340–$490），严格等宽对齐。
- 色板胶囊触感按压：140ms scale(0.97) 轻柔按压回弹，同步触发对应材质 Web Audio 物理轻叩共振声。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，自动环绕光暂停且材质切换清爽落位无持续动画循环。

## 品牌语气
暖洞石画廊极简主义、静奢工业美学、物理材质真实感与精密触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-product-material-swatch-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
