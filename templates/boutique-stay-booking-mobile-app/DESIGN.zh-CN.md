---
name: "精品民宿预订移动应用"
name_en: "Boutique Stay Booking Mobile App"
colors:
  sunlit_white: "#FFFEFC"
  warm_sand: "#F6F3ED"
  deep_slate: "#141B24"
  coastal_terracotta: "#E05A47"
  sea_teal: "#0D9488"
  slate_muted: "#52606D"
  sand_hairline: "#E5DFD5"
typography:
  brand_wordmark_stay_titles_boarding_pass_hero: { family: "Fraunces", weights: [400, 600] }
  app_interface_filters_amenities_forms: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  nightly_prices_door_codes_map_pins_dates: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全幅响应式 PWA 架构外壳：桌面端 224px 左侧导航栏 + 流动分屏工作区（56% 可滚动房源卡片区 / 44% 吸顶交互式 SVG 地图）；移动端全宽单栏布局，左右 16px 边距，底部预留 76px 安全内边距避开底部导航栏。"
radius: "温润大方的旅宿质感圆角（房源摄影卡片 14px-18px、搜索栏与分类胶囊 999px、带缺口票据边缘的数字入住通行证 20px）。"
---

# 精品民宿预订移动应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **晨光纯白** `#FFFEFC` — 主应用画布与详情面板底色
- **暖沙米白** `#F6F3ED` — 次级卡片、搜索胶囊与桌面端左侧导航栏底色
- **深邃板岩蓝** `#141B24` — 主标题、激活态胶囊与入住通行证页眉底色
- **海岸陶土红** `#E05A47` — 主预订 CTA、激活态地图价格图钉与已收藏爱心色
- **海湾青绿** `#0D9488` — 已确认预订徽章、水域等深线点缀与可订状态色
- **柔灰板岩** `#52606D` — 次级地理位置元信息与副标题（满足 WCAG AA >= 4.5:1 对比度）
- **暖沙细线** `#E5DFD5` — 利落的 1px 卡片描边与分割线

## 字体排版
- **品牌字标、居所名称与入住通行证主标题** — Fraunces（OFL），字重 400/600。请自托管字体文件。
- **应用界面、筛选项、设施清单与预订表单** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **每晚价格、智能门锁密码、地图价格图钉与入离日期** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全幅响应式 PWA 架构外壳：桌面端 224px 左侧导航栏 + 流动分屏工作区（56% 可滚动房源卡片区 / 44% 吸顶交互式 SVG 地图）；移动端全宽单栏布局，左右 16px 边距，底部预留 76px 安全内边距避开底部导航栏。
- 圆角：温润大方的旅宿质感圆角（房源摄影卡片 14px-18px、搜索栏与分类胶囊 999px、带缺口票据边缘的数字入住通行证 20px）。

## 动效语言
- 鼠标悬停房源卡片时，交互式 SVG 地图上对应的价格图钉平滑放大并切换为海岸陶土红（反之亦然）。
- 房源详情与预订抽屉具备顺滑的底部弹出/侧滑入场过渡，点击心愿单收藏爱心呈现富有触感的轻弹动效。
- 所有过渡效果在 prefers-reduced-motion 环境下优雅降级。

## 视觉与图像风格
六张风格统一的金色晨光建筑旅宿实景摄影，严格 1:1 映射 6 处风格各异的精选居所（悬崖雪松木屋、晨光海岸拱窗阁楼、桧木玄武岩温泉别院、烧杉松林玻璃屋、陶土庭院泡池别墅、山坡葡萄园石灰岩别馆），并辅以原创定制 SVG 编辑风格房东插画肖像。

## 品牌语气
沐浴日光、宁静雅致、杂志编辑般的旅宿品味与温暖克制的建筑权威感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/boutique-stay-booking-mobile-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
