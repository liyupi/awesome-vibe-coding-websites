> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 瑞士风格设计机构作品集

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为位于 [CITY]、专注于 [DISCIPLINE] 的小型设计工作室 [BRAND] 打造的双页作品集网站。整体严格遵循瑞士国际主义平面设计风格：清晰可见的 12 列网格、左对齐右参差的超大号无衬线标题、红黑白三色体系、极细分割线以及全面编号的视觉秩序。首页（`index.html`）介绍工作室并以带横线的列表呈现六个编号案例研究；案例详情页（`case-study.html?p=01` … `?p=06`）从内容文件中动态渲染对应项目。点击项目行时，借助跨文档 View Transitions 将项目编号与标题平滑变形为案例首屏标题，并以全屏红色幕布划过作为降级过渡方案。所有视觉图形均由代码绘制的几何 SVG 构成。

- 目标受众：[BRAND] 的潜在客户（文化机构、公共交通管理部门、出版机构、艺术节主办方），看重严密的设计方法论，同时兼顾浏览工作室作品的设计师同行。
- 核心目标：第一眼即展现工作室的专业严谨，引导访客点开案例研究，并进而通过 [CONTACT_EMAIL] 取得联系。
- 语气风格：精准、冷静、笃定且实事求是。使用简短陈述句，用数字替代形容词，不用感叹号，不使用夸大的营销最高级措辞。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript（MPA 多页应用）
- 样式：Tailwind CSS 3.4
- 依赖库：motion（Motion for vanilla JS, v11）（MIT）、tailwindcss（MIT）、postcss（MIT）、autoprefixer（MIT）、typescript（Apache-2.0）、vite（MIT）、@fontsource-variable/inter-tight（OFL-1.1）、@fontsource-variable/inter（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `vanilla-ts` 模板初始化，随后执行 `npm install motion @fontsource-variable/inter-tight @fontsource-variable/inter @fontsource/ibm-plex-mono` 以及 `npm install -D tailwindcss@3.4 postcss autoprefixer`。
  - `package.json` 脚本："dev": "vite"、"build": "tsc && vite build"、"preview": "vite preview"。
  - `vite.config.ts`：`base: './'`、`build.sourcemap: false`、`build.rollupOptions.input = { main: resolve(__dirname, 'index.html'), case: resolve(__dirname, 'case-study.html') }`。
  - 项目文件：`index.html`、`case-study.html`、`public/favicon.svg`、`src/content.ts`、`src/art.ts`、`src/styles.css`、`src/home.ts`、`src/case.ts`、`src/shared/chrome.ts`（顶栏与页脚结构）、`src/shared/reveal.ts`、`src/shared/transitions.ts`、`src/shared/grid-overlay.ts`、`tailwind.config.js`、`postcss.config.js`、`ASSETS.md`。
  - 每个 HTML 文件仅包含 `<div id="app"></div>`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、一段在首帧绘制前执行 `document.documentElement.classList.add('js')` 的内联脚本，以及模块入口脚本（`./src/home.ts` 或 `./src/case.ts`）。所有 DOM 结构均由 TypeScript 读取 `src/content.ts` 渲染。
  - 全部文案集中于 `src/content.ts`：工作室信息、导航、首屏分行标题、统计数字、服务清单、设计原则、页脚，以及包含六个对象的 `projects` 数组 `{ id: '01'…'06', title, discipline, sector, year, client, role, scope, team, intro, brief: [p1, p2], system: [{ title, text } ×4], quote, attribution, results: [{ value, label } ×3], art: 'transit' | 'staves' | 'wheels' | 'specimen' | 'arcs' | 'dots', figCaptions: [c1, c2, c3, c4] }`。若变量值不同于默认值，需重写本文件全部文案以契合新品牌、城市、专业方向与精选项目，保持原有结构、数量与大致篇幅。
  - `tailwind.config.js`：`content: ['./index.html','./case-study.html','./src/**/*.ts']`；`theme.extend.colors = { paper: '#FFFFFF', ink: '#111111', signal: '#E62314' }`；`fontFamily = { display: ['"Inter Tight Variable"','Arial','sans-serif'], sans: ['"Inter Variable"','Arial','sans-serif'], mono: ['"IBM Plex Mono"','monospace'] }`；所有 `borderRadius` 均设为 `0`。
  - 在入口模块顶部统一引入字体：`import '@fontsource-variable/inter-tight'; import '@fontsource-variable/inter'; import '@fontsource/ibm-plex-mono/400.css'; import '@fontsource/ibm-plex-mono/500.css'`。
  - `src/styles.css` 包含 `@tailwind base/components/utilities`、`.grid-12` 容器、`.caption` 与 `.rule` 组件、限定在 `html.js` 下的入场初始状态、`@view-transition` 规则、所有 `::view-transition-*` 伪元素样式与 `@keyframes`、`#wipe` 幕布面板及网格叠加层样式。
  - `.grid-12`：`display: grid; grid-template-columns: repeat(4, minmax(0,1fr)); column-gap: 12px; padding-inline: 16px`。在 ≥768px：`repeat(12, minmax(0,1fr))`、`column-gap: 20px`、`padding-inline: 24px`。在 ≥1280px：`column-gap: 24px`、`padding-inline: 32px`。每个区块都使用 `.grid-12` 并仅通过 `col-start`/`col-span` 定位子元素，不得用任意外边距手动偏移内容。
  - `src/art.ts` 导出 `art(kind, variant: 'a' | 'b' | 'c', aspectClass)`，返回内联 `<svg viewBox="0 0 1200 800" preserveAspectRatio="xMidYMid slice" role="img" aria-label=…>` 字符串（具体构图见「素材」章节）。
  - 案例页读取 `new URLSearchParams(location.search).get('p')`，未知或缺失参数时回退至 `'01'`。`document.title` 为 `<项目标题> — [BRAND]`；首页标题为 `[BRAND] — [DISCIPLINE]，[CITY]`。
  - 所有站内链接均指向具体文件名：`./index.html`、`./index.html#work`、`./index.html#studio`、`./index.html#contact`、`./case-study.html?p=01` 等。

## 变量
- [BRAND] — 工作室名称（默认：「奥斯兰德」）。原创简短工作室名称，用于顶栏文字徽标、简介文案与页脚。
- [CITY] — 所在城市（默认：「巴塞尔」）。展示在顶栏标注、简介段落与页脚地址中。
- [DISCIPLINE] — 专业领域（默认：「品牌识别、出版编排与导视设计」）。决定服务清单与六个虚构案例的主题方向。
- [FEATURED_PROJECT] — 精选项目（案例 01）（默认：「北厅轨道交通导视系统」）。案例 01 的标题，展示在精选区块及完整案例研究页中。
- [CONTACT_EMAIL] — 联系邮箱（默认：「studio@ostrand.example」）。在联系区块与页脚中作为 mailto 链接展示；演示请使用 `.example` 域名。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/swiss-design-agency-portfolio 的小号「Template by VibeFather」链接（默认：是；删除此行可移除）。

下方「页面与区块」中的文案均按默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后替换内容而无需修改组件。

## 设计规范
### 色彩
- 纸白 `#FFFFFF` — 页面背景，以及红黑区块上的反白文字
- 炭墨 `#111111` — 全部正文、1px 极细分割线、黑色区块与联系/页脚背景
- 信号红 `#E62314` — 列表行悬停底色、案例编号、原则色带、几何图形强调色、转场幕布与暗底焦点环
- 网格淡红 `rgba(230,35,20,0.08)` — 仅用于网格叠加层列填充（配 1px `rgba(230,35,20,0.35)` 列边界线）

### 字体排版
- 展示标题：首屏、区块主标题、项目名、编号与文字徽标：Inter Tight Variable（OFL），字重 500/700/800
- 正文：说明文字、导航、列表：Inter Variable（OFL），字重 400/500
- 标注说明：如 (02) 的区块标签、元信息标签、图注与页脚小字：IBM Plex Mono（OFL），字重 400/500

### 布局与动效
- 间距：8px 基准单位。区块上下内边距桌面端 160px / 移动端 96px。顶栏桌面高 56px，移动高 48px。项目行桌面高 112px（`padding-block: 32px`），移动端自适应高、上下内边距 20px。字号层级：首屏主标题 `clamp(4rem, 14.5vw, 15rem)`、字重 800、行高 0.84、字距 `-0.045em`；区块标题 `clamp(2.5rem, 6vw, 6rem)`、字重 700、行高 0.9、字距 `-0.035em`；列表行标题 `clamp(1.5rem, 3vw, 2.75rem)`、字重 700、字距 `-0.02em`；案例巨幅编号 `clamp(7.5rem, 24vw, 22.5rem)`、字重 800、行高 0.8、字距 `-0.05em`。正文 Inter 桌面 17px/1.45、移动 16px，最大宽 60ch。`.caption` 为 IBM Plex Mono 500、12px、行高 1.3、大写、字距 `0.04em`。所有文字一律左对齐、右参差；数字启用 `font-variant-numeric: tabular-nums`。
- 圆角：全局严格为 0。包括按钮、焦点环与图形在内，任何元素均无圆角。
- 动效：标题逐行显现：标题以分行数组存储，渲染为 `<span class="line" style="display:block;overflow:hidden"><span class="line-inner" style="display:block">…</span></span>`。在 `html.js` 下 `.line-inner` 初始位于 `translateY(105%)`。当标题进入视口（Motion `inView`，`amount: 0.4`，仅一次），每行内层以缓动 `[0.22, 1, 0.36, 1]` 在 700ms 内过渡到 `translateY(0)`，错峰 70ms。首屏标题于页面加载 100ms 后触发。
- 动效：细线绘制：带有 `data-reveal="rule"` 的 1px 炭墨横线初始为 `scaleX(0)`（`transform-origin: left`），进入视口后以 `[0.65, 0, 0.35, 1]` 在 600ms 内伸展至 `scaleX(1)`。项目列表的顶部横线按 60ms 逐行错峰。
- 动效：渐显上浮：带有 `data-reveal="fade"` 的标注与段落从 `opacity: 0`、`translateY(16px)` 在进入视口时以 ease-out 500ms 过渡到 `opacity: 1`、`0`。
- 动效：图形裁切显现：带有 `data-reveal="clip"` 的艺术图形块在可见度达 25% 时从 `clip-path: inset(0 0 100% 0)` 以 `[0.76, 0, 0.24, 1]` 在 900ms 内展开至 `inset(0 0 0 0)`。
- 动效：列表行悬停（指针设备）：背景在 150ms 线性过渡为信号红，全部文字转为纸白，箭头 SVG 在 200ms 内从 `0deg` 旋转至 `-45deg`，编号向右平移 8px。`:focus-visible` 呈现相同状态并额外叠加内缩 `-2px` 的 2px 炭墨外框。
- 动效：跨文档页面转场（首页 ↔ 案例页、案例页 → 下一案例）：启用 `@view-transition { navigation: auto; }`。被点击链接内的 `[data-vt=num]` 与 `[data-vt=title]` 元素被赋予 `view-transition-name: proj-num` 与 `proj-title`；案例首屏的编号与标题带有相同名称，从而实现形变衔接。`::view-transition` 背景设为 `#E62314`，使页面切换间隙露出整片信号红。`::view-transition-old(root)` 在 250ms ease 内淡出；`::view-transition-new(root)` 延迟 150ms 后在 600ms `cubic-bezier(0.65,0,0.35,1)` 内从 `clip-path: inset(100% 0 0 0)` 展开至 `inset(0)`。`::view-transition-group(proj-num)` 与 `(proj-title)` 均在 600ms `cubic-bezier(0.65,0,0.35,1)` 内过渡，其新旧图像采用 `height:100%; width:auto; object-position:left top`，旧图在前 40% 淡出、新图在 30% 至 100% 淡入。
- 动效：降级红色幕布转场（当 `'onpageswap' in window` 为 `false` 时）：使用固定的 `#wipe` 容器（`inset: 0`、背景 `#E62314`、`z-index: 100`、`pointer-events: none`、`clip-path: inset(100% 0 0 0)`）。点击带 `data-transition` 的站内链接时先 `preventDefault`，写入 `sessionStorage 'gridline:wipe' = '1'`，用 Motion 将幕布在 420ms、`[0.76, 0, 0.24, 1]` 内拉升至 `inset(0 0 0 0)`，随后跳转 `location.href`。新页面加载时若检测到该标记，则从 `inset(0)` 出发以同缓动在 480ms 内收起至 `inset(0 0 100% 0)`，完成后清除标记。
- 动效：网格叠加层切换：不透明度在 0 ↔ 1 间以 200ms 渐隐渐显。
- 动效：`prefers-reduced-motion: reduce`：跳过全部入场动画（元素直接以终态呈现），在媒体查询中设置 `@view-transition { navigation: none; }`，禁用幕布转场，并取消悬停时的旋转与位移（仅保留换色反馈）。不使用平滑滚动库或滚动劫持；锚点跳转仅使用原生 CSS `scroll-behavior: smooth`，并在减少动态偏好下关闭。
- 图像与视觉：不含照片、不含人物。全部视觉均为 `src/art.ts` 生成的扁平几何 SVG 构图，仅由纸白、炭墨与信号红构成：在 1200×800 `viewBox` 内以 100 单位为模数的 12×8 网格上排列条块、圆形、圆环、扇弧、点阵与巨幅字母。无细于 8 单位的描边，无渐变、无阴影、无纹理。箭头为内联 SVG 折线（描边 2px、方头端点、`currentColor`）。变体 a：纸白背景、炭墨元素、单处红色点缀；变体 b：信号红背景、纸白与炭墨元素；变体 c：炭墨背景、纸白元素、单处红色点缀。

## 页面与区块
### [BRAND] — [DISCIPLINE]，[CITY]（`index.html`）
1. **网格叠加层与转场幕布** — 固定定位的 `div#grid-overlay`（`inset: 0`、`pointer-events: none`、`z-index: 90`、`opacity: 0`），内部包含高 100% 的 `.grid-12` 及 12 个子 `div`（768px 以下为 4 个）。每个子列填充 `rgba(230,35,20,0.08)` 并带 1px `rgba(230,35,20,0.35)` 左右边线。可通过顶栏「网格」按钮或 `G` 键切换（在输入框内键入时忽略），状态持久化于 `localStorage 'gridline:grid'`，默认关闭。同时放置用于降级转场的固定 `div#wipe`（`aria-hidden`）。
   布局：位于全部内容之上的全视口固定层。叠加层列宽与 `.grid-12` 完全重合，使页面排版对齐关系一目了然。
   动效：网格叠加层 200ms 淡入淡出；幕布转场按「设计规范 > 布局与动效」执行。
2. **顶栏** — 左侧文字徽标「[BRAND]」（Inter Tight 800、20px、字距 `-0.03em`），右侧间隔 6px 紧跟一枚 10×10px 信号红方块。标注「[DISCIPLINE]」。标注「[CITY] — 始于 2011」。导航项：「作品」（`./index.html#work`）、「工作室」（`./index.html#studio`）、「联系」（`./index.html#contact`），Inter 500 15px，悬停时变信号红并呈现偏移 4px 的 1px 下划线。导航后放置「网格」切换按钮：标注文字「网格」配一枚 1px 炭墨边框的 10×10px 方块（开启时填满信号红），带 `aria-pressed` 属性。
   布局：`position: sticky`、`top: 0`、`z-index: 50`、纸白背景、1px 炭墨底线、高 56px，元素垂直居中。桌面端 `.grid-12`：文字徽标占第 1–3 列，领域标注占第 4–6 列，城市标注占第 7–9 列，导航与网格按钮占第 10–12 列并右对齐（项间距 20px）。移动端（4 列）：文字徽标占第 1–2 列，导航占第 3–4 列右对齐（13px）；隐藏标注与网格按钮（`G` 键仍可用）。
   动效：加载时无入场动画。导航悬停变色 150ms。
3. **首屏（00）** — 左上角标注「(00) 索引」。主标题分行：`['秩序，', '由此', '可见。']`。导语段落（桌面 Inter 20px/1.4，移动 17px）：「[BRAND] 是一家扎根 [CITY] 的九人设计工作室，专注品牌识别、出版编排与导视设计。我们构建在高压场景下依然稳固的系统：无论是时速 60 公里掠过的路牌、9 pt 排印的书页，还是任意尺寸的屏幕。」配一枚 1:1 纯信号红实心方块。下方统计数据带包含四项，每项为大号数字（Inter Tight 700、`clamp(3rem, 5vw, 4.5rem)`、等宽数字）配标注标签：「112」/「已交付项目」、「14」/「执业年限」、「09」/「团队成员」、「23」/「长期客户」。
   布局：区块上内边距桌面 96px / 移动 64px，下内边距 160 / 96px。第 1 行：标注占第 1–3 列。第 2 行：主标题占第 1–12 列，上外边距 24px。第 3 行（上外边距 64px）：信号红方块占桌面第 1–2 列，导语占第 7–11 列。第 4 行（上外边距 120px）：通栏 1px 炭墨横线占第 1–12 列，随后四项数据分占第 1–3、4–6、7–9、10–12 列，除首列外均带 1px 炭墨左竖线，上内边距 24px。移动端：主标题通栏、红方块占第 1–1 列（1:1）、导语占第 1–4 列、统计数据排为 2×2 网格（第 1–2 列、第 3–4 列）。
   动效：首屏加载 100ms 后触发主标题逐行显现；900ms 后信号红方块自下而上裁切显现；导语与统计数据进入视口渐显上浮；统计分割线横向绘制。
4. **精选案例（01）** — 标注「(01) 精选」。展示项目 01 的大幅艺术图形块（`art: 'transit'`、变体 b）。下方信息栏包含：编号「01」（`data-vt=num`、Inter Tight 700、48px）、标题「[FEATURED_PROJECT]」（`data-vt=title`、Inter Tight 700、`clamp(1.5rem, 3vw, 2.75rem)`）、标注「导视设计 — 2025」，以及带内联箭头 SVG 的链接「查看案例研究」。整个信息栏包裹在一个 `<a href="./case-study.html?p=01" data-transition data-project="01">` 中。
   布局：标注占第 1–3 列，下外边距 24px。艺术图形占第 1–12 列，桌面宽高比 21/9、移动 4/5。信息栏（上外边距 16px、顶部 1px 炭墨横线、上内边距 16px）：编号占第 1 列、标题占第 2–7 列、领域与年份标注占第 8–10 列、「查看案例研究 →」占第 11–12 列右对齐。移动端：编号占第 1 列、标题占第 2–4 列，标注与链接堆叠于其下方的第 2–4 列。
   动效：艺术块裁切显现、横线绘制。悬停信息栏时标题与链接变为信号红，箭头在 200ms 内右移 6px。
5. **精选作品索引（02）** — 区块 `id="work"`。头部行：标注「(02) 精选作品」与「06 个项目」。六条项目行，每行都是一个 `<a href="./case-study.html?p=NN" data-transition data-project="NN">`，含编号（`data-vt=num`）、标题（`data-vt=title`）、行业、领域、年份及 24px 箭头 SVG（横线配尖角箭头）。默认六条记录：01「[FEATURED_PROJECT]」— 区域公共交通局 — 导视设计 — 2025；02「室内乐季刊」— 室内乐协会 — 出版编排 — 2024；03「单车图集」— 自行车合作社 — 品牌识别 — 2024；04「玄武岩字体样本册」— 独立字厂 — 出版编排 — 2023；05「湖畔爵士 2023」— 湖滨音乐节 — 海报系列 — 2023；06「河流自然博物馆」— 流域自然史博物馆 — 展览视觉 — 2022。
   布局：头部行占第 1–6 列 / 第 7–12 列右对齐，下外边距 32px。每行均为带 1px 炭墨顶线（`data-reveal=rule`）的 `.grid-12`，最后一行加底线。行高 112px，垂直居中。编号占第 1 列（Inter Tight 700、40px），标题占第 2–7 列，行业占第 8–9 列（Inter 15px），领域与年份占第 10–11 列（标注样式），箭头占第 12 列右对齐。移动端：编号占第 1 列（28px），标题占第 2–4 列（24px），标题下方第 2–4 列为单行标注「导视设计 · 2025」且右侧紧跟箭头；隐藏行业列。
   动效：横线按 60ms 错峰绘制，标题渐显上浮。悬停或聚焦时整行反色为信号红底、纸白字，箭头旋转 -45deg，编号右移 8px。点击时 `transitions.ts` 为该行编号与标题设置 `view-transition-name`（`proj-num`/`proj-title`），并将 `sessionStorage 'gridline:last'` 设为 `NN` 后导航。
6. **工作室（03）** — 区块 `id="studio"`。标注「(03) 工作室」。宣言标题分行（Inter Tight 500、`clamp(2rem, 4.2vw, 4rem)`、行高 1.02、字距 `-0.025em`）：`['每个项目都始于网格，', '以及一个问题：读者', '最先需要什么？其余', '皆是层级秩序。']`。三列服务清单，每列含一个标注小标题与五项 Inter 17px 列表项。品牌识别：视觉识别系统、文字标识、品牌规范手册、字体选型、动效原则。出版编排：杂志与期刊、书籍与画册、年度报告、字体样本册、数字出版物。导视设计：标识导视系统、象形图标家族、地图与信息图表、展览平面图形、公共交通信息。
   布局：桌面端标注占第 1–3 列，与第 4–12 列的宣言同行对齐。服务清单上外边距 120px，分占第 4–6、7–9、10–12 列，每列顶部配 1px 炭墨横线与 16px 上内边距，列表项间距 8px。移动端：依次为标注、占第 1–4 列的宣言，以及以 48px 间距垂直堆叠于第 1–4 列的服务清单。
   动效：宣言逐行显现，清单顶线绘制，列表项按 40ms 错峰渐显上浮。
7. **原则色带** — 通栏满幅信号红色带。纸白主标题分行（Inter Tight 800、`clamp(3rem, 9vw, 9rem)`、行高 0.86、字距 `-0.04em`）：`['十二列网格。', '一抹正红。', '拒绝冗余装饰。']`。纸白标注：「工作室原则，2026 修订版」。纸白编号列表：「01 内容决定网格」、「02 层级先于风格」、「03 每条线落在模数上」。
   布局：信号红背景撑满左右边缘，上下内边距桌面 120px / 移动 80px。`.grid-12` 内主标题占第 1–12 列；其下（上外边距 64px）为 1px 纸白通栏横线（第 1–12 列），接着标注占第 1–3 列，编号列表占第 7–12 列排成三行，每行顶部配不透明纯白 1px 横线。
   动效：主标题逐行显现，横线绘制。
8. **联系（04）与页脚** — 区块 `id="contact"`，炭墨背景、纸白文字。标注「(04) 联系」。主标题分行：`['开启一个', '新项目。']`（近首屏字号：`clamp(4rem, 12vw, 12rem)`）。邮箱 mailto 链接「[CONTACT_EMAIL]」（Inter Tight 700、`clamp(1.5rem, 3.5vw, 3rem)`、2px 下划线偏移 8px，悬停变信号红），后接箭头 SVG。下方紧凑四列页脚（内容 Inter 13px/1.5、标签用标注样式）：工作室列「[BRAND]」、「网格路 12 号」、「4000 [CITY]」；联系列「[CONTACT_EMAIL]」、「周一至周五，09–18」；索引列「作品」、「工作室」、「联系」链接；版权说明列「排印采用 Inter Tight、Inter 与 IBM Plex Mono。构建于 12 列网格之上。本站未采用任何摄影图片。」底行：「© 2026 [BRAND]」、「回到顶部 ↑」（指向 `./index.html#top`，箭头以 SVG 绘制），若提示词包含署明条款，则以标注样式呈现该链接。
   布局：上内边距 160 / 96px。标注占第 1–3 列，主标题占第 1–12 列，邮箱链接占第 1–12 列（上外边距 48px）。页脚上外边距 160px：1px 纸白横线占第 1–12 列，四列分占第 1–3、4–6、7–9、10–12 列（移动端为 2×2 排布于第 1–2 / 3–4 列）。底行上外边距 64px，配 1px 纸白顶线：版权占第 1–4 列，署明占第 5–8 列，回到顶部占第 9–12 列右对齐；下内边距 32px。
   动效：标题逐行显现，纸白横线绘制。邮箱悬停 150ms 变色且箭头右移 6px。

### <项目标题> — [BRAND]（`case-study.html`）
1. **顶栏与叠加层** — 与首页完全一致的顶栏、网格叠加层与 `#wipe` 幕布。导航首项增加「← 返回索引」（指向 `./index.html#work`，箭头由 SVG 绘制）。
   布局：与首页顶栏完全一致。
   动效：与首页一致。
2. **案例首屏** — 标注行：「案例研究」与「(NN/06)」。信号红大号编号「NN」采用案例巨幅编号字号，设 `view-transition-name: proj-num` 与 `width: fit-content`。项目标题（如「[FEATURED_PROJECT]」）采用炭墨色 Inter Tight 800、`clamp(3rem, 8.5vw, 9.5rem)`、行高 0.88、字距 `-0.04em`，设 `view-transition-name: proj-title` 与 `width: fit-content`。
   布局：上内边距 64px。标注行「案例研究」占第 1–3 列，「(NN/06)」占第 10–12 列右对齐。桌面端编号占第 1–4 列、标题占第 5–12 列，同行顶部对齐、上外边距 40px，标题自然换行。移动端编号占第 1–4 列居上，标题占第 1–4 列居下，间距 16px。
   动效：通过 View Transition 进入时，编号与标题直接从被点击行变形过渡而来；直接打开页面时，标题执行逐行显现（按内容文件自然断行或单行），编号在 500ms 内淡入。
3. **元信息表与导语** — 五格元信息，每格为标注标签加 Inter 500 17px 数值。项目 01 为：客户「北厅区域公共交通局」、年份「2025」、职责「导视系统、象形图标、字体排印」、范围「41 座车站，1,800 块标牌」、团队「4 位设计师」。导语（Inter Tight 500、`clamp(1.5rem, 2.4vw, 2.25rem)`、行高 1.15）：「为涵盖 41 座车站的区域铁路网打造的完整乘客信息系统，让初来乍到的旅客也能在两秒内读懂去向。」
   布局：上外边距 120px。通栏 1px 炭墨横线占第 1–12 列，随后五格分占桌面第 1–2、3–5、6–8、9–10、11–12 列，除首格外均带 1px 炭墨左竖线与 16px 内边距。移动端转为两列横行（标签占第 1–2 列、值占第 3–4 列），每行带顶线。导语上外边距 96px，占桌面第 4–10 列（移动第 1–4 列）。
   动效：横线绘制，信息格按 50ms 错峰渐显上浮。导语不用逐行揭幕，采用渐显上浮。
4. **图 1 — 全出血展示** — 渲染该项目对应类型的变体 b 几何图形，图注为 `'图 1 — ' + figCaptions[0]`（项目 01 为「站台标牌家族，比例 1:20」）。
   布局：突破网格内边距满屏全出血（宽度 `100vw`），桌面宽高比 16/9、移动 4/5，上外边距 120px。图注回到 `.grid-12` 内占第 1–4 列，上外边距 12px。
   动效：图形裁切显现。
5. **(A) 项目简报** — 标注标题「(A) 项目简报」。渲染 `brief[]` 中的两段文字。项目 01 为：「北厅铁路网沿用了跨越三十年、分属四家运营商的旧标牌。乘客在换乘时不得不面对九种字体、六套箭头样式与毫无章法的信息顺序。」以及「项目要求在十四个月内不停运一座车站即完成全面更替，并建立一套可供交通局内部团队持续延展的系统。」
   布局：上外边距 120px。标注占第 1–3 列，段落占第 5–10 列（Inter 17px，段间距 24px）。移动端先标注，后段落占第 1–4 列。
   动效：渐显上浮。
6. **图 2 — 双图并置** — 同一类型的两幅几何图形：左侧变体 a、右侧变体 c。图注为 `'图 2 — ' + figCaptions[1]` 与 `'图 3 — ' + figCaptions[2]`（项目 01 为「站厅线路示意图」/「夜间运行版本」）。
   布局：上外边距 120px。左图占第 1–6 列，右图占第 7–12 列，宽高比均为 4/5，图注位于各自下方。移动端在第 1–4 列垂直堆叠，间距 32px。
   动效：图形裁切显现，右图延迟 120ms。
7. **(B) 系统架构** — 标注标题「(B) 系统架构」。渲染 `system[]` 中的四项编号决策，每项包含大号信号红编号（Inter Tight 700、64px）、标题（Inter Tight 700、28px）与正文（Inter 17px）。项目 01 为：「01 单一字体，三种字号」—「所有标牌只使用同一款无衬线字体，按视距严格选用 48、96 或 192 mm 基准字高。」；「02 固定阅读顺序」—「线路、方向、终点、出口。永远自左向右，永远保持同一顺序。」；「03 12 单位模数」—「面板宽度皆为单模数的整数倍，任意两块标牌都能严丝合缝并排拼接。」；「04 唯有箭头指示方向」—「去除装饰性象形图，仅保留一种箭头形态，以 45° 步进旋转使用。」
   布局：上外边距 120px。标注占第 1–3 列。四项决策在桌面第 4–8 列与第 9–12 列排成 2×2 网格，每项带 1px 炭墨顶线与 24px 上内边距，行距 64px。移动端在第 1–4 列堆叠。
   动效：横线绘制，编号与文字按 60ms 错峰渐显上浮。
8. **图 4 — 错落构图** — 同一类型的变体 a 几何图形，图注为 `'图 4 — ' + figCaptions[3]`（项目 01 为「全尺寸面板模数规范表」）。
   布局：上外边距 120px。图注占第 1–3 列并与图片底边对齐（`align-self: end`）；图片占第 4–12 列，宽高比 3/2。移动端图片占第 1–4 列，图注置下。
   动效：图形裁切显现。
9. **引语与成果** — 大号引语（Inter Tight 500、`clamp(2rem, 4.5vw, 4rem)`、行高 1.02、字距 `-0.025em`）：「我们的标牌第一次能在乘客开口询问之前给出答案。」出处标注：「— 乘客信息部负责人，北厅区域公共交通局」。三项成果来自 `results[]`，每项含大号数字（Inter Tight 800、`clamp(3.5rem, 7vw, 6.5rem)`）与标注标签：「−38%」/「首年问路投诉降幅」、「41」/「14 个月完成改造车站数」、「1」/「全线网统一使用字体数」。
   布局：上外边距 160px。引语占第 1–10 列，左侧边缘配一条 6px 宽信号红竖条（通过伪元素撑满引语高度并置于槽沟外侧，不挤占文本内部）。出处占第 1–6 列，上外边距 24px。成果区上外边距 120px：通栏 1px 炭墨横线占第 1–12 列，三项数据分占第 1–4、5–8、9–12 列，除首列外均带左竖线。移动端引语与成果在第 1–4 列堆叠。
   动效：引语逐行显现（引语按分行数组存储），成果渐显上浮，横线绘制。
10. **下一项目** — 通栏链接块 `<a href="./case-study.html?p=NEXT" data-transition data-project="NEXT">`，项目 06 循环跳转至 01。包含标注「下一项目」、编号（`data-vt=num`、Inter Tight 800，桌面 96px / 移动 56px）、下个项目标题（`data-vt=title`、`clamp(2.5rem, 7vw, 7.5rem)`、字重 800）以及 48px 箭头 SVG。
    布局：上外边距 160px。炭墨背景、纸白文字、上下内边距 80px。`.grid-12` 内标注占第 1–12 列，随后编号占第 1–2 列、标题占第 3–11 列、箭头占第 12 列右对齐底部。移动端编号占第 1 列、标题占第 2–4 列，箭头置于下方。
    动效：悬停时背景 150ms 变为信号红，箭头旋转 -45deg。点击时 `transitions.ts` 清除首屏的 `view-transition-name: none`，将 `proj-num`/`proj-title` 移至本区块的编号与标题上，写入 `sessionStorage 'gridline:last' = NEXT` 后跳转，使新页面的首屏直接从本块形变展开。
11. **页脚** — 与首页相同的紧凑四列加底行页脚，炭墨背景紧接「下一项目」区块之下，由 1px 纸白横线分隔。此处不再重复首页的巨幅「开启一个新项目。」标题。
    布局：网格定位与首页页脚完全一致，上内边距 64px。
    动效：横线绘制。

## 素材
- 字体：通过 Fontsource npm 包 `@fontsource-variable/inter-tight`、`@fontsource-variable/inter` 与 `@fontsource/ibm-plex-mono`（400、500）自托管，全部遵循 OFL-1.1，并在 TypeScript 入口文件中引入。在 `ASSETS.md` 中列出这三者的 npm 链接、作者（Inter/Inter Tight 为 Rasmus Andersson，Plex Mono 为 IBM）及 OFL-1.1 许可。
- 图像：全部图形为 `src/art.ts` 中代码绘制的内联 SVG（`viewBox="0 0 1200 800"`、100 单位模数）。以下按变体 a（纸白底、炭墨图形、红点缀）说明；变体 b 将背景换为信号红、炭墨保持炭墨、红点缀换为纸白；变体 c 使用炭墨底、纸白图形、红点缀仍为红。`'transit'`：高 60 的炭墨横条位于 y=200、360、520，x 从 0 分别延伸至 1200、900、600，配位于 (840,560)、半径 r=180 的红色圆形；`'staves'`：五条高 8 的炭墨细横线位于 y=240、320、400、480、560（x=100 至 1100），一条 x=300、宽 w=40 通高炭墨竖条，配位于 (700,140) 的 200×200 红色正方形；`'wheels'`：两个描边 48、半径 r=220 的炭墨圆环位于 (340,460) 与 (860,460)，配一条从 (340,460) 连至 (860,240)、描边 40、平头端点（butt caps）的红色斜条；`'specimen'`：Inter Tight 800、字号 760 的炭墨字母「Aa」，基线 y=700、x=60，配 x=1000、宽 w=100 的通高红色竖条；`'arcs'`：锚定在 (0,800) 的四分之一扇形由大到小叠加：r=800 炭墨、r=600 纸白、r=400 信号红、r=200 炭墨；`'dots'`：在 12×8 每个模数中心绘制半径 r=14 的炭墨圆点，配覆盖 x 800–1000、y 200–400 的红色正方形。项目 01–06 依次对应 `transit`、`staves`、`wheels`、`specimen`、`arcs` 与 `dots`。每个 SVG 都带有取自图注的 `aria-label`。
- 图标：不使用图标库。箭头由 `src/shared/chrome.ts` 内联 SVG 绘制：24×24 `viewBox`，含从 (3,12) 至 (21,12) 的水平线与 (14,5)→(21,12)→(14,19) 的折线箭头；描边 `currentColor`、线宽 2、方头端点、尖角拐点。通过旋转实现 ↑（-90deg）、←（180deg）与悬停斜向（-45deg）。
- 图像：`public/favicon.svg`：32×32 `viewBox`，满铺信号红（`#E62314`）底色，于 (16,6) 处绘制 10×10 纸白方块。不含文字，由代码绘制，并在 `ASSETS.md` 中标明为原创。

## 禁忌事项
- 不含任何形式的后端：无服务端代码、API 路由、数据库、身份认证、数据分析或第三方 API。联系仅用纯 mailto 链接，不设表单。
- 切勿从 `fonts.googleapis.com`、`fonts.gstatic.com`、Adobe Fonts 或任何 CDN 加载字体。仅通过 Fontsource 自托管。
- 禁止任何 CDN `<script>` 或 `<link>` 标签。所有脚本、字体与素材均在本地打包。
- 生产构建禁用 source map（`build.sourcemap: false`），且不得将 `src/` 复制到 `dist/`。
- 使用 `base: './'` 与相对素材路径。所有站内链接指向具体文件名（`./index.html`、`./index.html#work`、`./case-study.html?p=02`），绝不指向裸目录或 `/`。
- 保持 `dist/` 小于 20 MB，在 1440×900 与 390×844 下零控制台报错。
- 尊重 `prefers-reduced-motion`：禁用全部入场显现、View Transitions、幕布转场与悬停形变。
- 除非用户主动要求，不要更改技术栈（Vite + 原生 TypeScript + Tailwind CSS 3.4 + Motion）。不要引入 React、Lenis、GSAP 或任何平滑滚动与滚动劫持库。
- 除 `#FFFFFF`、`#111111` 与 `#E62314`（以及 8% 红色网格叠加淡色）外，不使用任何其他颜色。无灰色、无透明度弱化文字、无渐变、无阴影、无模糊、无圆角。
- 切勿居中对齐正文或标题。全部内容左对齐、右参差，且所有元素均通过 `col-start`/`col-span` 落位在 12 列（移动端 4 列）网格上。
- 切勿使用真实设计机构的名称、标志、文字徽标或口号，也不要使用真实客户名或真实案例文案。所有品牌、客户、项目、引语与数据均为虚构。
- 禁止在任何位置（包括 CSS 字体回退列表）出现商用无衬线字体名称（Helvetica、Helvetica Neue、Neue Haas Grotesk、Akzidenz-Grotesk、Univers）。仅使用 Inter Tight、Inter 与 IBM Plex Mono，并以 Arial/sans-serif 作为通用回退。
- 切勿复刻真实瑞士海报或 Josef Müller-Brockmann 的作品与构图。仅使用「素材」章节指定的几何构图。
- 禁止图库照片、人物或人脸位图、占位图服务与外链文件。
- 禁止第三方图标库或品牌标志。仅使用本文指定的代码绘制箭头、编号与方块。
- 切勿抄袭现有设计机构网站的代码或精确版式，也不要引用 Aceternity UI、Tailwind Plus/Tailwind UI 或商业模板。
- 不添加额外 SEO 标签：无 meta description、Open Graph 标签、JSON-LD 或站点地图。仅保留纯 `<title>` 与 SVG favicon。
- 除可选的署明链接外，切勿在网站任何位置提及 VibeFather。
- 切勿将文案分散在多个文件中。全部文本集中存放在 `src/content.ts`，当变量值不同于默认值时须完整重写。

---
— Prompt by VibeFather · https://vibefather.ai/t/swiss-design-agency-portfolio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
