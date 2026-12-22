---
name: "编辑风格律师事务所网站"
name_en: "Editorial Law Firm Website"
colors:
  paper: "#F3EFE7"
  paper_deep: "#E8E2D6"
  ink: "#17150F"
  night: "#1E1C18"
  graphite: "#4A463E"
  muted: "#857E71"
  rule: "#D3CBBC"
  oxblood: "#7A1E1E"
  oxblood_deep: "#5C1515"
  ivory: "#EEE8DC"
typography:
  display_h1_h2_wordmark_practice_names_result_figures_article_titles_monogram_initials_family_bodoni_moda_variable_optical_size_axis_auto_italic_400_for_the_highlighted_phrase_in_each_heading: { family: "Bodoni Moda", weights: [400, 500, 600] }
  text_body_nav_buttons_form_fields_faq_answers_captions_longer_than_one_line_family_public_sans_variable: { family: "Public Sans", weights: [400, 500, 600] }
  mono_eyebrows_section_numbers_01_figure_captions_fig_1_step_labels_read_times_reference_numbers_office_hours_table_family_ibm_plex_mono: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "8px 基准网格。容器最大宽度 1360px 居中，左右内边距桌面端 40px、平板端 24px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 128px、768px 以下 88px。首页每节均以 SectionHead 开篇：通栏 1px 细线米灰分隔线，下方 20px 放置等宽编号（§ 01，IBM Plex Mono 500 12px 暗红）、等宽标签（12px 大写，字距 0.14em 柔灰）与右侧等宽计数（06 项领域）。字号阶梯：H1 clamp(56px, 8.6vw, 136px) Bodoni 500 行高 0.94 字距 -0.025em；H2 clamp(40px, 5.2vw, 84px) Bodoni 500 行高 0.98 字距 -0.02em；H3 32px Bodoni 500 行高 1.1；正文 Public Sans 400 17px / 1.65（768px 以下 16px），长文最大宽度 64ch；导语 21px / 1.5 石墨灰；眉标 IBM Plex Mono 400 12px 大写字距 0.14em 柔灰。按钮高 52px，左右内边距 28px，Public Sans 500 15px 字距 0.01em。"
radius: "全站一律直角（0）——包括卡片、照片、按钮、输入框、单选卡片与手风琴行。仅有的圆角元素是 8px 的「正在办公」状态圆点、联系区块中的 999px 状态胶囊以及提交成功的圆形对勾徽标。"
---

# 编辑风格律师事务所网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸面米白** `#F3EFE7` — 两个页面的主背景色。
- **深纸面** `#E8E2D6` — 交替区块背景（执业准则、咨询预约、业务领域页刊头）、列表行悬停态、首字母纹章方块、输入框聚焦填充色。
- **墨黑** `#17150F` — 标题、纸面正文、顶部信息栏、页脚背景与主描边按钮。
- **深夜灰黑** `#1E1C18` — 「案例战绩」区块背景色。
- **石墨灰** `#4A463E` — 次要正文与长文区块的段落文字。
- **柔灰** `#857E71` — 眉标、图注、区块编号、输入框占位符与阅读时长。
- **细线米灰** `#D3CBBC` — 纸面背景上的全部 1px 极细分隔线、卡片边框、输入框边框与表格线条。
- **暗红** `#7A1E1E` — 全站唯一强调色：主按钮、当前激活索引项、标题斜体强调词、案例数字上方小横条、进度条、错误文字与焦点环。
- **深暗红** `#5C1515` — 暗红按钮的悬停与按压状态。
- **象牙白** `#EEE8DC` — 深夜灰黑与墨黑背景上的文字颜色；深色背景上的极细分隔线采用 14% 不透明度的象牙白。

## 字体排版
- **展示字体：H1、H2、文字标识、业务领域名称、案例战绩数字、文章标题、首字母纹章缩写（字体族 'Bodoni Moda Variable'，光学字号轴 auto）。每条标题中的强调短语使用 Italic 400。** — Bodoni Moda（OFL），字重 400/500/600。请自托管字体文件。
- **正文字体：正文、导航、按钮、表单字段、FAQ 回答、超过一行的图注（字体族 'Public Sans Variable'）。** — Public Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：眉标、区块编号（§ 01）、图注前缀（图 1 —）、步骤标签、阅读时长、预约编号与办公时间表（字体族 'IBM Plex Mono'）。** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准网格。容器最大宽度 1360px 居中，左右内边距桌面端 40px、平板端 24px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 128px、768px 以下 88px。首页每节均以 SectionHead 开篇：通栏 1px 细线米灰分隔线，下方 20px 放置等宽编号（§ 01，IBM Plex Mono 500 12px 暗红）、等宽标签（12px 大写，字距 0.14em 柔灰）与右侧等宽计数（06 项领域）。字号阶梯：H1 clamp(56px, 8.6vw, 136px) Bodoni 500 行高 0.94 字距 -0.025em；H2 clamp(40px, 5.2vw, 84px) Bodoni 500 行高 0.98 字距 -0.02em；H3 32px Bodoni 500 行高 1.1；正文 Public Sans 400 17px / 1.65（768px 以下 16px），长文最大宽度 64ch；导语 21px / 1.5 石墨灰；眉标 IBM Plex Mono 400 12px 大写字距 0.14em 柔灰。按钮高 52px，左右内边距 28px，Public Sans 500 15px 字距 0.01em。
- 圆角：全站一律直角（0）——包括卡片、照片、按钮、输入框、单选卡片与手风琴行。仅有的圆角元素是 8px 的「正在办公」状态圆点、联系区块中的 999px 状态胶囊以及提交成功的圆形对勾徽标。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.2, 0.7, 0.2, 1) 用于显影动画；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于手风琴展开与表单步骤切换。
- 显影（Reveal）：被 <Reveal> 包裹的区块从 opacity 0、translateY(16px) 开始，在 15% 进入视口时以 700ms --ease-out 过渡至静止状态（Motion whileInView，viewport once）。同列表兄弟项按 70ms 交错延迟（传入 index 属性）。
- 标题遮罩揭示：H1 与每个 H2 在 content.ts 中拆分为逐行字符串数组（斜体短语以 *星号* 标记）。每行置于 overflow-hidden 块内；进入视口时（H1 加载 120ms 后）内部 span 在 900ms --ease-out 内从 translateY(105%) 升至 0，逐行交错 90ms。
- 数字递增：案例战绩数字与首屏核心数据栏的数字部分在 40% 进入视口时触发一次从 0 至目标值的 1400ms easeOutCubic 递增动画（useCountUp 配合 requestAnimationFrame）。前后缀（$、M、%、个月）保持静态，小数保留原精度（4.2、48.6）。非数字结果（已驳回）仅做淡入。
- 首屏照片：加载时在 1600ms --ease-out 内由 1.06 缩放至 1；滚动时图像在相框内部平移 0 至 -6% 高度（基于相框滚动进度的 Motion useScroll + useTransform）。相框本身不移动。
- 链接下划线：.link-draw 采用 background-image linear-gradient(currentColor, currentColor)、左下角 background-size 0% 1px、no-repeat；悬停或 focus-visible 时在 300ms --ease-out 内展开至 100% 1px。
- 列表行与卡片：业务领域行与实务笔记行悬停时背景 200ms 淡变为深纸面，箭头右移 6px，编号转为暗红。律师首字母纹章方块在 300ms 内切换为墨黑底色配象牙白字母。
- 手风琴（FAQ、实务笔记）：使用 Motion（AnimatePresence，height 0 → auto，opacity 0 → 1）以 320ms --ease-io 展开收起；Plus 图标旋转 45° 变为叉号。
- 咨询表单步骤：离场步骤左移 24px 淡出，入场步骤从右侧 24px 移入，时长 260ms --ease-io（AnimatePresence mode 'wait'）；点击返回时方向反转。进度条宽度 400ms 过渡。
- 页眉状态：位于页面顶部时透明无边框；滚动超过 24px 后以 200ms 过渡呈现 92% 不透明度纸面背景、backdrop-filter blur(8px) 与底部 1px 细线米灰边框。
- prefers-reduced-motion: reduce — 禁用标题遮罩、显影位移、视差、首屏缩放、数字递增（直接显示终值）、步骤滑动（0ms 切换）及平滑滚动；保留悬停变色效果。

## 视觉与图像风格
仅使用真实纪实摄影：律所自有会议室、接待区、咨询室、摆放案卷的办公桌、窗外街景与沿街入口（六张专为本模板制作的照片），外加四张公有领域 / CC0 照片（法院走廊、法律图书馆、法典书库与十九世纪手写契约）。全站绝不出现人物或面孔。每张照片均套用 .photo 样式（filter saturate(0.82) contrast(1.04) sepia(0.06)、object-fit cover、1px 细线米灰描边、无阴影、直角边角）并配 IBM Plex Mono 12px 柔灰图注（以「图 n —」按页序编号）。律师采用排版首字母纹章，不用照片。其余图形均以代码绘制：favicon、联系区块内联 SVG 街道地图、分隔线与成功对勾圆章。图标仅用 lucide-react，描边宽度 1.5。

## 品牌语气
沉稳、直白且笃定。采用简短陈述句与具体数字，所有法律术语均配以通俗解释，杜绝浮夸营销词与感叹号。整体口吻如同坐在会议桌对面、从容解释案情的资深合伙人。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-law-firm-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
