---
name: "3D 旗舰零售空间规划器"
name_en: "3D Flagship Retail Space Planner"
colors:
  gallery_travertine: "#F4F1EA"
  terrazzo_linen: "#E9E3D7"
  monolith_ink: "#171717"
  spotlight_brass: "#B48544"
  dwell_emerald: "#246655"
  limestone_rule: "#D6CEC0"
typography:
  studio_brand_mark_store_concepts_lease_proposal_headings: { family: "Cormorant Garamond", weights: [500, 600] }
  fixture_catalog_sliders_merchandising_tabs: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  sku_count_sales_m_rent_ratio_footfall_capex_bom: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全屏 1440x900 建筑规划工作台：52px 顶部工作室栏、左侧 256px 18 款道具目录与材质方案栏、中央 Three.js 画廊剖面视口（支持切换 2D 平面分屏 + 底部灯光/动线/射灯/机位胶囊），以及右侧 296px 已选道具与实时零售经济/CapEx 检查器。移动端 390x844 上方呈现利落的 46vh 3D 画廊舞台，下方堆叠道具、经济模型与提案标签抽屉。"
radius: "建筑画廊的克制秩序：CAD 画布 2px、选项卡片 6px、灯光氛围与视图胶囊 999px。"
---

# 3D 旗舰零售空间规划器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊洞石** `#F4F1EA` — 主工作区背景与平面蓝图地面
- **水磨石亚麻** `#E9E3D7` — 侧边栏、道具卡片与经济指标磁贴
- **巨石墨黑** `#171717` — 标题、CAD 结构墙体与激活态控件
- **射灯黄铜** `#B48544` — 轨道射灯高光、当前选中态与主操作按钮
- **停留翡翠绿** `#246655` — 顾客动线路径、健康租售比与黄金停留区
- **石灰岩细线** `#D6CEC0` — 1px 建筑发丝线与面板边框

## 字体排版
- **工作室品牌字标、门店概念与租赁提案标题** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **道具目录、参数滑块与视觉陈列标签页** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **SKU 数量、坪效营收/m²、租售比 %、客流量与装修 CapEx 清单** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全屏 1440x900 建筑规划工作台：52px 顶部工作室栏、左侧 256px 18 款道具目录与材质方案栏、中央 Three.js 画廊剖面视口（支持切换 2D 平面分屏 + 底部灯光/动线/射灯/机位胶囊），以及右侧 296px 已选道具与实时零售经济/CapEx 检查器。移动端 390x844 上方呈现利落的 46vh 3D 画廊舞台，下方堆叠道具、经济模型与提案标签抽屉。
- 圆角：建筑画廊的克制秩序：CAD 画布 2px、选项卡片 6px、灯光氛围与视图胶囊 999px。

## 动效语言
- 平滑阻尼机位滑移（转角剖面主镜、临街橱窗视角、平视画廊漫游、正交俯视平面）。
- 沿弧形停留样条线流动的动态顾客客流光脉冲。
- 晨间日光、晚间画廊射灯与活动暖琥珀灯光系统即时切换。

## 视觉与图像风格
100% 程序化 Three.js 旗舰零售建筑模型、CanvasTexture 洞石/水磨石/橡木 PBR 贴图、半透明光锥以及 2D 平面图 SVG。

## 品牌语气
静谧建筑画廊式奢华：日光石灰岩的澄澈宁静、层次分明的轨道射灯张力、精准锐利的零售数据分析。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-flagship-retail-space-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
