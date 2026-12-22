---
name: "护肤品牌商店"
name_en: "Skincare Brand Shop"
colors:
  bone: "#F6F1E7"
  clay: "#EDE5D6"
  card: "#FFFEFA"
  olive_ink: "#3B4231"
  olive_deep: "#2B3125"
  olive_mist: "#E5E9DD"
  ink: "#2C2A24"
  umber: "#6E6656"
  blush: "#D9A795"
  blush_deep: "#C08A75"
  rule: "#DFD7C5"
  good: "#5F7D5A"
typography:
  display_h1_h2_product_names_prices_the_wordmark_cormorant_garamond_apothecary_serif: { family: "Cormorant Garamond", weights: [500, 600] }
  text_and_ui_body_eyebrows_buttons_quiz_options_forms_captions_tabular_numerals_for_prices: { family: "Work Sans", weights: [400, 500, 600] }
spacing: "8px 基础网格。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块纵向内边距桌面端 100px、1024px 以下 76px、640px 以下 60px——保有药房专柜般的松弛宁静。字阶：H1 为 clamp(42px, 6.2vw, 78px) Cormorant 500，行高 1.05；H2 为 clamp(28px, 3.8vw, 44px) Cormorant 500；产品名 Cormorant 600 24px；价格 Cormorant 600 26px 暖腮红等宽数字；导语 Work Sans 400 17.5px / 1.65 88% 不透明度橄榄墨；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Work Sans 600 12px 大写字距 0.18em 赭褐；图注 13px 赭褐。按钮：高 50px，Work Sans 600 14px；主按钮橄榄墨底配瓶标白字；测试行动按钮深腮红底配瓶标白字；次按钮 1px 橄榄墨边框。输入框：高 50px，1px 细线灰边框，瓶标白底，聚焦为橄榄墨边框。全局焦点环：2px 橄榄墨外轮廓，偏移 3px。"
radius: "卡片、按钮、输入框、标签与照片均为 2px——如药瓶贴签般规整的边角。仅胶囊标签与购物车角标使用 999px。"
---

# 护肤品牌商店 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖骨白** `#F6F1E7` — 全站页面底色。
- **陶土浅灰** `#EDE5D6` — 交替区块底色（产品区、成分词典）、标签芯片与悬停填充。
- **瓶标白** `#FFFEFA` — 产品卡片、测试面板与购物车抽屉底色。
- **橄榄墨** `#3B4231` — 标题与正文主色、主按钮底色、焦点轮廓。
- **深橄榄** `#2B3125` — 悬停与按压态、页脚底色。
- **橄榄薄雾** `#E5E9DD` — 选中标签填充、图标底槽、当前测试步骤底色。
- **炭墨** `#2C2A24` — 次级标题文字与图标色。
- **赭褐** `#6E6656` — 次要正文、图注、眉标与成分尾注。
- **暖腮红** `#D9A795` — 全站唯一暖色强调：价格数字、测试高亮、活性成分圆点与 focus-visible 点缀。
- **深腮红** `#C08A75` — 暖腮红的悬停与按压态。
- **细线灰** `#DFD7C5` — 1px 细分割线、卡片边框、输入框边框、抽屉分隔线。
- **植萃绿** `#5F7D5A` — 购物车勾选标记、纯素徽章、现货提示。

## 字体排版
- **展示标题：H1、H2、产品名称、价格、品牌字标 — Cormorant Garamond 药房风衬线体** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、测试选项、表单、图注；价格启用等宽数字** — Work Sans（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块纵向内边距桌面端 100px、1024px 以下 76px、640px 以下 60px——保有药房专柜般的松弛宁静。字阶：H1 为 clamp(42px, 6.2vw, 78px) Cormorant 500，行高 1.05；H2 为 clamp(28px, 3.8vw, 44px) Cormorant 500；产品名 Cormorant 600 24px；价格 Cormorant 600 26px 暖腮红等宽数字；导语 Work Sans 400 17.5px / 1.65 88% 不透明度橄榄墨；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Work Sans 600 12px 大写字距 0.18em 赭褐；图注 13px 赭褐。按钮：高 50px，Work Sans 600 14px；主按钮橄榄墨底配瓶标白字；测试行动按钮深腮红底配瓶标白字；次按钮 1px 橄榄墨边框。输入框：高 50px，1px 细线灰边框，瓶标白底，聚焦为橄榄墨边框。全局焦点环：2px 橄榄墨外轮廓，偏移 3px。
- 圆角：卡片、按钮、输入框、标签与照片均为 2px——如药瓶贴签般规整的边角。仅胶囊标签与购物车角标使用 999px。

## 动效语言
- 缓动曲线：显现与测试切换使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；抽屉与详情切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。沉稳而笃定——如一滴顺滑的乳液。
- 区块显现：被 <Reveal> 包裹的内容以 opacity 0、translateY(12px) 起步，进入视口 15% 时以 750ms --ease-out 落定（Motion whileInView，viewport once）；同级元素错峰 75ms。
- 首屏：质地特写照片在 2400ms 内由 1.04→1.0 缓落；H1 缓缓上浮；眉标旁代码绘制的枝叶线条单次描边成形。
- 定制测试：步骤间水平滑动 16px，耗时 280ms --ease-io（AnimatePresence mode 'wait'）；选项芯片选中时 150ms 由橄榄薄雾过渡为橄榄墨；ResultPanel 中的三款推荐产品错峰 90ms 显现，价格数字同步滚动计数。
- 产品卡片：悬停上浮 3px 同时活性成分圆点微亮；点击原地交叉淡入展开详情面板。
- 产品详情：成分表各行错峰 40ms 显现；质地特写图平滑交叉淡入。
- 购物车：加购时角标 1→1.3→1 轻弹；抽屉自右侧以 420ms --ease-out 滑出；增减数量时小计在 300ms 内滚动更新；模拟结账提交后盖上一枚代码绘制的暖腮红「ORDER NOTES」印章（本演示仅本地保存）。
- 链接：.link-draw 在悬停与 focus-visible 时用 280ms 生长出一条 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭缩放、错峰显现与数字滚动；所有元素直接呈现静止态；保留颜色与边框悬停反馈。结合 index.css 中的 CSS @media 与组件中的 Motion useReducedMotion 实现。

## 视觉与图像风格
真实感棚拍质感，六张图专为本模板统一制作：骨白柔光药房美学、玻璃瓶与陶土质感、深灰岩板上的质地微距。绝不出现人脸或皮肤特写——仅呈现瓶器、滴管、水滴与膏体抹色。无任何可读文字或 Logo。每张图使用 object-fit cover 并遵循「素材」中指定的 object-position，2px 圆角、无投影；铺于暖骨白底上的照片加 1px 细线灰描边。图注采用 Work Sans 13px 赭褐。代码绘制元素包括：站点图标、枝叶点缀、活性圆点、测试步骤标记、印章与标签。图标仅限 lucide-react，描边宽度 1.75。

## 品牌语气
药房专柜般的沉静克制：短句直陈事实，坦然报出活性成分与浓度比例，顺便冷幽默地调侃一句繁复的十二步护肤法。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/skincare-brand-shop · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
