---
name: "越野跑爬升配速应用"
name_en: "Trail Running Elevation Pace App"
colors:
  alpine_chalk_paper: "#F7F5F0"
  summit_card_white: "#FFFFFF"
  pine_granite_ink: "#15201B"
  runnable_ridge_teal: "#0F766E"
  steep_climb_terracotta: "#C85028"
  topo_contour_rule: "#E3DFD6"
typography:
  course_titles_app_nameplate_summit_elevation_callouts: { family: "Space Grotesk", weights: [500, 600, 700] }
  aid_station_details_fueling_cues_trail_journal_notes: { family: "Inter", weights: [400, 500, 600] }
  gap_splits_5_14_km_grade_14_2_elevation_2_140_m_arrival_eta_03_42_10: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的单栏移动端山地人机工学布局（`max-w-[430px]`），配备拇指友好的配速调节控件与清爽的底部 3 标签栏（`剖面`、`分段`、`补给与日志`）。"
radius: "利落的 12px–14px 地形卡片与触感饱满的胶囊形赛道芯片。"
---

# 越野跑爬升配速应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **高山白垩纸** `#F7F5F0` — 主日光等高线越野 PWA 画布
- **峰顶卡片白** `#FFFFFF` — 海拔剖面图面板、补给站分段表与补给计时卡片
- **松岩墨黑** `#15201B` — 主标题、等高线标注与高对比度配速数字
- **可跑山脊青** `#0F766E` — 可跑坡度渐变、充裕关门余量徽章与激活标签页
- **陡坡赤陶橙** `#C85028` — 坡度 >12% 的陡峭爬升段、实时海拔滑块游标与「开始补给计时」按钮
- **等高线标尺灰** `#E3DFD6` — 精细 1px 高山海拔网格线

## 字体排版
- **赛道标题、应用名牌与顶峰海拔标注** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **补给站详情、补给提示与越野日志笔记** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **GAP 分段配速（`5:14 /km`）、坡度（`+14.2%`）、海拔（`2,140 m`）、预计到达时间（`03:42:10`）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的单栏移动端山地人机工学布局（`max-w-[430px]`），配备拇指友好的配速调节控件与清爽的底部 3 标签栏（`剖面`、`分段`、`补给与日志`）。
- 圆角：利落的 12px–14px 地形卡片与触感饱满的胶囊形赛道芯片。

## 动效语言
- 沿 SVG 山脊剖面图 60fps 丝滑指针/触控拖动，实时刷新海拔、瞬时坡度百分比与 GAP 配速
- 在 5 条精选山地赛道间切换时呈现流畅的山脊轮廓变形过渡

## 视觉与图像风格
100% 确定性 SVG 高山海拔剖面图、等高线地形装饰与坡度热力分段（零外部图片）。

## 品牌语气
瑞士高山等高线越野地图——沐浴日光的山岩白垩底色、精细等高线纹样、松针花岗岩墨色、赤陶色爬升标尺与利落的等宽表格配速数字。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/trail-running-elevation-pace-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
