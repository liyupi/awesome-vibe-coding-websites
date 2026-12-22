---
name: "独立书店网站"
name_en: "Independent Bookstore Website"
colors:
  papercream: "#F8F3E6"
  kraft: "#EFE7D2"
  card: "#FFFEF8"
  inkbrown: "#3A2E22"
  mocha: "#7C6A55"
  mustard: "#D9A420"
  mustard_deep: "#B8871A"
  forestrule: "#5F7155"
  rule: "#E1D8C2"
typography:
  display_h1_h2_book_titles_event_names_the_wordmark_bitter_slab_serif_papery_and_warm: { family: "Bitter", weights: [500, 700] }
  text_and_ui_body_eyebrows_buttons_forms_captions_tabular_numerals_for_hours: { family: "Nunito Sans", weights: [400, 600, 700] }
spacing: "8px 基础单位。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号层级：H1 clamp(42px, 6.2vw, 76px) Bitter 700、行高 1.05；H2 clamp(28px, 3.8vw, 44px) Bitter 700；书名 19px Bitter 700；导语 Nunito 400 17.5px / 1.65 90% 深墨褐；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Nunito 700 12px 大写字距 0.16em 摩卡棕；图注 13px 摩卡棕。按钮高 50px，Nunito 700 14px；主按钮芥末黄底配书签白字，次按钮 1px 深墨褐描边。输入框高 50px，1px 细线米边框、书签白底，聚焦为芥末黄边框。全局聚焦环：2px 芥末黄外框配 3px 偏移。"
radius: "卡片、按钮、输入框与照片 8px；仅胶囊、营业圆点与推荐丝带使用 999px。"
---

# 独立书店网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油纸** `#F8F3E6` — 全站页面背景。
- **牛皮纸** `#EFE7D2` — 交替区块背景（活动、读书会）、标签芯片与悬停填充。
- **书签白** `#FFFEF8` — 推荐卡片、活动票根、订书面板与确认卡。
- **深墨褐** `#3A2E22` — 标题、正文与图标颜色。
- **摩卡棕** `#7C6A55` — 次要文本、图注、眉标与打烊状态。
- **芥末黄** `#D9A420` — 唯一强调色：主按钮、活动日期块、读书会丝带、聚焦环与价格圆点。
- **深芥末** `#B8871A` — 悬停与按压态。
- **森林绿** `#5F7155` — 沉静的辅助色：营业中圆点、读书会藤纹与店员推荐丝带。
- **细线米** `#E1D8C2` — 1px 细线、卡片边框、输入框边框与票根齿孔线。

## 字体排版
- **展示：H1、H2、书名、活动名与字标——温润有纸感的粗衬线 Bitter** — Bitter（OFL），字重 500/700。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、表单、图注；营业时间使用等宽数字** — Nunito Sans（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号层级：H1 clamp(42px, 6.2vw, 76px) Bitter 700、行高 1.05；H2 clamp(28px, 3.8vw, 44px) Bitter 700；书名 19px Bitter 700；导语 Nunito 400 17.5px / 1.65 90% 深墨褐；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Nunito 700 12px 大写字距 0.16em 摩卡棕；图注 13px 摩卡棕。按钮高 50px，Nunito 700 14px；主按钮芥末黄底配书签白字，次按钮 1px 深墨褐描边。输入框高 50px，1px 细线米边框、书签白底，聚焦为芥末黄边框。全局聚焦环：2px 芥末黄外框配 3px 偏移。
- 圆角：卡片、按钮、输入框与照片 8px；仅胶囊、营业圆点与推荐丝带使用 999px。

## 动效语言
- 缓动曲线：入场与轮播使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；表单状态切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。如翻纸般不疾不徐。
- Reveal：<Reveal> 包裹的区块初始 opacity 0、translateY(12px)，进入视口 15% 时以 750ms --ease-out 落位（Motion whileInView，viewport once）；同级元素错峰 75ms。
- 首屏书架图在 2200ms 内从 1.04 轻缓缩放至 1.0；H1 上浮入场；一枚代码绘制的小书签在眉标旁滑入一次。
- 推荐书单轮播采用横向 scroll-snap 配左右翻页箭头；卡片悬停上浮 3px 且封面微倾 2deg，店员姓名丝带淡入。
- 活动票根进入视口时齿孔虚线绘出；悬停上浮 3px 且芥末黄日期方块提亮。
- 读书会丝带尾端绘制一次；加入说明交叉淡变。
- 订书表单中日期芯片选中后 150ms 填充芥末黄；校验不通过时轻晃 4px 并显示温和的行内提示；提交后在 320ms --ease-io 内切换为 Confirmed——代码绘制的书签印章滑入，显示「已记入清单！」「[NAME]，等《[TITLE]》一到柜台我们就发邮件通知你。」及可带入原信息的「修改订单」按钮，并持久化于 localStorage。
- 链接类 .link-draw 在悬停与 focus-visible 时于 280ms 内绘出 1px currentColor 下划线。
- prefers-reduced-motion: reduce 下关闭轮播吸附动画（仍可自由滚动）、倾斜、线条绘制与错峰入场，所有元素保持静止，仅保留颜色与边框悬停变化。在 index.css 中结合 CSS @media 并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
六张风格统一的温暖实景摄影，专为本模板制作：琥珀店灯、木质书架、纸张质感（店内小猫可选）。图书封面仅呈现无字抽象艺术——生成的无字书脊与肌理封面绝不出现可读书名；店招同样不含可读文字。书店人肖像为 AI 生成的虚构人物（系围裙、正在理书、面带暖笑）作为示例店员照。绝不出现顾客面孔、可读标牌或商标。所有图片均采用 object-fit cover 并使用「素材」指定的 object-position，8px 圆角无阴影。图注为 Nunito 13px 摩卡棕。favicon、书签图形、票根齿孔、丝带与印章全部由代码绘制。图标仅用 lucide-react，描边宽度 1.75。

## 品牌语气
书店掌柜的闲谈口吻：温暖、有主见，一辈子只舍得用一次感叹号。虚构书目配上诚实的一句话书评，对电子书阅读器恰如其分地开一次冷玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/independent-bookstore-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
