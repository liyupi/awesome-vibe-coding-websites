---
name: "3D 全球风与海洋地球仪"
name_en: "3D Global Wind & Ocean Globe"
colors:
  abyssal_marine: "#050B16"
  bathymetry_slate: "#0B1526"
  telemetry_white: "#EEF4FA"
  bioluminescent_teal: "#00E5C4"
  thermal_coral: "#FF5D47"
  solar_amber: "#FFBE3B"
  observatory_hairline: "#1A2C47"
typography:
  observatory_title_layer_headers_big_metric_values: { family: "Space Grotesk", weights: [500, 600, 700] }
  scientific_explanations_layer_descriptions: { family: "Inter", weights: [400, 500, 600] }
  lat_lon_coordinates_hpa_pressure_knots_c_anomalies: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 1440x900 暗色科学观测台布局（零垂直裁切与横向溢出）：顶部 52px 图层控制栏、居中极具统治力的 3D 行星地球仪（约占 68% 宽度）与右侧 370px 精致遥测与观测站检视控制台并排。在 390x844 移动端优雅适配，顶部保留大尺寸 3D 地球画布，下方切换紧凑图层 / 浮标遥测标签页。"
radius: "精密遥测圆角规范：毛玻璃 HUD 卡片 14px、图层开关 8px、气压高度胶囊 999px。"
---

# 3D 全球风与海洋地球仪 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深海渊蓝** `#050B16` — 主深空观测台深邃背景
- **测深板岩** `#0B1526` — 半透明遥测面板、浮标检视器与图层停靠栏底色
- **遥测冷白** `#EEF4FA` — 主标题、经纬度坐标与清晰数字读数
- **生物荧光青** `#00E5C4` — 低温洋流流线、活跃遥测浮标信标与主行动按钮
- **热力珊瑚红** `#FF5D47` — 温暖湾流/黑潮洋流、高速急流核心与正海表温异常
- **太阳琥珀** `#FFBE3B` — 中速风带、风暴涡度中心与气压指示
- **观测台细线** `#1A2C47` — 1px 精密 HUD 分割线与经纬网线

## 字体排版
- **观测台主标题、图层名称与大号核心指标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **科学解说与图层描述文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **经纬度坐标、hPa 气压、节（knots）、°C 温度与异常值** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全视口 1440x900 暗色科学观测台布局（零垂直裁切与横向溢出）：顶部 52px 图层控制栏、居中极具统治力的 3D 行星地球仪（约占 68% 宽度）与右侧 370px 精致遥测与观测站检视控制台并排。在 390x844 移动端优雅适配，顶部保留大尺寸 3D 地球画布，下方切换紧凑图层 / 浮标遥测标签页。
- 圆角：精密遥测圆角规范：毛玻璃 HUD 卡片 14px、图层开关 8px、气压高度胶囊 999px。

## 动效语言
- 数千条生物荧光青、太阳琥珀与热力珊瑚红弯曲风场/洋流流线以 60fps 持续流淌于缓缓自转的 3D 球体之上。
- 点击任意 3D 遥测浮标（北大西洋暖流、黑潮暖流、赤道太平洋、南大洋、北太平洋急流、阿拉伯季风、德雷克海峡、北极极地涡旋）时，镜头平滑飞抵聚焦。
- 从 1000 hPa 近地面滑动至 250 hPa 高空急流时，粒子流速与环流形态平滑过渡，且严格遵循 prefers-reduced-motion。

## 视觉与图像风格
100% 程序化 Three.js 3D 地球仪，融合可辨识的大陆地貌、深邃海盆等深线、GLSL Fresnel 大气边缘辉光、发光球面流线、微尘星野以及可交互脉冲 3D 观测站图钉。

## 品牌语气
科学精准、海洋奇观、沉稳精密仪器权威感、刀锋般利落的排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-global-wind-ocean-globe · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
