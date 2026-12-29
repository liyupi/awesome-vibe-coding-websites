---
name: "3D 定制电动升降桌人体工学商店"
name_en: "3D Custom Standing Desk Ergonomics Store"
rounded: "full"
colors:
  warm_architectural_paper: "#F5F1E9"
  studio_linen_surface: "#FDFBF7"
  machined_graphite_steel: "#1B1E23"
  kiln_terracotta_signal: "#C4552D"
  oiled_studio_oak: "#C89D6C"
  forest_linoleum_moss: "#2F4A40"
  drafting_hairline_rule: "#DDD5C7"
  warm_muted_stone: "#6B655D"
typography:
  storefront_section_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  editorial_copy_controls_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  height_readouts_dimensions_specs_prices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "舒展建筑版式布局，居中容器 max-w-[1380px]，桌面端 24px–32px 栅格间距与 1px #DDD5C7 制图边框，区块纵向留白 72px–96px（移动端 48px）；首屏 62%/38% 左右分栏在 390x844 移动端自然堆叠（上方 ~360px 3D 视口、下方配置面板），零横向溢出。"
radius: "3D 工作室视口框与核心建筑卡片 14px，材质色卡与配件开关 10px，预设高度胶囊与购物袋计数徽章 9999px。"
---

# 3D 定制电动升降桌人体工学商店 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸建筑底** `#F5F1E9` — 门店主暖纸背景，点缀细微建筑制图网格韵律
- **工作室亚麻白** `#FDFBF7` — 悬浮配置器面板、姿态计算器卡片、参数区块与侧滑结账抽屉表面
- **精加工石墨钢** `#1B1E23` — 主展示标题、深色钢架漆面、高对比主按钮与蓝图线条色
- **窑变赤陶信号** `#C4552D` — 实时高度标尺、姿态高亮与选中态指示的工业信号强调色
- **油润工作室橡木** `#C89D6C` — 天然白橡木实木桌面色调与材质色卡强调色
- **森林苔藓油毡** `#2F4A40` — 建筑哑光亚麻油毡桌面饰面及声学/人体工学指标强调色
- **制图细标线** `#DDD5C7` — 锐利 1px 建筑边框、尺寸标尺与规格参数表分割线
- **暖调静音石灰** `#6B655D` — 次要工程元信息、单位标签与柔和注释文字色

## 字体排版
- **门店主标与区块展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文文案、交互控件与抽屉界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **高度读数、尺寸规格、参数与价格** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：舒展建筑版式布局，居中容器 max-w-[1380px]，桌面端 24px–32px 栅格间距与 1px #DDD5C7 制图边框，区块纵向留白 72px–96px（移动端 48px）；首屏 62%/38% 左右分栏在 390x844 移动端自然堆叠（上方 ~360px 3D 视口、下方配置面板），零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js WebGL PBR 工作室渲染 + 程序化 HTML5 Canvas 微距材质贴图 + 锐利建筑 SVG 工程蓝图与姿态侧立面图解，零外部图片、HDRI/GLTF 文件与商用硬件轮廓。

## 形状与圆角
- 圆角规范：3D 工作室视口框与核心建筑卡片 14px，材质色卡与配件开关 10px，预设高度胶囊与购物袋计数徽章 9999px。（规范档位：`full`）

## 动效语言
- 实时 60fps Three.js 三节伸缩立柱驱动：拖动高度滑块或点按坐姿（72 cm）、半站（92 cm）、站姿（112 cm）平滑驱动三节嵌套钢柱从 68 cm 伸缩至 122 cm，桌面、手控器、理线槽与显示器支架协同升降。
- 丝滑镜头视角切换（520ms 三次缓动）：在 3/4 工作室、正立面、桌下理线槽与木纹细节 4 视角间柔和过渡，拖拽时无缝交回阻尼 OrbitControls。
- 触感材质与配件切换：切换桌面饰面、宽幅尺寸、钢架漆面与 3D 配件即时更新三维几何与 PBR 贴图，附带 180ms 控件反馈零闪烁。
- 姿态实验室实时 SVG 轮廓插值：拖动身高滑块同步平滑更新坐/站人体比例、90 度前臂角标线与平视视线。
- 遵循 prefers-reduced-motion：关闭待机镜头微呼吸并直达目标高度与视角，保留完整 3D 交互。

## 品牌语气
暖纸建筑杂志极简美学融合日式北欧工业工程质感：温润纸面基底、精加工石墨黑油墨、毫米级精准读数与克制的窑变赤陶点缀。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-custom-standing-desk-ergonomics-store · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
