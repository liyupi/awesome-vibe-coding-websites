---
name: "天气预报 App"
name_en: "Weather Forecast App"
colors:
  daytime_sky_top: "#6EC1FF"
  daytime_sky_horizon: "#DDF1FF"
  deep_sky_ink: "#0F2033"
  muted_slate_ink: "#334E68"
  solar_amber: "#F59E0B"
  storm_slate: "#1C2738"
  night_indigo: "#0B132B"
  frosted_card: "rgba(255, 255, 255, 0.72)"
typography:
  hero_temperature_city_display: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  forecast_copy_labels: { family: "Inter", weights: [400, 500, 600] }
  telemetry_coordinates_hourly_metrics: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "疏朗通透的大气感仪表盘网格：居中 max-w-6xl 容器、20px–24px 磨砂卡片内边距、16px Bento 卡片间距。"
radius: "柔和 20px 天气 Bento 卡片圆角、12px 内部仪表盘与标签圆角、999px 天气场景与单位切换胶囊。"
---

# 天气预报 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **晴空天顶蓝** `#6EC1FF` — 默认晴朗天气的上层天空渐变色
- **晴空地平浅蓝** `#DDF1FF` — 默认晴朗天气的地平线天空渐变色
- **深空墨蓝** `#0F2033` — 浅色日间晴空下的主正文与高对比度标题字色
- **柔和石板蓝** `#334E68` — 日间磨砂卡片上的次级标签与元数据文字
- **晨曦琥珀** `#F59E0B` — 温度范围条暖色端、紫外线提示与日出弧线
- **风暴岩灰** `#1C2738` — 降雨与雷暴天气的深沉大气背景
- **暗夜靛蓝** `#0B132B` — 晴朗星空夜背景，搭配清晰 #F4F7FB 亮白文字
- **磨砂玻璃面** `rgba(255, 255, 255, 0.72)` — 日间半透明磨砂面板底色，辅以锐利 1px 描边

## 字体排版
- **首屏大号气温与城市名展示** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **预报说明文案与指标标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **气象遥测数值、经纬度坐标与逐时读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：疏朗通透的大气感仪表盘网格：居中 max-w-6xl 容器、20px–24px 磨砂卡片内边距、16px Bento 卡片间距。
- 圆角：柔和 20px 天气 Bento 卡片圆角、12px 内部仪表盘与标签圆角、999px 天气场景与单位切换胶囊。

## 动效语言
- 持续 60fps 运行的 HTML5 Canvas 天空实景动画（飘移积云、带水花飞溅的斜向雨丝、轻盈雪花、翻涌薄雾带、分叉闪电瞬闪、闪烁群星与流星、金色日光射线）
- 切换城市或预览 7 种气象场景时呈现平滑的 400ms 色彩主题过渡
- 风格化降水雷达地图支持交互式播放/暂停时间轴循环
- 严格尊重 prefers-reduced-motion，在减弱动态模式下渲染清晰无闪烁的静态大气画面

## 视觉与图像风格
100% 代码绘制的大气气象视觉艺术：全视口 HTML5 Canvas 实时天空渲染器、锐利 SVG 风向罗盘、日出/日落太阳轨迹弧、SVG 月相图、风格化等高线降水雷达 Canvas 以及 Lucide 气象符号。

## 品牌语气
清澈冷冽的北欧大气仪表风格：通透光感的天空渐变、在日间晴空与夜间雷暴主题下均严守 WCAG AA 对比度的半透明磨砂卡片，以及精准对齐的等宽数字。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/weather-forecast-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
