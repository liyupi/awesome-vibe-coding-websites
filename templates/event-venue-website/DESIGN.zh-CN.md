---
name: "活动场地网站"
name_en: "Event Venue Website"
colors:
  gallery_white: "#FAF8F4"
  linen: "#F0EBE1"
  card: "#FFFFFF"
  charcoal: "#2B2926"
  charcoal_deep: "#1E1C1A"
  stone_gray: "#6E6A61"
  champagne: "#C2A265"
  champagne_deep: "#A3853F"
  rule: "#E2DCCF"
  good: "#3E8E6D"
typography:
  display_h1_h2_h3_space_names_capacity_figures_the_wordmark_cormorant_garamond_gallery_elegant: { family: "Cormorant Garamond", weights: [500, 600] }
  text_and_ui_body_eyebrows_buttons_forms_captions_tabular_numerals_for_capacities_and_hours: { family: "Jost", weights: [400, 500, 600] }
spacing: "采用 8px 基础单位。容器最大宽度 1240px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 108px、1024px 以下 80px、640px 以下 62px——让画廊式留白自然舒展。字号阶梯：H1 clamp(46px, 6.8vw, 88px) Cormorant 500、行高 1.04；H2 clamp(30px, 4vw, 50px) Cormorant 500；H3 22px Cormorant 600；容量数字 Cormorant 600 34px 香槟金等宽数字；导语 Jost 400 17.5px / 1.65 炭黑 88%；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Jost 600 12px 大写 letter-spacing 0.2em 石岩灰；图注 13px 石岩灰。按钮：高 52px，Jost 600 13.5px 大写 letter-spacing 0.08em。主按钮：香槟金填充、炭黑文字。次按钮：1px 炭黑/40% 边框。输入框：高 50px，1px 细线砂边框，卡片白填充，聚焦时切换为香槟金边框。全站焦点环统一为 2px 香槟金外轮廓加 3px 偏移。"
radius: "卡片、按钮、输入框、筹码与照片统一 4px——建筑般利落。仅胶囊标签、模式筹码与人数步进器使用 999px。"
---

# 活动场地网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊白** `#FAF8F4` — 全站主页面背景。
- **亚麻米** `#F0EBE1` — 交替区块背景（空间、套餐）、筹码与悬停填充。
- **卡片白** `#FFFFFF` — 空间卡片、套餐卡片、咨询面板与灯箱边框。
- **炭黑** `#2B2926` — 标题与正文主色、页脚背景及照片叠层（以 rgba(43,41,38,x) 形式使用）。
- **深炭黑** `#1E1C1A` — 悬停表面与首屏遮罩深色。
- **石岩灰** `#6E6A61` — 次要文字、图注、眉标与禁用状态。
- **香槟金** `#C2A265` — 唯一主强调色：主按钮、容量数字、选中模式、焦点环与平面图桌块填充。
- **深香槟** `#A3853F` — 悬停与按下状态。
- **细线砂** `#E2DCCF` — 1px 分割线、卡片边框、输入框边框与平面图网格线。
- **森林绿** `#3E8E6D` — 档期勾号、提交成功标记与后勤图标。

## 字体排版
- **展示字体：H1、H2、H3、厅室名称、容量数字与字标——画廊般优雅的 Cormorant Garamond** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **正文与界面字体：正文、眉标、按钮、表单与图注；容量与时长采用等宽数字** — Jost（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基础单位。容器最大宽度 1240px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 108px、1024px 以下 80px、640px 以下 62px——让画廊式留白自然舒展。字号阶梯：H1 clamp(46px, 6.8vw, 88px) Cormorant 500、行高 1.04；H2 clamp(30px, 4vw, 50px) Cormorant 500；H3 22px Cormorant 600；容量数字 Cormorant 600 34px 香槟金等宽数字；导语 Jost 400 17.5px / 1.65 炭黑 88%；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Jost 600 12px 大写 letter-spacing 0.2em 石岩灰；图注 13px 石岩灰。按钮：高 52px，Jost 600 13.5px 大写 letter-spacing 0.08em。主按钮：香槟金填充、炭黑文字。次按钮：1px 炭黑/40% 边框。输入框：高 50px，1px 细线砂边框，卡片白填充，聚焦时切换为香槟金边框。全站焦点环统一为 2px 香槟金外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、筹码与照片统一 4px——建筑般利落。仅胶囊标签、模式筹码与人数步进器使用 999px。

## 动效语言
- 缓动曲线：入场与画廊使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；平面图模式切换与表单切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。沉着从容。
- 入场显现：包裹在 <Reveal> 中的模块从 opacity 0、translateY(12px) 起步，当 12% 进入视口时以 750ms --ease-out 落定（Motion whileInView，viewport once）；同级元素交错延迟 70ms。
- 首屏：布置妥帖的主厅照片在 2400ms 内由 1.04 缩放至 1.0，同时遮罩提亮 4%；H1 上移 16px 并交错 140ms；承诺语下方绘出一条香槟金细线。
- 平面图模式：圆桌与排座平滑滑向新位置（Motion layout，400ms --ease-io）；舞池/舞台色块交叉淡入淡出；CapacityReadout 在 450ms 内平滑计数至新人数；模式筹码在 150ms 内填充为香槟金。
- 容量表：数字不做跳跃动画；行悬停时填充亚麻米并滑出一条 2px 香槟金细线。
- 画廊：悬停时照片微放大至 1.03 且图注向上淡入；点击打开 Lightbox 灯箱（炭黑 88% 遮罩，支持键盘方向键与 Escape，关闭后焦点返回触发项）。
- 档期咨询：人数步进器在数值变更时轻弹；档期筹码选中时填充香槟金；校验失败时轻晃 4px 并显示行内提示；提交后切换至 SentCard（320ms --ease-io）——代码绘制的香槟金「已入档」印章轻柔缩放显现，展示「谢谢你，[NAME]。」、「我们会在一天内回复真实可用档期。」、厅室/模式/人数回显，以及预填返回的「修改咨询信息」。持久化至 localStorage。
- 链接：.link-draw 在悬停与 focus-visible 时于 280ms 内绘出 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 平面图模式瞬时切换，关闭全部缩放、计数与交错动画；所有元素以静止态呈现；保留颜色与边框悬停效果。在 index.css 中使用 CSS @media，并在组件内配合 Motion 的 useReducedMotion。

## 视觉与图像风格
六张风格统一的实景摄影，专为本模板制作：柔和自然光下的挑高工业仓房空间，呈空场或活动布场状态——餐桌铺设整齐、座椅排布有序，画面中无宾客、无正脸、无任何可读招牌或供应商商标。场地经理肖像为 AI 生成的虚构人物（四十多岁、身着亚麻西装的亲切东道主），供真实场地日后替换为自家经理照片。每张照片按「素材」指定的 object-position 使用 object-fit cover，4px 圆角、无阴影。图注采用 Jost 13px 石岩灰。代码绘制元素包括：favicon、交互平面图（厅室、餐桌、舞池、图例）、印章、筹码与容量表。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
东道主式的从容笃定：精确数字、温暖细节，杜绝婚庆行业的甜腻套话；顺带针对宵禁时间来一句冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/event-venue-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
