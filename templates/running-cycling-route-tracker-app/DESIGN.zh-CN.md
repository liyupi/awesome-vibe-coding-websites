---
name: "跑步骑行路线追踪 App"
name_en: "Running Cycling Route Tracker App"
colors:
  trail_obsidian: "#0D1117"
  topo_charcoal: "#151B23"
  kinetic_trail_orange: "#FF5A1F"
  cardio_neon_lime: "#A3E635"
  altitude_ice_cyan: "#38BDF8"
  slate_topo_line: "#242E3D"
typography:
  app_headings_route_names_and_oversized_distance_stats: { family: "Space Grotesk", weights: [500, 600, 700] }
  feed_metadata_gear_notes_and_controls: { family: "Inter", weights: [400, 500, 600] }
  live_split_clock_pace_4_28_km_cadence_178_spm_and_elevation_gain: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "零伪手机边框——流式全视口 PWA：桌面端 1440x900 采用 236px 左侧导航栏 + 分屏地图/动态遥测区；移动端 390x844 采用清爽全屏视图 + 64px 吸底 4 标签栏（触控热区 >=44px）。"
radius: "运动风 12px-16px 卡片，配利落的 1px 边框与胶囊形项目切换按钮。"
---

# 跑步骑行路线追踪 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **山径曜石黑** `#0D1117` — 深色运动遥测主画布
- **等高线炭灰** `#151B23` — 运动卡片、地形图容器与侧边导航栏
- **动能越野橙** `#FF5A1F` — 实时 GPS 轨迹线、开始记录主按钮与当前激活标签
- **心肺霓虹青柠** `#A3E635` — 周目标达成进度、个人最佳徽章与步频高亮
- **海拔冰青蓝** `#38BDF8` — 海拔剖面渐变填充与骑行筛选强调色
- **板岩等高线** `#242E3D` — 地形等高线与 1px 卡片分割细线

## 字体排版
- **应用标题、路线名称与超大号里程数据** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **动态元数据、装备备注与界面控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时分段计时、配速（4:28 /km）、步频（178 spm）与累计爬升** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：零伪手机边框——流式全视口 PWA：桌面端 1440x900 采用 236px 左侧导航栏 + 分屏地图/动态遥测区；移动端 390x844 采用清爽全屏视图 + 64px 吸底 4 标签栏（触控热区 >=44px）。
- 圆角：运动风 12px-16px 卡片，配利落的 1px 边框与胶囊形项目切换按钮。

## 动效语言
- 实时记录过程中 GPS 信标沿 SVG 路径动态推进、柔和呼吸式实时状态圆点、平滑的海拔柱状悬浮反馈，并遵循 prefers-reduced-motion。

## 视觉与图像风格
纯代码绘制的风格化等高线地形 SVG 地图、多路线折线轨迹、海拔面积图与跑鞋里程磨损进度条。

## 品牌语气
充满动能、利落、硬核运动风、数据清晰——将专业 GPS 运动腕表的精准可读性带到 Web 端。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/running-cycling-route-tracker-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
