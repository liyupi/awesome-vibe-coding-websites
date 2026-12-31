---
name: "手作波霸与果茶定制点单小程序"
name_en: "Craft Boba & Tea Customizer App"
rounded: "full"
colors:
  rice_paper_canvas: "#FBF5EA"
  toasted_linen: "#F3E7D3"
  card_cream: "#FFFDF8"
  roasted_espresso_ink: "#2A1A14"
  warm_cocoa_muted: "#6B5144"
  burnt_caramel_oolong: "#C96A2B"
  ceremonial_matcha: "#2F6F4E"
  taro_velvet: "#7E4FA8"
  honey_yuzu: "#E5A024"
  kraft_paper_hairline: "#DFCBB1"
typography:
  display_headings_drink_titles_and_cup_stage_price_callouts: { family: "Fraunces", weights: [600, 700, 800] }
  ui_controls_descriptions_navigation_tabs_and_cart_line_items: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_kcal_readouts_currency_prices_queue_ticket_numbers_and_ready_timers: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "基于 8px 栅格的紧凑触控节奏：移动端卡片内边距 12px–16px、纵向间距 12px、触控热区 >= 44px；桌面端在 max-w-[1380px] 响应式工作区内采用 24px–32px 舒展留白与粘性双栏调杯舞台。"
radius: "温和圆润的手作卡片圆角：主调杯舞台与集章卡 24px，菜单卡与选项托盘 16px，按钮与选项胶囊 9999px 全圆角；配 1.5px 深焙浓缩墨或牛皮纸细线描边与 2px–3px 底部按压实影。"
---

# 手作波霸与果茶定制点单小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸画布** `#FBF5EA` — 页面主背景色，叠加极轻的程序化纸张颗粒纹理
- **烘焙亚麻** `#F3E7D3` — 抬升选项托盘、饮品杯舞台背景与触感选项胶囊底色
- **乳霜卡片** `#FFFDF8` — 激活态触感卡片、结账抽屉表面与集章卡片纸基
- **深焙浓缩墨** `#2A1A14` — 主展示标题、正文墨色与触感硬描边边框（对比度 >= 12:1）
- **暖可可次墨** `#6B5144` — 辅助描述、热量标签与元信息文字（在 #FBF5EA 上对比度 >= 6:1）
- **焦糖炭焙乌龙** `#C96A2B` — 品牌主强调色、加入购物袋主按钮、激活标签胶囊与甜度条填充色
- **仪式抹茶绿** `#2F6F4E` — 首屏强双色辅助主色，用于门店营业脉动点、抹茶徽章与集章确认态
- **丝绒芋泥紫** `#7E4FA8` — 轻快点缀色，用于小料高亮标签、集章里程碑与饮食偏好角标
- **蜂蜜柚子金** `#E5A024` — 温暖金黄点缀色，用于蜜酿波霸珍珠、星级标签与奖励横幅
- **牛皮纸细线** `#DFCBB1` — 卡片边框、撕拉取茶票虚线分隔与未选中选项描边

## 字体排版
- **展示标题、饮品主名与饮品杯舞台价格大字** — Fraunces（OFL），字重 600/700/800。请自托管字体文件。
- **界面控件、饮品说明、导航标签与购物袋明细** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽热量读数、金额数字、取茶票号与预计倒计时** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：基于 8px 栅格的紧凑触控节奏：移动端卡片内边距 12px–16px、纵向间距 12px、触控热区 >= 44px；桌面端在 max-w-[1380px] 响应式工作区内采用 24px–32px 舒展留白与粘性双栏调杯舞台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的程序化 SVG 插画与图标，零外部图片。核心为多层交互式 SVG 波霸杯，具备玻璃高光、杯垫投影、实时热敏贴纸、动态茶液渐变、黑糖挂壁虎纹、浮冰块、热饮杯套与热气、6 种小料层与芝士奶盖；菜单卡片复用迷你版 SVG 饮品杯渲染器。

## 形状与圆角
- 圆角规范：温和圆润的手作卡片圆角：主调杯舞台与集章卡 24px，菜单卡与选项托盘 16px，按钮与选项胶囊 9999px 全圆角；配 1.5px 深焙浓缩墨或牛皮纸细线描边与 2px–3px 底部按压实影。（规范档位：`full`）

## 动效语言
- 选项芯片、招牌预设卡与主操作按钮具备弹簧阻尼触觉按压回弹（点击态 translateY(2px) 伴随底影收拢）。
- 程序化 SVG 饮品杯顶部液面持续呈现轻柔正弦波纹，半透明浮冰块随液面柔和上下浮动。
- 触发式物理摇杯动效（阻尼侧倾 + 液面晃动 + 珍珠微弹），切换茶底或小料时带顺滑沉降过渡。
- 下单或兑换奖励时 8 枚集章卡触发油墨印章落印动效，并完整支持 prefers-reduced-motion 退化为瞬时状态。

## 品牌语气
温暖、手作、轻快且克制——如同洒满阳光的社区精品茶吧，配有印章牛皮纸菜单与干脆利落的触觉按压反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bubble-boba-tea-customizer-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
