---
name: "在线课程销售页"
name_en: "Online Course Sales Page"
colors:
  cream: "#FAF6EE"
  walnut: "#EFE6D5"
  card: "#FFFEFA"
  espresso: "#2E241C"
  roast: "#5C4E40"
  marigold: "#D98A1F"
  marigold_deep: "#B8710F"
  sage: "#6E7F5E"
  rule: "#E2D8C4"
typography:
  display_h1_h2_h3_module_titles_the_course_name_price_figures: { family: "Domine", weights: [500, 700] }
  text_and_ui_body_eyebrows_buttons_accordion_lessons_faq_captions_tabular_numerals_for_run_times_and_figures: { family: "Assistant", weights: [400, 600, 700] }
spacing: "以 8px 为基准单位。容器最大宽度 1080px 并居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。单栏主体搭配两栏首屏与讲师简介。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(40px, 6vw, 68px) Domine 700，行高 1.05；H2 clamp(30px, 4vw, 46px) Domine 700；H3 22px Domine 700；导语 Assistant 400 18px / 1.7 意式浓咖 90%；正文 16px / 1.75（最大行宽 66ch）；眉标 Assistant 700 12px 大写字距 0.16em 深焙棕，前置 24px x 2px 金盏橙短线；图注 13px 深焙棕。按钮：高度 52px，Assistant 700 15px；主按钮金盏橙填充配暖白卡片文字，次按钮 1px 意式浓咖 30% 边框配意式浓咖文字。无输入框（无表单）。全局焦点环：2px 金盏橙 outline，偏移 3px。"
radius: "卡片、视频画框、手风琴面板、按钮与保障面板采用 14px 圆角。仅标签芯片、播放圆钮、时长角标与模块编号使用 999px 全圆角。"
---

# 在线课程销售页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油纸** `#FAF6EE` — 全站页面主背景。
- **核桃暖米** `#EFE6D5` — 交替区块背景（课程大纲、学员成果、FAQ）、悬停填充与标签底色。
- **暖白卡片** `#FFFEFA` — 定价卡片、手风琴面板、成果卡片与视频画框表面色。
- **意式浓咖** `#2E241C` — 标题、正文、图标颜色与播放图标。
- **深焙棕** `#5C4E40` — 次要文本、图注、眉标与课时时长。
- **金盏橙** `#D98A1F` — 唯一强调色：报名按钮、播放按钮圆底、模块编号、价格数字、焦点外框与勾选图标。
- **深金盏** `#B8710F` — 按钮悬停与按下态，以及展开手风琴时的模块编号填充色。
- **鼠尾草绿** `#6E7F5E` — 柔和辅助色：退款保障盾牌、「包含内容」勾选符号与示例数据标注。
- **浅褐细线** `#E2D8C4` — 1px 细线、卡片边框、手风琴分隔线与视频画框边框。

## 字体排版
- **展示字体：H1、H2、H3、模块标题、课程名称与价格数字** — Domine（OFL），字重 500/700。请自托管字体文件。
- **正文与界面字体：正文、眉标、按钮、手风琴课时、FAQ、图注；时长与数值采用等宽数字** — Assistant（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。容器最大宽度 1080px 并居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。单栏主体搭配两栏首屏与讲师简介。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(40px, 6vw, 68px) Domine 700，行高 1.05；H2 clamp(30px, 4vw, 46px) Domine 700；H3 22px Domine 700；导语 Assistant 400 18px / 1.7 意式浓咖 90%；正文 16px / 1.75（最大行宽 66ch）；眉标 Assistant 700 12px 大写字距 0.16em 深焙棕，前置 24px x 2px 金盏橙短线；图注 13px 深焙棕。按钮：高度 52px，Assistant 700 15px；主按钮金盏橙填充配暖白卡片文字，次按钮 1px 意式浓咖 30% 边框配意式浓咖文字。无输入框（无表单）。全局焦点环：2px 金盏橙 outline，偏移 3px。
- 圆角：卡片、视频画框、手风琴面板、按钮与保障面板采用 14px 圆角。仅标签芯片、播放圆钮、时长角标与模块编号使用 999px 全圆角。

## 动效语言
- 缓动函数：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显影与手风琴；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于价格方案切换与弹窗。温润沉稳——适合端着咖啡从容浏览。
- 入场显影：由 <Reveal> 包裹的区块初始为 opacity 0、translateY(14px)，进入视口 15% 时在 700ms 内以 --ease-out 落位（Motion whileInView，viewport once）。同级元素错峰 80ms。
- 首屏：H1 从下方 20px 处以 130ms 错峰上浮；视频画框在 2000ms 内从 1.03 缩放至 1.0；播放圆形按钮柔和脉动（scale 1→1.06，2400ms 循环，减弱动态下关闭）；时长角标最后淡入。
- PlayModal 弹窗：意式浓咖 45% 遮罩在 200ms 内淡入；暖白卡片面板在 280ms --ease-out 内上移 16px；内容含带斜杠播放图标、「本演示页面不包含真实视频——正式课程页将在此播放课程预告片。」以及一句来自 [INSTRUCTOR] 的寄语。按 Escape 或点击遮罩关闭，焦点归还播放按钮。
- 课程大纲手风琴：单开模式（一次仅展开一个模块）；展开时高度在 340ms --ease-io 内从 0→auto 平滑过渡；模块编号填充金盏橙；课时行 30ms 错峰淡入；Plus 旋转 45 度变为 X。展开时模块总时长数字递增至累计值。
- PlanToggle 方案切换：滑块 220ms --ease-io 滑动；两处价格数字交叉淡变且省钱说明同步切换；页眉吸顶报名按钮价格同步交叉淡变（共享状态库）。
- 学员成果卡片：示例数字在显现时执行一次递增计数（700ms）；「（示例）」标注永不做动画。
- 退款保障：滚动进入视口时，盾牌图标通过 stroke-dashoffset 执行一次描边绘制。
- FAQ 手风琴：高度与不透明度在 300ms --ease-io 内过渡；Plus 图标旋转。
- 吸顶页眉：首屏上方透明配意式浓咖文字；滚动超过 40px 后，250ms 内切换为奶油纸 95%、背景模糊、1px 浅褐细线底边框；同时显现报名按钮（首屏 CTA 可见时隐藏）。
- 链接：.link-draw 在悬停与 focus-visible 时于 280ms 内生长 1px currentColor 下划线。
- prefers-reduced-motion: reduce——关闭脉动、缩放、数字递增（直接显示终值）、错峰与描边绘制；保留颜色与边框悬停效果。在 index.css 使用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
仅使用温暖而富有触感的真实桌面摄影，六张均为本模板统一风格定制：暖色台灯光、奶油与核桃木台面、创作工具与细腻颗粒。绝不出现人物——仅含书桌、展示抽象色块的屏幕、空白网格笔记本（无可读文字）、色板与手工道具。画面中无任何可读文字、Logo 或品牌标识（屏幕仅为抽象图形）。每张照片采用 object-fit cover 及素材章节指定的 object-position，14px 圆角，无阴影；奶油纸底上的照片加 1px 浅褐细线边框。图注用 Assistant 13px 深焙棕。纯代码绘制：favicon、播放图标与时长角标、模块编号、勾选符号、保障盾牌、方案芯片与分隔线。图标仅限 lucide-react，线宽 1.75。

## 品牌语气
鼓舞人心且具体务实，像讲师发给新学员的第一封邮件：给出具体可衡量的成果（「你将做出一款 60 秒可玩的小游戏」），绝不夸大收入承诺，每一屏穿插一句温暖幽默的小玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/online-course-sales-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
