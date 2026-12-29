---
name: "保龄球馆订道与实时记分小程序"
name_en: "Bowling Alley Lane Booking Mini-App"
rounded: "full"
colors:
  midnight_alley_indigo: "#11131C"
  smoked_velvet_booth: "#1A1E2D"
  warm_pin_ivory: "#FAF4E6"
  chrome_booth_slate: "#9AA3BA"
  maraschino_neon_coral: "#FF4D6D"
  arcade_marquee_amber: "#FFB703"
  electric_pinball_teal: "#2EE6C5"
  lane_wood_charcoal: "#262C40"
typography:
  retro_marquee_wordmark_screen_headings_lane_zone_titles_and_bold_ctas: { family: "Space Grotesk", weights: [500, 600, 700] }
  bowler_profiles_snack_descriptions_split_pay_notes_and_helper_hints: { family: "Inter", weights: [400, 500, 600] }
  10_frame_scoreboard_digits_x_spare_marks_us_shoe_sizes_ball_weights_prices_and_split_shares: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 移动视口遵循干脆的 4px 俏皮暗色栅格：16px 左右页边距、12px 卡片间距、14px 卡片内边距、细腻 1px `#FAF4E6/10` 镀铬描边，每个球道卡位、鞋码芯片、投球模拟键、小食步进器与底栏项均保证不小于 44px 触控尺寸。桌面端（>640px）保留 36px 舒展边距，居中并排呈现 410px 同步酒廊总览侧栏与 390px 极简建筑感移动视口壳层，两者间距 52px。"
radius: "暗色丝绒酒廊卡片、球道平面图框与记分板外框 18px，鞋码芯片、瓶数按键与小食卡 12px，分区筛选胶囊、全中/补中徽章与已付开关全胶囊圆角 9999px，球手编辑抽屉顶部圆角 22px，桌面建筑感移动视口壳层外圆角 36px。"
---

# 保龄球馆订道与实时记分小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜球道靛** `#11131C` — 浓郁复古暗夜移动端主画布与霓虹酒廊桌面展示底色
- **烟熏丝绒卡座** `#1A1E2D` — 抬升暗色球道卡片、记分牌外框、小食卡片与分账小票表面
- **暖球瓶象牙白** `#FAF4E6` — 高对比主标题、球手姓名、复古记分数字与暗色高可读正文
- **镀铬卡座灰** `#9AA3BA` — 次级鞋码、局次说明、拼盘配料与未激活底栏标签
- **霓虹樱桃珊瑚** `#FF4D6D` — 俏皮复古主按钮强调色、全中播报、VIP 酒廊高亮与结账角标
- **街机灯牌琥珀** `#FFB703` — 选中球道流光、全中（X）符号、领跑球手皇冠与暖枫木道面点缀
- **电光弹球青** `#2EE6C5` — 空闲可订球道灯、补中（/）徽章、分账已结勾选与入场凭证确认态
- **球道暗木炭** `#262C40` — 细腻抬升边框、未选鞋码芯片与清晰 10 局记分格分隔线

## 字体排版
- **复古灯牌字标、页面标题、球道分区标题与醒目主按钮** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **球手档案、小食描述、分账说明与提示文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **10 局记分数字、X/补中符号、鞋码、球重、单价与 AA 分摊金额** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动视口遵循干脆的 4px 俏皮暗色栅格：16px 左右页边距、12px 卡片间距、14px 卡片内边距、细腻 1px `#FAF4E6/10` 镀铬描边，每个球道卡位、鞋码芯片、投球模拟键、小食步进器与底栏项均保证不小于 44px 触控尺寸。桌面端（>640px）保留 36px 舒展边距，居中并排呈现 410px 同步酒廊总览侧栏与 390px 极简建筑感移动视口壳层，两者间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的复古矢量 SVG 图形与 Lucide 图标，零外部图片请求。包含复古球瓶与 V 形霓虹徽标 [BRAND]、带枫木助跑箭头与常规/护栏/VIP 分区的交互式 8 道俯视 SVG 保龄球馆平面图、记分板上的动态 10 瓶三角瓶阵 SVG、俏皮多彩几何球手头像徽章、定制复古美式餐吧矢量小食图标，以及确定性高对比 SVG 球道入场二维码通行证。

## 形状与圆角
- 圆角规范：暗色丝绒酒廊卡片、球道平面图框与记分板外框 18px，鞋码芯片、瓶数按键与小食卡 12px，分区筛选胶囊、全中/补中徽章与已付开关全胶囊圆角 9999px，球手编辑抽屉顶部圆角 22px，桌面建筑感移动视口壳层外圆角 36px。（规范档位：`full`）

## 动效语言
- 在俯视 SVG 保龄球馆平面图上选中球道时，街机灯牌琥珀球道边缘在 200ms cubic-bezier(0.22, 1, 0.36, 1) 内点亮光晕并脉冲照亮球瓶区。
- 在实时记分板掷出全中（X）或补中（/）时，SVG 10 瓶三角阵中的被击倒球瓶在 220ms 内顺滑倒下，并弹出街机琥珀或电光弹球青庆祝徽章。
- 加购球道边小食拼盘时，等宽购物车角标轻弹，每人 AA 均摊金额在 180ms 内平滑刷新。
- 在 #/checkout 切换任意球友的「已付 / 待付」芯片时，电光弹球青结算进度条在 220ms 内平滑推进。
- 全部霓虹脉冲、球瓶击倒与视图切换动画均严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
俏皮的中世纪复古街机格调、温润暗夜酒廊霓虹光影、灵动电子记分牌质感，微醺灯光下依然社交感十足、一眼清晰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bowling-alley-lane-booking-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
