---
name: "3D 模块化露营木屋配置器"
name_en: "3D Modular Camper Cabin Configurator"
rounded: "full"
colors:
  warm_limestone_paper: "#F3EFE7"
  sanded_birch_surface: "#EAE3D5"
  charred_cedar_ink: "#161816"
  lichen_slate: "#595D56"
  alpine_pine_green: "#1F4A3B"
  kiln_copper_oxide: "#C45A28"
  drafting_hairline_rule: "#D5CDC0"
  alpine_dusk_slate: "#192028"
typography:
  architectural_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_interface_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  cad_telemetry_dimensions_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "最大宽度 1380px 的居中建筑版式容器，移动端 24px / 桌面端 40px 外边距，主要板块之间以清晰 1px 制图细线分隔，编辑区纵向节奏 72px–96px，并确保 1440x900 桌面首屏即刻完整呈现 3D 配置器核心舞台。"
radius: "硬朗克制的工业建筑质感：结构面板、蓝图画框与配置卡采用 2px 至 4px 锐利微圆角；9999px 全圆胶囊仅用于 3D 舞台上紧凑的视角预设按钮与状态指示徽章。"
---

# 3D 模块化露营木屋配置器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖石灰纸白** `#F3EFE7` — 主页面背景与建筑制图纸基底
- **细磨桦木浅底** `#EAE3D5` — 次级参数卡片、CAD 蓝图画板与表单容器底色
- **炭化雪松墨黑** `#161816` — 主文字排印、细线制图分割线与高对比度舞台控制胶囊
- **地衣岩灰** `#595D56` — 次级说明文字、单位标注与 CAD 尺寸标尺文字
- **高山冷杉绿** `#1F4A3B` — 品牌主强调色，用于选中态配置卡、遥测徽章、蓝图高亮与结构标注
- **窑烧氧化铜** `#C45A28` — 高对比度工业主行动按钮、实时光伏能量指示器与黄昏室内暖光点缀
- **制图细线灰** `#D5CDC0` — 1px 建筑网格边框、表格分隔线与 CAD 十字准星线条
- **高山暮色岩板** `#192028` — 深色建筑对比带，用于黄昏灯光舞台背景与离网工程参数展带

## 字体排版
- **建筑展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文与界面标签** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **CAD 遥测、尺寸与报价等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：最大宽度 1380px 的居中建筑版式容器，移动端 24px / 桌面端 40px 外边距，主要板块之间以清晰 1px 制图细线分隔，编辑区纵向节奏 72px–96px，并确保 1440x900 桌面首屏即刻完整呈现 3D 配置器核心舞台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码原生绘制、零外部位图：使用 Three.js 实时渲染建筑木屋并结合程序化 CanvasTexture PBR 木纹与直立锁边铝板凹凸贴图，搭配风格化高山林地平台与针叶树剪影、精密 2D SVG 建筑平面图与墙体剖面图，以及 Lucide 图标。

## 形状与圆角
- 圆角规范：硬朗克制的工业建筑质感：结构面板、蓝图画框与配置卡采用 2px 至 4px 锐利微圆角；9999px 全圆胶囊仅用于 3D 舞台上紧凑的视角预设按钮与状态指示徽章。（规范档位：`full`）

## 动效语言
- Three.js 视角预设切换采用 650ms 三次缓出平滑插值；空闲时保持轻柔缓慢的自动旋转展示，用户指针一经拖拽即刻平滑让权。
- 日光至黄昏照明切换采用 550ms 渐变过渡，同步插值天空渐变色、平行太阳高度角、阴影暖度以及室内琥珀色暖光点光源。
- 分项美元总价与 CAD 建筑面积遥测数值采用 220ms 顺滑数字滚动过渡，并启用 tabular-nums 等宽数字对齐。
- 材质色块按钮、户型选项卡与蓝图分区标点提供 180ms 细微边框与指示器阻尼反馈；在 prefers-reduced-motion 下全面降级为干脆的瞬时状态切换。

## 品牌语气
建筑感、沉静、富有触感且以工程指标为导向：将北欧工作室的克制美学与严谨的结构参数、透明分项定价融为一体。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-modular-camper-cabin-configurator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
