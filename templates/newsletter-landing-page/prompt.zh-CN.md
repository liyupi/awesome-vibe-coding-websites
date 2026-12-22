> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新闻通讯落地页

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；保留其余所有设计、布局与交互细节。

## 简介
为 [BRAND] 打造的单页邮件通讯订阅落地页——一份关于[TOPIC]的每周长信，由 [AUTHOR] 执笔，于[CADENCE]寄送给 [SUBS] 名读者（示例数据）。页面靠文章本身打动读者，而不是空泛地介绍自己：三篇往期试读、读者真实感评语、过刊归档，以及触手可及的订阅表单——带行内校验、客户端欢迎卡，以及首屏滚出视口后浮现的底部吸底订阅条。全站仅含一页 `index.html`，通过区块锚点导航（`#issues`、`#quotes`、`#archive`、`#about`）。全部功能在浏览器本地运行，不向任何外部服务器提交数据。

- 目标受众：收件箱里早已塞满订阅、正在掂量这份通讯值不值得留下的读者——默认面向 25–45 岁的开发者与技术负责人，富有好奇心且对增长黑客腔调深恶痛绝。他们会先读一篇试读再做决定。
- 核心目标：赢得订阅。访客在十秒内即可看懂通讯主题、作者身份与发送频率；两分钟内读完一篇节选并再次遇见订阅表单。
- 语气风格：与通讯本身一脉相承：温暖、精准、略带冷幽默。每一行都用具体细节代替抽象口号；绝不使用「加入我们的社区」，全文不滥用感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev，从 `'motion/react'` 导入) (MIT), lucide-react (ISC), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource-variable/newsreader (OFL-1.1), @fontsource/space-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。项目根目录仅保留一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4（`tailwindcss` + `postcss` + `autoprefixer`），`content` 为 `['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」的全部颜色以 kebab-case 键名添加到 `theme.extend.colors`（`paper`, `wash`, `card`, `ink`, `umber`, `rule`, `redlink`, `redlink-deep`, `olive-tick`），并设置 `fontFamily`：`serif: ['Newsreader Variable', 'Georgia', 'serif']`，`mono: ['Space Mono', 'ui-monospace', 'monospace']`。将 `borderRadius.DEFAULT` 设为 `6px`，并添加 `maxWidth: { container: '1000px' }`——信笺版心天生宜窄。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/newsreader'`（包含斜体轴）以及 `'@fontsource/space-mono/400.css'`、`'@fontsource/space-mono/700.css'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带类型定义的全部文案、数字、期号试读、读者评语、过刊目录、承诺文案与发送频率），`src/lib/brand.ts`（`brandSlug` 为 [BRAND] 转小写并将连续非字母数字字符替换为 `'-'`，中文名可使用拼音或英文标识；`emailDomain` 为去除连字符后的 `brandSlug + '.com'`），`src/lib/storage.ts`（包裹在 `try/catch` 中的安全 `localStorage` 读写，键名以 `brandSlug + ':'` 为前缀）。
  - 状态管理：`src/store/subscribe.ts` 是一个极简外部状态库（`useSyncExternalStore`），保存 `{ email, subscribed }` 并持久化到 `localStorage` 键 `brandSlug + ':reader'`。订阅成功后展示欢迎卡；点击「不是你？」可重置回表单。
  - `src/components/` 中的组件：`Header.tsx`、`SubscribeForm.tsx`（含校验与 `WelcomeCard.tsx`）、`StickyBar.tsx`（首屏表单滚出视口后出现，已订阅则隐藏）、`EnvelopeCard.tsx`（带手绘邮票的最新一期信封卡片）、`Reveal.tsx`、`Eyebrow.tsx`、`Footer.tsx`；`Hero.tsx`、`Issues.tsx`（带首字下沉的 `IssueCard.tsx`）、`ProofStrip.tsx`、`Quotes.tsx`、`Archive.tsx`、`Inbox.tsx`。由 `src/pages/Home.tsx` 组合呈现。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html` 设置 `<meta name='theme-color' content='#F8F4EC'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] —— 一份关于[TOPIC]的每周长信</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件与 `favicon.svg`（及作者肖像）。控制总大小在 5 MB 以内。

## 变量
- [BRAND] — 通讯名称（默认：「页边批注」）。虚构的邮件通讯名称。用于刊头字标、页面标题、页脚、邮箱（`hello@` + 去除连字符后的 `brandSlug` + `.com`）以及 `localStorage` 键名。不得使用真实通讯名称。
- [AUTHOR] — 作者姓名（默认：「沈清和」）。虚构作者姓名。用于署名栏、关于作者区块、信末落款（「—— 沈清和」）与读者评语语境。不得使用真实作者姓名。
- [TOPIC] — 主题内容（默认：「小软件团队的工程手艺」）。一句简短具体的主题短语，驱动标题、核心承诺、期号标题、读者评语与收件箱内容区块。保持真实有分量的议题，而非泛泛标签堆砌。
- [CADENCE] — 发送节奏（默认：「每周二清晨六点」）。信件抵达的时间规律（例如「每周二清晨六点」「每周日晚八点」）。用于承诺行、佐证条以及收件箱区块的问答说明。只写星期与时段，绝不出现具体日历日期。
- [SUBS] — 订阅人数（默认：「11,204」）。带千分位逗号的示例读者人数，显示在佐证条与吸底订阅条中。首次出现时必须标注「（示例）」。建议取值在 1,000–50,000 之间。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/newsletter-landing-page（默认：yes；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与图片说明。布局、色彩、排版与动效保持不变。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 宣纸底 Paper `#F8F4EC` — 全站页面主背景色。
- 淡米洗 Wash `#F0EADD` — 交替区块背景（读者评语、过刊归档）、悬停底色、分类标签底色。
- 象牙卡 Card `#FFFEF9` — 期号试读卡片、信封卡片、表单面板、欢迎卡片。
- 浓墨黑 Ink `#26211B` — 标题、正文、刊头字标、图标色。
- 焦褐灰 Umber `#6B6155` — 次要文字、图注、眉标、过刊元数据。
- 细线米 Rule `#E0D8C8` — 1px 细分割线、卡片边框、输入框边框、过刊行线。
- 朱砂红链 Redlink `#A33B2E` — 唯一主强调色：链接、订阅按钮、邮票、选中文字底色、焦点环、首字下沉。
- 深朱砂 Redlink Deep `#862E23` — 按钮悬停与按压态。
- 橄榄勾 Olive Tick `#5C6B4C` — 克制的第二辅助色：收件箱清单勾选图标、「永久免费」勾号、阅读时长圆点。

### 字体排版
- 展示与正文：刊头、H1–H3、期号试读正文、引语 —— Newsreader 凭借光学字号轴兼顾标题与正文：Newsreader (OFL)，字重 400/500/600
- 眉标与元数据：发送频率、期号、分类标签、表单标签（大写）：Space Mono (OFL)，字重 400/700

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1000px，居中对齐，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。主体为单栏流式排布，首屏采用两栏结构。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号层级：刊头（H1）`clamp(48px, 7vw, 92px)` Newsreader 500、行高 1.0、字距 -0.01em；H2 `clamp(30px, 4vw, 48px)` Newsreader 500；H3 22px Newsreader 600；导语 Newsreader 400 19px / 1.65，90% Ink；正文 Newsreader 400 17px / 1.75（最大行宽 62ch）；试读正文 Newsreader 400 16px / 1.8 配朱砂红首字下沉；眉标 Space Mono 700 11px 大写、字距 0.22em、Umber；图注 Space Mono 400 12px Umber。按钮：高 52px，左右内边距 26px，Space Mono 700 13px 大写、字距 0.1em。订阅按钮：Redlink 底配 Paper 字；次按钮：1px 30% Ink 边框配 Ink 字。输入框：高 52px，1px Rule 边框，Card 底色，16px Newsreader，聚焦时边框变 Redlink。全局焦点环：2px Redlink 外轮廓、3px 偏移。链接：Redlink 配 `.link-draw` 动态下划线。
- 圆角：卡片、信封、表单面板与按钮均为 6px。仅分类标签与阅读时长圆点使用 999px 全圆角。
- 动效：缓动曲线：`--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)` 用于显隐与欢迎卡切换；`--ease-io` `cubic-bezier(0.65, 0, 0.35, 1)` 用于吸底订阅条与过刊悬停。整体纸感温润、从容不迫。
- 动效：显隐入场：`<Reveal>` 包裹的区块从 `opacity: 0`、`translateY(14px)` 起步，进入视口 15% 时以 800ms `--ease-out` 柔和落位（Motion `whileInView`，仅触发一次）。同级元素错峰 90ms。
- 动效：刊头字标：名称分段文字按 120ms 错峰浮起；末端的朱砂红句点以 200ms 缩放盖章落定。
- 动效：`EnvelopeCard`：加载时信封折口阴影线绘出，邮票从 `-6deg` 轻旋落稳至 `-3deg`，邮戳圆环描边绘制一次（600ms，减弱动效下禁用）。
- 动效：订阅表单：邮箱格式不合法时轻晃 3px 一次并显示行内提示（「差一点 —— 这个邮箱地址好像缺了一截」）；提交时按钮显示「订阅中…」持续 500ms，随后表单区域以 280ms `--ease-io` 滑换为 `WelcomeCard` —— Newsreader 500 26px 标题「欢迎上船。」，正文「第 48 期将在[CADENCE]寄达。在此之前，下方就是全部往期归档。」以及返回表单的链接「不是你？换一个邮箱地址」。
- 动效：`StickyBar`：当首屏表单完全滚出视口 200ms 后吸底出现（适配安全区），260ms 上滑 16px；一旦完成订阅或页脚进入视口即刻隐藏；内部嵌有与首屏镜像同步的紧凑订阅表单。
- 动效：试读卡片：悬停上浮 3px，首字下沉由 Redlink 转深为 Redlink Deep；点击后在原位展开完整第一节正文（340ms 高度过渡），并显示折痕线与「折起」按钮 —— 每一期像展开一封信一样阅读，而非弹出模态框。
- 动效：过刊行：悬停时底色填满 Wash，期号向右轻滑 6px 并点亮 Redlink 细标；各行以 40ms 错峰显隐。
- 动效：读者评语：卡片仅以 4px 微幅上浮显隐；引号符号保持静止（克制正是精髓）。
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时用 300ms 展开 1px Redlink 下划线；`::selection` 为 Redlink 底配 Paper 字。
- 动效：`prefers-reduced-motion: reduce` —— 关闭邮票/邮戳描边、错峰入场、滑动切换（改为瞬间切换）以及吸底条滑动（直接原地呈现）；保留色彩与边框悬停反馈。结合 `index.css` 中的 `@media` 与组件内 Motion 的 `useReducedMotion` 实现。
- 视觉与图像：不使用图库照片或外部图片（除本地自托管的虚构作者小肖像外），整个页面以精致排版搭配手绘邮政细节构建。`EnvelopeCard` 的邮票、邮戳与折口阴影为内联 SVG；首字下沉通过 CSS `::first-letter` 实现；过刊阅读时长圆点与收件箱勾选标由代码绘制。页面整体覆有一层极淡的纸张肌理（2% 透明度 Ink 的重复径向渐变）。图标仅用 `lucide-react`，描边宽度 1.5。

## 页面与区块
### 邮件通讯（`index.html`）
1. **内容文件与文案规范** — 以下文案按默认值编写（[BRAND] = 页边批注，[AUTHOR] = 沈清和，[TOPIC] = 小软件团队的工程手艺，[CADENCE] = 每周二清晨六点，[SUBS] = 11,204）。将所有文案与数字统一存入 `src/content.ts` 并从中渲染。若任意变量值变化，请同步改写承诺语、各期标题与试读正文、读者评语、过刊条目与收件箱清单，使其紧扣新通讯主题且真实可信，同时保持相同结构与数量（3 篇试读、4 条读者评语、10 行过刊归档、3 条收件箱要点）。全部读者、期号与数字均为虚构；订阅数首次出现时标注「（示例）」。设定事实：永久免费；每周一封，偶有双倍特刊；期号连续递增（当前已发至第 47 期，下期第 48 期）；阅读时长 4–9 分钟；一键退订即刻生效。肖像图：`portrait-june.webp` 为 AI 生成的虚构人物，对应默认作者 [AUTHOR]（不与任何真实人物相似）；alt 保持为「正在撰写下一期通讯的 [AUTHOR]」。
   布局：无
   动效：无
2. **顶部导航栏** — 左侧：刊头字标「[BRAND]。」（Newsreader 500 20px，句点为 Redlink 朱砂红），链接至 `./index.html`。右侧（Space Mono 12px 大写）：「试读」→ `#issues`、「过刊」→ `#archive`、「关于」→ `#about`，以及小巧订阅标签「订阅」→ 跳转至首屏表单并聚焦邮箱输入框。640px 以下仅保留刊头与订阅标签。
   布局：顶部吸顶，92% Paper 背景模糊配底部 1px Rule 细边框，高 64px，与容器对齐。
3. **首屏与订阅表单** — 左右两栏。左栏：眉标「每周长信 —— [CADENCE]」；H1「小团队，」/「*更锋利。*」；核心承诺（19px，最大宽度 520px）：「[BRAND] 是一份关于[TOPIC]的每周长信 —— 写什么撑得住、什么会崩塌，以及能从更小团队身上偷师的真本事。由 [AUTHOR] 执笔，每周一页实在话。」下方为 `SubscribeForm`（邮箱输入框 + Redlink「订阅」按钮，560px 以下通栏堆叠）、行内承诺条（Space Mono 11px Umber）：「永久免费 · 每周一封 · 一键退订」，以及三项等宽字勾选佐证：「下期第 48 期，[CADENCE]寄出」、「[SUBS] 位读者（示例）」、「4–9 分钟读完，分秒不亏」。右栏：`EnvelopeCard` —— 将最新一期（第 47 期《会议本身就是一条消息》）呈现为一封已拆封的信封：手绘微倾朱砂红邮票、圆形邮戳、等宽字「No. 47」、Newsreader 500 24px 标题、正文前两行节选，以及「阅读约 6 分钟」—— 点击平滑锚点滚动至试读区并展开该期全文试读。
   布局：Paper 背景，顶部内边距 112px。左 6 列，右 5 列偏移 1 列。信封采用 Card 白底、1px Rule 边框、2px 虚线信封折口线与轻柔 4px 纸张阴影——也是全页唯一的阴影。
4. **往期试读** — 区块 `id='issues'`。眉标「近期刊物」，H2「先读一篇，再做决定。」三张 `IssueCard`：No. 47《会议本身就是一条消息》—— 分类「团队」—— 6 分钟 ——「你的日历在向新入职第一天的同事悄悄透露路线图的真相。这一期跟踪了一支研发团队整整一周保留、砍掉以及暗中武器化的各类会议…」；No. 46《两张披萨团队总在吃冷披萨》—— 分类「手艺」—— 8 分钟 ——「那条著名的规模法则一直管用，直到它突然失灵。一份关于团队涨到九个人时究竟哪里会先断裂的田野笔记，取材自三支挺过来的团队和一支没挺过来的…」；No. 45《值班日志》—— 分类「实践」—— 5 分钟 ——「一支团队坚持一整年手写记录每一次线上告警后的复盘：哪些报警纯属虚惊，哪些是技术债，还有哪一条其实指向某位同事的习惯…」。每张卡片点击均可在原位展开完整第一节（每期另备三段正文存放在 `src/content.ts`），底部带折痕线与「折起信笺」按钮。
   布局：Wash 背景。3 列排布、列间距 24px（860px 以下单列堆叠）。卡片内依次为 Redlink 等宽期号「No. 47」、分类标签、Newsreader 600 22px 标题、带首字下沉的节选、带圆点的阅读时长行。展开时卡片自然向下延展。
5. **数据佐证条** — Paper 背景上一条上下细线框住的横带：左「[SUBS] 位读者」（Newsreader 500 28px）后接 11px Umber 等宽字「（示例）」；中「每周一封，每季度附赠两期加长双刊。」；右「[CADENCE]准时寄出 —— 不搞打卡，不贩卖焦虑。」（等宽字）。
   布局：通栏横带，上下 1px Rule 细边框，垂直内边距 32px，三段内容在移动端自动换行。
6. **读者评语** — 区块 `id='quotes'`。眉标「读者回信」，H2「收件箱里的四个理由。」四条评语：「『这是唯一一份寄到当周我一定会读完的通讯。清和写团队就像老练的修车师傅聊发动机——毫无玄学，全是零件。』」——「陈蔚然 · 资深工程师」；「『我把第 46 期转发给联合创始人，邮件标题就写「团建前先看这个」。结果那次复盘会彻底变了样。』」——「周航 & 林默 · 两人创业团队」；「『发现这份通讯的同一周，我退订了另外四份订阅。它配得上收件箱里的位置。』」——「匿名读者，来自反馈表单」；「『我们团队的迭代复盘现在有一条固定议程，直接照搬自第 41 期。我们坦荡地管它叫偷师。』」——「高远 · 技术负责人」。
   布局：Paper 背景。2×2 网格、间距 24px（760px 以下单列）；Card 白底配 1px Rule 边框，引文 Newsreader 400 斜体 18px / 1.7，署名 Space Mono 12px Umber。
7. **过刊归档** — 区块 `id='archive'`。眉标「往期目录」，H2「四十七期，全部免费。」十行过刊（从第 47 期倒序至第 38 期）：No. 47《会议本身就是一条消息》· 团队 · 6 分钟；No. 46《两张披萨团队总在吃冷披萨》· 手艺 · 8 分钟；No. 45《值班日志》· 实践 · 5 分钟；No. 44《慎重招下你的第一位同伴》· 团队 · 9 分钟；No. 43《README 里藏着真实文化》· 手艺 · 7 分钟；No. 42《排期估算就是带截止日的虚构小说》· 实践 · 6 分钟；No. 41《真正管用的复盘会》· 实践 · 8 分钟；No. 40《一仓一队，绝无例外》· 手艺 · 5 分钟；No. 39《救回整个季度的实习生》· 团队 · 7 分钟；No. 38《删掉那座 Wiki》· 手艺 · 4 分钟。各行链接为 `#`（供作者自行替换的占位锚点），底部收尾一行：「第 1–37 期安安静静待在老通讯退休的地方；客气地写信来问，我们会拂去灰尘翻给你。」
   布局：Wash 背景。行间以 1px Rule 分隔：固定宽 Redlink 等宽期号、Newsreader 500 18px 标题、分类标签、右对齐阅读时长圆点。悬停填满 Paper 底色。容器最大宽度 760px。
8. **你将收到什么** — 区块 `id='about'`。眉标「关于这封信」，H2「一页纸，三部分。」带 Olive Tick 勾选图标的三条要点：「一个关于[TOPIC]的真洞察，取材自真实团队经历，隐去人名但保留后果」；「一项本周就能上手的实操方法 —— 一套会议模板、一段脚本或一张核对单 —— 并诚实写明失效场景」；「一份值得花时间的推荐：某本书的一章、一件顺手工具或一篇好文章，绝不夹带广告」。右侧顶部置小幅作者肖像 `portrait-june.webp`（4:5 比例，1px Rule 边框，图注「正在撰写下一期通讯的 [AUTHOR]」），下方为作者简介：「[AUTHOR] 在两人的小作坊和两百人的大团队里都待过，如今专门写那些小团队里的事——因为在那里，手艺的分量听得最清楚。每一封信都在寄出前一晚亲手写完，而你能从字里行间看出来，是那种好的看出来。」底部等宽字退订承诺：「退订规则：一键退订、即刻生效、零问卷挽留 —— 按钮第一次点就管用」。
   布局：Paper 背景。两栏结构：要点占 7 列，作者介绍占 4 列偏移 1 列（肖像最大宽度 220px 置于顶部）。退订承诺横跨通栏置于细分割线下方。
9. **页脚** — Wash 背景横带：左侧为小号刊头「[BRAND]。」与「由 [AUTHOR] 撰写 · hello@ + emailDomain」；右侧为锚点链接「试读 / 过刊 / 关于」以及指向表单的「订阅」。细分割线下方底行：「© [BRAND]。示例数字，真实观点。」
   布局：垂直内边距 48px，左右两栏，底行位于细线下方 24px；640px 以下纵向堆叠。

## 素材
- image：专为本设计制作的模板肖像（可随本模板免费分发）：https://media.vibefather.ai/assets/9677dbf6-86a5-42da-b79d-e9cb76f8f7fc/portrait-june.webp → `public/images/portrait-june.webp`（关于区块作者肖像；alt：「正在撰写下一期通讯的 [AUTHOR]」）。
- icon：仅使用 `lucide-react`：`Mail`, `Check`, `X`, `ArrowDown`, `Clock`, `ChevronDown`, `Quote`。描边宽度 1.5，尺寸 16–24px，颜色继承父级。手写 `public/favicon.svg`：`viewBox="0 0 32 32"`，32x32 圆角 6 矩形填充 `#F8F4EC` 配 1px Ink 边框，内嵌一枚微倾 4deg 的朱砂红（Redlink `#A33B2E`）类邮票方块，中心绘宣纸色星号。不设其他 Logo：通讯名称始终以文字排版呈现。
- image：其余视觉均纯代码绘制 —— 无摄影图库、无外部图片。信封卡片的邮票、邮戳与折口阴影；首字下沉（CSS `::first-letter`）；阅读时长圆点；收件箱勾选标；纸张肌理覆盖层，全部以 SVG/CSS 实现。编写 `ASSETS.md`，列出 `lucide-react`（ISC）、`@fontsource-variable/newsreader` 与 `@fontsource/space-mono`（OFL-1.1），以及 `portrait-june.webp` 的模板分发说明，并说明其余视觉元素均为代码绘制。
- font：安装 `@fontsource-variable/newsreader` 与 `@fontsource/space-mono`，并按「项目配置」要求在 `src/fonts.ts` 中导入。Vite 会自动将 woff2 字体打包进 `dist/`。

## 禁忌事项
- 严禁后端、真实表单提交或调用任何外部 API：订阅状态仅存于浏览器本地（`localStorage`），确认卡片诚实告知仅作本地演示保存，不出现任何邮件服务商名称或标识。
- 全站单页链接均为锚点（`./index.html#issues`、`#archive`、`#about`），仅过刊行使用 `#` 占位供作者日后填入。
- 全量自托管：字体通过 Fontsource 引入，图标为 npm 包或内联 SVG。严禁 CDN `<script>`/`<link>` 标签、Google Fonts 或统计脚本。
- 生产构建代码压缩、无 source maps、不得将 `src/` 复制到 `dist/`，单条命令 `npm run build`，输出 `dist/` 小于 5 MB。
- 严禁使用真实通讯、作家、读者或平台名称；订阅人数为示例数据并在首次出现时明确标注；不加任何真实邮件平台徽章。
- 页面任何位置不得出现日历日期或年份；过刊仅按期号编号不标日期；发送频率仅写星期与时段；站点绝不显示当前日期。
- 除可选的页脚署名链接外，站内绝不提及 VibeFather 或其他品牌；全部文案为原创自然简体中文。
- 全局尊重 `prefers-reduced-motion`：关闭邮票与邮戳描边、错峰显隐、吸底条滑动（改为原地出现）以及试读展开动画；保留色彩与边框悬停状态。
- 页面须在 1440x900 桌面端与 390x844 移动端零控制台报错运行；表单与展开试读支持纯键盘操作，每个交互元素均有清晰的焦点环。
- 文案保持具体扎实：杜绝占位乱数、杜绝「加入我们的社区」等空话；每一期标题、阅读时长与数字统一维护在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/newsletter-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
