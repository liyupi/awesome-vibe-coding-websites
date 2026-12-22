---
name: "交互式科学解说页"
name_en: "Interactive Science Explainer"
colors:
  paper: "#F6F2EA"
  paper_deep: "#EDE6D8"
  ink: "#1B1E23"
  ink_muted: "#5C6169"
  rule: "#D8D0C0"
  teal: "#1F7A7A"
  teal_wash: "#D5E8E5"
  coral: "#E0654A"
  coral_wash: "#F7DDD4"
typography:
  display_serif_h1_h2_step_headings_pull_quote_captions_italic_masthead_wordmark: { family: "Newsreader (variable, with italic)", weights: [400, 500, 600] }
  text_sans_body_copy_dek_fallback_buttons_quiz_options: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  mono_kickers_figure_numbers_callout_numbers_readouts_axis_labels: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "8px 基准单位。页面最大宽度 1200px，两侧留白 32px（720px 以下为 20px）。12 列网格，列间距 24px。阅读栏最大宽度 640px（约 66ch）。桌面端区块上下内边距 160px，移动端 96px。每个滚动步骤最小高度 80vh。字号层级：H1 为 clamp(3rem, 6.5vw, 6rem)、行高 0.98、字距 -0.02em、Newsreader 500；H2 为 clamp(2.25rem, 4vw, 3.5rem)、行高 1.05、Newsreader 500；步骤标题 1.5rem、Newsreader 600；正文 18px、行高 1.65、IBM Plex Sans 400；副题 1.5rem、Newsreader 400 斜体；图注 15px、Newsreader 400 斜体、淡墨灰；眉题 12px、IBM Plex Mono 500、大写、字距 0.12em、青绿；读数 28px、IBM Plex Mono 500 并启用 tabular-nums。"
radius: "近乎直角风格：图表面板、卡片与按钮为 2px；仅滑块圆钮、标注编号圆点与「已抵消」徽章使用 999px。"
---

# 交互式科学解说页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#F6F2EA` — 页面背景（温润米白）
- **深纸白** `#EDE6D8` — 图表面板、相位实验室卡片、测验选项悬停底色、SVG 剖面填充
- **墨黑** `#1B1E23` — 正文、标题、叠加合成波、SVG 轮廓线
- **淡墨灰** `#5C6169` — 图注、署名行、非激活步骤、坐标轴标签
- **细线灰** `#D8D0C0` — 1px 分隔细线、画布网格线、滑块轨道
- **青绿** `#1F7A7A` — 噪声 / 信号色：噪声波形、眉题、阅读进度条、正确答案
- **浅青底** `#D5E8E5` — 测验答对反馈与「已抵消」徽章的淡青底色
- **珊瑚红** `#E0654A` — 反相声波色：反相波形、滑块圆钮、耳罩内部信号路径、错误答案
- **浅珊瑚底** `#F7DDD4` — 测验答错反馈的淡珊瑚底色

## 字体排版
- **展示衬线体：H1、H2、步骤标题、引语、斜体图注、刊头字标** — Newsreader (variable, with italic)（OFL），字重 400/500/600。请自托管字体文件。
- **正文无衬线体：正文、副题后备字体、按钮、测验选项** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：眉题、图号、标注编号、实时读数、坐标轴标签** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。页面最大宽度 1200px，两侧留白 32px（720px 以下为 20px）。12 列网格，列间距 24px。阅读栏最大宽度 640px（约 66ch）。桌面端区块上下内边距 160px，移动端 96px。每个滚动步骤最小高度 80vh。字号层级：H1 为 clamp(3rem, 6.5vw, 6rem)、行高 0.98、字距 -0.02em、Newsreader 500；H2 为 clamp(2.25rem, 4vw, 3.5rem)、行高 1.05、Newsreader 500；步骤标题 1.5rem、Newsreader 600；正文 18px、行高 1.65、IBM Plex Sans 400；副题 1.5rem、Newsreader 400 斜体；图注 15px、Newsreader 400 斜体、淡墨灰；眉题 12px、IBM Plex Mono 500、大写、字距 0.12em、青绿；读数 28px、IBM Plex Mono 500 并启用 tabular-nums。
- 圆角：近乎直角风格：图表面板、卡片与按钮为 2px；仅滑块圆钮、标注编号圆点与「已抵消」徽章使用 999px。

## 动效语言
- 画布波形以 requestAnimationFrame 平缓播放：基波每 2.4s 完成一个完整周期，离开视口时暂停。
- 滚动步骤切换时，图表状态通过 easeInOutCubic 在 600ms 内插值过渡波形参数（振幅、频率、叠加层）。
- 文字步骤：非激活步骤透明度 0.35，激活步骤透明度 1，过渡 400ms ease。
- 段落与标题首次进入视口时显现：透明度 0→1 且 translateY 12px→0，600ms cubic-bezier(0.2,0.7,0.2,1)，错开 80ms，仅触发一次。
- 耳罩部件以 stroke-dashoffset（700ms）描边绘制并配合 fill-opacity 0→1（400ms，延迟 300ms）；标注圆点 200ms ease-out 从 0.6 缩放至 1；最后一步信号路径虚线沿外置麦克风至耳道流动（stroke-dashoffset 循环，1.6s linear infinite）。
- 相位实验室读数在 150ms 内平滑过渡数值；当 |phase−180| ≤ 4 时，「已抵消」徽章在 200ms 内淡入并由 0.9 缩放至 1。
- 图 4 进入视口时，频段柱条从高度 0 向上生长：800ms easeOutCubic，每频段错开 60ms。
- 刊头下方的阅读进度细线随滚动位置实时填充（transform: scaleX，无过渡）。
- prefers-reduced-motion: reduce 模式下：波形渲染为单帧静态画面（t=0）且仅在输入变更时重绘；步骤与状态切换瞬时完成；无显现位移（仅透明度，0ms）；耳罩信号路径为静态虚线；柱状图直接满高显示；滑块、拖拽与测验保持完整可用。

## 视觉与图像风格
不使用照片与位图。所有视觉图形均由代码绘制：Canvas 2D 线框波形（2px 描边、圆角线帽）置于淡细线灰网格之上，内联 SVG 图解采用 1.5px 墨黑轮廓。剖切面在深纸白底上采用 45° 斜线阴影（墨黑 25% 透明度，间距 6px），海绵垫采用点阵图案。青绿色始终代表噪声，珊瑚红始终代表反相声波，墨黑色代表合成结果。图表在细线下方配等宽图号（如「FIG. 2」）与斜体图注。

## 品牌语气
冷静、精准、温润，如同一篇上乘的科学杂志特稿。使用简短的陈述句，不用感叹号，不夸大渲染，不留未加解释的专业术语。配有图号、图注与克制的笃定感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-science-explainer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
