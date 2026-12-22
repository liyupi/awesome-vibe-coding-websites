> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 极简开发者作品集

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为常驻 [LOCATION]、专注 [FOCUS] 的 [ROLE] [NAME] 打造单页个人作品集。页面必须真正做到极简：个人简介、四个附带技术栈标签的精选项目、三篇技术文章、三个开源仓库卡片（含示例星标与代码绘制的语言圆点）、带「近况」说明的联系区块，以及可持久化且首次访问遵循系统偏好的明暗主题切换开关。单页结构：`index.html` 包含各个区块（`#projects`、`#writing`、`#oss`、`#contact`）。一切均在浏览器本地运行，不向任何服务端提交数据，所有站外链接均使用 `#` 占位。

- 目标受众：通过链接点进来的工程师与招聘经理，通常会在九十秒内作出判断。他们只看简介、两个项目和近况栏；任何多余装饰都会显得用力过猛。
- 核心目标：赢得一封邮件或一次关注。访客在十秒内看清「是谁、做什么、在哪里」，在两分钟内浏览完代表作品与近期动向。
- 语调风格：直率务实的工程师口吻：短句为主、动词优先，每个区块至多出现一次冷幽默。绝不写「热衷于打造令人愉悦体验的工匠」之类的空话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/ibm-plex-mono (OFL-1.1)、@fontsource/schibsted-grotesk (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅保留一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 配置 Tailwind 3.4，启用 `darkMode: 'class'`，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线命名加入「设计规范」中的所有颜色（`paper-light`、`surface-dark`、`ink`、`ink-soft`、`rule`、`accent`、`accent-deep`、`faint`），并配置 `fontFamily`：`mono: ['IBM Plex Mono', 'ui-monospace', 'monospace']`、`sans: ['Schibsted Grotesk', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `6px`，并新增 `maxWidth: { column: '640px' }`——作品集应当是克制的窄栏阅读体验。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/ibm-plex-mono/400.css'`、`'@fontsource/ibm-plex-mono/600.css'`、`'@fontsource/schibsted-grotesk/400.css'`与 `'@fontsource/schibsted-grotesk/500.css'`；在入口文件中引入 `src/fonts.ts` 和 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型定义的全部文案、项目、文章、仓库、技术栈标签、近况行与链接）、`src/lib/brand.ts`（`personSlug` 为将 [NAME] 转为小写并把连续非字母数字字符替换为 `'-'` 所得，若为中文名则提供对应的拉丁拼音 slug；`emailDomain` 为去除连字符后的 `personSlug + '.dev'`）、`src/lib/theme.ts`（`getTheme()` 读取已存储的 `'light'|'dark'` 或回退至 `matchMedia`；`applyTheme` 切换 `document.documentElement.classList` 上的 `'dark'` 并更新 `meta theme-color`）。
  - 状态管理：`src/store/theme.ts` 是基于 `src/lib/theme.ts` 的轻量外部 store（使用 `useSyncExternalStore`）；切换开关负责翻转状态并持久化至 `localStorage` 键 `'theme'`。
  - `src/components/` 下的组件：`ThemeToggle.tsx`（Sun/Moon 图标 300ms 旋转交叉淡入淡出）、`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Intro.tsx`、`Projects.tsx`（含 `ProjectRow.tsx` 与 `TagList.tsx`）、`Writing.tsx`（`PostRow.tsx`）、`OpenSource.tsx`（`RepoCard.tsx`、`LangDot.tsx`）、`Now.tsx`、`Footer.tsx`。由 `src/pages/Home.tsx` 组合呈现。
  - 按「素材」章节要求编写 `public/favicon.svg`。`index.html`：设置 `<meta name='theme-color' content='#FBFAF7' id='theme-meta'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[NAME] — [ROLE]</title>`。在 `index.html` 的 `<head>` 中加入一小段内联脚本（读取 `localStorage` `'theme'` || `matchMedia`，在 `<html>` 上切换 `'dark'` 类名），在首次绘制前应用主题以避免闪屏。
  - 按「素材」章节要求在项目根目录撰写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、`woff2` 字体、`favicon.svg` 以及两张照片。总体积控制在 5 MB 以内。

## 变量
- [NAME] — 姓名（默认：「林诺尔」）。开发者的名字，用于简介、页面标题、页脚、邮箱（`hi@` + `personSlug` + `.dev`）以及顶部报头。必须为虚构人物。
- [ROLE] — 职位（默认：「后端工程师」）。主标题专业方向，用于页面标题、简介副行及某一项项目背景中。保持为单一真实职衔，不堆砌复合热词。
- [FOCUS] — 专攻领域（默认：「数据库与开发者工具」）。概括专攻方向的短语，驱动简介第二句、四个项目中的两个以及全部三个开源仓库。保持为真实技术领域。
- [LOCATION] — 所在地（默认：「加拿大多伦多」）。城市与国家，用于简介的可合作状态行与页脚。可使用真实地名，但雇主保持虚构。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/minimal-developer-portfolio（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写每一个标题、段落、标签与配图描述——保持相同的篇幅、语调与结构。布局、色彩、排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 浅纸白 `#FBFAF7` — 浅色模式页面背景。
- 暗岩黑 `#121212` — 深色模式页面背景（主推设计）。
- 墨色 `#17181A` — 浅色模式正文；深色模式表面使用微抬的 `#1A1A1C` 卡片层次替代生硬边框。
- 柔墨 `#55575C` — 浅色模式次要文字；深色模式下为 `#A8A9AD`——同一 Token 对应双套取值。
- 细线灰 `#E8E6E0` — 浅色模式细分割线与标签边框；深色模式下为 `#2A2A2D`。
- 强调橙 `#E8590C` — 两套主题共用的唯一强调色：链接、主题开关、技术栈圆点、仓库语言圆点、焦点环及简介中的光标符。
- 深强调橙 `#C74A08` — 两套主题下的链接悬停与按压态。
- 微灰底 `#F1EFEA` — 浅色模式悬停填充色；深色模式下为 `#1E1E20`。

### 排版
- 等宽字体（姓名、大写区块标签、技术栈标签、仓库数据、可合作状态行、终端光标、页脚）：IBM Plex Mono (OFL)，字重 400/600
- 无衬线字体（简介、项目说明、文章摘要、仓库简介、近况行）：Schibsted Grotesk (OFL)，字重 400/500

### 布局与动效
- 间距：8px 基准单位。单栏最大宽度 640px，居中排布，左右内边距桌面端 32px、640px 以下 20px——纯窄单栏，不用多列网格。区块垂直间距桌面端 88px、640px 以下 64px。字阶：姓名 `clamp(40px, 7vw, 64px)` IBM Plex Mono 600，行高 1.05；区块标签 mono 600 12px 全大写字距 `0.18em` 且后接强调色细线；项目标题 sans 500 20px；简介 sans 400 17px / 1.75（最大宽 `58ch`）；正文 15.5px / 1.7；技术标签 mono 400 12px 配 6px 圆点；图注 mono 12px 柔墨色。全页唯一按钮是主题切换键（36px 方形）；联系方式均为纯文字链接。全局焦点环：2px 强调色外框配 3px 偏移。
- 圆角：仓库卡片、标签胶囊与主题切换按钮为 6px，其余元素一律直角——由极细分割线建立结构。
- 动效：缓动函数 `--ease-out: cubic-bezier(0.22, 0.61, 0.36, 1)`。在视觉与节奏上双重克制：耗时 200–400ms、位移微小，除光标闪烁外没有任何循环动画。
- 动效：主题切换：图标旋转 180deg 并在 300ms 内实现 Sun/Moon 交叉淡入淡出；配色通过 CSS 自定义属性在 220ms 内平滑过渡（不做布局动画）；`meta theme-color` 即时更新。
- 动效：简介区：姓名单次上浮 12px；状态行末尾的等宽光标以 1.2s 步进节奏循环闪烁（开启减少动态效果时关闭）。
- 动效：滚动显现：包裹在 `<Reveal>` 中的行从 `opacity: 0`、`translateY(8px)` 开始，进入视口 20% 时在 400ms 内按 `--ease-out` 落定（Motion `whileInView`，`viewport once`）。相邻项错开 40ms——几乎不易察觉，恰好契合极简气质。
- 动效：项目行：悬停时标题右缩进 4px，`ArrowUpRight` 图标轻移 2px，技术栈圆点微亮。
- 动效：开源卡片：悬停时上浮 2px，星标数字在强调色下轻跳一次；语言圆点柔和脉动一次（`scale 1→1.15→1`，800ms，仅一次）。
- 动效：文字链接：`.link-draw` 在悬停与 `focus-visible` 时用 220ms 横向展开 1px 强调色下划线。
- 动效：`prefers-reduced-motion: reduce`——关闭光标闪烁、取消一切过渡（主题即时切换）、所有显现元素直接处于静止态。在 `index.css` 中配合 CSS `@media` 与组件内 Motion 的 `useReducedMotion` 共同实现。
- 图像风格：全站仅使用两张模板摄影图，不增设其他图片：（1）`portrait-noor.webp`——一张虚构开发者的低调专业肖像（柔和窗光、深色中性背景、沉静自信），在简介区裁切为 88px 圆形展示，作为供用户替换为本人照片的占位头像；（2）`night-desk.webp`——一张充满氛围感的深夜居家书桌宽幅照片：两台泛着终端绿光的显示器、机械键盘、支架上的头戴耳机、一盏台灯——作为开发者气质的视觉锚点置于「精选项目」与「技术写作」之间。两张图均为 0px 直角外框并带极细深色边框；深色主题下夜景图自动降至 85% 亮度。其余所有视觉元素均以代码绘制（终端符号、语言圆点、主题图标、仓库卡片）。图标仅使用 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 个人作品集（`index.html`）
1. **内容文件与文案规范** — 下文所有示例文案均按默认值编写（[NAME] = 林诺尔，[ROLE] = 后端工程师，[FOCUS] = 数据库与开发者工具，[LOCATION] = 加拿大多伦多）。将每一条文案、标签与列表存入 `src/content.ts` 并从中渲染。若任意变量取值变更，请同步重写个人简介、全部项目描述、文章标题/摘要、开源仓库简介与近况行，使其贴合新开发者背景且真实可信，同时维持相同的结构与数量（4 个项目各配 2–4 个标签、3 篇文章、3 个仓库、1 条近况）。所有项目、文章、仓库与数值均为虚构；星标须在区块说明中标注「（示例）」。联系邮箱为 `hi@` + `emailDomain`，社交账号为 `'@'` + 去连字符的 `personSlug`；全部站外链接使用 `'#'` 占位。
   布局：无独立布局
   动效：无独立动效
2. **顶部报头** — 简介区上方的一行窄栏：左侧以 mono 600 14px 显示 `noor.dev`（即 `emailDomain`）并链接至 `./index.html`；右侧放置 `ThemeToggle`。不设导航菜单——页面足够精炼，多余锚点导航反成累赘（各区块标签仍自带 `id` 以便深链接直达）。
   布局：顶部粘滞定位，滚动超过 24px 前保持透明，之后切换为 80% 不透明度背景 + 模糊 + 1px 细线灰底边。高度 56px。
3. **个人简介** — 顶部以 88px 圆形呈现肖像 `portrait-noor.webp`（深色细环边框，alt「开发者头像占位图」），紧接下方为姓名（H1）。等宽职位行：「[ROLE] — [FOCUS]」，末尾附带闪烁光标。两句话简介：「我专做系统里平时没人注意、直到出事才被看见的部分：存储引擎、数据迁移工具，以及让凌晨三点上线依然波澜不惊的查询检查器。此前待过两家你没听说过的创业公司，和一家你肯定知道的数据库厂商。」下方以 mono 13px 呈现状态行：「[LOCATION] · 支持远程 · 乐于接手有意思的难题」（末尾附带风格化下划线光标）。
   布局：浅纸白/暗岩黑背景，顶部内边距 120px、底部 64px。简介正文最大宽度 `58ch`。
4. **深夜书桌** — 撑满单栏宽度的照片 `night-desk.webp`（16:9，alt「深夜里的开发者书桌，两台显示器亮着终端绿色代码」），下方配等宽图注：「糟糕提交的诞生地」。这是整页位于「精选项目」与「技术写作」之间唯一一处开阔的视觉呼吸带。
   布局：撑满栏宽，0px 圆角，1px 深色细边框；图注采用 mono 12px 柔墨色，位于图片下方 24px；整块位于项目列表下方 64px、写作区上方 64px。
5. **精选项目** — 区块 `id='projects'`，标签「SELECTED WORK / 精选项目」。四条项目行：1）「quartermoon」——「像耐心的资深工程师一样拆解查询计划的可视化工具——丢进一条 EXPLAIN，读懂完整故事。」——标签：Rust · PostgreSQL · WASM——链接 `#`。2）「ledgermist」——「支持时间旅行读取的复式记账存储引擎；演示数据库是一家虚构面包房，因为账本也配拥有快乐。」——标签：Go · LSM-tree · gRPC——链接 `#`。3）「sqlscratch」——「零配置、可分享快照的 SQL 草稿本——大家贴进代码评审里的终于不再是截图。」——标签：TypeScript · SQLite · CRDTs——链接 `#`。4）「pgtender」——「Postgres 贴身看护工具：比监控面板更早发现表膨胀，替你写好总在拖延的 VACUUM 排期。」——标签：Python · psycopg——链接 `#`。
   布局：行与行之间仅以 1px 细线分隔（不使用卡片）：标题 sans 500 20px，悬停浮现 `ArrowUpRight`；一句话简介 15.5px 柔墨色；技术标签 mono 12px 配强调色圆点。单行垂直内边距 40px。
6. **技术写作** — 区块 `id='writing'`，标签「WRITING / 技术写作」。三条文章行（不带日期）：1）「重写一次 WAL 让我学到的事」——「预写日志是你写给未来自己的承诺。用四千两百字聊透如何兑现它。」——14 分钟。2）「迁移工具本身就是产品」——「没人会把升级数据库当消遣；把最无聊的路径修成最快的高速路。」——8 分钟。3）「为小查询辩护」——「你的 ORM 是无辜的，WHERE 子句可未必。」——6 分钟。所有行链接至 `#`。
   布局：细线分隔的列表行：标题 sans 500 17px，简介 14.5px 柔墨色，阅读时长 mono 12px 右对齐。
7. **开源项目** — 区块 `id='oss'`，标签「OPEN SOURCE / 开源项目」，附带说明「星标为示例数据，提交是真功夫」。三张仓库卡片：1）「btree-garten」——LangDot Rust——「面向教学与生产、对序列化友好的 B-Tree 实现。」——「★ 1.2k（示例）」。2）「explain-it」——LangDot TypeScript——「把 EXPLAIN 输出翻译成人话，还附带脚注。」——「★ 640（示例）」。3）「vacaysched」——LangDot Python——「懂得尊重磁盘 I/O 预算的 Vacuum 调度器。」——「★ 210（示例）」。每张卡片包含 mono 600 15px 仓库名、14.5px 简介与底部数据行，链接 `#`。
   布局：三张卡片横排（间距 16px），微灰底表面配 1px 细线边框、20px 内边距；视口小于 760px 时纵向堆叠。
8. **近况与联系** — 区块 `id='contact'`，标签「NOW / 近况」。近况行（sans 17px）：「近期：让 quartermoon 不再含糊其辞地解释并行执行计划，顺便动笔写那篇没人催更的 WAL 续篇。」联系行采用 mono 14px：Mail `hi@` + `emailDomain`（mailto）；AtSign `'@'` + 去连字符的 `personSlug`（`#`）；Rss「博客订阅」（`#`）。收尾一句：「收件箱常开，日程表好商量。」
   布局：顶部细线封顶区块；每条联系信息高 32px，图标与文字间距 20px。
9. **页脚** — 单行 mono 12px 柔墨色：「© [NAME]。无追踪、无 Cookie、无暗黑模式套路——好吧，倒真有一个深色模式。」
   布局：垂直内边距 48px，顶部细线分隔，居中对齐。

## 素材
- image：本模板专属摄影图（可随模板免费再分发）：https://media.vibefather.ai/assets/dbe3f0a9-91ae-47f3-a42d-16ad896cffb0/portrait-noor.webp → `public/images/portrait-noor.webp`（简介头像，88px 圆形；alt「开发者头像占位图」）；https://media.vibefather.ai/assets/dbe3f0a9-91ae-47f3-a42d-16ad896cffb0/night-desk.webp → `public/images/night-desk.webp`（位于项目与写作之间的深夜书桌横幅；alt「深夜里的开发者书桌，两台显示器亮着终端绿色代码」）。
- icon：仅限 `lucide-react`：Sun、Moon、ArrowUpRight、Mail、AtSign、Rss、Star。描边宽度 1.75，尺寸 16–24px，颜色继承父级。星标与语言圆点为代码绘制符号，绝不使用任何平台商标。手写 `public/favicon.svg`：`viewBox="0 0 32 32"`，32x32 矩形 `rx="6"`，填充 `#121212`（深色优先）配 1px `#E8590C` 描边，内置强调色终端光标符号（`>` + 下划线）。不设其他 Logo：开发者姓名始终以纯字体排版呈现。
- image：其余视觉完全由代码绘制——不再额外引入照片、头像、截图或外部图片。光标、语言圆点、星标符号、主题图标与 favicon 均为 SVG/CSS。撰写 `ASSETS.md`，列出 `lucide-react` (ISC)、`@fontsource/ibm-plex-mono` 与 `@fontsource/schibsted-grotesk` (OFL-1.1) 及上述本地模板照片信息。
- font：安装 `@fontsource/ibm-plex-mono` 与 `@fontsource/schibsted-grotesk`，并按「项目配置」在 `src/fonts.ts` 中引入。由 Vite 将 `woff2` 文件打包进 `dist/`。

## 禁忌事项
- 无后端、无表单提交、无任何 API `fetch` 请求：主题状态仅依靠 `localStorage` + `classList`；所有站外链接均为 `#` 占位或 `mailto`。
- 此单页内的所有跳转均为锚点链接（`./index.html#projects`、`#writing`、`#oss`、`#contact`）或联系占位链接。
- 全部资源自托管：字体通过 Fontsource，图标使用 npm 包或内联 SVG。严禁 CDN `<script>` 或 `<link>` 标签、Google Fonts 或任何数据统计——页脚文案也对此作出了承诺。
- 生产构建：代码压缩、不生成 sourcemap、不将 `src/` 复制到 `dist/`、单一命令 `npm run build`，输出目录 `dist/` 控制在 5 MB 以下。
- 禁止出现真实开发者、真实仓库、真实雇主或第三方平台名称；不放真实人物照片或平台品牌图标（仅用通用代码符号）；星标须注明示例属性。
- 全站不出现任何日期或年份：写作列表只标注阅读时长而非发布日期；页面绝不显示当天日期。
- 除可选页脚署名链接外，站内绝不提及 VibeFather 或其他真实品牌；全部文案保持原创虚构且自然地道。
- 尊重 `prefers-reduced-motion` 与 `prefers-color-scheme`：减少动态效果下关闭光标闪烁与一切过渡动画；首次访问跟随系统配色；用户切换后的主题持久保存。
- 在 1440x900 桌面端与 390x844 移动端下，明暗双主题均须零控制台报错；所有可交互元素支持纯键盘操作且焦点环清晰可见；首屏加载无主题闪烁（依赖 `<head>` 内联预绘制脚本）。
- 文案务求具体扎实：禁止 lorem 占位文，禁止出现「充满热情」类套话；每一个标签、星标与阅读时长都须存放在 `src/content.ts` 中。

---
— Prompt by VibeFather · https://vibefather.ai/t/minimal-developer-portfolio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
