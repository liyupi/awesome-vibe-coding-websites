---
name: "移动端悬浮变形购物车栏"
name_en: "Mobile Floating Cart Morph Bar"
rounded: "full"
colors:
  pure_gallery_white: "#FFFFFF"
  obsidian_lacquer_chassis: "#111113"
  smoked_graphite_well: "#191A1F"
  anodized_hairline_edge: "#2A2B32"
  warm_alabaster_ivory: "#F7F4EE"
  cashmere_stone_muted: "#9A958C"
  satin_champagne_brass: "#D4AF72"
  deep_espresso_cta_ink: "#15120D"
  atelier_emerald_seal: "#34D399"
typography:
  luxury_brand_atelier_wordmark_and_refined_sheet_subtitle_accents: { family: "Cormorant Garamond", weights: [500, 600] }
  cart_header_label_object_names_variant_descriptors_shipping_progress_text_and_express_checkout_cta: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  rolling_vertical_tabular_odometer_prices_line_subtotals_quantity_stepper_counters_and_copyable_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "视觉居中的零杂讯纯白工作室舞台（min-h-[100dvh] w-full flex flex-col items-center justify-center p-4 py-8 pb-20 sm:pb-8 overflow-x-hidden），无任何外部导航栏、营销大标题、商品目录页或可见页脚。展开变形订单抽屉宽 w-[min(404px,calc(100vw-32px))]，内留白 20px，纵向节奏 12px；紧凑悬浮胶囊宽 w-[min(348px,calc(100vw-32px))]、高 64px，触控热区 >=44px，390x844 与 1440x900 视口严格 0px 横向溢出。"
radius: "30px 雕塑感黑曜石漆面抽屉（rounded-[30px]）平滑变形为 9999px 全圆角紧凑悬浮购物车胶囊，16px 凹陷商品行卡片与器物缩略槽，全圆角胶囊（9999px）步进器、计数角标、极速结账按钮与右下角 Controls/Code 触发器，以及 18px 向上弹出浮层。"
---

# 移动端悬浮变形购物车栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯净画廊白** `#FFFFFF` — 零杂讯全视口极简纯白工作室画布
- **黑曜石漆面机身** `#111113` — 标志性雕塑感暗色奢品变形购物车栏与展开摘要抽屉外壳
- **烟熏石墨凹槽** `#191A1F` — 黑曜石抽屉内部的商品行、触感 +/- 步进槽与随手加购伴侣栏
- **阳极细线描边** `#2A2B32` — 1px 精致外框描边、行分隔线与步进按钮轮廓
- **暖雪花象牙白** `#F7F4EE` — 商品主标题、工坊顶栏字标、里程表主数字与高对比文字
- **羊绒暖石次色** `#9A958C` — 规格副标（'180ml · 琥珀玻璃'）、配送摘要副文案与次要控件
- **缎面香槟黄铜** `#D4AF72` — 标志性极速结账主按钮、飞入微徽章光珠、免运费进度填充与高亮计数点缀
- **浓缩深咖按钮墨** `#15120D` — 直接渲染在缎面香槟黄铜按钮上的 WCAG AAA 高对比文字
- **工坊翡翠印记** `#34D399` — 免运费解锁状态与极速结账确认回执印章

## 字体排版
- **奢品 [BRAND] 工坊字标与抽屉优雅副标题点缀** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **购物袋标题、器物名称、规格说明、运费进度文案与极速结账按钮** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **纵向滚轮等宽里程表价格、单行小计、数量步进数字与可复制 TSX/CSS 代码视图** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：视觉居中的零杂讯纯白工作室舞台（min-h-[100dvh] w-full flex flex-col items-center justify-center p-4 py-8 pb-20 sm:pb-8 overflow-x-hidden），无任何外部导航栏、营销大标题、商品目录页或可见页脚。展开变形订单抽屉宽 w-[min(404px,calc(100vw-32px))]，内留白 20px，纵向节奏 12px；紧凑悬浮胶囊宽 w-[min(348px,calc(100vw-32px))]、高 64px，触控热区 >=44px，390x844 与 1440x900 视口严格 0px 横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制极简奢品器物缩略图与矢量界面工艺，零外部图片请求。包含嵌入暖烟熏玻璃方槽内的定制微缩 SVG 器物剪影（极简药房琥珀滴管瓶、拉丝黄铜置物盘、哑光陶瓷香膏罐、织纹亚麻旅行袋）以及锐利 Lucide 1.75px 描边图标。

## 形状与圆角
- 圆角规范：30px 雕塑感黑曜石漆面抽屉（rounded-[30px]）平滑变形为 9999px 全圆角紧凑悬浮购物车胶囊，16px 凹陷商品行卡片与器物缩略槽，全圆角胶囊（9999px）步进器、计数角标、极速结账按钮与右下角 Controls/Code 触发器，以及 18px 向上弹出浮层。（规范档位：`full`）

## 动效语言
- 在紧凑悬浮胶囊与展开明细摘要抽屉之间切换时，执行丝滑 420ms 弹簧布局变形（cubic-bezier(0.22, 1, 0.36, 1)），平滑插值容器宽度、最大高度、圆角（9999px <-> 30px）以及间隔 40ms 的商品行渐显上浮入场。
- 每次单价或总计变动时，仅在 PriceOdometer 字轮内平滑纵向滚动对应等宽数字列（280ms cubic-bezier(0.16, 1, 0.3, 1)），金额增加向上滚动、减少向下滚动。
- 点击任意 + 步进或伴侣加购按钮时，生成一枚闪耀的缎面香槟黄铜（+1）飞入微徽章，沿顺滑 440ms 抛物线轨迹直抵购物袋计数角标，并在命中瞬间触发 240ms 弹簧缩放弹跳（scale 1.0 -> 1.38 -> 1.0）。
- 小计跨过 [CURRENCY_SYMBOL][FREE_SHIP_THRESHOLD] 门槛时，香槟色运费进度条平滑填满至 100%，同时状态徽章交叉淡变为工坊翡翠绿（#34D399）并伴随清脆勾选微弹跳。
- 按下 [CHECKOUT_CTA] 时播放 900ms 香槟流光授权扫掠，随即干净切换为动态 SVG 勾选路径绘制的订单确认态并附带即时重置按钮。
- 所有变形过渡、里程表滚动、飞入徽章与流光循环均遵循 prefers-reduced-motion: reduce，提供利落的即时状态反馈。

## 品牌语气
极简奢品工坊工艺——纯净画廊白衬托雕塑感哑光黑曜石漆面、缎面香槟黄铜点缀、衬线体与等宽数字的精致反差、清晰机械卡点触感与零视觉杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-floating-cart-morph-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
