---
name: "膳食计划与购物清单应用"
name_en: "Meal Planner & Grocery List App"
colors:
  fresh_linen: "#FBF9F4"
  card_white: "#FFFFFF"
  forest_ink: "#1B2A22"
  herb_green: "#2D6A4F"
  tomato_red: "#DC4A2D"
  warm_oat: "#EFEAE0"
typography:
  editorial_recipe_titles_and_headings: { family: "Fraunces", weights: [600, 700] }
  meal_cards_steps_and_grocery_items: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  scaled_quantities_prep_minutes_and_counts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）为固定 64px 底部标签栏留出舒适安全间距。桌面端（>=1024px）呈现全高 236px 左侧导航栏、7 日膳食日历网格，以及右侧实时货架分区购物清单栏。"
radius: "菜品卡片与食谱抽屉采用 16px 圆角，餐次槽位与货架分组采用 12px 圆角，星期胶囊与份量步进器采用 999px 全圆角。"
---

# 膳食计划与购物清单应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **清新亚麻白** `#FBF9F4` — 温润厨房亚麻布背景底色
- **卡片纯白** `#FFFFFF` — 餐次卡片、食谱抽屉与分区清单表面
- **森林墨绿** `#1B2A22` — 主标题、食谱名称与高可读性正文
- **香草深绿** `#2D6A4F` — 主行动按钮、激活标签、勾选标记与蔬果分区徽章
- **番茄暖红** `#DC4A2D` — 快捷换菜强调、晚餐标识与储藏室余量提醒
- **暖燕麦米** `#EFEAE0` — 柔和边框、标签胶囊与星期选择器底色

## 字体排版
- **编辑感食谱标题与区块标题** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **餐次卡片、步骤说明与购物清单条目** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **缩放后食材克数、备菜分钟数与数量统计** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）为固定 64px 底部标签栏留出舒适安全间距。桌面端（>=1024px）呈现全高 236px 左侧导航栏、7 日膳食日历网格，以及右侧实时货架分区购物清单栏。
- 圆角：菜品卡片与食谱抽屉采用 16px 圆角，餐次槽位与货架分组采用 12px 圆角，星期胶囊与份量步进器采用 999px 全圆角。

## 动效语言
- 平滑上滑展开的「替换餐品」与「食谱烹饪模式」抽屉，搭配食材用量实时缩放过渡。
- 勾选购物清单条目时呈现清脆的删除线划掉动效。
- 遵循 prefers-reduced-motion 偏好设置，所有内容加载即刻可见。

## 视觉与图像风格
六张风格统一的阳光家庭料理摄影图，盛装于哑光斑点亚麻陶碗与温润橡木台面之上，画面零文字、零标志。

## 品牌语气
温暖有机、令人垂涎、清爽从容的家庭厨房静谧质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/meal-planner-grocery-list-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
