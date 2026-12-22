---
name: "3D 定制厨房橱柜规划器"
name_en: "3D Custom Kitchen Cabinetry Planner"
colors:
  limewash_plaster: "#F5F1E8"
  warm_linen_rail: "#ECE5D8"
  millwork_ink: "#191816"
  brushed_bronze: "#9A673A"
  sage_blueprint: "#2E4F4B"
  limestone_rule: "#D5CCB9"
typography:
  studio_wordmark_layout_titles_print_monograph_headers: { family: "Cormorant Garamond", weights: [500, 600] }
  catalog_ui_controls_inspector_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  millimeter_dimensions_work_triangle_legs_solar_hour_bom_pricing: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 1440x900 建筑级工作台：顶部 52px 命令栏、左侧 260px 模块化目录与材质色板边栏、中央分屏 3D + 2D CAD 画布（默认 65/35 沐光 3D 展厅 + 同步 2D 平面/立面 CAD）、右侧 296px 属性检查器（当前选中模块、饰面覆盖、日光与 LED 照明、NKBA 遥测指标及实时 BOM 总价）。390x844 移动端采用整洁堆叠布局，上方 46vh 为 3D/2D 视口，下方为标签页式目录/饰面/BOM 面板。"
radius: "建筑级克制：2px CAD 图面、6px 工具栏与色板控件、999px 视图与相机胶囊按钮。"
---

# 3D 定制厨房橱柜规划器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **石灰漆灰泥** `#F5F1E8` — 主工作空间与绘图蓝图背景
- **暖亚麻边栏** `#ECE5D8` — 侧边面板、目录卡片与悬浮控件表面
- **木作墨黑** `#191816` — 标题、CAD 结构墙体与高对比度文字排版
- **拉丝青铜** `#9A673A` — 激活态拉手、主操作按钮与建筑选中态强调色
- **鼠尾草蓝图绿** `#2E4F4B` — NKBA 工作三角最优动线、CAD 徽章与立面标注
- **石灰岩细线** `#D5CCB9` — 1px 建筑分割线与面板边框

## 字体排版
- **工作室字标、布局标题与打印专著页眉** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **目录界面、控件与属性检查器标签** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **毫米尺寸、工作三角边长、日光时刻与 BOM 报价** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全出血 1440x900 建筑级工作台：顶部 52px 命令栏、左侧 260px 模块化目录与材质色板边栏、中央分屏 3D + 2D CAD 画布（默认 65/35 沐光 3D 展厅 + 同步 2D 平面/立面 CAD）、右侧 296px 属性检查器（当前选中模块、饰面覆盖、日光与 LED 照明、NKBA 遥测指标及实时 BOM 总价）。390x844 移动端采用整洁堆叠布局，上方 46vh 为 3D/2D 视口，下方为标签页式目录/饰面/BOM 面板。
- 圆角：建筑级克制：2px CAD 图面、6px 工具栏与色板控件、999px 视图与相机胶囊按钮。

## 动效语言
- Three.js 阻尼平滑相机运镜，在主视角、中岛、立面与平面视图间流畅滑行。
- 切换「打开柜门」时的弹性缓动柜门旋转与抽屉滑出动画。
- 拖动 07:00–22:00 照明滑块时的实时平行日光方位角变化与暖色柜底 LED 渐亮。

## 视觉与图像风格
100% 程序化 Three.js 橱柜几何体、CanvasTexture PBR 橡木/胡桃木/洞石/黄铜贴图与矢量建筑 CAD 图纸。

## 品牌语气
北欧建筑专著般的清晰质感、触手可及的精密木作工艺、沉静奢华，摒弃一切千篇一律的通用 SaaS 装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-custom-kitchen-cabinetry-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
