---
name: "新年礼盒定制电商商店"
name_en: "New Year Commerce Gift Bundle Store"
rounded: "full"
colors:
  warm_parchment: "#F6EFE4"
  alabaster_linen: "#FBF8F2"
  lacquer_espresso: "#1C1512"
  ceremonial_vermilion: "#B83227"
  champagne_gold: "#B98B3E"
  warm_umber_ink: "#574B43"
  botanical_sage: "#3A5442"
  stone_rule: "#DFD3C0"
typography:
  display_headings_and_editorial_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_product_cards_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_digits_sku_codes_prices_and_receipt_ledger: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "最大容器宽度 1280px，移动端 24px / 桌面端 40px 侧边距，画报区块间采用 72px–96px 垂直节奏，卡片内边距 24px，并以 1px 水平石灰细线分隔主要区块。"
radius: "克制画报几何圆角：礼盒托盘、商品画框与按钮采用 4px；汇总卡片与收据纸张采用 8px；仅紧凑满减徽章与丝带色板采用 999px 全圆角。"
---

# 新年礼盒定制电商商店 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖羊皮纸** `#F6EFE4` — 主画报页面画布与暖纸基底色
- **宣白亚麻** `#FBF8F2` — 商品卡片、礼盒托盘分格、FAQ 行与侧滑购物袋抽屉表层
- **深漆木褐** `#1C1512` — 主标题、展示数字、高对比按钮与深色工坊溯源区块
- **仪式朱砂红** `#B83227` — 标志性新年丝带强调色、主按钮、激活槽位边框、火漆徽记与顶部公告栏
- **香槟铜金** `#B98B3E` — 礼盒细线隔板、满减里程碑圆环、黄铜徽章与烫金点缀
- **暖褐墨灰** `#574B43` — 正文文案、风味笔记、规格元信息与次级说明（满足 WCAG AA 对比度）
- **草木鼠尾草绿** `#3A5442` — 满减解锁确认胶囊、优惠码生效态与小批发运状态徽标
- **石灰细线** `#DFD3C0` — 利落的 1px 结构描边、价格明细分割线与卡片框线

## 字体排版
- **展示标题与画报大字** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件、商品卡片与正文内容** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **倒计时数字、SKU 编号、价格与收据账单** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：最大容器宽度 1280px，移动端 24px / 桌面端 40px 侧边距，画报区块间采用 72px–96px 垂直节奏，卡片内边距 24px，并以 1px 水平石灰细线分隔主要区块。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：一整套暖阳棚拍画报静物摄影，涵盖奢华硬装礼盒及五款手作单品（乌龙茶罐、琥珀竖纹雪松蜡烛、金箔单一产地黑巧、手工锁线亚麻笔记本、朱砂真丝缎带与黄铜火漆套装），统一置于暖色洞石背景，并辅以精细内联 SVG 植物火漆徽章与黄铜内格花纹。

## 形状与圆角
- 圆角规范：克制画报几何圆角：礼盒托盘、商品画框与按钮采用 4px；汇总卡片与收据纸张采用 8px；仅紧凑满减徽章与丝带色板采用 999px 全圆角。（规范档位：`full`）

## 动效语言
- 动态滚动倒计时每 1000ms 更新一次，采用 tabular-nums 等宽对齐与分隔符柔和呼吸过渡。
- 自选礼盒槽位卡片在插入或替换手作单品时以 220ms cubic-bezier(0.22, 1, 0.36, 1) 平滑过渡，伴随金色细线微闪与 Web Audio 触感点击音。
- 阶梯满减进度条流畅填充，突破 $120 与 $200 时里程碑圆环以草木鼠尾草绿与香槟铜金点亮。
- 侧滑购物袋抽屉与订单收据弹窗以 260ms ease-out 滑入并配暖深褐半透明背景遮罩，支持 ESC 与外部点击关闭。
- 所有过渡遵循 prefers-reduced-motion: reduce，禁用位移动画并保持清晰即时的视觉状态。

## 品牌语气
温暖、富有触感且克制考究的奢华画报气质——提供具体的产地风味、材质克重与工艺细节，杜绝喧闹促销感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-commerce-gift-bundle-store · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
