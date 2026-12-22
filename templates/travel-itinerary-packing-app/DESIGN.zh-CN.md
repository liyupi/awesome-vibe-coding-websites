---
name: "旅行行程与行李打包应用"
name_en: "Travel Itinerary & Packing App"
colors:
  sunlit_sand: "#FDFBF7"
  card_white: "#FFFFFF"
  ocean_ink: "#0F2537"
  mediterranean_teal: "#0D9488"
  sunset_coral: "#F97316"
  warm_driftwood: "#64748B"
typography:
  editorial_travel_titles_and_place_headings: { family: "Fraunces", weights: [600, 700] }
  schedule_descriptions_checklists_and_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  stop_times_booking_refs_currency_rates_and_packing_counts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）为底部固定的 64px 标签栏留出清晰净空。桌面端（>=1024px）呈现全高 236px 侧边栏 + 左侧时间轴与右侧风格化海岸路线图 / 行程准备度分栏。"
radius: "首图横幅与去处卡片采用 18px，时间轴站点卡片采用 14px，第 1 天–第 5 天切换胶囊与货币切换采用 999px。"
---

# 旅行行程与行李打包应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳沙白** `#FDFBF7` — 温暖日光纸感应用画布
- **卡片纯白** `#FFFFFF` — 行程站点、预算卡片与打包分组
- **深海墨蓝** `#0F2537` — 主标题、首图遮罩与深海质感卡片
- **地中海青** `#0D9488` — 激活天数标签、路线连线、已打包勾选与主按钮
- **落日珊瑚** `#F97316` — 预订徽章、汇率高亮、美食坐标与添加站点按钮
- **暖漂木灰** `#64748B` — 辅助备注、时长与预订确认码

## 字体排版
- **编辑风旅行标题与地点标题** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **行程说明、打包清单与界面文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **站点时间、预订编号、汇率与打包计数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）为底部固定的 64px 标签栏留出清晰净空。桌面端（>=1024px）呈现全高 236px 侧边栏 + 左侧时间轴与右侧风格化海岸路线图 / 行程准备度分栏。
- 圆角：首图横幅与去处卡片采用 18px，时间轴站点卡片采用 14px，第 1 天–第 5 天切换胶囊与货币切换采用 999px。

## 动效语言
- 每个日程站点均支持流畅展开/折叠预订详情手风琴。
- 实时更新的打包进度条与即时汇率换算反馈。
- 尊重 prefers-reduced-motion；所有内容即时可见。

## 视觉与图像风格
六张风格统一的黄金时刻海岸旅行摄影，采用温暖编辑风 35mm 光影（松石蓝海湾、悬崖露台酒店、木质帆船渔港、海景露天咖啡餐桌、迷迭香悬崖步道、落日扬帆），画面零文字零标志。

## 品牌语气
阳光明媚、松弛宁静、编辑杂志感、井然有序的海岸愉悦氛围。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/travel-itinerary-packing-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
