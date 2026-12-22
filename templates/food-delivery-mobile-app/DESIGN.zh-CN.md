---
name: "外卖送餐移动应用"
name_en: "Food Delivery Mobile App"
colors:
  warm_white: "#FFFDF9"
  espresso_ink: "#1C1917"
  saffron_orange: "#EA580C"
  basil_green: "#16A34A"
  warm_sand: "#F4EFE6"
  stone_muted: "#78716C"
typography:
  appetizing_editorial_display_headings: { family: "Fraunces", weights: [600, 700] }
  menus_cards_and_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  prices_etas_promo_codes_and_order_ids: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）采用 16px 左右内边距，底部预留 84px 安全间距以避开固定底部标签栏与悬浮购物车横幅。桌面端（>=1024px）呈现清爽顶栏 + 2 列餐厅网格，右侧配 360px 粘性购物车与实时订单栏。"
radius: "菜品卡片与客制化底部面板 16px，菜单行与地图卡片 12px，菜系筛选标签与预计送达胶囊 999px。"
---

# 外卖送餐移动应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖食米白** `#FFFDF9` — 温暖诱人的浅色主画布背景
- **意式浓缩黑** `#1C1917` — 主标题、价格数字与高对比卡片底色
- **番红花炽橙** `#EA580C` — 下单主操作按钮、当前菜系标签、骑手坐标点与优惠高亮
- **罗勒鲜绿** `#16A34A` — 实时预计送达徽章、认证评分、优惠已生效状态与当前配送节点
- **暖砂浅底** `#F4EFE6` — 柔和输入框底色、标签背景与地图区块
- **暖石柔灰** `#78716C` — 距离元信息、菜品描述与次级辅助说明

## 字体排版
- **诱人编辑风展示标题** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **菜单、卡片与交互控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **价格、预计送达时间、优惠码与订单编号** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）采用 16px 左右内边距，底部预留 84px 安全间距以避开固定底部标签栏与悬浮购物车横幅。桌面端（>=1024px）呈现清爽顶栏 + 2 列餐厅网格，右侧配 360px 粘性购物车与实时订单栏。
- 圆角：菜品卡片与客制化底部面板 16px，菜单行与地图卡片 12px，菜系筛选标签与预计送达胶囊 999px。

## 动效语言
- 菜品客制化底部面板与移动端购物车抽屉采用丝滑上滑过渡动画。
- 「订单」视图中骑手实时标记沿风格化 SVG 社区街道路径平滑移动。
- 遵循 prefers-reduced-motion；所有内容加载即可见。

## 视觉与图像风格
六张风格统一的自然暖日光棚拍美食照片，呈现手工粗陶餐盘与温润原木桌面上的新鲜现制邻里料理，无任何品牌 Logo、文字或包装标签。

## 品牌语气
温暖诱人、贴近邻里、高效利落且信息清晰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/food-delivery-mobile-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
