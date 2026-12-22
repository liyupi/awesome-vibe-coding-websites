---
name: "赛车手个人网站"
name_en: "Racing Driver Personal Website"
colors:
  carbon_graphite: "#121417"
  electric_cobalt: "#2F6BFF"
  safety_orange: "#FF6A1A"
  track_chalk: "#F2F2EF"
  paddock_slate: "#1C2027"
typography:
  driver_wordmark_race_numbers_display_headlines: { family: "Barlow Condensed", weights: [600, 700, 800] }
  editorial_copy_store_details: { family: "Inter", weights: [400, 500, 600] }
  lap_times_speed_gear_points_telemetry: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "满幅 3D 头盔影棚首屏，下方在 1280px 最大宽度网格中交替排布高密度遥测仪表盘与利落的编辑区块，390px 移动端零横向溢出。"
radius: "14px 工业切角质感卡片配 1px 细腻粉笔白描边；赛季涂装与区块锚点采用利落胶囊按钮。"
---

# 赛车手个人网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **碳黑石墨** `#121417` — 主暗色编辑背景与影棚地面
- **电光钴蓝** `#2F6BFF` — 主品牌强调色、激活遥测与第一赛季涂装
- **安全橙** `#FF6A1A` — 高速点缀、弯心路肩与第二赛季涂装
- **赛道粉笔白** `#F2F2EF` — 利落的编辑标题、明朗对比面板与粉笔白点缀
- **围场板岩** `#1C2027` — 卡片表层、仪表盘边框与遥测仪表

## 字体排版
- **车手字标、赛号与大号展示标题** — Barlow Condensed（OFL），字重 600/700/800。请自托管字体文件。
- **编辑正文与商店详情** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **圈速、车速、挡位与积分遥测** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：满幅 3D 头盔影棚首屏，下方在 1280px 最大宽度网格中交替排布高密度遥测仪表盘与利落的编辑区块，390px 移动端零横向溢出。
- 圆角：14px 工业切角质感卡片配 1px 细腻粉笔白描边；赛季涂装与区块锚点采用利落胶囊按钮。

## 动效语言
- 指针拖拽实现 360° 惯性头盔旋转，涂装配色与轮廓光随滚动进度及涂装胶囊平滑渐变。
- 支持滚动进度与滑块双驱动的发光赛车标记绕纯代码赛道飞驰，实时刷新车速、挡位、转速与横向 G 值。
- 围场幕后卡片与复刻周边卡片悬停时呈现细腻磁吸微倾效果。
- 遵循 prefers-reduced-motion，关闭惯性自旋与磁吸悬停，同时保持所有控件完全可交互。

## 视觉与图像风格
100% 纯代码打造的 Three.js 3D 雕塑感赛车头盔（Canvas 绘制涂装贴图）、交互式纯代码地球赛历、矢量赛道遥测图、平面设计风围场卡片以及 SVG 复刻头盔商店预览。

## 品牌语气
疾速动感、精密工程质感、自信利落的赛车运动编辑格调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/racing-driver-personal-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
