---
name: "数字营销机构网站"
name_en: "Digital Marketing Agency Website"
colors:
  offblack: "#101112"
  coal: "#1A1C1E"
  bone: "#F4F1E8"
  paper: "#FBFAF6"
  ink_soft: "#8E8B82"
  lime: "#C8F135"
  lime_deep: "#A8CC1E"
  lime_mist: "#2A2E14"
  rule_dark: "#2E3134"
typography:
  display_h1_h2_service_tiles_case_names_metric_figures_the_wordmark_space_grotesk_at_poster_sizes_uppercase: { family: "Space Grotesk", weights: [500, 700] }
  text_and_ui_body_eyebrows_buttons_chips_forms_captions_tabular_numerals_for_all_figures: { family: "Inter", weights: [400, 600, 700] }
spacing: "8px 基准单位。容器最大宽度 1240px，居中对齐，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列栅格，列间距 24px。区块垂直内边距桌面端 112px、1024px 以下 84px、640px 以下 64px。字阶：H1 clamp(56px, 10vw, 140px) Space Grotesk 700 大写，行高 0.92，字距 -0.01em；H2 clamp(34px, 4.6vw, 64px) Space Grotesk 700 大写；服务磁贴标题 22px Grotesk 700；指标数字 Grotesk 700 56px 酸橙绿等宽数字；导语 Inter 400 18px / 1.6 骨白 85% 不透明度；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Inter 700 12px 大写 字距 0.22em 柔墨；图注 13px 柔墨。按钮：高 54px，Inter 700 14px 大写 字距 0.08em。主按钮：酸橙绿填充、炭黑文字；次按钮：1px 骨白/30% 边框、骨白文字。输入框：高 52px，煤灰填充、1px 暗线边框、骨白文字、聚焦时酸橙绿边框。全局焦点环：2px 酸橙绿外轮廓，偏移 3px。"
radius: "全站所有元素统一 0px——磁贴、按钮、标签、卡片、输入框与表单面板。锐利即品牌态度。"
---

# 数字营销机构网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **炭黑** `#101112` — 页面主背景——工作室默认采用暗黑基底。
- **煤灰** `#1A1C1E` — 交替区块背景（服务、流程）及卡片表面。
- **骨白** `#F4F1E8` — 主文字色：深色背景上的标题、正文与按钮文字。
- **纸白** `#FBFAF6` — 反转浅色面板：方案咨询表单与提交确认面板切换为浅底。
- **柔墨** `#8E8B82` — 辅助文字、图注、眉标与未选中标签。
- **酸橙绿** `#C8F135` — 唯一强调色：主按钮、递增数字、滚动条分隔块、选中标签、焦点环与指标大数字。
- **深酸橙** `#A8CC1E` — 酸橙绿悬停与按压态。
- **暗苔绿** `#2A2E14` — 深色背景上的选中标签填充与指标槽底色。
- **暗线** `#2E3134` — 1px 细分割线、卡片边框、输入框边框与滚动条边界。

## 字体排版
- **展示标题：H1、H2、服务磁贴、案例名称、指标数字与字标——海报级大字号、全大写 Space Grotesk** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、标签、表单与图注；所有数字启用等宽数字** — Inter（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1240px，居中对齐，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列栅格，列间距 24px。区块垂直内边距桌面端 112px、1024px 以下 84px、640px 以下 64px。字阶：H1 clamp(56px, 10vw, 140px) Space Grotesk 700 大写，行高 0.92，字距 -0.01em；H2 clamp(34px, 4.6vw, 64px) Space Grotesk 700 大写；服务磁贴标题 22px Grotesk 700；指标数字 Grotesk 700 56px 酸橙绿等宽数字；导语 Inter 400 18px / 1.6 骨白 85% 不透明度；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Inter 700 12px 大写 字距 0.22em 柔墨；图注 13px 柔墨。按钮：高 54px，Inter 700 14px 大写 字距 0.08em。主按钮：酸橙绿填充、炭黑文字；次按钮：1px 骨白/30% 边框、骨白文字。输入框：高 52px，煤灰填充、1px 暗线边框、骨白文字、聚焦时酸橙绿边框。全局焦点环：2px 酸橙绿外轮廓，偏移 3px。
- 圆角：全站所有元素统一 0px——磁贴、按钮、标签、卡片、输入框与表单面板。锐利即品牌态度。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显现与计数动画；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于表单切换与滚动条暂停。利落果断。
- 显现动画：包裹在 <Reveal> 中的区块初始为 opacity 0、translateY(16px)，当 12% 进入视口时以 550ms --ease-out 落位（Motion whileInView，viewport once）。同级元素错峰 60ms。
- 首屏：H1 各词从左右交替偏移 24px 滑入（错峰 90ms）；抽象递增柱状 SVG 历时 800ms 向上绘制；Ticker 在首屏底部以 60px/s 匀速滚动，悬停暂停，减弱动效模式下静态展示。
- 滚动条：Grotesk 700 大写虚构客户名之间以代码绘制的酸橙绿小方块分隔；复制双份内容实现无缝循环。
- 数字递增：每个案例指标在首次进入视口时从 0 递增至目标数值（800ms --ease-out，等宽数字）；数字落定后 % 等后缀弹出。
- 服务磁贴：悬停时 200ms 反转成骨白底配炭黑字；磁贴内图标单次旋转 90deg。
- 案例卡片：悬停时位移 0（拒绝浮起——保持粗野硬朗风格），但卡片内酸橙绿图表徽章（迷你柱状/折线/环形图）在每次悬停时触发一次数据动画。
- 方案表单：预算胶囊选中时 150ms 变为暗苔绿填充配酸橙绿字；服务标签支持独立多选切换；校验失败时水平抖动 5px 并展示行内提示；提交后以 280ms --ease-io 切换至 SentPanel——面板翻转为纸白底配炭黑字，代码绘制的酸橙绿「已发送」印章以 scale 1.2→1 盖下，并回显所选预算与服务。
- 链接：.link-draw 在悬停与 focus-visible 时历时 220ms 展开 1px 骨白下划线。
- prefers-reduced-motion: reduce —— 停止滚动条运动（改为静态横排）、跳过计数动画（直接显示终值）、关闭绘制与盖章动画；保留颜色与边框悬停变化。在 index.css 使用 CSS @media，并在组件中配合 Motion 的 useReducedMotion。

## 视觉与图像风格
两张 AI 生成的工作室摄影（虚构人物），处于炭黑与酸橙绿的视觉世界中——一场作战室头脑风暴与一次团队围屏讨论；其余全部用代码绘制。首屏递增柱状 SVG、案例图表徽章（酸橙绿描边柱状/折线/环形图）、滚动条分隔符、首字母头像块与网站图标均由 SVG/CSS 实现。不使用图库照、办公室摆拍照、真实客户 Logo（滚动条仅用虚构名称）或任何平台品牌图标。图标仅用 lucide-react，描边宽度 2。

## 品牌语气
自信、具体、拒绝空话。多用扎实动词、虚构但可信的数据，外加一个拿营销漏斗开涮的冷笑话。绝不说「我们赋能协同效应」这类套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/digital-marketing-agency-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
