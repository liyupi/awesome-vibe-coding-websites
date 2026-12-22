---
name: "教会社区网站"
name_en: "Church Community Website"
colors:
  warm_white: "#FAF7F0"
  stonepaper: "#F0EBE0"
  card: "#FFFFFF"
  teal: "#2F6B5E"
  teal_deep: "#224F45"
  teal_mist: "#E2EEEA"
  ink: "#2C2A24"
  slate: "#6B675D"
  wheat: "#C9A54E"
  rule: "#E4DDCE"
typography:
  display_h1_h2_h3_sermon_titles_group_names_the_wordmark_sorts_mill_goudy_gentle_and_bookish: { family: "Sorts Mill Goudy", weights: [400] }
  text_and_ui_body_eyebrows_buttons_forms_captions_tabular_numerals_for_times: { family: "Source Sans 3", weights: [400, 600, 700] }
spacing: "8px 基础单位。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 100px、1024px 以下 76px、640px 以下 60px。字阶：H1 clamp(42px, 6vw, 72px) Sorts Mill Goudy 400、行高 1.08；H2 clamp(28px, 3.8vw, 44px) Goudy 400；H3 21px Goudy 400；讲道标题 Goudy 19px；导语 Source Sans 400 17.5px / 1.65 90% Ink；正文 15.5px / 1.7（max-width 62ch）；眉标 Source Sans 700 12px 大写 letter-spacing 0.15em Slate；图注 13px Slate。按钮：高 50px，Source Sans 700 14px。主按钮：Teal 填充、Card 文字。次按钮：1px Teal 描边。输入框：高 50px、1px Rule 边框、Card 填充、聚焦 Teal 边框。全局焦点环：2px Teal 轮廓外扩 3px 偏移。"
radius: "卡片、按钮、输入框、标签与照片均为 12px。仅胶囊按钮、开放状态圆点与筛选芯片使用 999px。"
---

# 教会社区网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖白** `#FAF7F0` — 全局页面背景色。
- **石纸** `#F0EBE0` — 交替区块背景（活动、小组）、芯片底色、悬停填充。
- **卡片白** `#FFFFFF` — 讲道列表行、活动卡片、打招呼面板。
- **松石青** `#2F6B5E` — 主色调：标题点缀、按钮、已选芯片、焦点轮廓环、系列圆点。
- **深松青** `#224F45` — 悬停态、页脚背景色。
- **青雾** `#E2EEEA` — 已选芯片浅底、图标底托。
- **墨褐** `#2C2A24` — 标题与正文文字、图标颜色。
- **岩灰** `#6B675D` — 次要文字、说明文字、眉标、非开放状态。
- **麦穗金** `#C9A54E` — 沉静的辅助色：活动星期方块、小组圆点、小型大写装饰。
- **细线** `#E4DDCE` — 1px 细线、卡片边框、输入框边框、分隔线。

## 字体排版
- **展示体：H1、H2、H3、讲道标题、小组名、文字标识 — Sorts Mill Goudy，温润书卷气** — Sorts Mill Goudy（OFL），字重 400。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、表单、说明文字；时间使用等宽数字** — Source Sans 3（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 100px、1024px 以下 76px、640px 以下 60px。字阶：H1 clamp(42px, 6vw, 72px) Sorts Mill Goudy 400、行高 1.08；H2 clamp(28px, 3.8vw, 44px) Goudy 400；H3 21px Goudy 400；讲道标题 Goudy 19px；导语 Source Sans 400 17.5px / 1.65 90% Ink；正文 15.5px / 1.7（max-width 62ch）；眉标 Source Sans 700 12px 大写 letter-spacing 0.15em Slate；图注 13px Slate。按钮：高 50px，Source Sans 700 14px。主按钮：Teal 填充、Card 文字。次按钮：1px Teal 描边。输入框：高 50px、1px Rule 边框、Card 填充、聚焦 Teal 边框。全局焦点环：2px Teal 轮廓外扩 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片均为 12px。仅胶囊按钮、开放状态圆点与筛选芯片使用 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显现与筛选；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于表单切换。从容不迫——宛如提早几分钟踏入大厅。
- 显现：由 <Reveal> 包裹的模块起始为 opacity 0、translateY(12px)，进入视口 15% 时以 800ms --ease-out 平缓落定（Motion whileInView，viewport once）。同级元素错峰 80ms。
- 首屏：礼堂照片在 2600ms 内提亮 4% 同时由 1.03→1.0 缩放；H1 缓步上浮；欢迎词下方绘出一条细麦穗金下划线，仅绘制一次。
- 聚会时段：开放状态下「开放中」圆点轻柔脉动（1800ms，减弱动态效果下关闭）；当日聚会行的松石青标线滑入一次。
- 讲道筛选：选中芯片时由青雾转松石青填充（150ms）；列表行以 popLayout 淡入重排（200ms 退出 / 380ms 滑移）；实时计数交叉淡变；筛选结果为空时显示「该组合暂无讲道记录——每周都会更新。」
- 活动卡片：悬停时麦穗金星期方块提亮，卡片上浮 3px。
- 小组：区块进入视口时圆点依序轻弹出现；悬停卡片上浮 2px。
- 打招呼表单：校验未通过时轻晃 4px 并显示温和的内联提示；提交后以 320ms --ease-io 切换为 SaidHello 视图，代码绘制的麦穗金「你好，朋友」印章轻柔放大显现，展示「谢谢你，[NAME]。」「[PASTOR] 会亲自回复——通常在一天之内。」，并附预填原内容的「再多说几句」按钮。状态持久化至 localStorage。
- 链接：.link-draw 在悬停与 focus-visible 时于 280ms 内绘出 1px currentColor 下划线。
- prefers-reduced-motion: reduce — 关闭脉动、绘线、重排与错峰；所有元素静态就位；保留颜色与边框悬停反馈。在 index.css 中使用 CSS @media，并在组件中结合 Motion 的 useReducedMotion。

## 视觉与图像风格
柔和明亮的纪实风实景摄影，四张均为本模板同风格定制：晨光洒满的礼堂、砖墙与温润木饰、社区聚会空间与备好共餐的长桌——聚焦建筑与生活气息，绝不出现人群正面人脸或特定宗派礼仪符号。牧师肖像为 AI 生成的虚构人物（一位身穿芥末黄开衫、神情和蔼的四十几岁女性）——作为真实教会日后替换自家牧师照片的占位图。照片中无可读文字或标牌。每张照片均使用 object-fit: cover 搭配「素材」指定的 object-position，12px 圆角，无阴影。图注为 Source Sans 13px Slate。代码绘制元素：favicon、系列圆点、星期方块、欢迎印章与芯片。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
温暖、平实、好客。句式简短，不带未经解释的圈内术语，对停车位带一点温和的幽默。以真诚的款待而非堆砌词藻来传达信仰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/church-community-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
