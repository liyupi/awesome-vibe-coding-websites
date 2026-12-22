> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 室内设计工作室网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值；其余所有内容保持不变。

## 简介
为位于 [CITY] 的室内设计工作室 [STUDIO] 构建单页网站——专注于营造 [STYLE_WORDS] 的空间，承接 [SCOPES]。整站以改造对比为核心说服力：包含两组支持拖拽与键盘操控的改造前后对比滑块、明确交付物的服务清单、五步设计流程、六组作品画廊、材质色样条，以及在客户端即时确认的咨询预约表单。单页结构为 index.html，包含区块锚点（#transformations、#services、#process、#work、#consult）。全部功能在浏览器端运行，不向任何服务器提交数据。

- 目标受众：35–60 岁计划翻新或重新安家的屋主，以及小型精品酒店/民宿主理人。他们常在夜晚小酌时浏览设计网站，喜欢拖拽看到的每一个前后对比滑块，并把邮件发给那些改造案例和流程看起来从容有序的工作室。
- 核心目标：促成设计咨询预约。访客在十秒内即可看到完工空间与令人跃跃欲试的对比滑块；两分钟内浏览完改造对比、设计流程与预约表单。
- 语气风格：温暖而精准，如同工作室自己的设计任务书：写明具体材质与房间名称，杜绝「策展级奢华静谧秘境」式空话，并对「主题背景墙」开一句不动声色的冷玩笑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 'motion/react' 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/fraunces (OFL-1.1)、@fontsource-variable/albert-sans (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。项目根目录放置单个 HTML 页面：index.html（入口 src/main.tsx）。
  - vite.config.ts：base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。不得将 src/ 复制进 dist/。
  - 通过 PostCSS 集成 Tailwind 3.4，content 为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的全部颜色以短横线命名键加入 theme.extend.colors（bone、greige、card、espresso、umber、bronze、bronze-deep、sage-gray、rule、night），设置 fontFamily display ['Fraunces Variable', 'Georgia', 'serif']、sans ['Albert Sans Variable', 'system-ui', 'sans-serif']；将 borderRadius DEFAULT 设为 6px，并添加 maxWidth { container: '1200px' }。
  - 在 src/fonts.ts 中导入 '@fontsource-variable/fraunces'（含斜体轴）与 '@fontsource-variable/albert-sans'；从入口文件导入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（存放带类型的全部文案、服务、步骤、项目、材质色样、表单标签与图片路径）；src/lib/brand.ts（studioSlug 为 [STUDIO] 转小写并将连续非字母数字字符替换为 '-'，emailDomain 为去除连字符的 studioSlug + '.com'）；src/lib/storage.ts（带 try/catch 保护的 localStorage 读写，键名以 studioSlug + ':' 为前缀）。
  - BeforeAfter 组件完全手写实现：采用相对定位画框，底图铺满「改造后」照片，上层「改造前」照片通过 clip-path inset(0 X% 0 0) 裁切，反向映射使向右拖拽时显露更多「改造后」画面；居中分割线配圆形手柄（ChevronsLeftRight 图标）；使用 pointerdown+move 实现带 4px 阈值的拖拽，方向键 ArrowLeft/Right 每次步进 5%，Home/End 直接贴边；设置 role='slider'、aria-valuenow/min/max 与清晰文本标签（如「显示改造前：40%」）。不引入第三方滑块库。
  - 状态管理：src/store/consult.ts 为轻量外部存储（useSyncExternalStore），保存 { room, budget, timeline, name, email, note, sent } 并持久化至 localStorage 键 studioSlug + ':consult'。
  - src/components/ 下的组件：Header.tsx、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx；Hero.tsx、BeforeAfter.tsx、Transformations.tsx、Services.tsx（ServiceCard.tsx）、Process.tsx（StepRow.tsx）、Gallery.tsx（ProjectCard.tsx、Lightbox.tsx）、MaterialsStrip.tsx、ConsultForm.tsx（BudgetPills.tsx、SentCard.tsx）。src/pages/Home.tsx 组合上述组件。
  - 首次构建前，使用 curl -L -o 按「素材」中列出的精确文件名将全部图片下载至 public/images/。构建过程本身不发起任何网络请求。
  - 按「素材」说明创建 public/favicon.svg。index.html 设置 lang en、<meta name='theme-color' content='#F4F0E8'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>、<title>[STUDIO] — [CITY] 室内设计工作室</title>。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 与六张图片，总体积控制在 10 MB 以内。

## 变量
- [STUDIO] — 工作室名称（默认：「原野与谷地设计」）。虚构的工作室名称，用于字标、标题、页脚、邮箱（hello@ + 去除连字符的 studioSlug + .com）与 localStorage 键名。严禁使用真实工作室名。
- [CITY] — 所在城市（默认：「俄勒冈州波特兰」）。工作室服务城市，用于标题、首屏文案、项目街区与页脚。可使用真实城市，街道必须虚构。
- [STYLE_WORDS] — 风格关键词（默认：「温暖、沉静而有沉淀感」）。描述工作室美学气质的三个形容词，驱动首屏导语、材质色样说明与流程语气。
- [SCOPES] — 业务范围（默认：「整屋改造与单间翻新」）。工作室承接的项目范围（如「整屋改造与单间翻新」「精品旅宿、餐厅与海滨宅邸」），驱动服务导语、作品集项目类型与咨询表单的房间选项。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」署名链接，指向 https://vibefather.ai/t/interior-design-studio-website（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图片说明。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后直接替换内容而无需修改组件。

## 设计规范
### 色彩
- 骨瓷米 `#F4F0E8` — 全站主页面背景。
- 暖灰米 `#EAE4D9` — 交替区块背景（服务、作品画廊）与悬停填充。
- 卡片白 `#FCFAF6` — 服务卡片、咨询面板与提交确认卡。
- 意式浓咖 `#2E2721` — 标题、正文与图标主色。
- 棕褐 `#655A4E` — 次要文字、图注、眉标与步骤序号。
- 古铜金 `#A87C4F` — 唯一主强调色：滑块手柄与分割线、主按钮、选中胶囊、焦点环与色样边框。
- 深古铜 `#8C663F` — 悬停与按下状态，以及时间线已填充线段。
- 鼠尾草灰 `#8B9084` — 沉静的辅助色：「改造前」标签、收起状态与照片图注。
- 细线米 `#DDD5C7` — 1px 分割线、卡片边框、输入框边框与画廊隔线。
- 深夜褐 `#221D18` — 页脚底色与照片叠层（以 rgba(34,29,24,x) 形式使用）。

### 字体排印
- 展示字体：H1、H2、H3、项目名、步骤标题与字标：Fraunces (OFL)，字重 500/600
- 正文与界面字体：正文、眉标、按钮、表单字段与图注；凡出现数字处使用等宽数字：Albert Sans (OFL)，字重 400/600/700

### 布局与动效
- 间距：采用 8px 基础单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字号阶梯：H1 clamp(44px, 6.6vw, 88px) Fraunces 500、行高 1.02；H2 clamp(30px, 4vw, 52px) Fraunces 500；H3 22px Fraunces 600；标题中的斜体短语采用 Fraunces 斜体（以 *星号* 标出，渲染为 <em>）；导语 Albert Sans 400 18px / 1.7 意式浓咖 90%；正文 16px / 1.75（最大行宽 64ch）；眉标 Albert Sans 700 12px 大写 letter-spacing 0.18em 棕褐，配 24px × 1px 古铜金横线；图注 13px 棕褐。按钮：高 52px，Albert Sans 700 14px。主按钮：古铜金填充、卡片白文字。次按钮：1px 意式浓咖/40% 边框、意式浓咖文字。输入框：高 50px，1px 细线米边框，卡片白填充，聚焦时切换为古铜金边框。全站焦点环统一为 2px 古铜金外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片统一 6px——克制的建筑感。仅胶囊选项与滑块手柄使用 999px。
- 动效：缓动曲线：入场使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；滑块步进与表单切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。不疾不徐——好空间值得耐心品味。
- 动效：入场显现：包裹在 <Reveal> 中的模块从 opacity 0、translateY(16px) 起步，当 15% 进入视口时以 800ms --ease-out 落定（Motion whileInView，viewport once）；同级元素交错延迟 90ms。
- 动效：首屏：空间照片在 2600ms 内由 1.04 缩放至 1.0；主标题上移 20px 并交错 140ms；眉标下方一条古铜金细线向外展开。
- 动效：前后对比滑块：手柄 1:1 实时跟随指针拖拽（拖拽中不加缓动，忠实跟手）；松手即稳停于当前位置；键盘步进以 120ms --ease-io 平滑移动；手柄旁的小型「拖动」提示标签在首次交互后淡出。分割线附带柔和的深夜褐/20% 阴影。
- 动效：流程时间线：以 1px 细线米为底轨，古铜金填充线随区块滚动向下生长（对列表使用 useScroll 驱动 scaleY）；每个步骤序号在进入视口 60% 时转为古铜金填充；各行采用标准入场显现。
- 动效：作品画廊：悬停时照片微放大至 1.02，同时底边升起图注条；点击打开 Lightbox 灯箱（深夜褐 85% 遮罩、图片最大 84vh、骨瓷米图注、方向键与 Escape 导航关闭，关闭后焦点回到触发卡片），过渡淡入 260ms。
- 动效：材质色样条：色样块以 60ms 逐个交错显现，使用 CSS 色块配古铜金细线框；悬停时色样上浮 3px 并显现材质标签。
- 动效：咨询表单：预算胶囊选中时在 150ms 内由暖灰米填充为古铜金；校验未通过时轻晃 4px 一次并给出行内提示；提交后表单面板以 300ms --ease-io 切换至 SentCard，同时代码绘制的古铜金信封盖合上一次。
- 动效：链接：.link-draw 在悬停与 focus-visible 时于 300ms 内绘出 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce —— 关闭首屏缩放、交错显现（直接显现）、步进缓动（按键即时跳转）与信封盖动画；保留颜色与边框悬停效果。在 index.css 中使用 CSS @media，并在组件内配合 Motion 的 useReducedMotion。
- 图像与视觉：六张风格统一的温暖实景摄影，专为本模板制作：柔和自然光、暖灰米与骨瓷米主调搭配古铜点缀与一盆鼠尾草绿植，画面中无人物（无正脸、无人手）。两组前后对比照严格共享完全一致的机位：「改造前」房间陈旧空荡（旧壁纸、裸灯泡、磨损地毯），「改造后」空间布置妥帖温暖——精确对齐的构图让滑动对比真实可信。画廊照片为不同角度的完工房间。画面无任何可读文字或商标。每张照片按「素材」指定的 object-position 使用 object-fit cover，6px 圆角、无阴影；位于骨瓷米背景上的照片加 1px 细线米边框。图注采用 Albert Sans 13px 棕褐。代码绘制元素包括：滑块手柄与分割线、材质色样块、步骤序号、信封印章与 favicon。图标仅使用 lucide-react，描边宽度 1.5。

## 页面与区块
### 工作室主页（`index.html`）
1. **内容文件与文案规范** — 以下全部文案按默认值编写（[STUDIO] = 原野与谷地设计，[CITY] = 俄勒冈州波特兰，[STYLE_WORDS] = 温暖、沉静而有沉淀感，[SCOPES] = 整屋改造与单间翻新）。将所有文案与数字集中存入 src/content.ts 并从中渲染。若任意变量变化，请同步改写首屏、服务、流程、项目、材质色样与表单文案，使之契合新工作室且真实可信，同时保持相同结构与数量（2 组前后对比、3 项服务、5 个步骤、4 组项目、6 块色样）。所有项目、客户与预算均为虚构。基础信息：两位主理人（伊内丝·韦尔与玛戈·菲尔德豪斯——至于工作室名字谁排前面，她们至今还在争论）；地址「[CITY] 桤木院 12 号」；免费初次咨询 45 分钟；表单预算区间：1 万美元以下、1–3.5 万美元、3.5–7.5 万美元、7.5 万美元以上；时间计划：「越快越好」、「本季度内」、「先了解一下」。
   布局：n/a
   动效：n/a
2. **页眉** — 左侧为字标「[STUDIO]」（Fraunces 600 20px，letter-spacing 0.02em），链接至 ./index.html。右侧导航（Albert Sans 600 14px）：「改造对比」→ #transformations、「服务项目」→ #services、「设计流程」→ #process、「作品集」→ #work，以及小巧的古铜金按钮「预约咨询」→ #consult。820px 以下隐藏导航，仅保留字标与预约按钮。
   布局：顶部吸顶，高度 72px，首屏之上透明，滚离首屏后切换为骨瓷米/94% 毛玻璃底配细线米边框。
3. **首屏** — 全幅铺满 hero-living.webp（92svh，最小 640px）。眉标（骨瓷米）：「室内设计 · [CITY]」。双行 H1：「让房间住起来」/「*宛如生来就属于你。*」。导语（骨瓷米 88%，最大宽 540px）：「[STUDIO] 为 [SCOPES] 打造 [STYLE_WORDS] 的室内空间——从一间棘手的角落到整套平面布局，每一步流程清晰可循。」单枚主按钮「从一次咨询开始」→ #consult。左下角附带小巧的代码绘制滑块小图标与提示：「向下滚动——下方改造对比均可直接拖动。」
   布局：照片 object-position 50% 60%；叠加深夜褐 0.35→0.05→0.75 渐变遮罩；文案锚定于左下距底 120px 处。
4. **改造对比** — 区块 id='transformations'。眉标「改造前后」，H2「拉动这条线，就是最好的提案。」两组 BeforeAfter 画框上下排布，间距 48px：1）「拉德区客厅」— before-living.webp / hero-living.webp（同机位）：改造前为过时壁纸、裸露灯泡与满铺米色旧地毯；改造后为温暖灰米墙面、橡木地板、亚麻沙发与一盆鼠尾草绿植。图注行：「范围：全屋客厅 · 5 周」与附语「只留下了老暖气片；其余物件各归更好去处。」2）「阿尔伯塔厨房餐角」— before-kitchen.webp / after-kitchen.webp：改造前为奶油色防火板台面与厚重窗帘；改造后为橡木台面、开放层架与黄铜壁灯。图注：「范围：饰面与灯光 · 3 周」与「格局分毫不改，气质焕然一新。」
   布局：骨瓷米背景。画框 16:9，容器通栏宽，6px 圆角，1px 细线米边框；左上/右上角钉住「改造前」/「改造后」标签（Albert Sans 700 11px 置于深夜褐/60% 筹码上）。画框下方为左右两段式图注行。
5. **服务项目** — 区块 id='services'。眉标「服务内容」，H2「三种合作方式。」三张卡片：1）「全案室内设计」—「从平面规划到最后一只靠垫：概念方案、施工图纸、软装采买、施工统筹、落地安装与陈设摆场。」—「单间或整屋 · 通常 8–14 周」—「$180/小时 或固定总价」。2）「单间焕新计划」—「一个房间、三周时间：梳理保留旧物、重新采购关键家具、把你早就放弃整理的层架重新搭出秩序。」—「适合客厅、卧室与玄关」—「$2,400 起」。3）「色彩与材质咨询」—「两小时上门勘察，给出一套真正买得到的配色与材质清单：墙漆、地板、台面、五金，并留下实体样板。」—「适合动工前的关键决策」—「一口价 $340」。网格下方一行安静附注：「凡有设计师渠道折扣的家具，优惠全额归你，不留给我们。」
   布局：暖灰米背景。三栏 24px 间距；卡片为卡片白底、1px 细线米边框、28px 内边距；标题 Fraunces 600 22px，交付内容 Albert Sans 15px / 1.7，规格行棕褐 13px，价格采用古铜金 600。
6. **设计流程** — 区块 id='work'。眉标「精选作品」，H2「四个房间，四户人家。」ProjectCard（照片、名称、范围一行）：1）gallery-dining.webp「欧文顿餐厅」—「传家老餐桌留用，其余焕然一新 · 单间焕新」；2）gallery-bedroom.webp「林雀主卧套房」—「献给浅眠者的安静卧房 · 全案设计」；3）hero-living.webp（复用）「拉德区客厅」—「详见上方对比滑块 · 全案设计」；4）after-kitchen.webp（复用）「阿尔伯塔厨房餐角」—「详见上方对比滑块 · 单间焕新」。点击开启 Lightbox 灯箱。
   布局：暖灰米背景。2×2 网格 20px 间距；卡片配 16:12 照片与悬停升起的图注条；700px 以下转为单栏。
7. **作品画廊** — 区块 id='work'。眉标「精选作品」，H2「六个房间，六户人家。」ProjectCard（照片、名称、范围一行）：1）gallery-dining.webp「欧文顿餐厅」—「传家老餐桌留用，其余焕然一新 · 单间焕新」；2）gallery-bedroom.webp「林雀主卧套房」—「献给浅眠者的安静卧房 · 全案设计」；3）gallery-bath.webp「蒂贝茨卫浴间」—「纠结已久的瓷砖方案终于落定 · 材质咨询」；4）hero-living.webp（复用）「拉德区客厅」—「详见上方对比滑块 · 全案设计」；5）gallery-office.webp「由客卧改成的书房」—「居家办公，告别委屈的小书桌 · 单间焕新」；6）gallery-entry.webp「坦然做脏活的入户泥室」—「让每件沾雨物件都有去处 · 单间焕新」。点击开启 Lightbox 灯箱。
   布局：暖灰米背景。3×2 网格 20px 间距；卡片配 16:12 照片与悬停升起的图注条；900px 以下 2 栏，640px 以下单栏。
8. **材质色样条** — 骨瓷米区块：眉标「本季常用色板」，以及六块带标签的 CSS 材质色样：「哑光白橡木」（#C9A97F）、「蛋壳光暖灰米墙漆」（#D9D2C5）、「本色原胚亚麻」（#E8E2D6）、「未封釉古铜五金」（#A87C4F）、「盆栽鼠尾草绿」（#8B9084）、「随处可见的意式浓咖」（#2E2721）。附注：「[STYLE_WORDS]——初次咨询时，这些实样可以带回家慢慢比对。」
   布局：通栏区块，内边距 96px；色样为 120×84 区块配 1px 古铜金细框，下方 12.5px 棕褐标签，滚入视口时交错显现。
9. **咨询预约表单** — 区块 id='consult'。眉标「从这里开始」，H2「初次咨询免费，时长四十五分钟。」卡片白面板包含：空间下拉选择（客厅 / 厨房 / 主卧套房 / 卫浴 / 整屋 / 其他空间）、BudgetPills（1 万以下 / 1–3.5 万 / 3.5–7.5 万 / 7.5 万+）、时间胶囊（「越快越好」/「本季度内」/「先了解一下」）、姓名与邮箱输入框、备注文本框（占位符「打算改哪间房、最困扰你的问题、期望完工时间——写下任意一项都很有帮助。」）；主按钮「提交咨询预约」，附注「仅保存于当前浏览器——真实站点将发送至工作室邮箱，此处不会扣费也不会对外发送。」SentCard 确认卡：代码绘制的信封盖缓缓合上，标题「预约已发送」（Fraunces 26px），正文「谢谢你，[NAME]——我们会在两天内回复可选时间。」，回显摘要（空间 · 预算 · 时间），以及预填返回的「修改预约信息」。持久化至 localStorage。
   布局：骨瓷米背景；面板最大宽 620px、内边距 32px、1px 细线米边框、6px 圆角；选项胶囊 999px 圆角、暖灰米底，选中时填充古铜金。
10. **页脚** — 深夜褐背景配骨瓷米色调文字。三栏排布：1）字标 +「[STUDIO]」位于「[STYLE_WORDS] 的室内空间 · [CITY]」之上；2）「工作室」：「[CITY] 桤木院 12 号」、hello@ + emailDomain、「周二至周六预约制接待」；3）「站内导览」：改造对比、服务项目、设计流程、作品集、预约咨询锚点。底部行：「© [STUDIO]。摄影素材专为本模板制作；空间故事倾心虚构。」
   布局：上下内边距 72px，三栏布局，底部行位于骨瓷米/15% 分割线下方 40px。768px 以下垂直堆叠。

## 素材
- 图像：专为本设计制作的模板摄影图（可随模板免费再分发）。请用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/d660de51-1b1d-4106-89c3-674c16d9c7be/hero-living.webp → public/images/hero-living.webp（站点首屏、滑块 1「改造后」图层及作品卡 3；object-position 50% 60%；alt「暖灰米墙面、橡木地板与亚麻沙发的温暖完工客厅」）；https://media.vibefather.ai/assets/d660de51-1b1d-4106-89c3-674c16d9c7be/before-living.webp → public/images/before-living.webp（滑块 1「改造前」，同机位；alt「改造前的同一间客厅：陈旧壁纸、裸灯泡与米色旧地毯」）；https://media.vibefather.ai/assets/d660de51-1b1d-4106-89c3-674c16d9c7be/before-kitchen.webp → public/images/before-kitchen.webp（滑块 2「改造前」；alt「奶油色防火板台面与厚重窗帘的陈旧厨房餐角」）；https://media.vibefather.ai/assets/d660de51-1b1d-4106-89c3-674c16d9c7be/after-kitchen.webp → public/images/after-kitchen.webp（滑块 2「改造后」及作品卡 4，同机位；alt「改造后的同一餐角：橡木台面、开放层架与黄铜壁灯」）；https://media.vibefather.ai/assets/d660de51-1b1d-4106-89c3-674c16d9c7be/gallery-dining.webp → public/images/gallery-dining.webp（作品卡 1；alt「现代吊灯下摆放着传家实木长桌的餐厅」）；https://media.vibefather.ai/assets/d660de51-1b1d-4106-89c3-674c16d9c7be/gallery-bedroom.webp → public/images/gallery-bedroom.webp（作品卡 2；alt「以亚麻织物与橡木打造的宁静主卧」）。共计六张图片。
- 图像：在项目根目录编写 ASSETS.md 表格，列明 path、source URL、author、license——每张照片占一行（source 为 'media.vibefather.ai, made for this template'，author 为 'VibeFather'，license 为 'Distributed with the template'），并补充 @fontsource-variable/fraunces 与 @fontsource-variable/albert-sans (OFL-1.1) 以及 lucide-react (ISC)。严禁替换为图库照片或含人物、正脸、人手及可读品牌字样的图片。
- 图标：仅使用 lucide-react：ChevronsLeftRight、ArrowLeft、ArrowRight、X、Check、ArrowUpRight、Ruler、Lamp、Sofa、MapPin、Mail、Clock。描边宽度 1.5，尺寸 16–24px，继承文字颜色。滑块手柄使用 ChevronsLeftRight；信封盖、色样框与 favicon 均为代码绘制 SVG。public/favicon.svg：viewBox 0 0 32 32，32×32 rx 5 矩形填充 #2E2721，中央为骨瓷米（#F4F0E8）拱形门洞图形配古铜金（#A87C4F）门框线条。不使用其他 Logo：工作室名始终以字体排印呈现。
- 字体：按配置说明安装 @fontsource-variable/fraunces 与 @fontsource-variable/albert-sans，并在 src/fonts.ts 中导入。Vite 会自动将 woff2 文件打包进 dist/。
- 图像：代码绘制内容包括滑块手柄、分割线与角标、色样块、步骤序号、信封盖与 favicon。不引入其他位图、插画或地图瓦片。

## 禁忌事项
- 严禁搭建后端、提交表单或请求任何 API：咨询预约仅保存在浏览器本地（localStorage）并如实告知；对比滑块为纯客户端状态。
- 本单页内全部链接均为锚点（./index.html#transformations、#services、#process、#work、#consult）。
- 全部资源自托管：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，图片下载至 public/images/。不使用任何 CDN <script> 或 <link> 标签、Google Fonts 或第三方分析统计。
- 生产构建需经压缩、不生成 source maps、不将 src/ 复制进 dist/，仅需单条命令 npm run build，且 dist/ 体积控制在 12 MB 以下。
- 严禁出现真实设计工作室、真实项目、客户或品牌家具名；照片中绝不出现人物、正脸或人手；任意画面不得包含可读文字或商标。
- 全站不出现任何具体日期或年份；站点绝不显示今日公历日期。
- 除可选的页脚署名链接外，站内任何位置不得提及 VibeFather 或其他真实品牌；全部文案均为原创自然表达。
- 严格尊重 prefers-reduced-motion：关闭首屏缩放、交错显现、步进缓动与信封盖动画；滑块仍须保持完整可拖拽与键盘可操控；保留颜色与边框悬停效果。
- 站点须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；滑块、胶囊与表单均须支持纯键盘操作（方向键步进滑块、Home/End 贴边），且每个交互元素均具清晰焦点环。
- 文案保持具象克制：杜绝 lorem 占位文，杜绝「策展级秘境」式空话；每项范围、价格与工期周数均集中维护于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/interior-design-studio-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
