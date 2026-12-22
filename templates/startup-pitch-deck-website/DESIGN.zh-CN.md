---
name: "创业路演网站"
name_en: "Startup Pitch Deck Website"
colors:
  ink: "#0B0B0C"
  surface: "#111113"
  raised: "#18181B"
  rule: "#2A2A2E"
  paper: "#F2EFE8"
  muted: "#8E8B85"
  faint: "#5C5A56"
  accent: "#3E6BFF"
  accent_deep: "#16224F"
  overtime: "#E5484D"
typography:
  display_wordmark_slide_headlines_big_numerals: { family: "Instrument Serif", weights: [400] }
  text_body_copy_card_titles_buttons: { family: "Inter", weights: [400, 500, 600] }
  mono_eyebrows_counter_chart_labels_metrics_footnotes: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "8px 基础网格单位。幻灯片宽度 768px 及以上内边距为 64px 88px 80px，低于 768px 为 24px 20px 72px。12 列网格，列间距 32px，内容最大宽度 1440px。幻灯片内纵向节奏：眉题至主标题 16px、主标题至正文 28px、正文至图表或卡片 48px。全局控件距视口边缘 20–28px。"
radius: "整体方正具编辑感：提示框 6px、图标按钮 8px、缩略图 10px、卡片 12px、产品窗口 14px、胶囊与导航圆点 999px。"
---

# 创业路演网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **墨黑 Ink** `#0B0B0C` — 页面与幻灯片背景（打印模式：#FFFFFF）
- **深灰层 Surface** `#111113` — 总览网格与演讲者面板背景
- **浮起层 Raised** `#18181B` — 卡片、产品窗口、提示框、标签胶囊（打印模式：#F4F2EE）
- **细线灰 Rule** `#2A2A2E` — 1px 细分割线、边框、坐标轴线（打印模式：#DAD6CE）
- **暖纸白 Paper** `#F2EFE8` — 主标题与主要文字（打印模式：#0B0B0C）
- **柔和灰 Muted** `#8E8B85` — 正文文案、说明文字、标签（打印模式：#55524C）
- **淡岩灰 Faint** `#5C5A56` — 脚注、坐标轴刻度文字
- **电光蓝 Accent** `#3E6BFF` — 全站唯一电光强调色：进度条、当前圆点、折线图线条、SOM 圆、高亮词、焦点环
- **深电光蓝 Accent Deep** `#16224F` — 高亮元素背后的强调色底衬及 [BRAND] 光晕
- **超时红 Overtime** `#E5484D` — 仅用于演讲者计时器，超过 10:00 目标时长后切换为此色

## 字体排版
- **展示字体：文字标志、幻灯片大标题、超大数字** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **正文字体：正文段落、卡片标题、按钮** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：眉题、页码计数器、图表标签、指标、脚注** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格单位。幻灯片宽度 768px 及以上内边距为 64px 88px 80px，低于 768px 为 24px 20px 72px。12 列网格，列间距 32px，内容最大宽度 1440px。幻灯片内纵向节奏：眉题至主标题 16px、主标题至正文 28px、正文至图表或卡片 48px。全局控件距视口边缘 20–28px。
- 圆角：整体方正具编辑感：提示框 6px、图标按钮 8px、缩略图 10px、卡片 12px、产品窗口 14px、胶囊与导航圆点 999px。

## 动效语言
- 全站入场统一使用缓动曲线 cubic-bezier(0.22, 1, 0.36, 1)；图表线条绘制使用 cubic-bezier(0.65, 0, 0.35, 1)。
- 切页过渡：离场页 0.25s 淡出，入场页 0.4s 淡入并沿导航方向位移 24px。
- 幻灯片激活内容显现：data-reveal 区块延迟 0.12s 后依次上浮 18px 并淡入，耗时 0.5s，交错间隔 0.07s。
- 图表与数字递增动画在所属页面每次激活时重新播放，离开时重置。
- 进度条宽度采用弹簧动画（stiffness 260, damping 32）；页码数字切换时纵向滑动 10px。
- 滚轮翻页带防抖：累计增量达 60px 翻一页，随后锁定 900ms。
- prefers-reduced-motion 模式下所有过渡改为瞬切，所有图表直接渲染为最终完成态；打印模式同理。

## 视觉与图像风格
无照片、无位图。所有视觉元素均由代码绘制：SVG 图表（嵌套市场圆、带面积填充的 ARR 折线图、斜线影线营收柱状图、资金用途横向堆叠条、2×2 竞争定位矩阵）、纯代码构建的虚构账单产品窗口、封面与结尾页 CSS 装饰线、团队首字母徽章，以及 stroke 1.5 的 Lucide 图标。斜线填充与光晕仅使用 Accent 色。

## 品牌语气
冷静、笃定且言之有物，宛如一场反复打磨的种子轮路演：简短直白的陈述句标题、扎实的数字，不使用空洞热词或感叹号。采用编辑杂志感深色视觉，搭配充裕留白与唯一一抹电光强调色。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/startup-pitch-deck-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
