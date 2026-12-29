---
name: "独立电影节排片选座官网"
name_en: "Indie Film Festival Seat Booking Site"
rounded: "none"
colors:
  screening_room_obsidian: "#0B0B0D"
  celluloid_slate: "#16161A"
  newsprint_chalk: "#F3F1EC"
  festival_vermilion: "#E03A2F"
  projector_amber: "#D99B43"
  ash_silver: "#8E8D94"
  reel_hairline: "#2A2A32"
typography:
  avant_garde_display_masthead: { family: "Syne", weights: [600, 700, 800] }
  editorial_notes_and_controls: { family: "Inter", weights: [400, 500, 600] }
  showtimes_print_gauges_and_seat_codes: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "棱角分明的欧洲电影期刊网格，容器最大宽度 max-w-[1360px]，移动端 24px / 桌面端 48px 水平留白，88px–120px 章节节奏并以严谨的 1px 片盘细线（#2A2A32）构筑边界。"
radius: "冷峻编辑影院几何：剧照画框、排片单元格与影片画册块采用 0px 锐利直角；单个影厅座位按钮与打孔票根采用 4px 精密微倒角。"
---

# 独立电影节排片选座官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **放映厅黑曜石** `#0B0B0D` — 全站深邃暗场影院主背景色
- **胶片板岩黑** `#16161A` — 抬升排片列表、选座图容器与入围影片卡片底色
- **报刊粉笔白** `#F3F1EC` — 高对比主标题、收藏电子票面纸张与锐利描边色
- **影节朱红** `#E03A2F` — 首屏届别色条、激活场馆标签与已选座位的标志性影院绒红强调色
- **放映机琥珀金** `#D99B43` — 首屏胶片徽标、35mm 拷贝角标及楼座尊享席位的暖钨丝光束强调色
- **银灰胶粒** `#8E8D94` — 导演署名、片长、座位坐标与次级元信息
- **片盘细线** `#2A2A32` — 框定排片表与画册网格的利落 1px 结构细线

## 字体排版
- **先锋展示报头** — Syne（OFL），字重 600/700/800。请自托管字体文件。
- **策展短评与交互控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **场次时刻、拷贝规格与座位编号** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：棱角分明的欧洲电影期刊网格，容器最大宽度 max-w-[1360px]，移动端 24px / 桌面端 48px 水平留白，88px–120px 章节节奏并以严谨的 1px 片盘细线（#2A2A32）构筑边界。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：三张风格高度统一、本地下载至 public/images/ 的深邃 35mm 影院摄影作品：hero.webp（16:9 暖钨丝放映光束斜穿空气微尘照亮朱红丝绒座席的现代主义暗场影厅）、projector.webp（4:3 琥珀钨丝光映照下的拉丝钢 35mm 电影放映机片盘与光学镜头微距）、auditorium.webp（4:3 暮色下清水混凝土柱廊、黑石倒影与朱红吸音幕布的现代电影节前厅）。

## 形状与圆角
- 圆角规范：冷峻编辑影院几何：剧照画框、排片单元格与影片画册块采用 0px 锐利直角；单个影厅座位按钮与打孔票根采用 4px 精密微倒角。（规范档位：`none`）

## 动效语言
- 点击影厅座位时呈现利落的 160ms 弹性按压微缩与色彩切换（胶片板岩黑 -> 影节朱红 / 放映机琥珀金）。
- 按场馆、展映日或策展单元筛选排片表行时呈现 260ms 平滑交叉淡入。
- 座位或场次变动时，实时打孔收藏电子票根触发克制的印章微脉冲反馈。
- 完整遵循 prefers-reduced-motion，且全部区块默认立即可见。

## 品牌语气
电影感、知性、凌厉且富有夜色氛围——仿佛印制在深墨黑卡纸上的欧洲 35mm 艺术影院展映手册。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/indie-film-festival-seat-booking-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
