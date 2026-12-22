---
name: "3D 户型图与室内设计工作室"
name_en: "3D Floorplan & Interior Studio"
colors:
  drafting_vellum: "#F5F2EB"
  warm_linen_panel: "#EDE8DE"
  architectural_ink: "#181715"
  studio_bronze: "#A06B3B"
  blueprint_slate: "#2A4359"
  hairline_stone: "#D6CFC1"
typography:
  studio_wordmark_preset_names_print_spec_headings: { family: "Cormorant Garamond", weights: [500, 600] }
  catalog_ui_inspector_controls_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  millimeter_dimensions_solar_azimuth_m_area_bom_pricing: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "铺满视口的 1440x900 桌面建筑工作台：顶部 52px 工作室命令栏、左侧 260px 家具与材质目录栏、中央同步分屏 2D/3D 视口（默认呈现富有张力的日光 3D 剖面视图 + 实时 2D 迷你蓝图或 50/50 分屏）、右侧 290px 选中构件 + 日照 + 实时面积/BOM 检查器。在移动端（390x844）采用有层次的堆叠布局，顶部保留醒目的 46vh 3D/2D 画布切换区，下方为标签页式目录 / 检查器 / BOM 抽屉。"
radius: "建筑级克制圆角：2px CAD 画布、6px 工具栏按钮与目录卡片、999px 视图模式与相机视角胶囊按钮。"
---

# 3D 户型图与室内设计工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **绘图硫酸纸** `#F5F2EB` — 主日光工作区与 2D 蓝图画布背景
- **暖亚麻面板** `#EDE8DE` — 侧边栏、目录卡片与微抬升工具轨
- **建筑墨黑** `#181715` — 主标题、结构墙体描边与高对比度清晰标签
- **工作室古铜** `#A06B3B` — 选中控制柄、日照弧线指示器与主操作强调色
- **蓝图岩蓝** `#2A4359` — 尺寸标注、结构网格标记与次级 CAD 徽章
- **细线石灰** `#D6CFC1` — 1px 建筑分隔线、工具栏隔断与面板边框

## 字体排版
- **工作室字标、预设名称与打印规格标题** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **目录界面、属性检查器控件与按钮** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **毫米尺寸、太阳方位角、m² 面积与 BOM 报价** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：铺满视口的 1440x900 桌面建筑工作台：顶部 52px 工作室命令栏、左侧 260px 家具与材质目录栏、中央同步分屏 2D/3D 视口（默认呈现富有张力的日光 3D 剖面视图 + 实时 2D 迷你蓝图或 50/50 分屏）、右侧 290px 选中构件 + 日照 + 实时面积/BOM 检查器。在移动端（390x844）采用有层次的堆叠布局，顶部保留醒目的 46vh 3D/2D 画布切换区，下方为标签页式目录 / 检查器 / BOM 抽屉。
- 圆角：建筑级克制圆角：2px CAD 画布、6px 工具栏按钮与目录卡片、999px 视图模式与相机视角胶囊按钮。

## 动效语言
- Three.js 相机在等轴剖面、人眼视角漫游与顶视立面之间平滑阻尼滑移。
- 拖动日照时刻滑块时，60fps 实时定向阳光与柔和阴影扫过墙体与家具。
- 在 0.1m 蓝图网格上拖动家具构件时提供利落的磁吸吸附反馈。

## 视觉与图像风格
100% 程序化 Three.js 建筑几何体、代码生成的 PBR 木纹/石材/混凝土纹理，以及矢量建筑蓝图线稿。

## 品牌语气
建筑级明晰度、沉静的绘图桌精度、温润触感材质，零 SaaS 营销浮夸感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-floorplan-interior-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
