---
name: "3D 等距城市街区规划器"
name_en: "3D Isometric Urban Block Planner"
colors:
  gallery_vellum: "#F3EFE6"
  basswood_tray: "#E8E1D3"
  drafting_charcoal: "#191C1E"
  terracotta_clay: "#C45E38"
  canopy_sage: "#346450"
  plinth_stone: "#D4CCBC"
typography:
  studio_wordmark_district_titles_competition_brief_headers: { family: "Cormorant Garamond", weights: [500, 600] }
  typology_cards_controls_zoning_legends: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  far_gfa_m_stories_solar_azimuth_altitude_uhi_c: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "满版 1440x900 城市规划工作站：52px 顶部命令栏、256px 左侧 14 类型建筑笔刷与层高侧栏、开阔居中的 Three.js 等距总图视口（底部悬浮机位 + 日照时刻 + 季节 + 剖面裁切 HUD），以及 292px 右侧城市主义 KPI 遥测、用地结构环形图与 2D 分区小地图栏。390x844 移动端在标签式类型库、日照/剖面与 KPI 抽屉上方堆叠醒目的 46vh 3D 城市街区舞台。"
radius: "建筑专著清晰规范：分区图 2px、卡片与笔刷 6px、视图与季节胶囊 999px。"
---

# 3D 等距城市街区规划器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊硫酸纸** `#F3EFE6` — 工作室背景与汇报图版留白边距
- **椴木托盘** `#E8E1D3` — 建筑类型画板与 KPI 侧边栏底色
- **制图炭黑** `#191C1E` — 标题、剖面箭头与激活态控件
- **陶土砖红** `#C45E38` — 选中地块高亮、热岛热点与主操作按钮
- **冠层鼠尾草** `#346450` — 绿地覆盖指标、公园类型与降温徽章
- **底座石线** `#D4CCBC` — 1px 建筑网格线与分隔边框

## 字体排版
- **工作室字标、片区标题与竞赛简报大标题** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **建筑类型卡片、交互控件与用地分区图例** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **容积率 FAR、总建面 GFA m²、层数、太阳方位角/高度角与热岛 Δ°C** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：满版 1440x900 城市规划工作站：52px 顶部命令栏、256px 左侧 14 类型建筑笔刷与层高侧栏、开阔居中的 Three.js 等距总图视口（底部悬浮机位 + 日照时刻 + 季节 + 剖面裁切 HUD），以及 292px 右侧城市主义 KPI 遥测、用地结构环形图与 2D 分区小地图栏。390x844 移动端在标签式类型库、日照/剖面与 KPI 抽屉上方堆叠醒目的 46vh 3D 城市街区舞台。
- 圆角：建筑专著清晰规范：分区图 2px、卡片与笔刷 6px、视图与季节胶囊 999px。

## 动效语言
- 顺滑阻尼镜头轨道与透视/等距视角过渡，放置地块时呈现柔和的建筑拔高生长微弹动效。
- 拖动日照时刻（06:00–20:00）或切换冬至/春秋分/夏至时，呈现 60fps 实时定向日光阴影弧线演变。
- 每次编辑地块时，实时 KPI 指标与用地构成条即时流畅重排。

## 视觉与图像风格
100% 程序化 Three.js 建筑椴木/重木/陶土城市街区模型、真实实时投影与锐利矢量用地分区图。

## 品牌语气
北欧建筑竞赛专著质感：克制温润的材质表现、精准犀利的分区遥测数据、绝无电子游戏卡通风。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-isometric-urban-block-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
