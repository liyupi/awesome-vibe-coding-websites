---
name: "航班搜索预订网站"
name_en: "Flight Search Booking Website"
colors:
  midnight_aviation_navy: "#0D1B2A"
  warm_cloud_linen: "#F7F5F0"
  sandstone_boarding_card: "#EDE8DE"
  champagne_brass: "#C99D5A"
  horizon_cobalt: "#2563A6"
  deep_slate_ink: "#121D28"
typography:
  destination_titles_hero_headlines_boarding_pass_city_names: { family: "Fraunces", weights: [400, 600] }
  flight_cards_filters_add_ons_passenger_form: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  iata_codes_zrh_lis_kix_flight_numbers_durations_prices_seat_ids: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "共享 1240px 建筑感容器；将沉静的暖云亚麻白（#F7F5F0）航班与目的地模块，与深邃的午夜航空深蓝（#0D1B2A）交互式客舱选座及首屏章节交替编排。"
radius: "利落登机牌票面框型（10px-14px），搭配精致齿孔分割缺口与 1px 砂岩细线。"
---

# 航班搜索预订网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜航空深蓝** `#0D1B2A` — 首屏底色、深色客舱选座舞台、登机牌顶栏与主按钮背景
- **暖云亚麻白** `#F7F5F0` — 搜索结果、目的地画廊与结算页的阳光编辑主画布
- **砂岩登机卡色** `#EDE8DE` — 票价矩阵底面、航班行程卡与票根柔和底色
- **香槟黄铜金** `#C99D5A` — 甄选套房舱位高亮、已选座位光环、激活票价徽章与主 CTA 按钮
- **地平线钴蓝** `#2563A6` — 精选主舱座位、直飞航班徽章与激活航线弧线
- **深板岩墨色** `#121D28` — 暖云亚麻白背景上的高对比度正文墨色

## 字体排版
- **目的地标题、首屏主标与登机牌城市名** — Fraunces（OFL），字重 400/600。请自托管字体文件。
- **航班卡片、筛选器、附加项与乘客表单** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **IATA 三字码（ZRH/LIS/KIX）、航班号、飞行时长、票价与座位编号** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：共享 1240px 建筑感容器；将沉静的暖云亚麻白（#F7F5F0）航班与目的地模块，与深邃的午夜航空深蓝（#0D1B2A）交互式客舱选座及首屏章节交替编排。
- 圆角：利落登机牌票面框型（10px-14px），搭配精致齿孔分割缺口与 1px 砂岩细线。

## 动效语言
- 对调航线时触发顺滑航迹点动画；在 SVG 机身选座图中点选座位时呈现清脆高亮脉冲。
- 搜索 → 选座 → 附加服务 → 登机牌全流程顺滑递进；全面遵循 prefers-reduced-motion。

## 视觉与图像风格
六张风格统一的金色时刻航空与旅行摄影：云海海岸线之上的暖光机翼首屏、静谧精品平躺商务套房客舱、里斯本夕阳陶瓦山海海岸、京都秋光杉木庭院、雷克雅未克薄雾玄武岩地热温泉湖，以及瑞士阿尔卑斯雪山湖畔日出。

## 品牌语气
从容的瑞士与欧洲待客之道、精准的航空工业质感、清晰的触感反馈——严禁闪烁倒计时或低价聚合站式的视觉杂乱。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/flight-search-booking-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
