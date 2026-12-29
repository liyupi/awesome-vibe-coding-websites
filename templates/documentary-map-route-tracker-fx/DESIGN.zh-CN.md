---
name: "纪录片地图航线追踪动效"
name_en: "Documentary Map Route Tracker FX"
rounded: "none"
colors:
  archival_parchment_sea: "#E6DBC5"
  parchment_land_relief: "#F4EDE0"
  archival_contour_ink: "#1F2320"
  vermilion_route_ink: "#C93B2B"
  nautical_teal_secondary: "#1E5C63"
  tactical_blueprint_sea: "#0B1320"
  blueprint_land_plate: "#142338"
  signal_amber_telemetry: "#F59E0B"
  radar_cyan_graticule: "#38BDF8"
typography:
  map_cartouche_headline_region_labels_and_waypoint_serif_titles: { family: "Fraunces", weights: [400, 600, 700] }
  floating_studio_controls_inspector_drawer_inputs_and_modal_tabs: { family: "Inter", weights: [400, 500, 600] }
  coordinates_bearing_degrees_elevation_meters_distance_km_timecode_and_code_snippets: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 100vw x 100vh 零外边距纯舞台；地图图框内嵌于画布左上角 28px 处；底部悬浮控制胶囊距底边 16px，紧凑胶囊控件之间保持 8px 间距。"
radius: "画布内部采用锐利的 2px-4px 切角制图 HUD 标注框；底部舞台控制条采用 9999px 全圆角胶囊按钮与 14px 圆角磨砂悬浮参数抽屉。"
---

# 纪录片地图航线追踪动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **古籍海图羊皮纸** `#E6DBC5` — 羊皮纸主题下的暖调制图海洋底色
- **羊皮纸地形陆地** `#F4EDE0` — 搭配多层棕褐等高线环的隆起矢量陆地填充色
- **古籍等高线墨黑** `#1F2320` — 主衬线标题、海岸线、罗盘刻度与高对比度 HUD 墨色
- **朱砂航线墨红** `#C93B2B` — 动态虚线主航线弧、雷达脉冲核心与当前激活航标信标色
- **深海青绿辅色** `#1E5C63` — 水深等深线、方位向量辅助线与次级 HUD 标签色
- **战术蓝图深海蓝** `#0B1320` — 深色战术蓝图主题下的深石板海洋底色
- **蓝图地形板块** `#142338` — 战术蓝图主题下带发光等高阶梯的矢量陆地轮廓色
- **信号琥珀遥测黄** `#F59E0B` — 战术蓝图主题下的高对比度发光航线、移动信标与激活遥测高亮色
- **雷达青色经纬线** `#38BDF8` — 战术蓝图主题下的经纬刻度线、脉冲光晕环与海拔剖面轨迹色

## 字体排版
- **地图图框标题、区域标注与航点衬线标题** — Fraunces（OFL），字重 400/600/700。请自托管字体文件。
- **悬浮控制台按钮、参数抽屉输入项与代码弹窗标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **经纬度坐标、航向角度、海拔米数、里程公里数、时间码与代码片段** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw x 100vh 零外边距纯舞台；地图图框内嵌于画布左上角 28px 处；底部悬浮控制胶囊距底边 16px，紧凑胶囊控件之间保持 8px 间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创 HTML5 Canvas 2D 程序化矢量制图，包含多岛屿与海岸半岛多边形轮廓、4 层嵌套地形高程等高线、细腻海洋排线等深带、带边缘经纬度刻度的精密网格、罗盘方位盘、离屏程序化古籍纸张颗粒噪点纹理及锐利几何 HUD 引导线，零外部图片或地图瓦片。

## 形状与圆角
- 圆角规范：画布内部采用锐利的 2px-4px 切角制图 HUD 标注框；底部舞台控制条采用 9999px 全圆角胶囊按钮与 14px 圆角磨砂悬浮参数抽屉。（规范档位：`none`）

## 动效语言
- 由 renderMapFrame(t) 中时间 t 纯粹驱动的 8.0 秒无缝确定性循环，采用三次贝塞尔缓动实现航点间的平滑加减速。
- 2.5D 倾斜透视投影（26 度细腻纵深透视与正交地形阴影偏移），配备阻尼平滑镜头跟拍与缩放，紧随航线前端并在收尾阶段自然拉远展现全廊。
- 双层柔光叠加的动态虚线测地线贝塞尔航线、清晰尾迹进度线、方向折线箭头，以及严格贴合曲线切线方向的矢量船只/飞行器图标。
- 每个途经航点与实时移动信标持续扩散的同心声呐雷达波纹，可选同步轻柔的 Web Audio 合成声呐滴答声。
- 带折线引导线的浮动 HUD 遥测卡片错落机械式浮现，实时插值显示里程（km）、海拔/高度剖面迷你折线图、航向度数与航段编号。

## 品牌语气
权威克制的编辑部制图美学，融合精致的古籍印刷肌理与沉着精准的战术仪表质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/documentary-map-route-tracker-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
