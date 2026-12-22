---
name: "新闻通讯落地页"
name_en: "Newsletter Landing Page"
colors:
  paper: "#F8F4EC"
  wash: "#F0EADD"
  card: "#FFFEF9"
  ink: "#26211B"
  umber: "#6B6155"
  rule: "#E0D8C8"
  redlink: "#A33B2E"
  redlink_deep: "#862E23"
  olive_tick: "#5C6B4C"
typography:
  display_and_body_masthead_h1_h3_issue_previews_quotes_newsreader_with_its_optical_size_axis_doing_both_jobs: { family: "Newsreader", weights: [400, 500, 600] }
  eyebrows_and_metadata_cadence_lines_issue_numbers_categories_form_labels_uppercase: { family: "Space Mono", weights: [400, 700] }
spacing: "8px 基准单位。容器最大宽度 1000px，居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。单栏流式排布配两栏首屏。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号：刊头 H1 clamp(48px, 7vw, 92px) Newsreader 500 行高 1.0 字距 -0.01em；H2 clamp(30px, 4vw, 48px) Newsreader 500；H3 22px Newsreader 600；导语 Newsreader 400 19px / 1.65 90% Ink；正文 Newsreader 400 17px / 1.75（最大 62ch）；试读正文 Newsreader 400 16px / 1.8 配 Redlink 首字下沉；眉标 Space Mono 700 11px 大写字距 0.22em Umber；图注 Space Mono 400 12px Umber。按钮高 52px、padding 0 26px、Space Mono 700 13px 大写字距 0.1em。输入框高 52px、1px Rule 边框、Card 底、16px Newsreader、聚焦 Redlink 边框。全局焦点环：2px Redlink 外轮廓偏移 3px。"
radius: "卡片、信封、表单面板与按钮均为 6px。仅分类标签与阅读时长圆点使用 999px 全圆角。"
---

# 新闻通讯落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **宣纸底 Paper** `#F8F4EC` — 全站页面主背景色。
- **淡米洗 Wash** `#F0EADD` — 交替区块背景（读者评语、过刊归档）、悬停底色、分类标签。
- **象牙卡 Card** `#FFFEF9` — 试读卡片、信封卡片、表单面板、欢迎卡片。
- **浓墨黑 Ink** `#26211B` — 标题、正文、刊头字标、图标颜色。
- **焦褐灰 Umber** `#6B6155` — 辅助文字、图注、眉标、过刊元数据。
- **细线米 Rule** `#E0D8C8` — 1px 细分割线、卡片边框、输入框边框、过刊行线。
- **朱砂红链 Redlink** `#A33B2E` — 唯一主强调色：链接、订阅按钮、邮票、选中色、焦点环、首字下沉。
- **深朱砂 Redlink Deep** `#862E23` — 按钮悬停与按压状态。
- **橄榄勾 Olive Tick** `#5C6B4C` — 克制的第二辅助色：收件箱清单勾选标、「免费」勾号、阅读时长圆点。

## 字体排版
- **展示与正文：刊头、H1–H3、试读正文、引语 —— Newsreader 借光学字号轴兼顾两职** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **眉标与元数据：发送频率、期号、分类标签、表单标签（大写）** — Space Mono（OFL），字重 400/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1000px，居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。单栏流式排布配两栏首屏。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号：刊头 H1 clamp(48px, 7vw, 92px) Newsreader 500 行高 1.0 字距 -0.01em；H2 clamp(30px, 4vw, 48px) Newsreader 500；H3 22px Newsreader 600；导语 Newsreader 400 19px / 1.65 90% Ink；正文 Newsreader 400 17px / 1.75（最大 62ch）；试读正文 Newsreader 400 16px / 1.8 配 Redlink 首字下沉；眉标 Space Mono 700 11px 大写字距 0.22em Umber；图注 Space Mono 400 12px Umber。按钮高 52px、padding 0 26px、Space Mono 700 13px 大写字距 0.1em。输入框高 52px、1px Rule 边框、Card 底、16px Newsreader、聚焦 Redlink 边框。全局焦点环：2px Redlink 外轮廓偏移 3px。
- 圆角：卡片、信封、表单面板与按钮均为 6px。仅分类标签与阅读时长圆点使用 999px 全圆角。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显隐与欢迎卡切换；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于吸底订阅条与过刊悬停。纸感温润、从容不迫。
- 显隐入场：<Reveal> 区块从 opacity 0、translateY(14px) 开始，进入视口 15% 时以 800ms --ease-out 落位（Motion whileInView，仅一次）。同级错峰 90ms。
- 刊头字标：名称词组按 120ms 错峰浮起；末端的 Redlink 句点以 200ms 缩放盖章落定。
- EnvelopeCard：加载时信封折口阴影线绘出，邮票从 -6deg 轻旋落稳至 -3deg，邮戳圆环描边一次（600ms，减弱动效下禁用）。
- 订阅表单：非法邮箱轻晃 3px 一次并显示行内提示；提交后按钮显示「订阅中…」500ms，随后以 280ms --ease-io 切换为 WelcomeCard 欢迎卡，告知下期将在 [CADENCE] 寄达，并提供切换邮箱返回表单。
- StickyBar：首屏表单完全滚出视口 200ms 后吸底上滑 16px（260ms，适配安全区）；完成订阅或页脚入视口时隐藏；内含与首屏同步的紧凑表单。
- 试读卡片：悬停上浮 3px，首字下沉由 Redlink 转 Redlink Deep；点击以 340ms 高度过渡在原位展开完整第一节并附折痕线——像折信一样展开，不用弹窗。
- 过刊行：悬停填满 Wash，期号右滑 6px 点亮 Redlink 细标；各行以 40ms 错峰显隐。
- 读者评语：卡片以 4px 微幅上浮显隐；开头引号保持静止。
- 链接：.link-draw 悬停与 focus-visible 时 300ms 展开 1px Redlink 下划线；::selection 为 Redlink 底配 Paper 字。
- prefers-reduced-motion: reduce —— 关闭邮票/邮戳描边、错峰、滑动（改为瞬间切换）与吸底条滑入（原地呈现）；保留色彩与边框悬停。结合 index.css 的 @media 与 Motion useReducedMotion 实现。

## 视觉与图像风格
不引入外部图库照片，整体以精致排版与手绘邮政细节构成。EnvelopeCard 的邮票、邮戳与折口阴影为内联 SVG；首字下沉使用 CSS ::first-letter；过刊阅读时长圆点与收件箱勾选标代码绘制。整页覆 2% Ink 重复径向渐变的极淡纸张肌理。图标仅用 lucide-react，描边宽度 1.5。

## 品牌语气
与通讯本身一脉相承：温暖、精准、略带冷幽默。每一行都用具体细节胜过抽象空话；不用「加入我们的社区」，不滥用感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/newsletter-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
