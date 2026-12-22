---
name: "浏览器飞行模拟游戏"
name_en: "Browser Flight Simulator Game"
colors:
  golden_horizon: "#FF9E5E"
  coastal_sky: "#3B7DD8"
  lagoon_teal: "#1C8C9E"
  terracotta_roof: "#E05A47"
  sunlit_sand: "#F2D7A0"
  pine_forest: "#2E6F52"
  hud_slate: "#0D1524"
typography:
  hud_titles_badges: { family: "Space Grotesk", weights: [600, 700] }
  aviation_instruments_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血 100vw × 100dvh 3D 画布，HUD 信息簇克制地内嵌于距边缘 16px 处，确保至少 75% 的视口面积留给纯净天空与群岛视野。"
radius: "半透明 HUD 仪表胶囊、活动切换器与触控操作盘统一使用 8px 圆角。"
---

# 浏览器飞行模拟游戏 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **落日地平线** `#FF9E5E` — 默认黄金时刻天空地平线辉光与机身受光面点缀
- **海岸晴空** `#3B7DD8` — 天空穹顶上部与日间大气渐变
- **泻湖青蓝** `#1C8C9E` — 自定义动态海洋着色器与海岸白色浪沫
- **陶瓦红** `#E05A47` — 机翼彩条、灯塔色带与港口小镇屋顶
- **暖阳金沙** `#F2D7A0` — 程序化岛屿沙滩与穿环赛道光门
- **松林深绿** `#2E6F52` — 实例化低多边形海岛雪松与松树丛
- **仪表深灰** `#0D1524` — 半透明航空 HUD 卡片（rgba(13,21,36,0.78)），搭配 #F4F7FC 高清文字与 #FFB547 琥珀色仪表刻度

## 字体排版
- **HUD 标题与徽标** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **航空仪表与遥测数据** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全出血 100vw × 100dvh 3D 画布，HUD 信息簇克制地内嵌于距边缘 16px 处，确保至少 75% 的视口面积留给纯净天空与群岛视野。
- 圆角：半透明 HUD 仪表胶囊、活动切换器与触控操作盘统一使用 8px 圆角。

## 动效语言
- 60fps 丝滑街机空气动力学手感，配合滚转时的摄像机弹簧滞后、旋转螺旋桨光盘、起伏海浪着色器与缓缓飘移的云团。
- 首帧立即进入黄金时刻自动巡航盘旋轨道，在任何用户输入前即呈现生机勃勃的飞行场景。
- 尊重 prefers-reduced-motion 偏好，自动衰减镜头抖动与云层飘移速度。

## 视觉与图像风格
100% 程序化 Three.js 低多边形 3D 世界，包含自定义 GLSL 海浪与海岸浪沫着色器、棱面岛屿高度场、实例化松林、彩绘港口小屋、红白条纹灯塔、柏油跑道、天空渐变穹顶，以及明亮的陶瓦红配奶白色双浮筒水上飞机。

## 品牌语气
轻快、富有探索感的海岸航空风格——清晰的仪表读数、富有温度的低多边形趣味美学，零冗余干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-flight-simulator-game · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
