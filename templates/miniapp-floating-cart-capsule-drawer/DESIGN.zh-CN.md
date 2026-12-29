---
name: "小程序悬浮购物车胶囊抽屉组件"
name_en: "MiniApp Floating Cart Capsule Drawer"
rounded: "full"
colors:
  warm_alabaster_stage: "#F6F3EC"
  porcelain_sheet_surface: "#FFFDFA"
  warm_stone_border: "#E7E1D6"
  obsidian_capsule: "#171513"
  charcoal_progress_well: "#27231F"
  citrus_gold_cta: "#F4B426"
  deep_espresso_ink: "#1C1917"
  muted_umber: "#6F675E"
  herb_sage_unlock: "#2B8A5B"
typography:
  ui_headings_product_chips_checkout_cta: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  rolling_price_odometer_badges_code_drawer: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "视口占满 100svh 并铺满纯色 #F6F3EC 暖雪花石膏底色，采用居中弹性列布局与 12px 水平安全内边距（px-3），确保最大宽度 max-w-[396px] 的交互组件群在 390px 移动端下严格 0px 水平溢出。快捷加购芯片区位于胶囊/抽屉容器上方 20px，采用均衡的 3 列网格（gap-2.5）。曜石黑胶囊保持 64px 高度、14px 左右内边距、44px 圆形购物袋徽章以及 >=44px 的结算胶囊触控高度。"
radius: "曜石黑悬浮购物胶囊收起态为 9999px 全圆胶囊（展开时顶部自然过渡为 rounded-b-[28px] rounded-t-[20px] 或利落贴合于 rounded-t-[28px] 抽屉底部），快捷加购芯片 20px（rounded-[20px]），结算 CTA 9999px，数量步进按钮 9999px，右下角 Controls 与 Code 浮动条 9999px，可折叠面板 20px。"
---

# 小程序悬浮购物车胶囊抽屉组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石膏舞台** `#F6F3EC` — 铺满整个视口的纯净无边框暖雪花石膏色工作台底色
- **暖白瓷卡片面** `#FFFDFA` — 快捷加购商品芯片与展开后购物车步进抽屉表面，配柔和暖灰细描边
- **暖石细描边** `#E7E1D6` — 1px 精致细线，用于勾勒快捷加购芯片、步进按钮与抽屉分隔线
- **曜石黑胶囊** `#171513` — 高对比度哑光曜石黑悬浮购物胶囊与购物袋徽章外壳
- **炭黑进度槽** `#27231F` — 嵌套于曜石黑药丸上方的免运费门槛信息条与进度条轨道
- **柑橘金高亮** `#F4B426` — 结算胶囊主按钮、抛物线飞行光点、实时件数角标与进度条填充的核心触感强调色
- **深焙浓缩墨** `#1C1917` — 主标题、商品名称、步进数字及柑橘金按钮上的高对比度文字色
- **柔和赭石灰** `#6F675E` — 商品风味副标、配送费说明与次级静态元信息文字色
- **鼠尾草解锁绿** `#2B8A5B` — 达成免运费门槛后的进度条填充色、解锁对勾徽章与下单成功确认高亮

## 字体排版
- **界面标题、商品芯片与结算按钮** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **滚动价格里程表、数量角标与代码抽屉** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：视口占满 100svh 并铺满纯色 #F6F3EC 暖雪花石膏底色，采用居中弹性列布局与 12px 水平安全内边距（px-3），确保最大宽度 max-w-[396px] 的交互组件群在 390px 移动端下严格 0px 水平溢出。快捷加购芯片区位于胶囊/抽屉容器上方 20px，采用均衡的 3 列网格（gap-2.5）。曜石黑胶囊保持 64px 高度、14px 左右内边距、44px 圆形购物袋徽章以及 >=44px 的结算胶囊触控高度。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制的几何矢量餐点图标（豆蔻面包卷、冰镇柚子冷萃杯、迷迭香橄榄佛卡夏、暖质感购物袋徽章），配合触感暖白瓷与哑光曜石黑阴影。零照片、零远程资源、零虚假手机边框。

## 形状与圆角
- 圆角规范：曜石黑悬浮购物胶囊收起态为 9999px 全圆胶囊（展开时顶部自然过渡为 rounded-b-[28px] rounded-t-[20px] 或利落贴合于 rounded-t-[28px] 抽屉底部），快捷加购芯片 20px（rounded-[20px]），结算 CTA 9999px，数量步进按钮 9999px，右下角 Controls 与 Code 浮动条 9999px，可折叠面板 20px。（规范档位：`full`）

## 动效语言
- 抛物线圆点飞入轨迹：点击快捷加购芯片时，12px 柑橘金圆点（#F4B426）沿中点上方抬高 72-110px 的二次贝塞尔弧线在 460ms（easeInOutCubic）内飞入曜石黑购物袋徽章并收缩放小。
- 购物袋挤压回弹反馈：圆点抵达瞬间，圆形购物袋徽章触发 320ms 弹簧冲击（scaleX 1.2 -> 0.92 -> 1.04 -> 1；scaleY 0.84 -> 1.12 -> 0.97 -> 1），同时件数角标轻盈弹跳（scale 0.7 -> 1.24 -> 1）。
- 垂直滚动价格里程表：实时小计的每位数字通过 0-9 垂直轨道（translateY(-digit * 10%)）在 360ms cubic-bezier(0.22, 1, 0.36, 1) 内顺滑滚动。
- 胶囊至抽屉弹簧展开：点击胶囊摘要区以 340ms cubic-bezier(0.22, 1, 0.36, 1) 向上平滑展开暖白瓷步进抽屉，伴随条目错落淡入与展开箭头 180deg 旋转。
- 免运门槛进度扫光：进度条以 400ms cubic-bezier(0.22, 1, 0.36, 1) 平滑更新宽度，达到 [FREE_DELIVERY_THRESHOLD] 时由 #F4B426 转为 #2B8A5B 并掠过一道柔和微光。
- 在 prefers-reduced-motion: reduce 模式下，抛物线飞行点、购物袋回弹与垂直里程表滚动均优雅降级为即时更新与柔和透明度反馈。

## 品牌语气
温暖人文触感极简主义——沉静的暖雪花石膏纸感画布、利落的曜石黑体量，以及富有亲和力的柑橘金行动高亮。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/miniapp-floating-cart-capsule-drawer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
