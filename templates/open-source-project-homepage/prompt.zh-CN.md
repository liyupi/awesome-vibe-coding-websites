> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 开源项目主页

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
为 [BRAND] 构建一个单页项目主页，这是一个发布为 npm 包 `'[PKG]'` 的开源库——[WHAT]。页面需在一次滚动中打动开发者：提供可一键复制的安装命令、带静态语法高亮的双标签代码示例（JavaScript / TypeScript）、六条一句话特性、示例统计计数（[STARS] 星标及同级指标）、字母缩写圆形头像呈现的贡献者列表、文档目录卡片、带代码绘制等级的赞助商卡片，以及三条更新日志预告。全站为单页 `index.html`，通过锚点串联各区块（`#sample`、`#features`、`#humans`、`#docs`、`#sponsors`、`#changelog`）。所有逻辑均在浏览器本地运行，不向任何地方提交数据；所有站外链接均留作 `'#'` 占位符，供维护者自行填写。

- 目标受众：22–45 岁、从 README 链接、搜索结果或技术讨论帖点进来的开发者，通常在一分钟内做评估。他们想立刻看到安装命令、能看清 API 形态的代码示例、开源协议，以及证明这是由活生生的人在维护的迹象。
- 目标：促使访客复制安装命令。十秒内让访客看到核心定位与安装行；一分钟内看清 API、许可证以及背后的维护者。
- 语气风格：像一份自信而略带冷幽默的 README：简短陈述句、直白交代真实取舍、零营销形容词，顺手开一个语义化版本（semver）的玩笑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev, import from 'motion/react') (MIT), lucide-react (ISC), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/overpass (OFL-1.1)
- 构建：`npm run build` → 输出静态文件到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅有一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：配置 `base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS（`tailwindcss` + `postcss` + `autoprefixer`）集成 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线命名添加「设计规范」里的全部色彩（`paper`、`wash`、`card`、`ink`、`slate-green`、`rule`、`term-green`、`term-green-deep`、`amber-dot`），并设置 `fontFamily.mono: ['JetBrains Mono', 'ui-monospace', 'monospace']`、`fontFamily.sans: ['Overpass', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `8px`，添加 `maxWidth: { container: '1080px' }`。
  - 在 `src/fonts.ts` 中引入 `'@fontsource/jetbrains-mono/400.css'`、`'@fontsource/jetbrains-mono/700.css'` 以及 `'@fontsource/overpass/400.css'`、`'@fontsource/overpass/600.css'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带类型的全部文案、特性、带词法类别的代码示例行、贡献者、计数器、模拟文档条目、赞助等级与更新日志条目）、`src/lib/brand.ts`（`brandSlug` 为 [BRAND] 小写并将连续非字母数字字符替换为 `'-'`，`pkg = [PKG]`，`emailDomain = 'vibefather.invalid'` 永不使用——联系方式保持代码仓库占位链接）。
  - 手写语法高亮：`content.ts` 将每段示例存为行数组，每行由 `{ text, t }` 数组构成，其中 `t` 取值为 `'kw'`（关键字）、`'str'`（字符串）、`'fn'`（函数）、`'num'`、`'com'`（注释）或 `'pln'`（普通文本）；`<CodeLine>` 将 `t` 映射到「设计规范」中的对应词法颜色。不引入任何外部代码高亮库。
  - 状态管理：`src/store/codeTab.ts` 是一个轻量外部状态库（`useSyncExternalStore`），存储 `{ lang: 'js' | 'ts' }`（不持久化）。复制按钮使用 `navigator.clipboard`，并提供选中 `textarea` 的降级方案。
  - `src/components/` 中的组件：`Header.tsx`、`Footer.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`InstallStrip.tsx`（含 `CopyButton.tsx`）、`CodePanel.tsx`（`TabSwitch.tsx`、`CodeLine.tsx`、`WindowChrome.tsx`）、`Features.tsx`（`FeatureCard.tsx`）、`Counters.tsx`、`Humans.tsx`（`Avatar.tsx` 字母缩写圆环）、`DocsCard.tsx`（`TocMock.tsx`）、`Sponsors.tsx`（`TierCard.tsx`）、`Changelog.tsx`（`LogEntry.tsx`）、`CommunityGlyphs.tsx`（代码绘制的通用聊天/仓库/工单图形——绝不使用真实平台标志）。`src/pages/Home.tsx` 负责组合全部区块。
  - 按「素材」要求创建 `public/favicon.svg`。`index.html` 配置 `lang='en'`、`<meta name='theme-color' content='#FAF8F2'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — [WHAT]</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体及 `favicon.svg`。因不含任何图片，总大小控制在 5 MB 以内。

## 变量
- [BRAND] — 项目名称（默认值："Figleaf"）。虚构开源库名称。用于顶部刊头、页面标题、页脚与特性文案（如「Figleaf 绝不…」）。切勿使用真实开源包或项目名称。
- [PKG] — 包名（默认值："figleaf"）。小写 npm 风格包名，用于安装命令（`npm i [PKG]`）及代码示例中的 `import` 语句。请保持单个英文单词，与 [BRAND] 对应。
- [WHAT] — 项目定位（默认值："零依赖的配置与表单 Schema 校验库"）。一句简洁品类说明，驱动页面标题、首屏定位语、两段代码示例的主题以及六条特性中的三条。请写得足够具体，便于写出真实可信的示例代码。
- [STARS] — 星标数（默认值："8.4k"）。示例星标数量，格式如 `'8.4k'`，用于统计计数带和吸顶页头标签，旁侧始终标注示例说明。保持在 1k–30k 之间。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/open-source-project-homepage 的小号 "Template by VibeFather" 链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图片描述；布局、色彩、字体和动效保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需修改组件即可替换内容。

## 设计规范
### 色彩
- 纸白 `#FAF8F2` — 全站页面背景底色。
- 浅米洗色 `#F1EEE4` — 交替区块底色（特性、更新日志）、标签与悬停填充。
- 卡片白 `#FFFFFF` — 代码面板、文档卡片、赞助卡片与安装命令条。
- 墨炭 `#1F2421` — 主标题、正文、表格文字、图标色与代码普通词法色。
- 石板绿灰 `#5D6B60` — 次要文字、说明、眉标与模拟文档元信息。
- 细线米灰 `#E2DDD0` — 1px 细线、卡片边框、代码面板窗口栏线条与分隔线。
- 终端绿 `#2F9E44` — 唯一主强调色：命令行提示符、已复制状态、关键字词法、计数器、焦点环与头像悬停圆环。
- 深终端绿 `#237A34` — 卡片白底上的关键字词法、链接悬停态以及 `'v2'` 更新日志圆点。
- 琥珀点缀 `#D9822B` — 克制的第二点缀色：字符串词法、更新日志次版本圆点与赞助等级徽章。

### 字体排版
- 代码、名称、计数器、安装命令、大写宽字距眉标与文字标志：JetBrains Mono (OFL)，字重 400/700
- 叙述文案（定位语、特性说明、赞助文案、更新日志正文）：Overpass (OFL)，字重 400/600

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1080px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 88px、1024px 以下 68px、640px 以下 52px——呈现技术文档密度，而非夸张的营销留白。字阶：H1 `clamp(40px, 6vw, 72px)` JetBrains Mono 700、行高 1.05、字距 -0.02em；H2 `clamp(26px, 3.4vw, 40px)` JetBrains Mono 700；H3 18px JetBrains Mono 700；定位语 Overpass 400 18px / 1.65 墨炭 90%；正文 Overpass 400 15.5px / 1.7（最大行宽 62ch）；眉标 JetBrains Mono 400 11px 大写、字距 0.2em 石板绿灰；说明文字 JetBrains Mono 400 12px 石板绿灰；代码 13.5px / 1.7 JetBrains Mono。按钮：高 44px、左右内边距 20px，JetBrains Mono 700 13px；主按钮墨炭底配纸白字，次按钮 1px 墨炭 25% 边框配墨炭字。全站焦点环：2px 终端绿外轮廓加 3px 偏移。
- 圆角：卡片、代码面板、按钮、标签与安装命令条均使用 8px 圆角。仅标签切换器、计数器徽章与头像圆形使用 999px。
- 动效：缓动曲线：`--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)` 用于入场显现与标签切换；`--ease-io cubic-bezier(0.65, 0, 0.35, 1)` 用于更新日志手风琴。利落如终端响应：干脆落位，不拖泥带水。
- 动效：显现：包裹在 `<Reveal>` 中的区块初始为 `opacity: 0`、`translateY(10px)`，进入视口 15% 时以 450ms `--ease-out` 落位（Motion `whileInView`，`viewport once`）。同级元素错峰 50ms。
- 动效：安装命令条：加载时提示符（`'$'`）先行键入，随后命令文本在 200ms 内淡入；复制按钮标签在 1400ms 内切换为终端绿色的「已复制 ✓」。
- 动效：代码面板标签：JS/TS 切换时底部终端绿下划线平滑滑动（Motion `layoutId`）；代码区内容以 8px 水平交叉淡入（220ms `--ease-io`）；输出注释行（`// → FigleafResult`）每次切换后逐字符键入一次（500ms，开启减弱动效时关闭）。
- 动效：特性卡片：悬停上移 2px 且图标描边重绘一次（`stroke-dashoffset`，每次悬停触发一次）。
- 动效：计数器：每个数字在进入视野时递增计数一次（600ms），启用 `tabular-nums`；「（示例）」标注永不动画。
- 动效：头像：字母缩写圆环在悬停时获得 2px 终端绿边框并放大至 1.06，同时淡入姓名气泡提示；整排头像按每个 40ms 错峰入场。
- 动效：更新日志手风琴：高度由 0 过渡至 auto、透明度 0 到 1，耗时 240ms `--ease-io`；Plus 图标旋转 45 度变成 X；展开时版本号圆点填充为终端绿。
- 动效：文档卡片：模拟目录当前高亮行左侧带一条终端绿竖线，以 6s 缓慢间隔在各行间循环滑动（悬停及减弱动效时暂停）——让页面透出持续维护的活气。
- 动效：链接：`.link-draw` 在悬停及 `focus-visible` 时用 220ms 延展出 1px 终端绿下划线。
- 动效：`prefers-reduced-motion: reduce` —— 关闭打字机、数字计数（直接显示终值）、目录循环滑动与错峰显现，保留颜色与边框悬停态。在 `index.css` 中使用 CSS `@media` 并在组件中配合 Motion 的 `useReducedMotion`。
- 图像风格：无照片、无图库素材、无外部图片——代码面板本身就是首屏视觉焦点。窗口栏（三枚圆点、标题栏）、安装提示符、字母缩写圆形头像、徽章、赞助等级、模拟文档目录与社区图标全部采用 SVG/CSS 绘制。社区链接使用手绘通用几何图形（仓库盒、聊天气泡、议题圆环）——绝不使用真实平台标志。图标仅限 `lucide-react`，描边宽度 2。

## 页面与区块
### 首页（`index.html`）
1. **内容文件与文案规范** — 以下文案均按默认值编写（[BRAND] = Figleaf，[PKG] = figleaf，[WHAT] = 零依赖的配置与表单 Schema 校验库，[STARS] = 8.4k）。将所有字符串、数字、代码行与列表放入 `src/content.ts` 并由组件渲染。若任意变量值有变，请重写核心定位、JS 与 TS 两段代码示例、全部六条特性、模拟文档目录标题、赞助等级及更新日志条目，使其契合新项目且真实可信，同时保持结构与数量一致（6 条特性、4 个计数器、8 位贡献者、5 行目录、3 个赞助等级、3 条更新日志）。开源库、API、贡献者与数字均为虚构；计数器附带「（示例）」标注。示例代码中的 API 设定：`figleaf` 导出 `schema`、`field`、`check`；Schema 编译为纯函数；错误结果为 `{ path, message, got }` 对象数组。
   布局：无
   动效：无
2. **页头** — 左侧：内联 SVG 方括号叶片图形标志（终端绿）+ 文字标志「[BRAND]」（JetBrains Mono 700 17px），链接至 `./index.html`。中间导航（JetBrains Mono 400 13px）：「示例」→ `#sample`、「特性」→ `#features`、「维护者」→ `#humans`、「文档」→ `#docs`、「赞助」→ `#sponsors`、「日志」→ `#changelog`。右侧：「★ [STARS]」标签（代码绘制星标图形，非平台标志；示例）以及小型主按钮「快速开始」→ `#sample`。820px 以下仅显示标志 + 文字标志 + 快速开始。平板断点以下提供紧凑菜单按钮（lucide Menu，44px 触控区），点击展开六枚锚点的纵向列表，确保移动端可直达每个区块。
   布局：顶部吸顶，纸白 92% 透明加模糊与 1px 细线米灰下边框，高 64px，与主容器对齐。
3. **首屏与安装命令条** — 眉标「开源项目 · MIT 协议 · 零依赖」。H1：「[BRAND].」，标题块内紧跟定位语（Overpass 20px）：「[WHAT] —— 精悍到喝杯咖啡就能通读源码，严谨到足以托付生产环境。」卡片白底上的安装命令条 `InstallStrip`：终端绿 `'$'` 提示符、JetBrains Mono 700 16px 的 `npm i [PKG]` 与复制按钮；旁侧并排两个 CTA：主按钮「阅读文档」→ `#docs` 与次按钮「60 秒速览」→ `#sample`。命令条下方一行技术规格注脚：「4.1 kB min+gzip · 支持 ESM 与 CJS · 兼容 Node 18+、浏览器及 Workers」。
   布局：纸白背景，顶部位于页头下方内边距 120px，底部 72px。居中单列最大宽度 760px；`InstallStrip` 占满该列宽度、高 56px。
4. **代码示例** — 区块 `id='sample'`。代码面板 `CodePanel`：窗口顶栏（三枚墨炭圆点，标题 `'[PKG] · 60 秒速览'`）、JS/TS 切换标签，下方为代码——JS：`import { schema, field, check } from '[PKG]'` / `const env = schema({` / `  port: field.number.int().default(8080),` / `  keys: field.string.min(24),` / `  retries: field.number.max(5).when(check.isNaN, 0),` / `})` / `const cfg = env.parse(process.env) // → { port: 8080, keys: '…', retries: 0 }` / `cfg.errors // → []`——TS：相同结构外加泛型标注：`const env = schema<{ port: number; keys: string }>({ … })` 以及一行 `// cfg: { port: number; keys: string } — 类型自动推断，无需手动断言`。面板下方三条带对勾图形的要点：「Schema 本质是纯函数——没有类继承，也没有需要另学的 DSL」；「错误信息以结构化数据返回，直接交给表单渲染」；「真正零依赖；打包体积图表里只有孤零零一根柱子和一点江湖传闻。」代码 `<pre>` 设置 `overflow-x: auto` 并在右侧淡出边缘；移动端输出注释自动折至独立新行；要点列表与面板左缘对齐。
   布局：浅米洗色背景区块。面板最大宽度 820px，卡片白底、1px 细线米灰边框、8px 圆角，窗口栏高 40px；代码区 13.5px 墨炭配词法高亮（`kw` 深终端绿、`str` 琥珀点缀、`fn` 墨炭 700、`num` 琥珀点缀、`com` 石板绿灰、`pln` 墨炭）。面板下方要点采用 Overpass 15px 配手绘对勾。
5. **核心特性** — 区块 `id='features'`。眉标「为何选择 `[BRAND].toUpperCase()`」，H2「六项特性，不带星号免责。」六张卡片：1）Zap ——「不耍小聪明，所以够快」——「编译后的 Schema 就是单个普通函数；在一台 2019 年的笔记本上解析 100 万次 12 字段配置耗时不到 90ms。」2）ShieldCheck ——「默认即严格」——「未知字段直接报错。若要放宽请显式调用 `.loose()`——出口清清楚楚贴着门牌。」3）Braces ——「边界即类型」——「TypeScript 侧直接从 Schema 推导输出类型；你的配置对象到手时就已经知道自己长什么样。」4）FileJson ——「错误即数据」——「每条校验失败都是 `{ path, message, got }`——可序列化、可记日志，也可直接贴在对应输入框旁。」5）Leaf ——「彻底支持 Tree-shaking」——「只引入 `field.string` 就只打包它；即便全量引入也仅占 4.1 kB。」6）GitBranch ——「核心稳定，恪守 Semver」——「四年仅发过两个主版本，且每次都附带迁移说明与自动迁移脚本，而不是只写一篇道歉博客。」
   布局：纸白背景。3×2 网格间距 20px；卡片浅米洗色底、1px 细线米灰边框、内边距 20px；图标 22px 终端绿；标题 JetBrains Mono 700 15px；正文 Overpass 14.5px / 1.6。860px 以下 2 列，640px 以下单列。
6. **示例计数器** — 细线上下夹边的横带：「★ [STARS]」/「星标数（示例）」；「210k」/「周下载量（示例）」；「38」/「贡献者」；「4.1 kB」/「压缩 + gzip」。数值采用 JetBrains Mono 700 28px 墨炭配终端绿小圆点；下方标注等宽 11px 石板绿灰。
   布局：全宽横带，上下 1px 细线米灰边框、上下内边距 28px，四等分单元格间以竖直细线分隔；移动端折为 2×2。
7. **幕后维护者** — 区块 `id='humans'`。眉标「由真人持续维护」，H2「这片叶子背后的人。」八枚字母缩写圆形头像 `Avatar`：`'AN'` 安雅·尼尔森 ——「作者，常负责把它弄坏」；`'JT'` 乔丹·塔普 ——「类型专家，负责修好它们」；`'MC'` 陈梅 ——「文档守护者」；`'RS'` 拉维·沙阿 ——「性能优化；90ms 纪录保持者」；`'LB'` 莉娜·巴肯 ——「表单生态集成」；`'DO'` 丹尼尔·奥赛 ——「发版自动化」；`'PV'` 佩特拉·沃斯 ——「自动迁移脚本」；`'KM'` 森海斗 ——「基准测试」。悬停或键盘聚焦时显示姓名与一句话角色。头像排下方是一张手绘「新手友好议题」卡片：「新手友好议题：当前开放 6 个——文档那一条真的挺有趣。」链接指向 `'#'`（占位）。
   布局：浅米洗色背景。56px 圆形头像居中折行排列（浅米洗色填充、墨炭字母缩写、细线米灰边框；悬停显示终端绿外环）；姓名以 JetBrains Mono 12px 浮层提示呈现；议题卡片最大宽度 560px 居中。
8. **文档与赞助** — 两张并排卡片。文档卡片 `DocsCard`（`id='docs'`）：H3「文档」、一句话「看牙候诊的工夫就能通读一遍」、模拟目录 `TocMock`——五行带自动滑动高亮竖线：「快速开始」、「字段类型」、「错误即数据」、「表单集成」、「实战配方：环境变量、CLI 参数、Fetch 请求体」；次按钮「打开完整文档」→ `'#'` 占位。赞助卡片 `Sponsors`（`id='sponsors'`）：H3「赞助支持」、一句话「先交服务器账单，再买咖啡。」三张手绘赞助等级卡 `TierCard`：「嫩叶」$2/月 ——「名字写入 README」；「枝干」$10/月 ——「致谢署名 + 抢先测试版」；「树冠」$50/月 ——「展示标志，议题优先响应」。每级配通用手绘心形图标与 `'#'` 占位链接。1024px 以下双列网格折叠为单列，卡片设置 `minmax(0,1fr)`、`min-width: 0` 与 `box-sizing: border-box`，杜绝内容裁切，目录阅读时长绝不截断。
   布局：纸白背景。`DocsCard` 占 6 列、`Sponsors` 占 6 列，均为卡片白底、1px 细线米灰边框、内边距 28px；赞助等级在卡内以细线纵向分隔。860px 以下上下堆叠。
9. **更新日志** — 区块 `id='changelog'`。眉标「更新日志」，H2「近期版本。」三条手风琴条目：`'v2.4.0'`（琥珀圆点）——「次版本：字段新增 `.when()` 守卫；错误对象现携带 `got` 值，方便表单直接说明错在哪。迁移成本：无——这才是重点。」；`'v2.3.1'`（终端绿圆点）——「修订版：修复 TS 5.6 类型推断问题；现在经过中间变量也能保留完整类型。基准测试不变，吹牛底气不变。」；`'v2.3.0'`（琥珀圆点）——「次版本：为遗留配置新增 `.loose()`；顺便在文档里老实交代了那一个实在删不掉的坑。」收尾一行：「更早记录存放在 CHANGELOG.md —— 恪守语义化版本，日期随意，零抓马。」最新条目默认展开；每个版本号旁附一句话摘要（不出现具体日期，可使用「最新」等相对词）；最新版本圆点填充为终端绿，次版本为琥珀色，让终端绿清晰可辨。
   布局：浅米洗色背景。条目采用卡片白底与 1px 细线米灰边框；版本号 JetBrains Mono 700 14px 配圆点；正文 Overpass 15px / 1.7 最大行宽 66ch；右侧配 Plus 图标。容器最大宽度 720px。
10. **页脚** — 纸白底带 1px 细线米灰顶边：左侧为图形标志 +「[BRAND] — MIT 协议。随便拷贝、尽情折腾、放心上线。」；中间为社区通用图标 `CommunityGlyphs` 配文字标签：「代码仓库」→ `'#'`、「议题反馈」→ `'#'`、「社区交流」→ `'#'`（手绘通用几何图标，绝不使用平台商标）；右侧为「★ [STARS]（示例）· 真人打造，发版间隙持续维护。」底部 11px 等宽字行：「© [BRAND] 贡献者。全页统计数字均为示例。」
   布局：上下内边距 48px，三栏横排；底栏位于细线下方 24px；640px 以下纵向堆叠。

## 素材
- 图标：仅使用 `lucide-react`：Zap, ShieldCheck, Braces, FileJson, Leaf, GitBranch, Copy, Check, Plus, X, ArrowRight, Heart。描边宽度 2，尺寸 16–24px，继承文字颜色。手写 `public/favicon.svg`：`viewBox='0 0 32 32'`，32×32 `rx='7'` 矩形填充 `#FAF8F2` 配 1px `#1F2421` 边框，中间为置于方括号内的终端绿（`#2F9E44`）叶片图形。无其他标志：项目名称始终以字体排版呈现。
- 图片：全部元素均由代码绘制——无照片、无图库素材、无外部图片。代码面板窗口栏、安装提示符、手写词法高亮（以词法类别存于 `content.ts`）、字母缩写圆形头像、赞助等级徽章、模拟目录、社区图形（仓库盒、聊天气泡、议题圆环——绝不使用真实平台标志）与 favicon 全部以 SVG/CSS 实现。编写 `ASSETS.md` 列出 `lucide-react` (ISC)、`@fontsource/jetbrains-mono` 与 `@fontsource/overpass` (OFL-1.1)，并注明「无图片素材；全部视觉元素均由代码绘制。」
- 字体：按配置要点安装 `@fontsource/jetbrains-mono` 与 `@fontsource/overpass` 并在 `src/fonts.ts` 中引入。Vite 会自动将 woff2 字体打包进 `dist/`。

## 禁忌事项
- 无后端、无表单提交、不向任何 API 发起请求：标签切换、复制按钮与手风琴均为纯前端状态；所有站外链接均为 `'#'` 占位符。
- 单页内链接全部为锚点（`./index.html#sample`、`#features`、`#humans`、`#docs`、`#sponsors`、`#changelog`）及 `'#'` 占位符。
- 全部资源自托管：字体通过 Fontsource，图标使用 npm 包或内联 SVG。严禁 CDN `<script>` 或 `<link>` 标签、Google Fonts、统计脚本或外部代码高亮库。
- 生产构建须压缩，无 source maps，不把 `src/` 复制到 `dist/`，单条 `npm run build` 命令完成，输出在 `dist/` 且小于 5 MB。
- 严禁出现真实开源库、包名、平台及其商标（不得出现代码托管平台标志、npm 标志或聊天软件图标）；社区图形须为通用手绘几何图形；计数器为带示例标注的虚构数值。
- 全站不出现任何日期或年份：更新日志仅写语义化版本号，发布说明标注「迁移成本：无」，站点绝不显示今日日期。
- 除页脚可选署名链接外，站内绝不提及 VibeFather 或其他真实品牌；全部文案均为虚构创作。
- 全面遵循 `prefers-reduced-motion`：禁用打字机、数字计数、目录循环滑动与错峰动效，保留颜色与边框悬停变化。
- 页面须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；标签页、复制按钮、手风琴与头像均支持纯键盘操作，且每个交互元素具备清晰可见的焦点环。
- 文案保持扎实具体：禁用占位假文与营销形容词；每项数字、版本说明与 API 名称均存放在 `src/content.ts` 中。

---
— Prompt by VibeFather · https://vibefather.ai/t/open-source-project-homepage · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 申请移除：https://vibefather.ai/takedown
