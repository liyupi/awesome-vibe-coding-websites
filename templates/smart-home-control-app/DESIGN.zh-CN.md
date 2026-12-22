---
name: "智能家居控制 App"
name_en: "Smart Home Control App"
colors:
  calm_slate_dark: "#0E1116"
  frosted_card: "#171C24"
  warm_amber_light: "#FBBF24"
  cool_cyan: "#38BDF8"
  crisp_white: "#F8FAFC"
  slate_muted: "#94A3B8"
typography:
  room_titles_and_bento_card_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  device_labels_and_scene_descriptions: { family: "Inter", weights: [400, 500, 600, 700] }
  temperatures_kelvin_color_temp_aqi_humidity_and_kw_draw: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）采用 16px 左右内边距，并在固定 64px 底部标签栏上方保留 84px 底部安全留白；桌面端（>=1024px）呈现 236px 左侧边栏 + 12 列响应式 Bento 仪表盘。"
radius: "主 Bento 磁贴与恒温表盘卡片 18px，快捷场景按钮与开关 12px，房间切换标签与模式胶囊 999px。"
---

# 智能家居控制 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **沉静深岩暗** `#0E1116` — 主暗色建筑感画布背景
- **磨砂卡片灰** `#171C24` — Bento 控制磁贴、恒温表盘卡片与能耗面板
- **暖琥珀光** `#FBBF24` — 开启灯光辉光、制热模式、晨起/影院场景与亮度滑轨
- **清冽青蓝** `#38BDF8` — 制冷模式、空气质量遥测、电动窗帘与实时功耗曲线
- **利落纯白** `#F8FAFC` — 主温度读数、房间名称与激活控件
- **柔和岩灰** `#94A3B8` — 次级遥测标签、瓦数读数与未激活标签页

## 字体排版
- **房间标题与 Bento 卡片标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **设备标签与场景说明** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **温度、色温开尔文值、AQI、湿度与千瓦功耗** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）采用 16px 左右内边距，并在固定 64px 底部标签栏上方保留 84px 底部安全留白；桌面端（>=1024px）呈现 236px 左侧边栏 + 12 列响应式 Bento 仪表盘。
- 圆角：主 Bento 磁贴与恒温表盘卡片 18px，快捷场景按钮与开关 12px，房间切换标签与模式胶囊 999px。

## 动效语言
- 暖琥珀或冷青蓝径向环境光晕随亮度与色温滑块实时平滑缩放过渡。
- 调节温度时，SVG 恒温器弧线与旋钮平滑旋转响应。
- 尊重 prefers-reduced-motion 系统偏好；首屏全部内容立即可见。

## 视觉与图像风格
100% 利落的代码绘制硬件遥测视觉：交互式圆形 SVG 恒温表盘、动态 CSS/SVG 环境光晕灯控卡、实时逐小时功耗 SVG 面积图，以及 Lucide 智能设备图标。

## 品牌语气
沉静、建筑感、触感细腻、暗色磨砂硬件精密美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/smart-home-control-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
