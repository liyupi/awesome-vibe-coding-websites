---
name: "餐包订阅落地页"
name_en: "Meal Kit Subscription Landing Page"
colors:
  warm_white: "#FBF7F0"
  linen: "#F2EBDD"
  card: "#FFFFFF"
  herb: "#4A6B3A"
  herb_deep: "#37522C"
  herb_mist: "#E6EDDD"
  ink: "#2E2B22"
  clay_gray: "#6E6858"
  tomato: "#D6552F"
  tomato_deep: "#B84320"
  rule: "#E1D8C6"
  good: "#5E7D4E"
typography:
  display_h1_h2_h3_dish_names_prices_the_wordmark_fraunces_kitchen_table_serif: { family: "Fraunces", weights: [500, 600] }
  text_and_ui_body_eyebrows_buttons_forms_captions_tabular_numerals_for_prices: { family: "Source Sans 3", weights: [400, 600, 700] }
spacing: "8px 基准单位。容器最大宽度 1140px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号规范：H1 clamp(42px, 6vw, 74px) Fraunces 500、行高 1.05；H2 clamp(28px, 3.8vw, 44px) Fraunces 500；菜品名 Fraunces 600 20px；单份价格 Fraunces 600 40px 番茄红等宽数字；导语 Source Sans 400 17.5px/1.65 88% 暖墨色；正文 15.5px/1.7（最大宽度 62ch）；眉标 Source Sans 700 12px 大写、字距 0.16em 陶土灰；图注 13px 陶土灰。按钮：高 50px、Source Sans 700 14px；主按钮香草绿底配纯白字，加入 CTA 为番茄红底配纯白字，次按钮 1px 香草绿边框。输入框：高 50px、1px 细线米灰边框、纯白底、聚焦边框变香草绿。全局焦点环：2px 香草绿外轮廓加 3px 偏移。"
radius: "卡片、按钮、输入框、标签与照片统一 12px。仅药丸徽章、人数份量圆点与配送日标签使用 999px。"
---

# 餐包订阅落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖米白** `#FBF7F0` — 全站页面主背景。
- **亚麻浅米** `#F2EBDD` — 交替区块背景（菜单、信任条）、选项标签与悬停底色。
- **纯白卡片** `#FFFFFF` — 菜品卡片、套餐面板、加入表单与已加入状态卡。
- **香草绿** `#4A6B3A` — 主色：标题强调、主按钮、选中标签与焦点环。
- **深草绿** `#37522C` — 悬停与按压态、页脚背景。
- **淡草绿** `#E6EDDD` — 选中标签填充、图标底槽与人数份量圆点。
- **暖墨色** `#2E2B22` — 标题、正文与图标主色。
- **陶土灰** `#6E6858` — 次要文本、图注、眉标与难度圆点。
- **番茄红** `#D6552F` — 唯一暖调强调色：加入主按钮、单份大号价格、配送日选中态与额外焦点强调。
- **深番茄红** `#B84320` — 行动按钮悬停与按压态。
- **细线米灰** `#E1D8C6` — 1px 细分割线、卡片边框、输入框边框与分隔线。
- **蔬果绿** `#5E7D4E` — 信任勾选、已加入打勾与素食徽章。

## 字体排版
- **展示字体：H1、H2、H3、菜品名、价格、文字标志——温暖餐桌感衬线体 Fraunces** — Fraunces（OFL），字重 500/600。请自托管字体文件。
- **正文与界面字体：正文、眉标、按钮、表单、图注；价格启用等宽对齐数字** — Source Sans 3（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1140px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号规范：H1 clamp(42px, 6vw, 74px) Fraunces 500、行高 1.05；H2 clamp(28px, 3.8vw, 44px) Fraunces 500；菜品名 Fraunces 600 20px；单份价格 Fraunces 600 40px 番茄红等宽数字；导语 Source Sans 400 17.5px/1.65 88% 暖墨色；正文 15.5px/1.7（最大宽度 62ch）；眉标 Source Sans 700 12px 大写、字距 0.16em 陶土灰；图注 13px 陶土灰。按钮：高 50px、Source Sans 700 14px；主按钮香草绿底配纯白字，加入 CTA 为番茄红底配纯白字，次按钮 1px 香草绿边框。输入框：高 50px、1px 细线米灰边框、纯白底、聚焦边框变香草绿。全局焦点环：2px 香草绿外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片统一 12px。仅药丸徽章、人数份量圆点与配送日标签使用 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显隐；--ease-io cubic-bezier(0.65, 0, 1, 0.35, 1) 用于套餐更新与加入成功态切换。节奏如厨房备菜般从容。
- 入场显隐：被 <Reveal> 包裹的区块初始状态为 opacity 0、translateY(12px)，进入视口 15% 时以 700ms --ease-out 落位（Motion whileInView，viewport once）。同级子项错开 70ms。
- 首屏：菜品照片在 2200ms 内从 1.04 缩至 1.0；H1 轻微上浮；餐碗上方的一缕小小热气波浪线描边绘制一次（减弱动态下关闭）。
- 套餐选择器：人数与餐数标签选中时 150ms 内由淡草绿转为香草绿；每周总价与单份价格在 450ms 内平滑计数至新数值；人数份量圆点（每人一点）依次弹出。
- 菜单卡片：悬停上浮 3px，烹饪难度圆点提亮。
- 流程区块：连接线随滚动绘制；步骤编号依次弹出。
- 加入表单：配送日标签选中时填充番茄红；无效提交触发 4px 轻晃并显示行内提示；提交后在 320ms --ease-io 内切换为 Joined——番茄红代码绘制「FIRST BOX」印章缩放盖下，显示「欢迎入座，[NAME]。」并回显套餐、配送日与单份价格，「修改」按钮保持预填，持久化在 localStorage。
- 文字链接：.link-draw 在悬停与 focus-visible 时于 280ms 内将 1px currentColor 下划线延展至全宽。
- prefers-reduced-motion: reduce — 无缩放、描边、计数或弹出动画，全部呈静止态，仅保留颜色与边框悬停。需在 index.css 中使用 @media 并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
全部采用真实俯拍美食摄影，六张均为本模板统一风格拍摄：暖色陶瓷餐盘俯拍、香草绿与番茄红点缀、柔和自然日光——仅拍已装盘菜品，无任何人脸、手部或可读文字。每张照片均使用 object-fit cover 与素材中指定的 object-position，12px 圆角、无阴影；暖米白背景上的照片加 1px 细线米灰描边。图注使用 Source Sans 13px 陶土灰。代码绘制元素：网站图标、人数份量圆点、热气波浪线、印章与选项标签。图标仅使用 lucide-react，线宽 1.75。

## 品牌语气
农场餐桌般的质朴温暖——句子简短、食材实在、数字坦诚，外加一句关于剩菜的俏皮幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/meal-kit-subscription-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
