---
name: "网络研讨会报名页"
name_en: "Webinar Registration Page"
colors:
  night: "#0B1526"
  panel: "#101E33"
  panel_2: "#15263F"
  line: "#24344D"
  bone: "#EDF2F7"
  mist: "#93A3B8"
  cyan: "#37C8E8"
  cyan_deep: "#1E9DBE"
  cyan_mist: "#12384A"
  slate_ink: "#0A111D"
  good: "#4ADE9B"
typography:
  display_h1_h2_countdown_digits_speaker_names_wordmark_sora_geometric_and_broadcast_cool: { family: "Sora", weights: [400, 600, 700] }
  text_and_ui_body_agenda_forms_captions_tabular_numerals_for_countdown_and_times: { family: "Inter", weights: [400, 500, 600] }
spacing: "8px 基础单位。容器最大宽度 1180px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 clamp(38px, 5.2vw, 64px) Sora 700，行高 1.06；H2 clamp(26px, 3.4vw, 40px) Sora 700；讲师姓名 Sora 600 19px；倒计时数字 Sora 700 等宽 44px（移动端 30px）配 11px 大写标签；导语 Inter 400 17px / 1.65 骨白 92%；正文 15.5px / 1.7；眉标 Inter 600 12px 全大写字距 0.16em 雾灰；图注 13px 雾灰。按钮高度 50px，Inter 600 14px，主按钮信号青配岩墨深文字，次按钮 1px 细线蓝边框配骨白文字。输入框/下拉框高度 50px，抬升面板底色、1px 细线蓝边框、聚焦信号青边框加 2px 偏移环。"
radius: "卡片、面板、按钮与输入框均为 10px；仅胶囊与标签使用 999px。"
---

# 网络研讨会报名页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深夜蓝** `#0B1526` — 全站页面背景色。
- **面板蓝** `#101E33` — 卡片、议程行与表单面板。
- **抬升面板** `#15263F` — 悬停填充、浮起面板与下拉选择框填充。
- **细线蓝** `#24344D` — 1px 细分隔线、卡片边框与输入框边框。
- **骨白** `#EDF2F7` — 主文字与标题。
- **雾灰** `#93A3B8` — 次要文字、图注、眉标与议程时间。
- **信号青** `#37C8E8` — 唯一的直播强调色：倒计时数字、主按钮、选中状态、标签与焦点环。
- **深信号青** `#1E9DBE` — 主按钮悬停与按压态。
- **青雾底** `#12384A` — 标签胶囊、报名面板底染与选中外环背景。
- **岩墨深** `#0A111D` — 信号青或骨白底上的深色文字。
- **确认绿** `#4ADE9B` — 回放/报名勾选标识与表单提交成功状态。

## 字体排版
- **展示标题：H1、H2、倒计时数字、讲师姓名、字标 — Sora，几何冷峻的演播室风格** — Sora（OFL），字重 400/600/700。请自托管字体文件。
- **正文与界面：正文、议程、表单、图注；倒计时与时间采用等宽数字** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器最大宽度 1180px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 clamp(38px, 5.2vw, 64px) Sora 700，行高 1.06；H2 clamp(26px, 3.4vw, 40px) Sora 700；讲师姓名 Sora 600 19px；倒计时数字 Sora 700 等宽 44px（移动端 30px）配 11px 大写标签；导语 Inter 400 17px / 1.65 骨白 92%；正文 15.5px / 1.7；眉标 Inter 600 12px 全大写字距 0.16em 雾灰；图注 13px 雾灰。按钮高度 50px，Inter 600 14px，主按钮信号青配岩墨深文字，次按钮 1px 细线蓝边框配骨白文字。输入框/下拉框高度 50px，抬升面板底色、1px 细线蓝边框、聚焦信号青边框加 2px 偏移环。
- 圆角：卡片、面板、按钮与输入框均为 10px；仅胶囊与标签使用 999px。

## 动效语言
- 缓动曲线：--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于数字翻牌；--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于区块显现，导播室般沉稳。
- 入场显现：被 <Reveal> 包裹的区块从 opacity 0、translateY(14px) 起步，进入视口 15% 时以 700ms --ease-out 落位（Motion whileInView，viewport once），同级错峰 70ms。
- 倒计时：数字按配置逐位翻牌；秒数位持续走动——这是实时信息而非装饰，减弱动态效果模式下仍继续变化（取消旋转）。
- 首屏：眉标下细青线一次性绘制（600ms）；H1 逐行上浮；倒计时面板最后淡入，并在秒数格轻闪一次柔和青光脉冲。
- 议程行：时间列先落位，其余内容随后显现；悬停时整行上移 2px，时段标签填充青雾底。
- 讲师区：卡片以 80ms 错峰显现；人像从 1.04 缩放轻落归位。
- ZoneSelect 切换：换算行 200ms 交叉淡切，固定双行高度防止布局抖动。
- 表单提交：面板交叉淡切为确认绿勾选提示：「已为你预留席位——本演示仅将报名信息保存在你的浏览器本地。」
- 链接：.link-draw 在悬停与 focus-visible 时用 260ms 生长出 1px currentColor 下划线。
- prefers-reduced-motion: reduce — 关闭数字旋转（即时切换数值）、人像缩放、脉冲与下划线绘制；倒计时照常走秒。在 index.css 中使用 CSS @media 并配合 Motion 的 useReducedMotion。

## 视觉与图像风格
三位讲师人像，均为专为此模板统一风格生成的 AI 虚构人物：深海蓝背景下的四分之三侧影棚光，神情沉稳自信，年龄与族裔多元（三十多岁黑人女性、四十多岁东亚男性、五十岁左右南亚女性），商务休闲装，不肖似任何真人。此处适合展示人脸——用于讲师卡片而非首屏焦点，首屏焦点为深夜蓝背景上的倒计时面板与排版。无可读文字、无 Logo、无带工牌挂绳。人像 object-fit cover，10px 圆角，1px 细线蓝描边。图标仅限 lucide-react，描边宽度 1.75。favicon 与议程时间轴由 SVG/CSS 绘制。

## 品牌语气
演播室般的从容克制：时间精准、承诺直白、零焦虑营销，顺手带一句关于日历邀请的冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/webinar-registration-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
