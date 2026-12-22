---
name: "3D 模块化置物架配置器"
name_en: "3D Modular Shelving Configurator"
colors:
  architectural_plaster: "#F6F3EC"
  linen_surface: "#FFFFFF"
  forest_slate_ink: "#1A2624"
  terracotta_clay: "#C8553D"
  sage_accent: "#3D6B59"
  brushed_brass: "#C6973F"
  plaster_hairline: "#E0DACD"
typography:
  warm_architectural_brand_collection_titles: { family: "Fraunces", weights: [500, 600] }
  clean_configurator_controls_finish_swatches: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  millimeter_dimensions_load_kg_panel_count_price_totals: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "沉静宽敞的 1440x900 全视口桌面端配置器布局（零垂直裁切或溢出）：顶部 56px 精致建筑顶栏，宽裕的 3D 日光室内视口（约占 66% 宽度）与右侧 410px 参数化定制与实时报价栏形成均衡构图。在移动端（390x844）平滑适配为顶部醒目 3D 视口加下方紧凑分页式「尺寸 / 格位 / 饰面」控件。"
radius: "柔和北欧木作倒角：舞台与报价卡片 14px、输入框 10px、饰面色板 999px。"
---

# 3D 模块化置物架配置器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **建筑暖灰泥** `#F6F3EC` — 主体日光艺廊房间与工作区画布背景
- **亚麻纯白** `#FFFFFF` — 利落的配置器面板、价格汇总栏与规格卡片底色
- **深森岩墨** `#1A2624` — 主衬线标题、高对比度 UI 标签与主操作按钮
- **陶土赤红** `#C8553D` — 标志性暖调饰面强调色、选中格位高亮与尺寸引出标注
- **鼠尾草绿** `#3D6B59` — 结构承重达标指示、粉末喷涂色板与次级交互高亮
- **拉丝黄铜** `#C6973F` — 3D 柜门拉手五金、精致品质徽章与聚焦态微光
- **灰泥细线** `#E0DACD` — 1px 建筑感分割线与面板边框

## 字体排版
- **温润建筑感品牌与系列标题** — Fraunces（OFL），字重 500/600。请自托管字体文件。
- **清爽配置器控件与饰面色板** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **毫米尺寸、承重 kg、板件数量与价格总计** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：沉静宽敞的 1440x900 全视口桌面端配置器布局（零垂直裁切或溢出）：顶部 56px 精致建筑顶栏，宽裕的 3D 日光室内视口（约占 66% 宽度）与右侧 410px 参数化定制与实时报价栏形成均衡构图。在移动端（390x844）平滑适配为顶部醒目 3D 视口加下方紧凑分页式「尺寸 / 格位 / 饰面」控件。
- 圆角：柔和北欧木作倒角：舞台与报价卡片 14px、输入框 10px、饰面色板 999px。

## 动效语言
- 拖动滑块时瞬时参数化重建 3D 几何结构，并在切换「五金开合预览」或点击储物格时触发流畅的弹簧缓动柜门开合与抽屉滑出动画。
- 射线检测悬停高亮，以柔和陶土赤红描边勾勒单个储物格，让用户一眼感知任意格位皆可点击定制门板或抽屉。
- 全面遵循 prefers-reduced-motion，在减弱动效模式下保持利落直接的状态切换。

## 视觉与图像风格
100% 程序化 Three.js 日光室内地板与踢脚线墙角、带可见桦木多层板切边与拉丝黄铜拉手的倒角参数化立板/层板、可开合铰链柜门与顺滑双抽屉、可自由开关的风格化建筑软装道具（彩色精装书、哑光粗陶器皿、黑胶唱片叠放），以及清晰的 3D 毫米级尺寸引出标尺线。

## 品牌语气
温暖北欧建筑极简主义——沉静克制、触感温润、精密榫卯工艺、诚实材质表达、零视觉噪音。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-modular-shelving-configurator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
