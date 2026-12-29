---
name: "移动端多币种实时汇率换算卡片"
name_en: "Mobile Multi-Currency FX Converter Card"
rounded: "full"
colors:
  frosted_daylight_stage: "#F5F7FA"
  porcelain_card_surface: "#FFFFFF"
  recessed_currency_well: "#F8FAFC"
  luminous_cobalt_primary: "#2563EB"
  fresh_emerald_savings: "#059669"
  mint_savings_tint: "#ECFDF5"
  obsidian_slate_ink: "#0F172A"
  cool_mist_secondary_ink: "#64748B"
typography:
  ui_headings_currency_labels_buttons: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  tabular_fx_amounts_rates_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "零外围装饰元素的居中日光展示舞台，独立换算卡片尺寸为 w-[min(380px,calc(100vw-32px))]，卡片内边距 20px，上下堆叠币种槽间距 10px 并由居中叠放的 44px 互换圆球衔接，快捷金额、费率胶囊与迷你折线图之间保持清爽 12px 垂直节奏。"
radius: "外层换算卡片 28px，内凹币种槽 18px，圆形互换圆球、币种选择胶囊与省钱徽章 9999px，主按钮与浮层 Controls/Code 抽屉 14px。"
---

# 移动端多币种实时汇率换算卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **磨砂日光舞台底色** `#F5F7FA` — 纯净轻盈的全屏浅色展示画布背景
- **瓷白卡片主表面** `#FFFFFF` — 居中独立 FX 换算卡片主体，配以清脆边框界定
- **内凹磨砂币种槽** `#F8FAFC` — 源币种/目标币种输入槽与费率汇总条柔和底色
- **澄澈钴蓝主强调** `#2563EB` — 互换圆球悬停光环、趋势曲线描边、键盘激活态与主按钮色
- **清新翡翠省钱绿** `#059669` — 实时汇率状态微点、省钱对比徽章文字与正涨幅标识
- **薄荷浅绿胶囊底** `#ECFDF5` — 突出较传统银行加点所省费用的柔和浅绿胶囊填充
- **深曜岩墨主字色** `#0F172A` — 主数字金额、币种代码与卡片主标题高对比墨色
- **清雾次级灰字** `#64748B` — 次要行标签、手续费元信息与未激活键盘辅助字

## 字体排版
- **界面标题、币种标签与按钮** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **等宽汇率金额、报价与代码检视** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：零外围装饰元素的居中日光展示舞台，独立换算卡片尺寸为 w-[min(380px,calc(100vw-32px))]，卡片内边距 20px，上下堆叠币种槽间距 10px 并由居中叠放的 44px 互换圆球衔接，快捷金额、费率胶囊与迷你折线图之间保持清爽 12px 垂直节奏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零外链图片、零国旗 CDN、零图库照片，全部以纯代码几何图形呈现：为 USD、EUR、GBP、JPY、CHF、SGD 定制圆形极简 SVG 币种徽章、手写平滑贝塞尔 SVG 趋势折线图与柔和线性填充渐变，以及清爽的 Lucide 图标。

## 形状与圆角
- 圆角规范：外层换算卡片 28px，内凹币种槽 18px，圆形互换圆球、币种选择胶囊与省钱徽章 9999px，主按钮与浮层 Controls/Code 抽屉 14px。（规范档位：`full`）

## 动效语言
- 点击悬浮互换圆球触发清脆的 180 度弹簧旋转（cubic-bezier(0.34, 1.56, 0.64, 1)，360ms）并伴随微妙按压缩放（0.92 -> 1.0），同时上下币种标签平滑交叉淡入并重新计算。
- 实时汇率与换算结果采用等宽数字 tabular-nums 排版与细腻透明度/位移微跳动，确保输入或敲击数字键盘时数字绝不左右抖动。
- 展开可选 3x4 移动端数字键盘采用 220ms 的 grid-template-rows（0fr -> 1fr）丝滑过渡，每枚按键具备 0.95 干脆按压反馈。
- 在 7 点 SVG 趋势迷你折线图上水平滑动指针或手指时，发光钴蓝圆点与垂直细十字准星实时紧贴数据点顺滑移动。
- 当系统开启 prefers-reduced-motion: reduce 时，全部弹簧旋转、展开过渡与微脉冲均降级为干脆瞬时切换。

## 品牌语气
清澈、透明、明亮日光感十足的现代金融科技极简主义，兼顾冷静精准。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-multi-currency-fx-converter-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
