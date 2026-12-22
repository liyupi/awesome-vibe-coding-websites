> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 无人机服务公司网站

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
为在 [SERVICE_REGION] 开展航拍与航测业务的无人机服务公司 [BRAND] 打造的单页清爽白底服务官网。首屏采用通栏正射航拍大图，叠加白色标题排版与等宽遥测数据标签，并随滚动产生细腻视差。随后依次为：三张带实景图与交付物标签的服务卡片（巡检、航测与成图、航拍与进度记录）；测绘前后对比滑块——同一场景配可拖拽分割线，处理后一侧由 Canvas 实时绘制（测绘网格、等高线、伪彩色调与橙色航点）；三步飞行作业流程条；附带四条量化实绩的行业应用区；带等宽图注的六图航拍画廊；以及纯前端询价表单。全站本地静态部署。

- 目标受众：需要可量化航测数据或航拍素材的 [AUDIENCE]，以及希望复用本模板打造自家作品集的无人机飞手、测绘机构与外业服务商。
- 核心目标：在一次连贯滚动中证明专业交付水准——首屏实景、交付物标签、交互式测绘对比滑块与项目画廊——并通过询价表单高效转化项目需求。
- 语气风格：直白务实、注重可量化表达。使用短句、测绘专业术语（GSD、正射影像、等高线）与具体的虚构数据；不讲极限冒险口号，不谈空域法规，不浮夸吹捧。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `motion/react` 引入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/archivo (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。单页入口 `index.html` 位于项目根目录，入口脚本为 `src/main.tsx`。`package.json` 脚本：`dev: 'vite'`、`build: 'tsc -b && vite build'`、`preview: 'vite preview'`。
  - `vite.config.ts`：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。图片存放于 `public/images/` 并统一以 `'./images/<file>'` 引用，确保在任意子路径下正常工作。将 `dist/` 体积控制在 6 MB 以内。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中扩展颜色（`cloud`、`skywash`、`mist`、`line`、`ink`、`slate`、`faint`、`sky`、`signal`、`signal-deep`、`signal-tint`）、字体 `display: ['Space Grotesk Variable', 'system-ui', 'sans-serif']`、`sans: ['Archivo Variable', 'system-ui', 'sans-serif']`、`mono: ['IBM Plex Mono', 'ui-monospace', 'monospace']`、`maxWidth: { container: '1200px' }`、`borderRadius: { card: '14px', chip: '6px', frame: '16px' }`。
  - `src/fonts.ts` 引入 `@fontsource-variable/space-grotesk`（500、600、700）、`@fontsource-variable/archivo`（400、500、600）与 `@fontsource/ibm-plex-mono`（`400.css`、`500.css`）；`src/main.tsx` 引入 `src/fonts.ts` 与 `src/index.css`。`index.css` 包含 Tailwind 指令、`body` 背景 `#FFFFFF` 与文字色 `#16242E`，以及在 `@media (prefers-reduced-motion: reduce)` 下将 CSS 动画与过渡缩短至 0.01ms。
  - 文件结构：`src/content.ts`（带类型定义的全部文案与数据）、`src/lib/brand.ts`（`brandSlug`、`emailDomain`、`companyName`、`address`）、`src/lib/mulberry32.ts`、`src/components/`（`Header.tsx`、`MobileMenu.tsx`、`Hero.tsx`、`Services.tsx`、`MapSlider.tsx`、`FlightDay.tsx`、`Industries.tsx`、`Gallery.tsx`、`QuoteForm.tsx`、`Footer.tsx`、`Button.tsx`、`Reveal.tsx`），由 `src/App.tsx` 按页面顺序组合。
  - `MapSlider.tsx` 自行绘制测绘处理侧：在原始影像上方叠加 `<canvas>` 图层，按「测绘对比滑块」区块的确定性算法（`mulberry32` 种子 `42`）实时渲染，并在窗口尺寸变化时重绘（防抖 150ms）。不引入任何图像处理库。
  - `Reveal.tsx` 使用 Motion 的 `whileInView` 包裹各区块执行上浮淡入（`opacity 0 -> 1`，`y 20 -> 0`，时长 0.6s，缓动 `[0.22, 1, 0.36, 1]`，`viewport` 设 `once` 且 `amount: 0.2`），在减弱动态效果下关闭动画。应用根部包裹 `<MotionConfig reducedMotion='user'>`。
  - `index.html`：设置 `<meta name='theme-color' content='#FFFFFF'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — 无人机巡检、航测成图与航拍</title>`。`public/favicon.svg` 为品牌徽标（深墨圆内含两枚白色向下折线箭头与一枚橙色航点圆点）。
  - 构建前先按「素材」区块中的 `curl` 指令将六张图片下载至 `public/images/`，并按要求在项目根目录编写 `ASSETS.md`。

## 变量
- [BRAND] — 品牌名称（默认值："鸥湾"）。虚构公司名称，站内自称为「[BRAND] 航测」。严禁使用真实无人机制造商、运营商或监管机构名称。
- [SERVICE_REGION] — 服务区域（默认值："长三角与东南沿海"）。机组执飞范围，用于首屏副标题、行业实绩与页脚；画廊中的项目地点也与之呼应。
- [AUDIENCE] — 客户群体（默认值："土木工程公司、测绘单位与影视摄制组"）。雇用本公司的复数客户群体描述，驱动首屏、行业实绩与询价表单文案。
- [DAY_RATE] — 起始日费（默认值："¥4,600"）。示例起始报价，在服务卡片与询价表单中以「每个飞行日 [DAY_RATE] 起」展示。虚构示例，可为任意带货币符号的金额。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/drone-services-company-website（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写所有标题、段落、标签与图示内容——保持相近的篇幅、语气与结构。布局、配色、排版与动效均保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块组织，以便日后在不修改组件代码的前提下替换内容。

## 设计规范
### 色彩
- 云白 cloud `#FFFFFF` — 界面主承载面：页眉、卡片、表单、页脚底色
- 晴空浅灰 skywash `#F2F6F9` — 交替区块浅色背景
- 雾蓝灰 mist `#E3ECF2` — 标签底色、内嵌面板、输入框填充
- 细线灰 line `#D3DEE6` — 1px 细线边框与分隔线
- 数据天蓝 sky `#2F6DA8` — 冷静数据蓝：白底链接、等高线着色基底与小型标记专用
- 深墨蓝 ink `#16242E` — 标题、滑块分割线、浅底主文字
- 石板灰蓝 slate `#4E6272` — 正文文案
- 淡岩灰 faint `#8AA0AF` — 图注、等宽标签、脚注
- 信号橙 signal `#F25C05` — 唯一强调色：行动按钮、滑块手柄、航点标记、激活态、实绩数字
- 深信号橙 signal-deep `#C94804` — 悬停与按下状态
- 柔橙浅底 signal-tint `#FDEADD` — 柔和橙色高亮、选中标签背景

### 排版
- 展示标题：H1 `clamp(40px, 5vw, 68px)` 行高 1.04 字距 -0.02em 字重 700；H2 `clamp(30px, 3.6vw, 46px)` 字重 700；卡片标题 22px 字重 600：Space Grotesk Variable (OFL)，字重 500/600/700
- 正文文本：正文 16px/1.6、副标题 17–18px、导航 14px、按钮 15px 字重 600：Archivo Variable (OFL)，字重 400/500/600
- 等宽字体：遥测标签、交付物标签、区块眉标（11–12px，字距 0.12em，大写）、画廊图注、表单标签：IBM Plex Mono (OFL)，字重 400/500

### 布局与动效
- 间距：8px 基准。容器最大宽度 1200px，左右内边距 24px（640px 以下为 20px）。区块上下内边距桌面端 104px，移动端 72px。区块头部下方留白 48px。卡片内边距 24px；测绘滑块画框在容器内通宽。
- 圆角：卡片与图卡 14px；标签 6px；输入框 8px；滑块画框 16px；主按钮与描边按钮为全胶囊圆角（999px）；画廊图砖 10px。
- 动效：首屏视差：在页面向下滚动前 120vh 过程中，背景航拍图向下平移自身高度的 0 -> 8%（`rAF` 驱动，仅操作 `transform`），遥测标签不透明度从 1 淡至 0.7；减弱动态效果下禁用。
- 动效：测绘对比滑块：支持指针或键盘拖动，位置限定在 0–100；当画框首次有 50% 进入视口且尚未被操作过时，执行一次 1.6s 提示扫动（50 -> 62 -> 40 -> 50）；减弱动态效果下禁用。
- 动效：滚动显现：上浮 20px、时长 0.6s、缓动 `[0.22, 1, 0.36, 1]`、仅触发一次，交错 0.06–0.1s。
- 动效：卡片悬停：图片在 400ms 内缩放 1 -> 1.04，卡片上浮 3px；画廊图注中的项目名称出现信号橙下划线。
- 动效：`prefers-reduced-motion`：禁用视差、提示扫动与缩放；区块直接原地显现；滑块依然可正常拖拽（属直接操控）。
- 图像与视觉：六张专为本模板生成的航拍图，呈现同一家机构作品集的统一质感：每张均为约 120 米高空垂直俯拍（正射 nadir 视角），晴朗上午自然光，投影锐利统一，冷静自然影调——涵盖河口滩涂、光伏阵列、条带农田、森林湖岸、梯级矿坑与小型码头。画面中无人物、无清晰车牌、无标牌或可读文字。白色界面叠加其上；滑块中的测绘叠加层完全由代码绘制，非修图合成。

## 页面与区块
### 首页 (`index.html`)
1. **内容文件与文案规范** — 本提示词中所有文案均按默认值撰写（`[BRAND]` = 鸥湾，`[SERVICE_REGION]` = 长三角与东南沿海，`[AUDIENCE]` = 土木工程公司、测绘单位与影视摄制组，`[DAY_RATE]` = ¥4,600）。请将所有字符串、数值、服务条目、标签、行业实绩、画廊图注、表单标签与页脚链接统一存入 `src/content.ts` 并由此渲染，组件中不硬编码文案。若变量值发生变更，请改写全部标题、副标题、服务描述、行业实绩、画廊图注与表单导语，使其贴合新公司与新区域且真实可信，同时保持原有结构、条目数（3 项服务、3 个步骤、4 个行业、6 张画廊图）与相近篇幅；画廊图注仍须准确描述对应照片的实际画面。`src/lib/brand.ts` 派生值：`brandSlug`（将品牌英文或拼音转小写、非字母数字替换为 `-`，默认 `ternbay`）、`emailDomain`（`brandSlug` 去连字符加 `.com`，如 `ternbay.com`）、`companyName`（`[BRAND] 航测科技有限公司`）、`address`（虚构地址如「浙江省宁波市北仑区海港东路 188 号 2 栋 204 室」，可随服务区域改写）。所有数字（GSD、面积、报价）均为虚构品牌示例；不放客户 Logo、客户评价、监管或资质徽章。
   布局：无直接视觉输出。`content.ts` 导出带类型对象：`brand`、`nav`、`hero`、`services`、`mapSlider`、`flightDay`、`industries`、`gallery`、`quote`、`footer`。区块顺序：页眉、首屏、核心服务、测绘对比滑块、飞行作业日、行业应用、项目画廊、询价表单、页脚。
2. **页眉（共享，吸顶）** — 左侧：品牌徽标 + 字标「[BRAND] 航测」（Space Grotesk 700，18px）。品牌徽标为 30px 内联 SVG：深墨（`#16242E`）圆形内垂直叠放两枚间隔 6px 的白色向下折线箭头（象征降落航道），下方箭头正中偏下点缀一枚 4px 信号橙圆点。导航链接（Archivo 500，14px，`#4E6272`，悬停 `#16242E`）：核心服务（`#services`）、测绘图室（`#mapping`）、行业应用（`#industries`）、项目案例（`#work`）。右侧：信号橙胶囊按钮「获取报价」（`href="#quote"`）。
   布局：顶部固定，高 68px，通宽；内部容器 1200px、左右内边距 24px，`flex justify-between items-center`。位于首屏上方时背景透明、文字反白，徽标切换为白边反白版（白圆配深墨箭头）；向下滚动超过 24px 后切换为浅色态：背景 `rgba(255,255,255,0.92)`、`backdrop-filter: blur(12px)`、底部 1px `#D3DEE6` 边框（过渡 200ms）。900px 以下隐藏中间导航，保留小号胶囊按钮与 40px Lucide `Menu` 图标按钮（首屏上为白色，滚动后为深墨色），点击后从页眉下方滑出通宽菜单面板（背景 `#FFFFFF`，底边 `#D3DEE6`），含四条 18px、行高 56px 的链接及通宽「获取报价」按钮；点击 X、按 Escape 或点击任一链接均可关闭。页内锚点采用平滑滚动并留 76px 顶部偏移。
   动效：移动端菜单面板使用 Motion 高度与不透明度 240ms ease-out 过渡；页眉状态切换采用 CSS 过渡，无多余动效。
3. **首屏：通栏垂直正射航拍** — 眉标（等宽 12px、大写、字距 0.14em、白/85%）：「无人机巡检 · 航测成图 · 航拍记录」。H1 分两行、白色：「大地实况，」/「尽在 120 米高空。」——其中「120 米」高亮为信号橙。副标题（18px、`rgba(255,255,255,0.85)`、最大宽 560px）：「[BRAND] 面向 [SERVICE_REGION] 执行巡检、航测与航拍任务，交付真正可量测的数据——1.2 cm 像素分辨率正射影像、可无限放大核查的巡检图集，以及能撑起开篇的航拍成片。」按钮：信号橙胶囊「获取报价」（`href="#quote"`）与白边透明胶囊「体验测绘滑块」（1.5px 白色边框、白字，`href="#mapping"`）。等宽 12px 大写遥测标签：「ALT 120 M」、「GSD 1.2 CM」、「FRAMES 2,400」、「WIND 9 KT」。右下角滚动引导：等宽 11px「SCROLL」配 Lucide `ChevronDown`，以 1.2s 周期轻缓起伏。
   布局：通屏首屏（`min-height: 92vh`）。背景图 `hero-coast.webp` 绝对定位 `inset-0`、`object-fit: cover`、`object-position: center`，上覆渐变遮罩 `linear-gradient(180deg, rgba(10,20,26,0.30) 0%, rgba(10,20,26,0.05) 40%, rgba(10,20,26,0.78) 100%)`。1200px 内容容器居于左下区域，`padding-bottom: 96px`；眉标、H1、副标题与按钮置于最大宽 640px 左栏。遥测标签：桌面端横向排列固定于页眉下方右上角（`top: 92px; right: 24px`），每枚标签背景 `rgba(255,255,255,0.85)`、`backdrop-blur 8px`、圆角 6px、内边距 `6px 10px`、深墨文字。滚动引导位于右下角 24px。移动端（<900px）：H1 40px；遥测标签取消固定，在按钮下方排成 2×2 网格；隐藏滚动引导。
   动效：视差：随首屏滚出视口，照片层向下平移自身高度的 0 -> 8%（`requestAnimationFrame` 仅驱动 `transform`，不触发重排）；遥测标签随滚动从 1 淡至 0.7。入场：100ms 后眉标、H1、副标题与按钮依次上浮淡入（`y 20 -> 0`，交错 0.08s）。减弱动态效果下照片固定、标签静止、内容直接显现。
4. **核心服务（#services）** — 区块眉标（等宽 12px、大写、字距 0.14em、`#8AA0AF`）：「作业范畴」。H2：「三大服务，皆有可量测交付物。」副标题（17px、`#4E6272`）：「每次起飞都落地为团队能直接打开使用的工程文件，而不只是一堆好看的画面。」卡片 01，等宽序号「01 / 巡检」，标题「无人机巡检」——「近距离查看人力难以抵达之处：屋顶光伏阵、火炬塔、桥面与检修栈道。」标签：`4K 变焦静帧 · 热成像成对图 · 缺陷标注`。报价行（等宽 12px、信号橙）：「每个飞行日 [DAY_RATE] 起」。卡片 02「02 / 航测」，标题「航测与地形测绘」——「可直接导入 CAD 的正射影像、等高线与土方量计算报告。」标签：`正射影像 · 0.5 M 等高线 · 土方报告`。卡片 03「03 / 航拍」，标题「影视航拍与进度追踪」——「每月固定航线复飞，产出全员可拖动审阅的延时进度与开篇级航拍素材。」标签：`4K60 · 航拍延时 · 进度网格`。
   布局：上下内边距 104px（移动端 72px），背景 `#FFFFFF`。区块头部左对齐，最大宽 640px，`margin-bottom: 48px`。三张卡片组成 3 列网格（间距 24px，900px 以下单列）。卡片背景 `#F2F6F9`，1px 边框 `#D3DEE6`，圆角 14px，`overflow: hidden`。顶部照片纵横比 4/3、`object-fit: cover`（依次使用 `svc-inspection.webp`、`svc-mapping.webp`、`svc-filming.webp`），左上角叠加白色等宽序号标签（圆角 6px）。正文区内边距 20px：标题（Space Grotesk 600，22px，`#16242E`）、正文（15px，`#4E6272`，行高 1.6）、标签行（等宽 10px 大写，`#4E6272` 文字、`#E3ECF2` 底色、圆角 6px、内边距 `4px 8px`、自动换行），底部为报价行。
   动效：卡片以 0.08s 交错上浮淡入（仅一次）。悬停时照片 400ms ease-out 放大至 1.04，卡片上浮 3px。减弱动态效果下静止。
5. **测绘对比滑块：处理前后对照（#mapping）** — 区块眉标：「测绘图室」。H2：「一次飞行，两种视角。」副标题（最大宽 620px）：「左右拖动分割线。左侧为原始航拍帧，右侧为同一张影像经测绘处理后的成图效果——等高线、坐标网格与航线均在浏览器中实时绘制。」角标（等宽 11px 白色标签）：左上「原始航拍帧」，右上「测绘成图层」。画框下方图注（13px、`#8AA0AF`）：「单次训练飞行的成对示例——同一照片在浏览器中以两种方式渲染，数据为演示样本。」以及等宽 11px 标签行（`#4E6272` 置于 `#E3ECF2`）：「GSD 2.4 CM」、「18 条等高线」、「3 个航点」、「网格 8×6」。
   布局：上下内边距 104px，背景 `#F2F6F9`。头部居中，最大宽 680px，`margin: 0 auto 32px`。滑块画框：`margin-top: 24px`、通宽、纵横比 16/9、圆角 16px、`overflow: hidden`、1px 边框 `#D3DEE6`、`position: relative`、`touch-action: pan-y`、`cursor: ew-resize`。底层 AFTER 与顶层 BEFORE 均由 `<canvas>` 渲染（顶部原始帧 Canvas 通过 `clip-path: inset(0 calc(100% - var(--pos)) 0 0)` 裁切）。Canvas 使用 `mulberry32(42)` 确定性绘制：1）原始层将 `svc-mapping.webp` 按 cover 适配绘制至画布，`ctx.filter` 设为 `'saturate(1.0) contrast(1.02)'`（未经测绘叠加的原始质感）；2）测绘处理层位于底层，同样基于该图像绘制：`ctx.filter` 设为 `'saturate(0.55) brightness(1.06)'`，叠加一层 `'multiply'` 混合模式的 `rgba(47,109,168,0.16)` 蓝色调，随后绘制测绘网格（竖线间隔 `width/8`、横线间隔 `height/6`，描边 `#16242E`、透明度 0.12、`setLineDash([2,6])`），再绘制 8 条等高线折线：对 `k` 从 0 到 7，`y(x) = height*(0.12 + 0.10*k) + 18*sin(x*0.008 + k*1.7) + 9*sin(x*0.021 + k*0.9)`，描边 `#16242E`、透明度 0.55、线宽 1.5（每第 4 条计曲线加粗至线宽 2.5、透明度 0.8），接着绘制航线：在 `(0.22w, 0.30h)`、`(0.55w, 0.62h)`、`(0.78w, 0.28h)` 绘制三枚半径 7px、描边 `#F25C05` 2.5px 且中心带 2.5px 实心圆点的航点圆环，并用虚线 `#F25C05`（`dash [8,6]`、线宽 2、透明度 0.9）依次连接，最后绘制四个 L 形四角裁切标记（`#16242E`、透明度 0.5）。图层堆叠顺序：`after-canvas` 在下，由 `--pos` 裁切的 `raw-canvas` 在上。两块画布随画框自适应尺寸，`devicePixelRatio` 上限为 2，尺寸变化时防抖 150ms 重绘。滑块手柄：位于 `var(--pos)` 的 2px 白色竖线（`#FFFFFF`，`box-shadow: 0 0 10px rgba(0,0,0,0.5)`），中央配一枚 44px 信号橙圆形旋钮（2px 白环），内嵌 18px 白色 Lucide `ChevronsLeftRight` 图标。角标为圆角 6px 白色标签，距左上/右上内缩 16px。无障碍支持：旋钮设为 `role='slider'`、`tabindex="0"`、`aria-label="对比原始航拍帧与测绘成图层"`、`aria-valuemin="0"`、`aria-valuemax="100"`、`aria-valuenow={pos}`；左右方向键步进 5、Shift+方向键步进 10、Home 归 0、End 置 100；聚焦环为 2px 信号橙、外偏 3px。指针交互：画框内任意处 `pointerdown` 即跳转位置并通过 `setPointerCapture` 拖拽，夹限 0–100，默认位置 50。移动端画框纵横比 4/3。
   动效：画框首次有 50% 进入视口且未被用户操作时，执行一次 1.6s 提示扫动（50 -> 62 -> 40 -> 50，`easeInOut`）；减弱动态效果下或用户触发任何交互后跳过。画框内无其他动画。
6. **飞行作业日流程条** — 一行三步，配等宽编号：`01 航线规划`——「出发前先敲定测绘网格、所需地面分辨率（GSD）与需避让的边角区域。」`02 外业执飞`——「一名飞手配一名观察员，按电池轮换节奏作业——单组电池可提供约 40 分钟有效航时。」`03 成果交付`——「起飞后 48 小时内，正射影像、等高线与在线成果文件夹直达你的邮箱。」底部一行小字（13px、`#8AA0AF`）：「以上交付清单用于展示成果格式，并非单日作业面积承诺。」
   布局：上下内边距 72px，背景 `#FFFFFF`，顶部 1px `#D3DEE6` 边框。1200px 容器内三列布局、列距 32px，每列包含等宽步骤编号（14px，信号橙）、标题（Space Grotesk 600，18px）与正文（15px，`#4E6272`）。移动端单列、行距 24px。
   动效：三列以 0.08s 交错上浮淡入（仅一次），无其他动画。
7. **行业应用（#industries）** — 区块眉标：「谁在委托我们」。H2：「专为看重数据的团队而设。」副标题：「四类典型任务，四条来自飞行日志的虚构实绩。」四张卡片：1）工程建设与土方（标签「进度追踪」）——「覆盖 14 个在建工地的双月进度网格，交付可逐帧拖动对比的延时影像。」2）能源与输电廊道（标签「热成像」）——「沿 60 km 输电廊道连续巡检，为每一档线路成对留存可见光与热成像图。」3）现代农业（标签「长势监测」）——「覆盖 3,000 亩流转农田的作物长势图，每季固定四次复飞。」4）海岸带与生态（标签「变化监测」）——「服务两项县级岸线监测计划的季度地形测绘，跨年度等高线精准套合。」每条实绩中的数字（`14`、`60 km`、`3,000`、`两项`）以信号橙高亮。
   布局：上下内边距 104px，背景 `#F2F6F9`。头部左对齐、最大宽 620px、`margin-bottom: 48px`。2×2 卡片网格（间距 20px，900px 以下单列）。卡片背景 `#FFFFFF`、1px `#D3DEE6` 边框、圆角 14px、内边距 24px、左侧 3px 信号橙竖条（`border-left`），含标题（Space Grotesk 600，20px）、正文（15px，`#4E6272`）及右上角等宽 10px `#E3ECF2` 标签。
   动效：卡片交错上浮淡入（仅一次）；悬停仅轻微加深边框，无位移。
8. **项目画廊（#work）** — 区块眉标：「飞行日志精选」。H2：「六次任务，同一种光影。」副标题：「每一帧皆垂直俯拍，每一次飞行皆可量测。」六张图砖顺序（图片 | 纵横比 | 图注）：1）`hero-coast.webp` | 16:9 | 「浅滩河口 · 航测成图 · GSD 1.2 CM」；2）`svc-inspection.webp` | 4:3 | 「12 号光伏阵 · 巡检 · 2,400 帧」；3）`svc-mapping.webp` | 4:3 | 「条带农田 · 地形测绘 · 0.5 M 等高线」；4）`gallery-quarry.webp` | 4:3 | 「04 号矿坑 · 土方量测 · GSD 2.0 CM」；5）`svc-filming.webp` | 4:3 | 「松岭湖畔 · 航拍成片 · 4K60」；6）`gallery-harbor.webp` | 4:3 | 「西港码头 · 岸线变化 · 季度复飞」。图注格式为等宽 11px 大写：虚构项目名 · 交付类型 · 关键指标。
   布局：上下内边距 104px，背景 `#FFFFFF`。头部左对齐。网格：>=1024px 为 3 列，以下（含 390px）为 2 列，间距 20px。每块图砖为 `figure`，图片圆角 10px、按条目设纵横比（16:9 或 4:3）、`object-fit: cover`、1px `#D3DEE6` 边框；图注置于图下，等宽 11px、`#8AA0AF`、`margin-top: 8px`，其中项目名使用 `#4E6272`。除前两张外其余图片均启用 `loading="lazy"`。为每张图片编写准确描述画面的 `alt` 文本（例如「辫状海岸河口垂直俯拍航拍图」）。
   动效：图砖 0.05s 交错上浮淡入（仅一次）。悬停时图片在框内（`overflow: hidden`）放大 1 -> 1.04，图注项目名出现信号橙下划线。减弱动态效果下静止。
9. **询价表单（#quote）** — 左栏：区块眉标「发起需求」。H2：「告诉我们场地情况。」正文（16px，`#4E6272`）：「发来项目概要——面积或里程、地形特征以及所需交付物。我们会在一个工作日内回复航线方案与明确日费报价，[DAY_RATE] 起。」联系信息块（等宽 13px）：`hello@` + `emailDomain`、公司虚构地址、「周一至周六，视气象条件执飞。」右栏表单字段（标签为等宽 11px 大写）：姓名（text，必填）、邮箱（email，必填）、公司/单位（text，选填）、所需服务（下拉选择：无人机巡检 / 航测与地形测绘 / 影视航拍与进度追踪）、场地规模（下拉选择：30 亩以下 / 30–300 亩 / 300 亩以上 / 线性廊道）、补充说明（textarea，占位符「地形条件、进场方式、截止日期——任何有用信息均可。」）。提交按钮：信号橙胶囊「发送需求概要」。提交成功后用确认面板替换表单：40px 柔橙浅底圆圈内含信号橙 `Check` 图标、标题「需求已收到」、文案「感谢来信——我们将在一个工作日内通过 `hello@` + `emailDomain` 回复航线方案与明确日费报价。」以及文字按钮「继续发送新需求」。校验提示：字段下方以信号橙显示行内提示「请填写此项」与「请输入有效的电子邮箱」，并设置 `aria-invalid`。
   布局：上下内边距 104px，背景 `#F2F6F9`。两栏布局：文案占 5 列，表单占 7 列。表单卡片背景 `#FFFFFF`、1px `#D3DEE6` 边框、圆角 14px、内边距 28px；字段按 2 列网格排布（姓名+邮箱、公司+所需服务、场地规模通宽、补充说明通宽）；输入框白底、1px `#D3DEE6` 边框、圆角 8px、内边距 `12px 14px`、2px 信号橙聚焦环；下拉框样式一致并配下拉箭头。移动端单列，卡片置于文案下方。
   动效：卡片上浮淡入（仅一次）。成功面板以 220ms 淡入并从 `scale 0.98` 过渡至 `1`。表单调用 `preventDefault` 仅切换本地状态，不向外发送任何请求。
10. **页脚** — 左侧：品牌徽标 +「[BRAND] 航测」，一行简介「面向 [AUDIENCE] 的无人机巡检、航测成图与航拍服务。」（随变量同步改写），随后列出虚构地址与 `hello@` + `emailDomain`。三列链接：核心服务（无人机巡检、航测与成图、影视航拍 -> `#services`）、项目与工具（测绘图室 `#mapping`、项目画廊 `#work`、行业应用 `#industries`）、关于公司（关于我们、安全说明、联系我们 -> `#top`，联系我们为 `mailto:`）。底行左侧为「© 」+ `companyName`（不带年份、不带日期）；右侧为「服务条款」、「隐私政策」（`#top`）文字链接与一枚 36px Lucide `Mail` 图标按钮（`mailto:`）；若启用则附上可选 `[CREDIT]` 链接。
   布局：内边距 `64px 0 36px`，背景 `#FFFFFF`，顶部 1px `#D3DEE6` 边框。1200px 容器内 12 列网格：品牌块占 5 列，三个链接列各占 2 列（列标题 Archivo 600 13px 大写、字距 0.08em、`#16242E`；链接 14px `#4E6272`，悬停 `#16242E`）。底行 `margin-top: 48px`、`padding-top: 20px`、顶部 1px `#D3DEE6` 边框、13px `#8AA0AF`、`flex justify-between`。移动端品牌块通宽、链接列排为 2 列网格、底行纵向堆叠。
   动效：除链接颜色过渡外无其他动画。

## 素材
- image：六张为本设计专属生成的模板图片（由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发），风格高度统一：垂直俯拍航拍图、晴朗上午自然光、冷静自然影调、无人物、无可读文字与标志。请用 `curl -L -o` 逐一下载至 `public/images/` 并以 `'./images/<file>'` 引用：https://media.vibefather.ai/assets/6a046743-4fa8-4fa2-bd23-d0d4074eb7c6/hero-coast.webp -> `public/images/hero-coast.webp`（首屏背景与画廊第 1 项；`alt`「辫状海岸河口垂直俯拍航拍图」）；https://media.vibefather.ai/assets/6a046743-4fa8-4fa2-bd23-d0d4074eb7c6/svc-inspection.webp -> `public/images/svc-inspection.webp`（服务卡 01、画廊第 2 项；`alt`「整齐排布的光伏面板阵列垂直俯拍航拍图」）；https://media.vibefather.ai/assets/6a046743-4fa8-4fa2-bd23-d0d4074eb7c6/svc-mapping.webp -> `public/images/svc-mapping.webp`（服务卡 02、测绘滑块双层底图、画廊第 3 项；`alt`「条带状耕作农田垂直俯拍航拍图」）；https://media.vibefather.ai/assets/6a046743-4fa8-4fa2-bd23-d0d4074eb7c6/svc-filming.webp -> `public/images/svc-filming.webp`（服务卡 03、画廊第 5 项；`alt`「松林与湖泊交界处垂直俯拍航拍图」）；https://media.vibefather.ai/assets/6a046743-4fa8-4fa2-bd23-d0d4074eb7c6/gallery-quarry.webp -> `public/images/gallery-quarry.webp`（画廊第 4 项；`alt`「带碧绿积水的梯级矿坑垂直俯拍航拍图」）；https://media.vibefather.ai/assets/6a046743-4fa8-4fa2-bd23-d0d4074eb7c6/gallery-harbor.webp -> `public/images/gallery-harbor.webp`（画廊第 6 项；`alt`「带平行泊位的小型码头垂直俯拍航拍图」）。共计六个文件，请勿替换为其他图片。
- image：纯代码绘制，无位图：品牌徽标与 `public/favicon.svg`（深墨圆、白色下降折线箭头、橙色航点圆点）、测绘滑块中的 Canvas 成图叠加层（网格、等高线、浅蓝着色、航线、角标——采用「测绘对比滑块」区块给出的确定性算法），以及所有界面标签。
- icon：`lucide-react` (ISC)，按需引入：`ChevronDown`、`ChevronsLeftRight`、`Search`、`Map`、`Film`、`Timer`、`Check`、`Menu`、`X`、`Mail`、`ArrowRight`、`MapPin`。禁止使用品牌标志或 Simple Icons。
- font：安装 `@fontsource-variable/space-grotesk`、`@fontsource-variable/archivo` 与 `@fontsource/ibm-plex-mono`（均为 OFL-1.1）并在 `src/fonts.ts` 中引入，由 Vite 将 woff2 文件打包进 `dist/`。
- image：在项目根目录编写 `ASSETS.md`，以表格列出（路径、来源 URL、作者、许可证）：`public/images/` 下六张图片各占一行，附上对应的 `media.vibefather.ai` URL、作者「VibeFather」、许可证「Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template」；三个 Fontsource 字体包（OFL-1.1，https://fontsource.org）与 `lucide-react`（Lucide contributors，ISC，https://lucide.dev）；并注明品牌徽标、favicon 与测绘叠加层均为本项目以代码绘制。

## 禁忌事项
- 不得包含任何形式的后端：无服务端代码、API 路由、数据库、鉴权、邮件服务、统计分析或第三方 API。询价表单仅调用 `preventDefault` 改变本地界面状态，不提交或发送任何数据。
- 禁止出现真实无人机制造商、运营商、监管机构或资质认证名称（不得使用厂商或机构商标、执照等级徽章或法规条款）；公司、项目、客户与飞行记录均为虚构。
- 文案与标签中禁止出现任何空域审批、法规、资质认证或保险理赔声明。
- 航拍照片不得出现可识别人物、可读文字、标牌、Logo 或带品牌属性的标志性地标——请严格使用上述六个文件，不得以图库照片或占位图服务替代补充。
- 测绘对比滑块必须是同一场景的两种处理方式，其中测绘侧由 Canvas 按规格实时绘制；保留画框下方的如实演示说明，绝不将演示处理图冒充为真实客户交付成果。
- 禁止从 `fonts.googleapis.com`、`fonts.gstatic.com`、Adobe Fonts 或任何 CDN 加载字体；仅通过上述三个 Fontsource 包自托管，禁用商业字体。
- 禁止任何 CDN `<script>` 或 `<link>` 标签；所有脚本、样式、字体、图标与图片必须预先安装或下载至项目并打包入 `dist/`。运行时绝不热链 `media.vibefather.ai` URL，必须先下载到本地。
- 生产构建不输出 source map（`build.sourcemap: false`），且不得将 `src/` 复制进 `dist/`。
- 统一使用相对资源路径（Vite `base: './'`，图片路径 `./images/<file>`）。站内链接仅限哈希锚点（`#services`、`#mapping`、`#industries`、`#work`、`#quote`、`#top`）或 `./index.html`，绝不使用裸目录或前导斜杠。
- 站点任意位置不得出现具体日期或年份：无版权年份、无飞行日期、无绑定年份的季节描述。页脚版权行仅保留 `companyName`。
- 报价与指标均为虚构公司的示例数值，不得表述为市场行情或正式报价承诺。
- 滑块、视差与滚动显现不得借用 Aceternity UI、Tailwind Plus / Tailwind UI 或任何付费模板的代码或组件，须按本文档规范自行实现。
- 严格尊重 `prefers-reduced-motion`：禁用视差、提示扫动、悬停缩放与显现动画；直接操控类交互（滑块拖拽、表单填写）保持可用。
- HTML 元素动画仅限操作 `transform` 与 `opacity`，绝不直接对 `width`、`height`、`top` 或 `left` 做动画。
- 在 1440×900 与 390×844 下均须零控制台报错且无横向滚动条；移动端首屏照片不得裁切遮挡主标题。
- 除页脚可选的 `[CREDIT]` 链接外，站点任何位置不得提及 VibeFather。

---
— Prompt by VibeFather · https://vibefather.ai/t/drone-services-company-website · CC BY-NC 4.0（非商业用途；商业使用需获得 VibeFather Pro 授权）· 申请下架：https://vibefather.ai/takedown
