---
name: "黑客松活动页"
name_en: "Hackathon Event Page"
colors:
  shell: "#0A0F0C"
  panel: "#101812"
  panel_2: "#16211A"
  line: "#23322A"
  bone: "#ECF2EC"
  mist: "#8FA093"
  lime: "#A8E63C"
  lime_deep: "#7FB92A"
  lime_mist: "#1D2A16"
  amber: "#E0A93C"
  violet: "#8A7BE8"
  slate_ink: "#0C1408"
  good: "#7FBF6A"
typography:
  display_h1_track_titles_judge_names_wordmark_space_grotesk: { family: "Space Grotesk", weights: [500, 700] }
  text_and_ui_body_forms_faq_inter: { family: "Inter", weights: [400, 500, 600] }
  mono_countdown_schedule_times_brackets_chips_jetbrains_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "8px 基础网格。容器最大宽度 1160px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。区块纵向内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 为 clamp(44px, 7vw, 84px) Space Grotesk 700 行高 1.02；H2 为 clamp(26px, 3.6vw, 40px) Space Grotesk 700；倒计时数字为 JetBrains 500 48px 等宽数字配 11px 大写雾灰标签；赛道标题 Space Grotesk 700 22px；奖金数字 Space Grotesk 700 30px；正文 15.5px / 1.7；眉标等宽 12px 大写字距 0.14em 雾灰；日程时间等宽 13px。按钮：高 48px，Inter 600 14px；主按钮电光酸橙底配岩墨文字，次按钮 1px 细线绿灰边框配骨白文字。输入框/选择器：高 48px，抬升面板底，1px 细线绿灰边框，聚焦时变为电光酸橙边框 + 2px 偏移光环。全局焦点环：2px 电光酸橙外轮廓，偏移 3px。"
radius: "卡片、面板、按钮、输入框 8px；日程行 4px；标签芯片与胶囊 999px。"
---

# 黑客松活动页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **终端壳黑** `#0A0F0C` — 页面背景——带一丝幽绿底调的近黑色。
- **暗绿面板** `#101812` — 卡片、日程行、表单面板底色。
- **抬升面板** `#16211A` — 悬停填充、抬升层级面板、下拉选择框。
- **细线绿灰** `#23322A` — 1px 细分割线：边框、表格行线、分隔符。
- **骨白** `#ECF2EC` — 主要正文与标题文字。
- **雾灰** `#8FA093` — 次要文字、眉标、日程时间。
- **电光酸橙** `#A8E63C` — 全站唯一高亮电光强调色：倒计时数字、主按钮、赛道奖金数字、焦点外框、激活态。
- **深酸橙** `#7FB92A` — 主按钮悬停与按压态。
- **酸橙薄雾** `#1D2A16` — 标签填充、已选赛道底色、一档赞助商铭牌底色。
- **琥珀黄** `#E0A93C` — 表单校验提示与「小憩」日程类型标签。
- **紫罗兰** `#8A7BE8` — 「补给」日程类型标签与其中一位评委角色强调色——克制使用。
- **岩墨** `#0C1408` — 酸橙填充底色上的深色文字。
- **确认绿** `#7FBF6A` — 报名成功面板与已报名状态。

## 字体排版
- **展示标题：H1、赛道标题、评委姓名、字标 — Space Grotesk** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **正文与界面：正文、表单、FAQ — Inter** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：倒计时、日程时间、括号、标签 — JetBrains Mono** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格。容器最大宽度 1160px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。区块纵向内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 为 clamp(44px, 7vw, 84px) Space Grotesk 700 行高 1.02；H2 为 clamp(26px, 3.6vw, 40px) Space Grotesk 700；倒计时数字为 JetBrains 500 48px 等宽数字配 11px 大写雾灰标签；赛道标题 Space Grotesk 700 22px；奖金数字 Space Grotesk 700 30px；正文 15.5px / 1.7；眉标等宽 12px 大写字距 0.14em 雾灰；日程时间等宽 13px。按钮：高 48px，Inter 600 14px；主按钮电光酸橙底配岩墨文字，次按钮 1px 细线绿灰边框配骨白文字。输入框/选择器：高 48px，抬升面板底，1px 细线绿灰边框，聚焦时变为电光酸橙边框 + 2px 偏移光环。全局焦点环：2px 电光酸橙外轮廓，偏移 3px。
- 圆角：卡片、面板、按钮、输入框 8px；日程行 4px；标签芯片与胶囊 999px。

## 动效语言
- 缓动曲线 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。终端般干脆利落：除区块显现外，没有任何过渡超过 400ms。
- 区块显现：进入视口 15% 时上浮 10px 耗时 500ms（Motion whileInView，仅触发一次）；同级元素错峰 60ms。
- 首屏：标题两侧的等宽方括号先展开绘制（各自平移 8px，240ms），随后大标题落稳；眉标下方的细酸橙线脉冲闪烁一次。
- 倒计时：数字即时切换（信息属性，保持等宽占位不跳动）；归零时整行以 300ms 淡入切换为开场状态行。
- 赛道卡片：悬停上浮 3px 同时奖金数字点亮为纯电光酸橙；推荐赛道常驻 1.5px 电光酸橙边框。
- 日程表：各行错峰 40ms 显现；区块类型标签（BUILD/FOOD/SLEEP/DEMOS）按各自色系着色；悬停时填充抬升面板底色。
- 评委：肖像从 1.04 倍缩放回稳，错峰 80ms。
- 报名区：字段错误提示以 160ms 淡入；成功面板以 260ms 交叉淡入；提交按钮的酸橙底色在悬停时加深。
- 链接：.link-draw 在悬停与 focus-visible 时用 240ms 生长出一条 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭显现动画、括号绘制与肖像缩放；倒计时保持跳动；颜色悬停反馈保留。结合 index.css 中的 CSS @media 与 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
四张评委肖像，均为风格统一的 AI 生成虚构人物：近黑背景下的低调布光配电光酸橙轮廓光，连帽衫、T 恤混搭西装外套，神情从容笃定，年龄与族裔多元（一位 30 多岁的拉丁裔女性、一位 50 岁左右的白人男性、一位 20 多岁的南亚裔男性、一位 40 岁左右的黑人女性），不与任何真实人物雷同。画面无可读文字、无 Logo、无挂绳或工牌。肖像采用 object-fit cover、8px 圆角、1px 细线绿灰描边。赞助商展示带采用纯排版通用风格：分三档排列字标式文字铭牌（不使用 Logo——全部为虚构名称纯字体排布）。图标仅用 lucide-react，描边宽度 1.75。站点图标为代码绘制 SVG。

## 品牌语气
熬夜灌满咖啡但温和友善：终端式简写表达，零企业官腔，再来一个关于凌晨三点调试代码的冷笑话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/hackathon-event-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
