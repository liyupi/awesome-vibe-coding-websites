---
name: "电动水翼通勤渡轮演示文稿"
name_en: "Electric Hydrofoil Commuter Ferry Deck"
colors:
  nordic_foam_alabaster: "#F6F8F9"
  deep_fjord_slate: "#0E1D2A"
  hydrofoil_signal_cyan: "#0891B2"
  wake_free_emerald: "#0F766E"
  brushed_hull_silver: "#E7EEF2"
  coastal_hairline: "#CBD7DF"
typography:
  crisp_nordic_industrial_display_slide_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  municipal_transit_narrative_tco_tables: { family: "Inter", weights: [400, 500, 600, 700] }
  knots_kwh_nm_wake_cm_seat_km_slide_counter: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口居中的 16:9 北欧演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现且无裁切；在 390x844 移动端提供清爽的响应式舞台与触控滑动。"
radius: "利落的 4px 技术示意图框与 6px 财务面板。"
---

# 电动水翼通勤渡轮演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **北欧浪沫雪花石** `#F6F8F9` — 主要通透北欧日光 16:9 幻灯片画布背景
- **深峡湾岩板蓝** `#0E1D2A` — 主几何标题、船体剪影与收尾深色幻灯片背景
- **水翼信号青** `#0891B2` — 主动浸没式水翼升力矢量、水道航线与进度导轨
- **无尾浪祖母绿** `#0F766E` — 能耗降幅曲线、CO2 减排徽章与正向 TCO 差值
- **拉丝船壳银** `#E7EEF2` — 内凹船舶遥测面板与交通对比表格
- **海岸细灰线** `#CBD7DF` — 1px 北欧网格边框

## 字体排版
- **利落北欧工业展示型幻灯片标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **市政交通论述正文与 TCO 表格** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **节数、kWh/nm、尾浪 cm、$/座公里与页码计数器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：视口居中的 16:9 北欧演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端完整呈现且无裁切；在 390x844 移动端提供清爽的响应式舞台与触控滑动。
- 圆角：利落的 4px 技术示意图框与 6px 财务面板。

## 动效语言
- 平滑的 220ms ease-out 幻灯片切换过渡（在 prefers-reduced-motion 下瞬时切换）
- 第 3 页实时 SVG 船体垂直抬升动画，在低速排水模式与 28 节腾空水翼模式之间切换

## 视觉与图像风格
定制内联 SVG 主动水翼船舶立面图、3 走廊海岸通勤航线图、水动力阻力曲线与市政 TCO 对比柱状图。

## 品牌语气
北欧工业极简主义——通透的北欧日光质感、利落的船舶蓝图优雅格调，以及经得起银行级审视的市政交通经济账。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/electric-hydrofoil-commuter-ferry-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
