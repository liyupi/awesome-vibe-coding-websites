---
name: "3D 模块化旅居房车工坊"
name_en: "3D Modular Camper Van Build Studio"
rounded: "full"
colors:
  architectural_warm_paper: "#F3EFE6"
  tactile_linen_surface: "#FAF7F1"
  draftsman_rule_stone: "#DDD5C6"
  deep_forest_pine: "#1F3B34"
  terracotta_canyon: "#C85A32"
  raw_brass_ochre: "#B5843A"
  smoked_espresso_ink: "#1E1B18"
  warm_slate_umber: "#5D554B"
typography:
  display_workshop_wordmark_section_headers_and_hero_off_grid_days_readout: { family: "Fraunces", weights: [600, 700] }
  ui_controls_carpentry_descriptions_and_navigation_tabs: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_watts_wh_energy_loads_kg_payload_mass_dimensions_and_usd_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端（>=1024px）采用全视口 100dvh 左右分屏，左侧为开阔自然光 3D 舞台（flex-1，不低于 60% 宽度），右侧固定 420px 触感亚麻工程配置轨道（内部留白 20px、卡片间距 14px、1px 石灰细线）。移动端（<1024px）采用纵向分层，上方 48dvh 为可交互 3D 舞台，下方 52dvh 为流畅可滚配置面板，两侧边距 16px 且所有触控目标 >=44px。"
radius: "温润木作触感：技术规格徽章与滑轨 6px，饰面与模块卡片 12px，画布悬浮机械状态开关与镜头预设采用 999px 全圆胶囊。"
---

# 3D 模块化旅居房车工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **建筑暖纸** `#F3EFE6` — 主自然光展厅底色、3D 舞台背景与制图画布
- **触感亚麻白** `#FAF7F1` — 右侧配置轨道面板、选配卡片与悬浮控制胶囊
- **制图石灰线** `#DDD5C6` — 1px 建筑极细分割线、卡片边框与仪表轨道
- **深林松青** `#1F3B34` — 主品牌强调色，用于激活标签、主 CTA 按钮、太阳能发电柱与离网续航高亮
- **峡谷赤陶** `#C85A32` — 温润户外辅强调色，用于载重警戒指示、电器能耗柱、采暖徽标与交互亮点
- **原铜赭金** `#B5843A` — 金属五金点缀色，用于锂电池遥测、木作榫卯标注与舱内暖灯指示
- **烟熏浓缩黑** `#1E1B18` — 主 Fraunces 标题、离网续航大字与高对比正文文字
- **暖岩深棕** `#5D554B` — 次级工程参数说明、尺寸标签与图表坐标轴（符合 WCAG AA 对比度）

## 字体排版
- **工坊展示标识、区块主标题与核心离网天数数字** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **界面控件、木作工艺描述与导航标签页** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽功率瓦数、Wh 能耗、千克荷载、毫米尺寸与美元报价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端（>=1024px）采用全视口 100dvh 左右分屏，左侧为开阔自然光 3D 舞台（flex-1，不低于 60% 宽度），右侧固定 420px 触感亚麻工程配置轨道（内部留白 20px、卡片间距 14px、1px 石灰细线）。移动端（<1024px）采用纵向分层，上方 48dvh 为可交互 3D 舞台，下方 52dvh 为流畅可滚配置面板，两侧边距 16px 且所有触控目标 >=44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 3D 建筑级房车几何与室内木作，程序化 512x512 CanvasTexture PBR 贴图（北欧白桦浅木纹、烟熏胡桃木、哑光鼠尾草饰面板、橡木地板条、编织亚麻布艺、防撕裂帐篷网格布、单晶硅太阳能板栅格与全地形深齿胎纹），内联 SVG 能量平衡图与 GVWR 荷载半圆仪表盘，以及 Lucide 矢量图标。零外部图片、零 HDRI、零远程模型。

## 形状与圆角
- 圆角规范：温润木作触感：技术规格徽章与滑轨 6px，饰面与模块卡片 12px，画布悬浮机械状态开关与镜头预设采用 999px 全圆胶囊。（规范档位：`full`）

## 动效语言
- 在「剖面三视图」「升顶阁楼」「厨台内舱」「后舱装备库」与「顶视平面图」5 个镜头预设间以 0.85s 三次缓动平滑切镜
- 铰链驱动的机械升顶动画，平滑将楔形车顶盖抬升至 28°，同步展开帆布帐壁并敞开纱网通风窗
- 同步双铰链后尾门开启运动（0° 至 135°），展开床下抽拉装备托盘与发光 LiFePO4 锂电池柜
- 流畅的卡座变床变形动画，将实木餐桌平稳降至卡座承托条并拼接亚麻坐垫形成平整大床
- 无级平滑的右侧车身剖面显隐过渡，并完整支持 prefers-reduced-motion 退化为利落直达状态

## 品牌语气
温润建筑木作质感、扎实户外工程素养、北欧制图室般克制精密——真诚耐看、细节丰盈，杜绝浮夸网红房车口号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-modular-camper-van-build-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
