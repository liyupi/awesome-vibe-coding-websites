> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 深色开发者工具发布页

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（一款面向 [LANGUAGES] 的本地优先 [PRODUCT]）打造的单页发布网站。页面通过直接展示产品工作过程来证明其速度与精准度：可逐字输入真实感审查会话的首屏终端、实时流式弹出逐行批注的 Diff 对比查看器、基准测试柱状竞速图、按 `?` 键呼出的快捷键浮层、更新日志预览以及一键复制到剪贴板的安装命令。所有视觉元素均以代码绘制，不使用任何照片。

- 目标受众：[AUDIENCE]——常驻终端的工程师与技术负责人，他们对营销页面天然警惕，会在不到一分钟内判断一款工具是否值得执行一次安装命令。
- 核心目标：促使访问者复制安装命令并运行第一次代码审查。次要目标：清晰展示一次审查的实际效果（终端 + Diff），用示意性基准数据佐证速度主张，并通过更新日志传达项目持续活跃的信号。
- 语气风格：精炼、技术化且自信，宛如一份撰写精良的 README。短句、具体数字、真实命令名，杜绝浮夸营销词（不得出现「革命性」「极速飙升」「超级赋能」「魔法」等词）。凡是开发者会在终端中输入或阅读的内容均使用等宽字体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。单页面结构：项目根目录放置 `index.html`，入口为 `src/main.tsx`。所有区块均位于此页面，通过哈希锚点访问（`#demo`、`#features`、`#benchmarks`、`#integrations`、`#changelog`、`#install`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 接入 Tailwind 3.4（tailwindcss + postcss + autoprefixer），`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部颜色以短横线命名（kebab-case）添加到 `theme.extend.colors`（`ink`、`panel`、`panel-2`、`line`、`line-strong`、`text`、`muted`、`faint`、`signal`、`signal-ink`、`add`、`add-bg`、`del`、`del-bg`、`warn`、`info`），并配置 `fontFamily`：`display: ['Space Grotesk Variable', 'system-ui', 'sans-serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`、`mono: ['JetBrains Mono Variable', 'ui-monospace', 'monospace']`。添加 `maxWidth: { container: '1200px' }` 与 `borderRadius: { DEFAULT: '6px', lg: '10px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/space-grotesk'`、`'@fontsource-variable/inter'` 和 `'@fontsource-variable/jetbrains-mono'`；在 `src/main.tsx` 中导入 `src/fonts.ts` 与 `src/index.css`。
  - `src/index.css`：引入 Tailwind 基础层；`html { scroll-behavior: smooth; scroll-padding-top: 72px }`（在 `prefers-reduced-motion` 下设为 `auto`）；`body` 使用 `ink` 背景、`text` 文字色、`sans` 字体并开启 `antialiased`；`::selection { background: #C6F43233 }`；定义 `.bg-grid` 工具类（两条 `#FFFFFF08` 1px 线性渐变，间距 48px，配合 `radial-gradient(ellipse at 50% 0%, black 30%, transparent 75%)` 遮罩）；定义 `.noise` 工具类，以内联 SVG `feTurbulence` data URI（`baseFrequency 0.9`、`opacity 0.035`）作为全页固定叠加层且 `pointer-events: none`；定义关键帧 `caret-blink`（`steps(1) 1s infinite`）与 `pulse-line`（Signal 左侧边框在 1.2s 内从 100% 淡出至 0%）。
  - 文件结构：`src/content.ts`（带类型的全部文案、数值、终端脚本、Diff 行、审查批注、基准行、特性卡片、标签芯片、更新日志条目和快捷键）、`src/lib/brand.ts`（导出 `BRAND`、`BRAND_SLUG` 和 `installCommands: { npm: 'npm i -g ' + BRAND_SLUG, brew: 'brew install ' + BRAND_SLUG, npx: 'npx ' + BRAND_SLUG + ' review' }`）、`src/lib/clipboard.ts`（优先调用 `navigator.clipboard.writeText`，并提供隐藏 textarea + `document.execCommand('copy')` 降级方案，包裹在 `try/catch` 中）、`src/lib/useReducedMotion.ts`（重新导出 Motion 的 `useReducedMotion`）、`src/lib/toast.ts`（基于 `useSyncExternalStore` 的轻量外部状态管理：`showToast(text)` 展示单条提示 1.8s）。
  - `src/components/` 中的组件：`Header.tsx`、`Wordmark.tsx`（内联 SVG 图标 + 品牌名）、`InstallBox.tsx`（标签页 + 命令 + 复制按钮；选中的标签页通过轻量状态共享，确保页面上的两个安装框保持同步）、`Terminal.tsx`（配套 `terminalScript.ts`：将各会话定义为步骤数组）、`DiffViewer.tsx`（含 `DiffLine.tsx`、`ReviewComment.tsx`、`FindingsPanel.tsx`）、`FeatureGrid.tsx`、`ConfigSnippet.tsx`、`BenchmarkRace.tsx`、`Integrations.tsx`、`Changelog.tsx`、`FinalCta.tsx`、`Footer.tsx`、`ShortcutOverlay.tsx`、`ShortcutHint.tsx`、`Toast.tsx`、`Kbd.tsx`、`SectionHeading.tsx`、`Reveal.tsx`（Motion `whileInView` 封装：`opacity` 0 至 1、`y` 16 至 0，时长 0.5s，`once`，`amount: 0.2`）。`src/App.tsx` 按「页面与区块」的顺序组合这些组件，并注册全局键盘监听（`src/lib/useShortcuts.ts`）。
  - Diff、终端和配置片段中的语法高亮通过 `src/lib/highlight.ts` 中的手写微型分词器完成（区分关键字、字符串、数字、注释、函数名），映射到对应的 Tailwind 类名。禁止引入语法高亮库。
  - 按「素材」章节说明制作 `public/favicon.svg`。`index.html`：设置 `<meta name='theme-color' content='#0A0B0D'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — 推送前即刻完成审查的 [PRODUCT]</title>`。
  - 在项目根目录编写 `ASSETS.md`，列出三个 Fontsource 字体包（OFL-1.1，附上游作者）、`lucide-react` (ISC)，并注明其余所有图形（字标图形、favicon、背景网格、噪点层、终端与 Diff 边框、柱状条）均为本项目原创代码绘制。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件和 `favicon.svg`。体积目标控制在 2 MB 以内。

## 变量
- [BRAND] — 产品名称（默认值：「棱尺」）。虚构的工具名称，一到两个词或简短中文名。用于字标、页面标题、主标题、终端横幅、批注作者行、特性文案、更新日志和页脚。绝不可使用真实存在的开发者工具名称。
- [BRAND_SLUG] — 命令与包名（默认值："ferrule"）。全小写、无空格。用作每条终端命令中的 CLI 命令名、安装框中的 npm/brew 包名、配置文件名（`.[BRAND_SLUG].toml`）以及 Diff 批注中的机器人名称。不要由它衍生其他内容。
- [PRODUCT] — 产品定位（默认值：「代码审查命令行工具」）。简短名词短语。驱动页面标题、首屏文案、特性卡片、终端会话内容、Diff 批注与基准指标。若改为测试运行器，则 Diff 批注变为失败测试注释；若改为代码检查器，则变为规则违规提示。
- [LANGUAGES] — 支持的语言或文件类型（默认值：「TypeScript、Go 与 Python」）。两到四种语言或格式。终端文件路径、Diff 代码示例、配置片段和首批集成芯片均围绕这些语言展开。
- [AUDIENCE] — 目标人群（默认值：「每天高频发布的工程团队」）。简短人群描述。用于首屏副标题、特性区引言以及最终行动号召。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/dark-developer-tool-launch-page（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签与示例内容。布局、色彩、字体与动效保持不变。
将所有文案、资源路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 墨黑 Ink `#0A0B0D` — 页面背景、终端主体背景
- 面板 Panel `#111317` — 卡片、Diff 查看器主体、安装框、快捷键浮层面板
- 二级面板 Panel 2 `#171A1F` — 终端与 Diff 标题栏、代码块头行（hunk header）、悬停行、键盘按键（kbd）
- 细线 Line `#22262D` — 所有 1px 细边框与分隔线、非激活基准柱状轨道
- 强调线 Line Strong `#323842` — 悬停边框、非激活基准柱体、kbd 底部边框
- 主文字 Text `#E7E9EC` — 标题与正文文字
- 次文字 Muted `#8C939D` — 辅助文案、行号、终端提示符路径、标签
- 弱文字 Faint `#5B626C` — 脚注、禁用态、Diff 上下文行号槽
- 信号绿 Signal `#C6F432` — 唯一强调色：主按钮、自身产品基准柱体、激活标签下划线、焦点环、终端光标、提示符中的 git 分支、最新（Latest）标签、字标图形
- 信号绿反色字 Signal Ink `#0A0B0D` — Signal 按钮与标签上的文字颜色
- 新增绿 Add `#3DDC97` — 新增行 +/- 槽位符号与文字着色、成功勾选图标、'perf' 与 'fix' 更新日志标签
- 新增行底色 Add BG `rgba(61,220,151,0.09)` — Diff 新增行背景
- 删除红 Del `#FF6B6B` — 删除行符号、高严重级别（high）圆点与标签、'breaking' 破坏性变更标签
- 删除行底色 Del BG `rgba(255,107,107,0.09)` — Diff 删除行背景
- 警告黄 Warn `#F5B841` — 中严重级别（medium）圆点与标签
- 信息蓝 Info `#6CB4FF` — 低严重级别（low）圆点与标签、'feat' 更新日志标签、代码关键字

### 字体排版
- 展示标题：首屏主标题（桌面端 56px / 移动端 38px，字重 600，字距 -0.03em，行高 1.02）、区块标题（36px / 28px，字重 600，字距 -0.02em）、统计数字：Space Grotesk (OFL)，字重 500/600/700
- 正文与界面：正文 16px/1.6 字重 400、卡片标题 16px 字重 500、按钮 14px 字重 500：Inter (OFL)，字重 400/500/600
- 等宽文本：终端（13.5px/1.7）、Diff（13px/1.65）、安装命令（15px）、眉标与标签（12px 大写，字距 0.08em）、所有数字、kbd 按键、芯片、版本标签：JetBrains Mono (OFL)，字重 400/500/700

### 布局与动效
- 间距：容器最大宽度 1200px，左右内边距 24px（640px 以下为 16px）。各区块之间以通栏 1px Line 边框分隔，桌面端上下内边距 112px，移动端 72px。网格在 Line 颜色背景上使用 1px 间距，使相邻单元格共享细线边框。卡片内边距 24px。基础单位 4px，节奏紧凑，不留巨大空带。
- 圆角：按钮、芯片、kbd 按键、输入框与标签为 6px；终端窗口、Diff 查看器、安装框、快捷键浮层面板与特性网格外框为 10px；仅严重级别圆点与快捷键提示芯片使用 999px。
- 动效：区块显现——每个区块标题与内容块在 20% 进入视口时淡入上移一次（`opacity` 0 至 1，`y` 16px 至 0，时长 0.5s，缓动 `[0.22, 1, 0.36, 1]`）；子元素错峰 0.06s。
- 动效：首屏终端——命令按每字符 32ms 逐字输入，配备闪烁块状光标（Signal 色，1s steps）；输出行每隔 110ms 逐行出现；加载旋转器按每 80ms 轮播盲文帧 `⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏` 共 900ms，随后替换为结果行。会话 2 最后一行输出完毕后停顿 2.6s，主体在 0.3s 内淡出并重新开始会话 1。仅当终端处于视口内时运行，滚出视口或标签页隐藏时暂停。
- 动效：Diff 查看器——当查看器 35% 进入视口时，三条审查批注按顺序间隔 1.1s 依次展开。每条批注展开前，其锚定代码行先触发 1.2s 的 `pulse-line` 高亮脉冲，随后批注卡片从高度 0 展开至 `auto` 且透明度 0 至 1（0.45s）；右侧「问题清单」面板中的对应条目同步由空心圆点变为实心严重级别圆点。
- 动效：基准柱状竞速——当图表 40% 进入视口时，柱条从宽度 0 增长至目标值（1.1s，缓动 `[0.22, 1, 0.36, 1]`，自上而下错峰 0.12s），右侧数值通过 Motion 的 `animate()` 驱动 motion value 同步递增计数，秒数保留一位小数，数量取整数。切换标签页时从 0 重新播放竞速动画。
- 动效：微交互——复制按钮将 Lucide `Copy` 图标切换为 `Check` 并伴随 0.15s 缩放弹跳，同时在底部居中弹出提示「已复制：<command>」持续 1.8s；按钮悬停上移 1px 并略微提亮；芯片与卡片悬停时边框切换为 Line Strong；激活标签下划线使用共享 `layoutId` 在标签间平滑滑动。
- 动效：快捷键浮层——遮罩在 0.2s 内淡入至 `rgba(10,11,13,0.72)` 并叠加 `backdrop-blur 6px`；面板在 0.2s 内从 0.97 缩放至 1 并淡入；按 `Esc` 或点击遮罩反向收起。
- 动效：更新日志展开——较早版本条目在 0.35s 内从高度 0 动画展开至 `auto` 并淡入。
- 动效：`prefers-reduced-motion`——禁用打字动画、旋转器与循环（终端静态完整渲染会话 1，并提供「重播」按钮切换至会话 2），Diff 批注默认全部展开，基准柱体与数字直接呈现最终值，区块显现立即生效，关闭平滑滚动。浮层与 Toast 仍正常显示，但移除缩放与位移。
- 图像与视觉：不使用任何照片或插画。全部视觉张力来自代码绘制的界面元素：终端窗口、Diff 查看器、柱状图、细线网格、首屏下方带径向淡出遮罩的极淡 48px 背景网格，以及覆盖全页的 3.5% SVG 噪点层。字标图形为内联 SVG：20x20 Signal 色圆角正方形（圆角 5），内置两条长度不等的 Ink 色横杠（象征两条 Diff 行），下方横杠向右偏移 4px。图标统一采用 Lucide，尺寸 18–20px，描边宽度 1.75。

## 页面与区块
### [BRAND] — 发布主页（`index.html`）
1. **内容文件与文案规范** — 下方所有文案均按默认值编写（`[BRAND]` = 棱尺，`[BRAND_SLUG]` = ferrule，`[PRODUCT]` = 代码审查命令行工具，`[LANGUAGES]` = TypeScript、Go 与 Python，`[AUDIENCE]` = 每天高频发布的工程团队）。将每一段字符串、数字、终端步骤、Diff 代码行、批注、基准数据行和列表都放入 `src/content.ts` 并从中渲染。若任意变量值发生变化，请同步改写全部标题、终端会话、文件路径、代码示例、审查批注、规则名、特性说明、基准指标与行标签、芯片与更新日志条目，使其贴合新产品且真实可信，同时保持原有结构、数量与大致字数。所有命令均使用 `[BRAND_SLUG]`；示例中所有仓库、文件路径、函数和提交记录均为虚构（示例仓库名为 `ledgerline`）。全页统一使用的产品设定：当前版本 `2.4.0`；共 `212` 条规则，其中 `143` 条支持自动修复，`38` 条为安全规则；1,240 行 PR 中位审查耗时 `1.8s`；应用修复后复审耗时 `0.4s`；冷启动 `140 ms`；支持完全离线运行；核心代码采用 `Apache-2.0` 协议。
   布局：无直接视觉输出。`content.ts` 导出带类型的对象：`nav`、`hero`、`install`、`terminalSessions`、`diff`（含 `file`、`hunks`、`lines`、`comments`、`findings`）、`features`、`config`、`benchmarks`（含 `tabs`、`rows`、`stats`、`footnote`）、`integrations`、`changelog`、`finalCta`、`footer`、`shortcuts`。
2. **顶部导航栏（吸顶，全局共享）** — 左侧：Wordmark（字标图形 + `[BRAND]`，JetBrains Mono 15px 字重 700）链接至 `#top`，紧跟版本胶囊 `'v2.4.0'`（等宽 11px，Muted 字色，1px Line 边框，圆角 6px）链接至 `#changelog`。中右侧导航链接（Inter 14px，Muted，悬停变为 Text）：「演示」（`#demo`）、「特性」（`#features`）、「基准」（`#benchmarks`）、「更新日志」（`#changelog`）。最右侧：一个带 Lucide `Keyboard` 图标的幽灵图标按钮（提示/aria-label 为「键盘快捷键 (?)」），点击打开快捷键浮层；以及一个主按钮「安装」（Signal 背景，Signal Ink 文字，Lucide `Download` 16px），点击滚动至 `#install`。
   布局：高 60px，通栏，`sticky top-0`，`z-40`，背景 `rgba(10,11,13,0.78)` 配合 `backdrop-blur 10px`，页面滚动超过 8px 后显示 1px Line 底部边框。内部采用 1200px 容器，flex 水平两端对齐、垂直居中。768px 以下隐藏四个导航链接，仅保留字标、键盘快捷键按钮和「安装」按钮，不设汉堡菜单。
   动效：滚动触发时底部边框在 0.2s 内淡入。当前视口所在区块对应的导航链接（`IntersectionObserver`，`rootMargin: -40% 0 -55% 0`）文字切换为 Text 色并显示 1px Signal 下划线。
3. **首屏区（`#top`）** — 左列自上而下：(1) 公告链接胶囊：等宽 12px 胶囊，带 Signal 圆点，文案「v2.4.0 — 新增 41 条规则的一键修复建议」与 Lucide `ArrowRight` 14px，链接至 `#changelog`。(2) 主标题（展示字体）：「推送之前，代码审查已经完成。」(3) 副标题（Inter 18px，Muted，最大宽度 520px）：「[BRAND] 是一款面向 TypeScript、Go 与 Python 的本地优先代码审查命令行工具。它只分析变更内容，针对真实缺陷留下逐行批注，并附上按键即可应用的修复补丁。专为每天高频发布的工程团队打造。」(4) InstallBox 安装框（详见下文）。(5) 按钮行：幽灵按钮「查看 Diff 审查演示」配 Lucide `ArrowDown` 链接至 `#demo`，右侧配辅助提示「或按 ? 查看快捷键」（等宽 12px Faint，其中的 `?` 以 `Kbd` 组件渲染）。(6) 等宽 12px 事实数据行，以中点分隔，Muted 字色：「1.8s 中位审查 · 212 条规则 · 完全离线运行 · Apache-2.0 核心」。InstallBox 安装框：10px 圆角 Panel 容器，1px Line 边框；顶部三个标签页 `'npm'`、`'brew'`、`'npx'`（等宽 12px，激活态为 Text 色带 2px Signal 下划线，非激活态为 Muted）；主体行左侧为 Signal 色 `'$'` 提示符，中间为等宽 15px 命令（`'npm i -g ferrule'` / `'brew install ferrule'` / `'npx ferrule review'`，由 `[BRAND_SLUG]` 拼接生成），右侧为 32px 复制图标按钮（Lucide `Copy`，aria-label 为「复制安装命令」），点击复制当前可见命令。右列：终端窗口。标题栏（36px，Panel 2，1px Line 底部边框）：左侧三个 10px Line Strong 色圆点（不使用红黄绿交通灯配色），居中为等宽 12px Muted 标题 `'~/work/ledgerline — zsh'`，右侧两个 28px 图标按钮分别为 Lucide `Pause`/`Play`（暂停/继续切换）和 `RotateCcw`（重播，aria-label 为「重播终端会话」）。主体（Ink 背景，20px 内边距，桌面端固定高 420px / 移动端 360px，`overflow: hidden`，随新行输出自动滚动至底部以保持最新内容可见）。会话 1 逐行脚本（提示符为 Muted `'~/work/ledgerline'` + Signal `'(feat/retry-queue)'` + Text `'$'`）：输入命令 `'ferrule review --base main'`；输出 `'◆ ferrule 2.4.0 · 14 files changed · +312 −87'`（`◆` 为 Signal 色）；旋转器行 `'⠋ Reading diff and call sites…'`；替换为 `'✓ Reviewed in 1.8s'`（`✓` 为 Add 色）；随后列出五条发现，每条带对应严重级别色点 `●`、定宽级别词、Text 色文件路径、Muted 行号与 Muted 说明：`'high    src/billing/retry-queue.ts:40   async callback inside forEach is never awaited'`；`'high    src/api/webhooks.ts:118   signature compared with === (timing leak)'`；`'medium  src/billing/retry-queue.ts:46   retry limit hard-coded to 3'`；`'medium  internal/ledger/post.go:203   error from tx.Rollback() ignored'`；`'low     scripts/backfill.py:31   bare except swallows KeyboardInterrupt'`；汇总行 `'2 high · 2 medium · 1 low · 4 fixes available'`（各数字按严重级别着色）；输入命令 `'ferrule fix 1 2 --apply'`；输出 `'✓ Applied 2 fixes · re-reviewed in 0.4s · 0 high remaining'`。会话 2（先清空主体）：输入 `'ferrule review --staged'`；输出 `'✓ Reviewed 3 files in 0.6s'`；`'No high or medium findings. 1 low:'`；`'● low  src/ui/InvoiceTable.tsx:88  list key uses array index in a sortable table'`；输入 `'git commit -m "fix: await retries in queue"'`；输出 `'◆ ferrule pre-commit hook · passed in 0.3s'`；`'[feat/retry-queue 4e1c9a2] fix: await retries in queue'`；`'2 files changed, 9 insertions(+), 6 deletions(-)'`。完成后循环播放。
   布局：通栏区块，底层叠加 `.bg-grid` 背景，上内边距 96px、下内边距 112px（移动端 56px / 72px）。容器内 `lg`（≥1024px）采用 12 列网格：左侧文案占 5 列并垂直居中，右侧终端占 7 列。1024px 以下改为纵向堆叠，文案在上、终端在下，均为全宽。终端外框 1px Line 边框、10px 圆角，配柔和阴影 `0 30px 80px -30px rgba(198,244,50,0.12)`。移动端较长终端行按 2 空格悬挂缩进折行（字号 12px）。InstallBox 最大宽度 460px，移动端全宽。
   动效：加载时标题、副标题、安装框与事实数据行以 0.06s 错峰淡入上移。终端打字动效遵循「设计规范」说明。暂停键控制脚本启停，重播键从会话 1 重新开始，按快捷键 `r` 同样触发重播。
4. **Diff 审查演示（`#demo`）** — 区块标题块：眉标（等宽 12px 大写 Signal）「逐行审查」；标题「批注直达代码行，告别长篇大论。」；引言（Muted，最大宽度 600px）：「每条发现都精准锚定在对应代码行，标注严重级别与规则名，且大多数附带可直接应用的补丁。以下展示的正是上方终端中的 retry-queue 变更。」Diff 查看器文件头栏：Lucide `FileCode2` 16px、路径 `'src/billing/retry-queue.ts'`（等宽 13px Text）、Add 色 `'+9'` 与 Del 色 `'−6'`，右侧为等宽 12px 标签「Unified」和幽灵按钮「重播批注」（Lucide `RotateCcw`）。代码块头行（Panel 2，Info 字色）：`'@@ -38,8 +38,14 @@ export async function drainQueue(queue: RetryQueue)'`。代码行（旧行号 | 新行号 | 符号 | 代码）：`' 38 | 38 |   | export async function drainQueue(queue: RetryQueue) {'`；`' 39 | 39 |   |   const due = await queue.takeDue(new Date());'`；`' 40 |    | - |   due.forEach((job) => {'`；`' 41 |    | - |     chargeInvoice(job.invoiceId);'`；`'    | 40 | + |   due.forEach(async (job) => {'`；`'    | 41 | + |     await chargeInvoice(job.invoiceId);'`；`'    | 42 | + |     metrics.increment("billing.retry.charged");'`；`' 42 | 43 |   |   });'`；`' 43 | 44 |   |'`；`'    | 45 | + |   for (const job of queue.failed()) {'`；`'    | 46 | + |     if (job.attempts < 3) {'`；`'    | 47 | + |       queue.schedule(job, backoff(job.attempts));'`；`'    | 48 | + |     }'`；`'    | 49 | + |   }'`；`' 44 |    | - |   log.info(`drained ${due.length} jobs`);'`；`'    | 50 | + |   log.info(`drained ${due.length} jobs, ${queue.failed().length} failed`);'`；`' 45 | 51 |   | }'`。批注 1，位于新第 40 行下方——作者行：16px 字标图形、等宽 12px Text `'ferrule'`、规则名 `'async-foreach-await'`（等宽 12px Muted）、严重级别标签 `'high'`（Del 文字配 Del BG，1px Del/40% 边框）；正文：「`forEach` 会忽略每个异步回调返回的 Promise，导致 `drainQueue` 在账单尚未扣款前就提前结束，且扣款失败时无法捕获异常。」；「建议修复」标签下方为 Add 着色的迷你代码块：`'for (const job of due) {'` / `'  await chargeInvoice(job.invoiceId);'` / `'  metrics.increment("billing.retry.charged");'` / `'}'`；操作区：小型主按钮「应用修复」配 `Kbd` `'a'`，幽灵按钮「忽略」配 `Kbd` `'i'`。批注 2，位于新第 46 行下方——规则 `'magic-number'`，标签 `'medium'`（Warn）：「重试上限 3 同时硬编码在 `src/api/webhooks.ts:77`。请改为读取 `config.billing.maxRetries`，确保两处逻辑保持同步。」建议修复：`'if (job.attempts < config.billing.maxRetries) {'`。批注 3，位于新第 50 行下方——规则 `'structured-logging'`，标签 `'low'`（Info）：「`queue.failed()` 会再次遍历整个队列。建议复用上方循环的计数，并将字段以结构化数据传入以便日志检索。」建议修复：`'log.info("drained", { due: due.length, failed: failedCount });'`。右侧问题清单面板：标题「发现问题 · 3」，依次列出三条问题，含严重级别圆点、规则名及「第 40 行」等位置；底部为等宽 12px 汇总行「1.8s · 14 个文件 · 已检 212 条规则」。点击任一问题项，Diff 平滑滚动至对应代码行并触发高亮脉冲。
   布局：容器内 `lg` 采用 8/4 分栏：左侧 Diff 查看器占 8 列，右侧问题清单占 4 列并吸顶（`top: 84px`）。1024px 以下问题清单移至 Diff 下方作为全宽卡片。Diff 查看器采用 Panel 背景、1px Line 边框、10px 圆角、`overflow: hidden`。代码行使用 CSS Grid 四列 `44px | 44px | 20px | 1fr`；行号右对齐 Faint 色，符号位使用 Add/Del 色，新增行底色 Add BG，删除行底色 Del BG，上下文行透明；代码由手写分词器着色（关键字 Info、字符串 Add、数字 Warn、函数名 Text、标点 Muted）。批注作为通栏行插入对应锚定行之后：Panel 2 卡片、16px 内边距、桌面端左缩进 108px（移动端 8px）、1px Line 边框、6px 圆角，以及 2px 对应严重级别颜色的左侧边线。移动端代码区域在查看器内部横向滚动（12px 字号），批注卡片则适配查看器宽度自动换行；整页绝不产生横向滚动。
   动效：批注展开顺序遵循「设计规范」。点击「应用修复」（或在批注获焦 / 针对最新展开的未处理批注按 `a`）后，批注收起为单行已解决状态「已解决 · 已应用修复」配 Add 色 Lucide `CheckCircle2`，锚定代码行以 0.3s 交叉淡入淡出替换为建议代码，右侧问题清单中对应项变为带删除线的 Faint 文本；点击「忽略」则收起为「已忽略 · 原因：误报」。点击「重播批注」恢复原始 Diff 并重新播放展开序列。
5. **特性网格（`#features`）** — 眉标「团队切换的原因」；标题「无缝融入你现有的研发循环。」；引言：「保存时、提交时、CI 中，一套规则、一致输出。为每天高频发布的工程团队而生。」六个网格单元，每个含 20px Signal 色 Lucide 图标、标题（Inter 16px 字重 500）、正文（Muted 14.5px，2–3 行）及底部指标（等宽 12px Faint，顶部 1px Line 分隔线）：(1) `Zap` —「只审变更 Diff」—「仅读取改动代码块及其涉及的调用点，2,000 行的 PR 只需几秒而非几分钟。」—「1.8s 中位耗时」。(2) `HardDrive` —「完全本地运行」—「代码绝不离开你的笔记本或 CI 运行器。飞机上、隔离内网和严格代理环境下都能稳定工作。」—「0 字节上传」。(3) `Wand2` —「可直接应用的修复」—「绝大多数问题都附带补丁。行内预览、一键应用，[BRAND] 随即自动复审结果。」—「143 / 212 条规则支持自动修复」。(4) `ShieldAlert` —「默认开启安全规则」—「涵盖恒定时间签名比对、Diff 中的密钥泄露、不安全反序列化及字符串拼接 SQL 等风险。」—「38 条安全规则」。(5) `Keyboard` —「键盘优先的终端界面」—「`j`/`k` 上下移动，`a` 应用补丁，`i` 附理由忽略。运行 `ferrule review -i` 进入交互视图。」—「在本页按 ? 体验」。(6) `FileCog` —「单一配置文件」—「规则、级别与忽略路径统一写在代码旁的 `.ferrule.toml` 中，随代码一同接受评审。」—「`.ferrule.toml`」。网格下方为 `ConfigSnippet`：左侧文案块「一次配置，处处生效。」（展示字体 22px）+ Muted 说明「同一份配置文件同时驱动 pre-commit 钩子、CI 检查步骤与编辑器诊断。」；右侧为标题为 `'.ferrule.toml'` 的代码面板，内容为：`'[review]'` / `'base = "main"'` / `'fail_on = "high"'` / `'languages = ["typescript", "go", "python"]'` / `''` / `'[rules]'` / `'"async-foreach-await" = "high"'` / `'"magic-number" = { level = "medium", ignore = ["tests/**"] }'` / `'"structured-logging" = "low"'`，并附带复制按钮。
   布局：网格外框 10px 圆角、1px Line 边框、`overflow: hidden`，在 Line 背景上使用 `gap: 1px` 的网格，使所有单元共享细线边框；单元格采用 Panel 背景、24px 内边距。`lg` 为 3 列，`md`（≥768px）为 2 列，更窄为 1 列。`ConfigSnippet` 位于下方 48px 处：`lg` 下 5/7 分栏，1024px 以下上下堆叠；代码面板复用 Diff 查看器的标题栏样式。
   动效：单元格以 0.06s 错峰显现。悬停单元格时背景切换为 Panel 2，图标上移 2px（0.2s）。
6. **基准测试（`#benchmarks`）** — 眉标「性能基准」；标题「快到每次保存都能顺手跑一遍。」；标题旁附等宽 11px 徽章「示意数据」。分段标签页：「审查耗时」与「缺陷检出」。标签页「审查耗时」——副说明「审查 1,240 行 PR 所需秒数 · 越低越好」；自上而下各行（标签，数值）：`'[BRAND]'` `1.8s`、`'[BRAND] --deep'` `4.6s`、「多工具检查链（5 款工具）」`7.9s`、「云端托管审查机器人」`38.0s`、「调用大模型的审查脚本」`52.4s`。标签页「缺陷检出」——副说明「50 个预设缺陷的检出数量 · 越高越好」；各行：`'[BRAND] --deep'` `46`、`'[BRAND]'` `41`、「调用大模型的审查脚本」`33`、「云端托管审查机器人」`29`、「多工具检查链（5 款工具）」`17`。右列纵向堆叠三张指标卡：「21×」+「快于云端托管审查机器人」；「0.4s」+「应用修复后的复审耗时」；「92%」+「深度模式下预设缺陷检出率」。图表下方脚注（等宽 11.5px，Faint，最大宽 720px）：「以上为本页示意数据。基于虚构的 1,240 行 TypeScript 与 Go 合并请求（内置 50 个预设缺陷），在 10 核笔记本上运行 10 次取中位数测得。其余对照项均为通用工具类别，不指代任何具体产品。」
   布局：`lg` 下采用 8/4 分栏（左侧图表占 8 列，右侧指标卡占 4 列），1024px 以下改为堆叠，其中指标卡在 `md` 排为 3 列横排、移动端单列堆叠。每条柱状行结构：220px 标签列（等宽 13px；`[BRAND]` 行采用 Text 色并在前配 6px Signal 方块，其余为 Muted）| 轨道（高 28px，Panel 背景，1px Line 边框，6px 圆角）内含柱体（`[BRAND]` 行用 Signal 色，其余用 Line Strong）| 64px 右对齐数值列（等宽 14px，`[BRAND]` 用 Text，其余用 Muted）。柱体宽度 = 当前值 / 当前标签页最大值。640px 以下标签移至轨道上方，数值移至轨道右端内部。指标卡：Panel 背景，1px Line 边框，10px 圆角，24px 内边距，数值采用展示字体 40px Text 色且单位为 Signal 色，说明文字 Muted 14px。
   动效：柱条竞速与数字递增遵循「设计规范」；激活标签底块通过 `layoutId` 平滑滑动。指标卡数字进入视口时向上计数一次。
7. **生态集成（`#integrations`）** — 眉标「工作流集成」；标题「顺理成章接入你已有的审查节点。」两行带标签的芯片列表。「适用场景」（标签等宽 12px Faint）：Pre-commit 钩子、Pre-push 钩子、CI 流水线、合并请求批注、编辑器诊断 (LSP)、SARIF 输出、JSON 输出、Monorepo 仓库、自托管运行器、离线模式。「支持语言」：首先列出 TypeScript、Go、Python（来自 `[LANGUAGES]`，每项带 6px Signal 圆点表示「完整支持」），随后为 JavaScript、Rust、Java、Kotlin、Ruby、SQL（无圆点，末尾附等宽 10px `'beta'` 标记）。仅使用纯文字芯片，绝不放任何品牌 Logo。两行下方放置一条带复制按钮的单行等宽命令：`'$ ferrule hooks install'`，配 Muted 说明「一步安装 pre-commit 钩子」。
   布局：容器内两行间距 24px。芯片采用 `inline-flex`、等宽 13px、`6px 12px` 内边距、1px Line 边框、6px 圆角、Panel 背景，自动换行且间距 8px。`md` 及以上左侧标签列宽 140px；移动端标签置于芯片组上方。
   动效：每行芯片按 0.02s 错峰淡入；悬停时边框转为 Line Strong，文字转为 Text。
8. **更新日志预览（`#changelog`）** — 眉标「更新日志」；标题「每周持续迭代。」；Muted 说明「最近四个发布版本。破坏性变更极少出现，且始终附带自动迁移命令。」条目（版本号等宽 13px 字重 700、类型标签、单行变更说明）：`v2.4.0` [最新，Signal 标签] [`feat`]「新增 41 条规则的修复建议；`ferrule fix` 现会在应用后自动复审。」；`v2.3.2` [`fix`]「修复 Go 泛型误触发变量遮蔽规则的问题。」；`v2.3.0` [`perf`]「引入共享解析缓存，冷启动耗时从 420 ms 降至 140 ms。」；`v2.2.0` [`feat`]「交互式 TUI：`ferrule review -i`，支持 `j`/`k` 导航与行内应用补丁。」默认隐藏直至展开的较早版本：`v2.1.1` [`fix`]「SARIF 输出新增规则帮助文档。」；`v2.1.0` [`feat`]「Python 支持结束测试阶段，内置 64 条规则。」；`v2.0.0` [`breaking`]「配置迁移至 `.ferrule.toml`，可通过 `ferrule migrate` 自动转换旧文件。」；`v1.9.0` [`feat`]「新增钩子安装命令：`ferrule hooks install`。」列表下方按钮：「展开较早的 4 个版本」配 Lucide `ChevronDown`，点击切换为「收起」配 `ChevronUp`。不显示任何日期。
   布局：最大宽度 760px，容器内左对齐。纵向时间轴：左侧 7px 处绘制 1px Line 竖线；每个条目在竖线上落一个 9px 圆点（`v2.4.0` 为 Signal 色，其余为 Line Strong），右侧依次排列版本标签、类型标签（`feat` 用 Info，`fix` 与 `perf` 用 Add，`breaking` 用 Del；等宽 11px，1px 40% 透明度同色边框，6px 圆角）以及 Text 15px 变更说明（`md` 及以上同行显示，移动端换行至标签下方）。条目间距 20px。
   动效：条目以 0.05s 错峰显现；展开动效遵循「设计规范」。快捷键 `l` 可跳转至此区块。
9. **最终安装行动号召（`#install`）** — 居中主标题（展示字体桌面端 44px / 移动端 32px）：「30 秒跑起你的第一次代码审查。」Muted 副标题：「面向每天高频发布的工程团队免费开放，从个人项目到 Monorepo 皆可即用。无需账号，绝不上传。」居中复用与首屏共享标签页状态的 `InstallBox`。下方展示三条带复制按钮的编号等宽步骤行：`'1  npm i -g ferrule'`（随当前选中安装标签联动）、`'2  ferrule review --base main'`、`'3  ferrule hooks install'`。最下方放置幽灵按钮「键盘快捷键」配 `Kbd` `'?'`，点击打开浮层。
   布局：居中单列，最大宽度 620px，置于通栏带状背景内，背景叠加 Signal 径向微光（`radial-gradient(600px circle at 50% 0%, rgba(198,244,50,0.08), transparent 70%)`）与淡网格。步骤行：Panel 背景、1px Line 边框、6px 圆角、`12px 16px` 内边距、Signal 色步骤编号、Text 色命令、右侧复制图标按钮；行间距 8px。
   动效：进入视口时淡入上移。复制反馈与 Toast 遵循「设计规范」。
10. **页脚** — 左侧：字标与 Muted 简介「[BRAND] — 面向 TypeScript、Go 与 Python 的本地优先代码审查命令行工具。」中间与右侧两列链接——「产品」：演示、特性、基准、更新日志（均为哈希锚点）；「安装」：npm、brew、npx（点击直接复制对应命令并弹出 Toast，使用链接样式的按钮实现）。底栏（顶部 1px Line 分隔线，等宽 12px Faint）：左侧「© [BRAND] 贡献者 · Apache-2.0 核心」，右侧若保留 `[CREDIT]` 则展示署名链接。
    布局：容器内上内边距 64px、下内边距 40px，`md` 下采用 3 列网格（品牌列更宽：`2fr 1fr 1fr`），移动端纵向堆叠。底栏 flex 两端对齐，移动端自动换行。
    动效：仅保留链接悬停变色。
11. **快捷键浮层与右下角提示芯片（全局）** — 提示芯片：固定在右下角，等宽 12px，「按 ? 查看快捷键」配 `Kbd` `'?'`，Panel 背景、1px Line 边框、999px 圆角；点击打开浮层。快捷键浮层：弹窗标题「键盘快捷键」（展示字体 20px）配关闭按钮（Lucide `X`），下方为双列快捷键清单（左侧 Text 14px 说明，右侧 `Kbd` 按键）：`'?'` 打开此面板；`'Esc'` 关闭面板；`'c'` 复制安装命令；`'d'` 跳转至 Diff 演示；`'f'` 跳转至特性区；`'b'` 跳转至基准测试；`'l'` 跳转至更新日志；`'i'` 跳转至安装区；`'t'` 返回顶部；`'r'` 重播终端会话；`'a'` 应用当前展开的修复建议（当 Diff 演示位于视口内时）。底部提示行（等宽 12px Faint）：「在输入框中输入文字时快捷键自动禁用。」`Kbd` 组件：等宽 12px，最小宽度 22px，高度 22px，居中对齐，Panel 2 背景，1px Line Strong 边框配 2px 底部边框，6px 圆角。
    布局：浮层面板宽 `min(560px, 100vw - 32px)`，最大高 `80vh` 且内部可滚动，视口居中，Panel 背景、1px Line 边框、10px 圆角、24px 内边距；各行间以 1px Line 分隔。提示芯片距底部和右侧各 20px（移动端 16px），浮层打开时自动隐藏；移动端仅显示「快捷键」与 `Kbd`。
    动效：开关动画遵循「设计规范」。全局键盘监听自动忽略组合键（Ctrl/Meta/Alt）以及焦点在 `input`、`textarea` 或 `contenteditable` 中的按键；按 `'c'` 复制当前选中标签页的安装命令并弹出 Toast；各区块快捷键平滑滚动（开启减弱动效时瞬间跳转）。浮层设置 `role="dialog"`、`aria-modal="true"` 及指向标题的 `aria-labelledby`，打开时焦点移至关闭按钮，Tab 焦点锁定在浮层内部，关闭时焦点归还至触发元素。

## 素材
- image：不使用任何照片、插画或位图图片。全部视觉图形均在本项目内以代码绘制：字标图形（见「设计规范」中的内联 SVG 说明）、终端与 Diff 查看器外框、严重级别圆点、柱状图、背景网格（CSS 渐变）与噪点层（内联 SVG `feTurbulence` data URI）。请在 `ASSETS.md` 中注明这些图形均为本项目原创。
- image：`public/favicon.svg`：32x32 SVG，包含一个 `#C6F432` 填充的圆角正方形（`rx 7`）和两条 `#0A0B0D` 横杠（`x 7, y 11, width 14, height 3` 与 `x 11, y 18, width 14, height 3`，圆角均为 `rx 1.5`）——与字标图形一致。手写代码实现，勿用生成器。
- icon：`lucide-react` (ISC)，通过 npm 安装并按需 tree-shaking 引入：`Copy`、`Check`、`Download`、`Keyboard`、`ArrowRight`、`ArrowDown`、`Pause`、`Play`、`RotateCcw`、`FileCode2`、`CheckCircle2`、`Zap`、`HardDrive`、`Wand2`、`ShieldAlert`、`FileCog`、`ChevronDown`、`ChevronUp`、`X`。尺寸 16–20px，`strokeWidth: 1.75`。禁止使用 octicon 风格或代码托管平台专属图标，禁止使用任何品牌图标。
- font：通过 Fontsource npm 包本地自托管，在 `src/fonts.ts` 中导入，使 Vite 将 woff2 文件打包进 `dist/`：`@fontsource-variable/space-grotesk`（Space Grotesk，OFL-1.1，Florian Karsten）、`@fontsource-variable/inter`（Inter，OFL-1.1，Rasmus Andersson）、`@fontsource-variable/jetbrains-mono`（JetBrains Mono，OFL-1.1，JetBrains）。在 `ASSETS.md` 中列出全部三款字体的包名、上游来源与许可证。

## 禁忌事项
- 严禁包含任何形式的后端：不得编写服务端代码、API 路由、数据库、鉴权、统计分析、向外提交的表单或调用第三方 API。复制到剪贴板与快捷键浮层是仅有的页面外浏览器交互。
- 严禁从 fonts.googleapis.com、fonts.gstatic.com、Adobe Fonts 或任何 CDN 加载字体。仅通过上述三个 Fontsource 包本地自托管。
- 严禁使用 CDN `<script>`、`<link>` 或 import maps。所有脚本、样式、字体和图标必须位于项目内并打包进 `dist/`。
- 生产构建禁止生成 source map（`build.sourcemap: false`），且不得将 `src/` 复制到 `dist/` 中。
- 使用相对资源路径（Vite `base: './'`）。内部链接仅限 `index.html` 的哈希锚点（`#demo`、`#features`、`#benchmarks`、`#integrations`、`#changelog`、`#install`、`#top`）或 `./index.html`，不得使用裸目录路径或前导斜杠。不得存在指向不存在页面的死链。
- 除非用户主动要求，否则不得擅自更换技术栈（Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + Motion + lucide-react + Fontsource）。不引入路由库、UI 组件库、语法高亮库、图表库或 3D 引擎。
- 严禁出现真实代码审查、Lint、测试或 AI 编程工具的名称、Logo 或字标。产品只能是虚构的 `[BRAND]`，唯一标识即代码绘制的图形与排版字标。
- 基准柱状竞速中不得使用真实跑分数据或真实竞品名称。对照行仅限通用类别（「云端托管审查机器人」「多工具检查链（5 款工具）」「调用大模型的审查脚本」），全部数值均为虚构，并保留「示意数据」徽章与测试方法脚注。
- 集成区及其他任何位置均不得出现真实公司或开源项目 Logo；集成项以通用名称的纯文字芯片呈现，语言项以纯文字呈现。
- 严禁照搬真实代码托管网站的 Diff 视图样式、配色、边框或 octicon 风格图标。按规范从零绘制 Diff 查看器，并仅使用 Lucide 图标。
- 终端、Diff、配置与更新日志示例中严禁出现真实仓库名、用户名、人物或真实业务代码。请使用虚构的 `ledgerline` 仓库及本文提供的示例代码。
- 严禁使用商业字体或未授权定制字体：仅限自托管的 Space Grotesk、Inter 与 JetBrains Mono (OFL)。
- 仅限使用 MIT、ISC、BSD、Apache-2.0、0BSD、CC0 或 Unlicense 协议的依赖（字体为 OFL）。不得使用 Aceternity UI、Tailwind Plus / Tailwind UI 或付费模板代码，所有交互效果均需手写。
- 严禁使用照片、图库图片、占位图服务、Unsplash、Pexels 或 Pixabay。所有视觉均以代码绘制。
- 仅保留单一强调色：Signal 荧光绿。Add、Del、Warn 与 Info 仅作为语义色用于 Diff、严重级别与更新日志标签，绝不可用于按钮或标题。禁止紫色渐变、毛玻璃卡片或除指定两处柔和光晕（终端投影与最终 CTA 径向微光）之外的任何霓虹发光效果。
- 除可选的页脚 `[CREDIT]` 链接外，网站任何位置不得提及 VibeFather 及其定价、会员或相关数字。
- 严格遵循「设计规范」中的 `prefers-reduced-motion` 要求：打字、旋转器、批注展开与柱状竞速直接呈现终态。终端循环在离开视口或标签页隐藏时自动暂停。
- 无障碍要求：所有交互元素均可通过键盘聚焦，并具备清晰的 2px Signal 焦点环（`outline-offset: 2px`）；浮层锁定焦点且支持 `Esc` 关闭；标签页使用 `role="tablist"`/`"tab"` 与 `aria-selected`；终端主体设置 `aria-live="off"` 并为会话 1 提供 `sr-only` 摘要；复制按钮配备 `aria-label`；Toast 使用 `role="status"`。
- 必须在 1440×900 与 390×844 分辨率下正常渲染，零控制台报错且整页无横向滚动（仅 Diff 代码区与终端行可在各自容器内滚动）。剪贴板操作必须包裹在 `try/catch` 中并提供 textarea 降级方案。
- `dist/` 总体积控制在 20 MB 以内（目标 2 MB 以内）。
- 禁止出现 Lorem ipsum、占位填充词或浮夸营销词。无需添加 meta description、Open Graph 标签、JSON-LD 或 sitemap，仅保留 `<title>` 与 favicon。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/dark-developer-tool-launch-page · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 申请移除：https://vibefather.ai/takedown
