---
name: "3D 地形路线规划器"
name_en: "3D Topographic Route Planner"
colors:
  expedition_paper: "#F4F1E8"
  map_card_white: "#FFFFFF"
  alpine_pine_ink: "#132A22"
  survey_vermilion: "#E84A27"
  glacial_sky: "#2563EB"
  topo_ochre: "#C89B3C"
  cartographic_hairline: "#D8D2C3"
typography:
  region_titles_route_headlines_key_stats: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_cartographic_labels_controls: { family: "Inter", weights: [400, 500, 600] }
  elevation_meters_grade_coordinates_gpx_distance: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "利落的 1440x900 桌面制图驾驶舱（零垂直裁切与水平溢出）：顶部 52px 测绘导航栏、宽阔的中央 3D 地形画布（约 70% 宽 × 72% 高），右侧配 340px 精致路线与图层控制台，底部配 156px 锐利交互式海拔剖面坞。移动端（390x844）依次垂直堆叠为顶部 3D 地形 → 海拔剖面条 → 紧凑控制区，确保零水平溢出。"
radius: "瑞士制图精度：地图舞台与海拔卡片 12px、图层开关 8px、航点徽标 999px。"
---

# 3D 地形路线规划器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **探险纸白** `#F4F1E8` — 主日光制图工作区画布
- **地图卡白** `#FFFFFF` — 悬浮遥测条、海拔图表坞与控制抽屉
- **高山松墨** `#132A22` — 主展示字体、地形等高线墨色与强分隔线
- **测绘朱红** `#E84A27` — 3D 贴地路线丝带、活动航点图钉与海拔剖面高亮
- **冰川天蓝** `#2563EB` — 水系/山脊点缀、当前地形图层切换与导出行动按钮
- **地形赭石** `#C89B3C` — 黄金时刻太阳指示器、山峰海拔标记与坡度警示色
- **制图细线** `#D8D2C3` — 1px 精密网格分隔线、罗盘刻度与面板边框

## 字体排版
- **区域标题、路线主标题与核心统计** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **清晰制图标签与交互控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **海拔米数、坡度百分比、坐标与 GPX 里程** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：利落的 1440x900 桌面制图驾驶舱（零垂直裁切与水平溢出）：顶部 52px 测绘导航栏、宽阔的中央 3D 地形画布（约 70% 宽 × 72% 高），右侧配 340px 精致路线与图层控制台，底部配 156px 锐利交互式海拔剖面坞。移动端（390x844）依次垂直堆叠为顶部 3D 地形 → 海拔剖面条 → 紧凑控制区，确保零水平溢出。
- 圆角：瑞士制图精度：地图舞台与海拔卡片 12px、图层开关 8px、航点徽标 999px。

## 动效语言
- 平滑的相机轨道阻尼，以及在 4 座程序化山体地块间切换时的柔和形变过渡。
- 悬停或拖动底部 SVG 海拔剖面图时，3D 路线信标沿贴地朱红色路线管实现 1:1 即时同步滑行。
- 拖动日照时间滑块（05:30 → 21:00）时，定向阳光角度与山体阴影长度实时旋转演变。

## 视觉与图像风格
100% 程序化 Three.js 剖面 3D 地形块，带分层岩层侧裙、高分辨率晕渲地貌与锐利瑞士等高线，可选坡度热力图与夜间等高线模式，发光测绘朱红 3D 路线管无缝贴合高程场，配编号山峰/航点图钉与指北针罗盘 HUD。

## 品牌语气
瑞士高山制图美学——锐利、权威、通透、富有触感且工程感十足。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-topographic-route-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
