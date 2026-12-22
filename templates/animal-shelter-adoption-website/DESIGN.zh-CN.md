---
name: "动物收容所领养网站"
name_en: "Animal Shelter Adoption Website"
colors:
  cream: "#FBF8F2"
  sand: "#F2EBDD"
  card: "#FFFFFF"
  meadow: "#3F7A52"
  meadow_deep: "#2E5E3E"
  meadow_mist: "#E5EFE5"
  ink: "#2C2A24"
  bark: "#6E675B"
  tangerine: "#E8833A"
  tangerine_deep: "#C96A25"
  rule: "#E5DCCB"
typography:
  display_h1_h2_h3_pet_names_tier_prices_the_wordmark: { family: "Quicksand", weights: [500, 700] }
  text_and_ui_body_eyebrows_buttons_form_fields_captions_tabular_numerals_for_stats_and_fees: { family: "Nunito Sans", weights: [400, 600, 700] }
spacing: "8px 基础单位。容器 max-width: 1180px 居中，桌面端左右内边距 48px、平板 32px、640px 以下 20px。12 栏网格、列间距 24px。区块纵向内边距：桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 clamp(42px, 6.4vw, 80px) Quicksand 700、行高 1.04；H2 clamp(28px, 3.8vw, 46px) Quicksand 700；H3 21px Quicksand 700；宠物名 Quicksand 700 22px；导语 Nunito 400 17.5px / 1.65 90% Ink；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Nunito 700 12px 大写、letter-spacing 0.16em Bark 色，前置手绘爪印图标；图注 13px Bark。按钮：高 50px、Nunito 700 14px，主按钮 Meadow 底配 Card 字，捐赠按钮 Tangerine 底配 Card 字，次按钮 1px Meadow 描边配 Meadow 字。输入框：高 50px、1px Rule 边框、Card 底色、聚焦 Meadow 边框。全局焦点环：2px Meadow 外轮廓偏移 3px。"
radius: "卡片、按钮、输入框、标签与照片统一 16px，处处圆润友好；999px 仅用于筛选胶囊、标签药丸、统计圆点与爪印圆点。"
---

# 动物收容所领养网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油米白** `#FBF8F2` — 两页通用的页面背景色。
- **暖沙色** `#F2EBDD` — 交替区块背景（捐赠、志愿）、悬停填充与标签底色。
- **纯白卡片** `#FFFFFF` — 宠物卡片、申请面板、提交确认卡与捐赠档位卡。
- **草甸绿** `#3F7A52` — 主色：标题强调、主按钮、已选筛选标签与焦点环。
- **深草甸绿** `#2E5E3E` — 主色悬停态与页脚背景。
- **浅草雾绿** `#E5EFE5` — 宠物详情点缀、筛选标签填充与性格标签底色。
- **暖炭黑** `#2C2A24` — 标题、正文与图标颜色。
- **树皮棕灰** `#6E675B` — 辅助文本、图注、眉标与筛选标签文字。
- **柑橘橙** `#E8833A` — 唯一暖色强调：捐赠按钮、领养费、统计数字、爱心图标与聚焦细节。
- **深柑橘橙** `#C96A25` — 柑橘橙悬停与按下状态。
- **浅褐细线** `#E5DCCB` — 1px 细线、卡片边框、输入框边框与分隔线。

## 字体排版
- **展示字体：H1、H2、H3、宠物名字、捐赠金额与文字标识** — Quicksand（OFL），字重 500/700。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、表单、图注；统计与费用使用等宽数字** — Nunito Sans（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器 max-width: 1180px 居中，桌面端左右内边距 48px、平板 32px、640px 以下 20px。12 栏网格、列间距 24px。区块纵向内边距：桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 clamp(42px, 6.4vw, 80px) Quicksand 700、行高 1.04；H2 clamp(28px, 3.8vw, 46px) Quicksand 700；H3 21px Quicksand 700；宠物名 Quicksand 700 22px；导语 Nunito 400 17.5px / 1.65 90% Ink；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Nunito 700 12px 大写、letter-spacing 0.16em Bark 色，前置手绘爪印图标；图注 13px Bark。按钮：高 50px、Nunito 700 14px，主按钮 Meadow 底配 Card 字，捐赠按钮 Tangerine 底配 Card 字，次按钮 1px Meadow 描边配 Meadow 字。输入框：高 50px、1px Rule 边框、Card 底色、聚焦 Meadow 边框。全局焦点环：2px Meadow 外轮廓偏移 3px。
- 圆角：卡片、按钮、输入框、标签与照片统一 16px，处处圆润友好；999px 仅用于筛选胶囊、标签药丸、统计圆点与爪印圆点。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显现与网格重排；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于申请提交切换，温柔自然。
- <Reveal> 包裹的区块从透明度 0、translateY(14px) 起始，进入视口 15% 时以 700ms --ease-out 落位（Motion whileInView 仅触发一次），同级错峰 75ms。
- 首屏照片在 2400ms 内从 1.04 缓缩至 1.0；标题轻升；三枚爪印沿理念文案依次走入（错峰 200ms，减弱动效模式下关闭）。
- 网格筛选卡片使用 Motion layout 配合 AnimatePresence mode 'popLayout'；退场卡片 180ms 淡出，保留卡片 380ms --ease-io 滑移；实时计数交叉淡变；无匹配时显示「没有完全吻合的小伙伴——放宽一个条件吧，它们全都很乖。」并附重置按钮。
- 宠物卡片悬停上浮 3px、照片微缩至 1.03，单行性格介绍由 Bark 变为 Meadow。
- 宠物详情页故事首行伴随 Meadow 下划线绘制显现；性格标签错峰 40ms；「相处友好」对勾绘制一次。
- 申请表单中预选宠物标签轻脉冲一次；无效提交轻晃 4px 并显示行内提示；提交后以 300ms --ease-io 切至确认态——绘制爱心爪印印章缩放落印，显示「已收到领养申请」与「收容所会在两天内回复——通常还会顺手多发几张照片。」
- 统计数字在显现时递增计数一次（600ms）；「（示例）」标注永不动画。
- 捐赠档位卡悬停上浮 2px，柑橘橙说明与金额细节提亮。
- .link-draw 链接在悬停与 focus-visible 时用 280ms 生长 1px currentColor 下划线。
- 在 prefers-reduced-motion: reduce 下移除所有缩放、错峰、数字递增与印章动画，所有元素静止呈现。需在 index.css 的 @media 与组件内 Motion useReducedMotion 中双重生效。

## 视觉与图像风格
六张为本模板专属打造的温暖实拍动物摄影，风格高度统一：柔和自然光、奶油与暖灰背景、放松且光线通透的小动物——涵盖肖像、动态与收容所角落；绝不出现人物（无人脸、无人手），无清晰文字或招牌。每张照片均采用 object-fit: cover 与素材中指定的 object-position，16px 圆角、无阴影；Cream 背景上的照片加 1px Rule 细边。图注用 Nunito 13px Bark。代码绘制元素包括爪印图标、爱心印章、性格标签、筛选胶囊与 favicon。图标仅用 lucide-react，线宽 1.75。

## 品牌语气
温暖、谈起小动物风趣有爱、谈起照护严肃负责。每只毛孩子都有鲜活的性格描写，而非冷冰冰的品种参数表；绝不搞道德绑架或卖惨施压。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/animal-shelter-adoption-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
