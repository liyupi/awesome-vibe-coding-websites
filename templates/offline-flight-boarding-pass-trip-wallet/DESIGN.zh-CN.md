---
name: "离线航班登机牌行程钱包"
name_en: "Offline Flight Boarding Pass Trip Wallet"
colors:
  deep_aviation_navy: "#0B192C"
  tarmac_mist: "#F1F5F9"
  boarding_card_white: "#FFFFFF"
  runway_amber: "#F59E0B"
  gate_emerald: "#10B981"
  signage_slate: "#475569"
typography:
  giant_3_letter_iata_airport_codes_kix_cph_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  trip_tabs_checklist_items_phrase_cards: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  flight_numbers_gates_seat_codes_pnr_countdown_timers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "零边框响应式 PWA：390x844 移动端为全屏贴边应用外壳配吸底 4 标签导航栏；1440x900 桌面端展开为宽敞的双栏航空指挥网格（左侧：当前齿孔登机牌叠卡 + 新增航班；右侧：时间线 / 座位图 / 行李清单 / 常用语标签工作区）。"
radius: "富有纸品触感的 18px 齿孔登机牌卡片（两侧带半圆撕口凹槽）、12px 清单卡片与胶囊状态徽章。"
---

# 离线航班登机牌行程钱包 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深海航空蓝** `#0B192C` — 主应用顶栏、当前登机牌顶部色带与导视权威感
- **停机坪雾灰** `#F1F5F9` — 清爽日光级移动端与桌面端应用底色
- **登机牌纯白** `#FFFFFF` — 利落齿孔登机牌与行李清单卡片
- **跑道琥珀黄** `#F59E0B` — 即将登机提醒、优先登机区标签与转机预警指示
- **登机口翡翠绿** `#10B981` — 航班准点状态、已校验离线缓存徽章与已选座位填充
- **导视石板灰** `#475569` — 航站楼说明文字、行李重量与精致票面虚线齿孔

## 字体排版
- **巨幅三字 IATA 机场代码（KIX / CPH）与大标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **行程标签页、清单条目与常用语卡片** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **航班号、登机口、座位号、订座编码 PNR 与倒计时** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：零边框响应式 PWA：390x844 移动端为全屏贴边应用外壳配吸底 4 标签导航栏；1440x900 桌面端展开为宽敞的双栏航空指挥网格（左侧：当前齿孔登机牌叠卡 + 新增航班；右侧：时间线 / 座位图 / 行李清单 / 常用语标签工作区）。
- 圆角：富有纸品触感的 18px 齿孔登机牌卡片（两侧带半圆撕口凹槽）、12px 清单卡片与胶囊状态徽章。

## 动效语言
- 点击切换多航段登机牌时呈现顺滑的 220ms 卡片选中抬升动画（遵循 prefers-reduced-motion 时即时切换）
- 模拟机场闸机扫码的清脆条码高亮增亮模态层

## 视觉与图像风格
纯高水准航空矢量图形：确定性可扫码风格 SVG 二维码与 PDF417 登机条形码、虚线航迹弧线顶部路由图，以及交互式 2D 双通道/单通道客舱座位图 SVG。

## 品牌语气
瑞士机场导视系统邂逅精致航空纸品——沉静清晰、高对比度航站楼标识与顺手自然的单指触控体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/offline-flight-boarding-pass-trip-wallet · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
