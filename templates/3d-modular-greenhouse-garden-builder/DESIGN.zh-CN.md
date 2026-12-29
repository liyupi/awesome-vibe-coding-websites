---
name: "3D 模块化玻璃温室花园定制器"
name_en: "3D Modular Greenhouse Garden Builder"
rounded: "full"
colors:
  warm_paper_canvas: "#F4EFE6"
  alabaster_card: "#FAF7F1"
  conservatory_forest: "#1F4A38"
  kiln_terracotta: "#B85A3A"
  solar_amber: "#D99B38"
  garden_slate_ink: "#1C221E"
  limestone_muted: "#58605A"
  architectural_hairline: "#D8D0C2"
typography:
  editorial_display_serif_for_hero_heading_section_titles_and_case_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  clean_humanist_sans_serif_for_controls_body_copy_and_drawer_forms: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  technical_monospace_for_dimensions_solar_angles_pricing_figures_and_engineering_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "最大宽度 1380px 的刊物级容器，桌面端 24px / 移动端 16px 外边距，锐利 1px 建筑细线边框（#D8D0C2），桌面端 88px（移动端 56px）疏朗纵向区块节奏，确保 1440px 与 390px 视口均实现 0px 横向溢出。"
radius: "克制的建筑几何圆角：3D 视口外框与主卡片采用 12px，表单控件与开关采用 8px，仅小型遥测胶囊与相机视角按钮使用 999px 全圆角。"
---

# 3D 模块化玻璃温室花园定制器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸画布** `#F4EFE6` — 页面主背景，呈现温润的建筑图纸触感
- **象牙白卡片** `#FAF7F1` — 抬升信息面板、配置器侧栏与报价抽屉表面
- **花房森绿** `#1F4A38` — 品牌主强调色，用于选中状态胶囊、主按钮填充与植物学标注
- **窑烧赤陶** `#B85A3A` — 暖调第二强调色，用于赤陶花盆、日照遥测标签与交互重点标注
- **日照琥珀** `#D99B38` — 太阳轨迹弧指示器、黄金时刻光照徽章与被动蓄热曲线强调色
- **园石墨黑** `#1C221E` — 高对比主标题、核心正文与锐利建筑标线（在暖纸底色上满足 WCAG AAA）
- **灰岩柔灰** `#58605A` — 辅助说明、结构字段标签与技术元数据（满足 WCAG AA）
- **建筑细线** `#D8D0C2` — 1px 刊物分割线、参数表格边框与工程图纸网格线

## 字体排版
- **首屏主标题、区块标题与案例标题使用的刊物展示衬线体** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **控件、正文与抽屉表单使用的清爽人文无衬线体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **尺寸标注、太阳高度角、价格数字与工程参数使用的技术等宽体** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：最大宽度 1380px 的刊物级容器，桌面端 24px / 移动端 16px 外边距，锐利 1px 建筑细线边框（#D8D0C2），桌面端 88px（移动端 56px）疏朗纵向区块节奏，确保 1440px 与 390px 视口均实现 0px 横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化实时 Three.js 建筑 3D 几何体与离屏 HTML5 Canvas 木纹/石材/碎石程序纹理，搭配锐利的内联建筑立面 SVG 与 Lucide 图标。零外部图片或 CDN 请求。

## 形状与圆角
- 圆角规范：克制的建筑几何圆角：3D 视口外框与主卡片采用 12px，表单控件与开关采用 8px，仅小型遥测胶囊与相机视角按钮使用 999px 全圆角。（规范档位：`full`）

## 动效语言
- 平滑阻尼的 Three.js OrbitControls 旋转与相机预设过渡（在 3/4 花园、正立面山墙、室内漫游与顶视日照视角间以 650ms 三次缓出插值切换）
- 连续铰链屋顶通风窗联动（切换自动通风模式或拖动通风开合滑块时，屋顶窗扇在 0° 至 38° 间平滑插值开合）
- 实时定向太阳光轨道扫掠，随季节与时间滑块拖动在室内碎石地面、石灰岩步道与高架菜床上投射真实立柱窗格阴影
- 细腻的按压阻尼反馈（150ms scale 0.98）与顺滑的右侧报价抽屉滑出过渡（280ms cubic-bezier(0.22, 1, 0.36, 1)）
- 完整尊重 prefers-reduced-motion：关闭待机缓转并令相机与抽屉切至瞬时到位

## 品牌语气
克制、建筑感、触觉细腻且严谨——如同一本由资深花房工坊印制的建筑专集，而非普通五金建材目录。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-modular-greenhouse-garden-builder · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
