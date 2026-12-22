---
name: "室内设计工作室网站"
name_en: "Interior Design Studio Website"
colors:
  bone: "#F4F0E8"
  greige: "#EAE4D9"
  card: "#FCFAF6"
  espresso: "#2E2721"
  umber: "#655A4E"
  bronze: "#A87C4F"
  bronze_deep: "#8C663F"
  sage_gray: "#8B9084"
  rule: "#DDD5C7"
  night: "#221D18"
typography:
  display_h1_h2_h3_project_names_step_titles_the_wordmark: { family: "Fraunces", weights: [500, 600] }
  text_and_ui_body_eyebrows_buttons_form_fields_captions_tabular_numerals_where_numbers_appear: { family: "Albert Sans", weights: [400, 600, 700] }
spacing: "采用 8px 基础单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字号阶梯：H1 clamp(44px, 6.6vw, 88px) Fraunces 500、行高 1.02；H2 clamp(30px, 4vw, 52px) Fraunces 500；H3 22px Fraunces 600；标题中的斜体短语采用 Fraunces 斜体（以 *星号* 标出，渲染为 <em>）；导语 Albert Sans 400 18px / 1.7 意式浓咖 90%；正文 16px / 1.75（最大行宽 64ch）；眉标 Albert Sans 700 12px 大写 letter-spacing 0.18em 棕褐，配 24px × 1px 古铜金横线；图注 13px 棕褐。按钮：高 52px，Albert Sans 700 14px。主按钮：古铜金填充、卡片白文字。次按钮：1px 意式浓咖/40% 边框、意式浓咖文字。输入框：高 50px，1px 细线米边框，卡片白填充，聚焦时切换为古铜金边框。全站焦点环统一为 2px 古铜金外轮廓加 3px 偏移。"
radius: "卡片、按钮、输入框、标签与照片统一 6px——克制的建筑感。仅胶囊选项与滑块手柄使用 999px。"
---

# 室内设计工作室网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **骨瓷米** `#F4F0E8` — 全站主页面背景。
- **暖灰米** `#EAE4D9` — 交替区块背景（服务、作品画廊）与悬停填充。
- **卡片白** `#FCFAF6` — 服务卡片、咨询面板与提交确认卡。
- **意式浓咖** `#2E2721` — 标题、正文与图标主色。
- **棕褐** `#655A4E` — 次要文字、图注、眉标与步骤序号。
- **古铜金** `#A87C4F` — 唯一主强调色：滑块手柄与分割线、主按钮、选中胶囊、焦点环与色样边框。
- **深古铜** `#8C663F` — 悬停与按下状态，以及时间线已填充线段。
- **鼠尾草灰** `#8B9084` — 沉静的辅助色：「改造前」标签、收起状态与照片图注。
- **细线米** `#DDD5C7` — 1px 分割线、卡片边框、输入框边框与画廊隔线。
- **深夜褐** `#221D18` — 页脚底色与照片叠层（以 rgba(34,29,24,x) 形式使用）。

## 字体排版
- **展示字体：H1、H2、H3、项目名、步骤标题与字标** — Fraunces（OFL），字重 500/600。请自托管字体文件。
- **正文与界面字体：正文、眉标、按钮、表单字段与图注；凡出现数字处使用等宽数字** — Albert Sans（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基础单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字号阶梯：H1 clamp(44px, 6.6vw, 88px) Fraunces 500、行高 1.02；H2 clamp(30px, 4vw, 52px) Fraunces 500；H3 22px Fraunces 600；标题中的斜体短语采用 Fraunces 斜体（以 *星号* 标出，渲染为 <em>）；导语 Albert Sans 400 18px / 1.7 意式浓咖 90%；正文 16px / 1.75（最大行宽 64ch）；眉标 Albert Sans 700 12px 大写 letter-spacing 0.18em 棕褐，配 24px × 1px 古铜金横线；图注 13px 棕褐。按钮：高 52px，Albert Sans 700 14px。主按钮：古铜金填充、卡片白文字。次按钮：1px 意式浓咖/40% 边框、意式浓咖文字。输入框：高 50px，1px 细线米边框，卡片白填充，聚焦时切换为古铜金边框。全站焦点环统一为 2px 古铜金外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片统一 6px——克制的建筑感。仅胶囊选项与滑块手柄使用 999px。

## 动效语言
- 缓动曲线：入场使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；滑块步进与表单切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。不疾不徐——好空间值得耐心品味。
- 入场显现：包裹在 <Reveal> 中的模块从 opacity 0、translateY(16px) 起步，当 15% 进入视口时以 800ms --ease-out 落定（Motion whileInView，viewport once）；同级元素交错延迟 90ms。
- 首屏：空间照片在 2600ms 内由 1.04 缩放至 1.0；主标题上移 20px 并交错 140ms；眉标下方一条古铜金细线向外展开。
- 前后对比滑块：手柄 1:1 实时跟随指针拖拽（拖拽中不加缓动，忠实跟手）；松手即稳停于当前位置；键盘步进以 120ms --ease-io 平滑移动；手柄旁的小型「拖动」提示标签在首次交互后淡出。分割线附带柔和的深夜褐/20% 阴影。
- 流程时间线：以 1px 细线米为底轨，古铜金填充线随区块滚动向下生长（对列表使用 useScroll 驱动 scaleY）；每个步骤序号在进入视口 60% 时转为古铜金填充；各行采用标准入场显现。
- 作品画廊：悬停时照片微放大至 1.02，同时底边升起图注条；点击打开 Lightbox 灯箱（深夜褐 85% 遮罩、图片最大 84vh、骨瓷米图注、方向键与 Escape 导航关闭，关闭后焦点回到触发卡片），过渡淡入 260ms。
- 材质色样条：色样块以 60ms 逐个交错显现，使用 CSS 色块配古铜金细线框；悬停时色样上浮 3px 并显现材质标签。
- 咨询表单：预算胶囊选中时在 150ms 内由暖灰米填充为古铜金；校验未通过时轻晃 4px 一次并给出行内提示；提交后表单面板以 300ms --ease-io 切换至 SentCard，同时代码绘制的古铜金信封盖合上一次。
- 链接：.link-draw 在悬停与 focus-visible 时于 300ms 内绘出 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭首屏缩放、交错显现（直接显现）、步进缓动（按键即时跳转）与信封盖动画；保留颜色与边框悬停效果。在 index.css 中使用 CSS @media，并在组件内配合 Motion 的 useReducedMotion。

## 视觉与图像风格
六张风格统一的温暖实景摄影，专为本模板制作：柔和自然光、暖灰米与骨瓷米主调搭配古铜点缀与一盆鼠尾草绿植，画面中无人物（无正脸、无人手）。两组前后对比照严格共享完全一致的机位：「改造前」房间陈旧空荡（旧壁纸、裸灯泡、磨损地毯），「改造后」空间布置妥帖温暖——精确对齐的构图让滑动对比真实可信。画廊照片为不同角度的完工房间。画面无任何可读文字或商标。每张照片按「素材」指定的 object-position 使用 object-fit cover，6px 圆角、无阴影；位于骨瓷米背景上的照片加 1px 细线米边框。图注采用 Albert Sans 13px 棕褐。代码绘制元素包括：滑块手柄与分割线、材质色样块、步骤序号、信封印章与 favicon。图标仅使用 lucide-react，描边宽度 1.5。

## 品牌语气
温暖而精准，如同工作室自己的设计任务书：写明具体材质与房间名称，杜绝「策展级奢华静谧秘境」式空话，并对「主题背景墙」开一句不动声色的冷玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interior-design-studio-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
