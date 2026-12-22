> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 模板库落地页

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
为原创 Vibe Coding 网站模板库 [BRAND] 打造单页主页。每个模板均附带可交互在线演示、构建它的完整提示词以及 `DESIGN.md`，用户可直接把提示词粘贴进 Claude Code、Codex、Cursor 或 Lovable 一键复现。整页呈现暗调技术美学：近黑中性底色、极细 1px 边框、等宽细节，以及唯一一抹酸性青柠强调色。首屏下方是一面自动滚动的浏览器窗口卡片墙，每张卡片皆为纯 CSS/SVG 绘制的原创微型网站。其后依次为：使用流程（选样 / 复制 / 上线）、本周热门模板、按类型浏览及数量统计、接入你的编码代理（CLI / MCP / Skill 代码标签页）、带席位进度条的 Pro 早鸟通道、常见问答与高密度页脚。

- 目标受众：使用 AI 编码代理搭建网站、需要扎实起步设计与可稳定复现提示词的开发者、设计师和独立创造者。
- 核心目标：让访客在五秒内明白每个模板都是「可运行的演示 + 可直接复制的提示词」，进而引导他们浏览模板（主行动按钮）、配置 CLI/MCP/Skill，或通过 mailto 链接申请 Pro 早鸟资格。
- 语调风格：精准、克制、讲究工艺。使用简短陈述句与具象名词，禁用夸张热词（不得出现「颠覆性」「超级赋能」「释放潜能」等）与注水文案。每个标题直指该区块所承载的内容。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 引入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。单页 `index.html`，通过 Hash 锚点（`#how`、`#trending`、`#types`、`#agent`、`#pro`、`#faq`）跳转各区块。
  - 通过 PostCSS 接入 Tailwind 3.4（tailwindcss + postcss + autoprefixer）。在 `theme.extend.colors` 中注册下文色板，并在 `theme.extend.fontFamily` 中注册三套字体（`display`、`sans`、`mono`）。
  - 将跑马灯关键帧、极光漂移、光标闪烁与 `prefers-reduced-motion` 覆盖规则写入 `src/index.css`。
  - `vite.config.ts`：`base: './'`、`build: { sourcemap: false, outDir: 'dist' }`，插件 `@vitejs/plugin-react`。切勿将 `src/` 复制到 `dist/`。
  - `dist/` 仅含 `index.html`、带哈希的 JS/CSS、自托管 woff2 字体与 `favicon.svg`，体积远低于 20 MB（预计低于 1 MB）。

## 变量
- [BRAND] — 品牌名称（默认："流光索引"）。用于页眉与页脚文字字标、`<title>`、FAQ 标题及版权行。
- [BRAND_SLUG] — CLI / 包标识（默认："lumen-index"）。用于代码片段中的小写标识：`npx [BRAND_SLUG]`、`[BRAND_SLUG]-mcp`、`[BRAND_SLUG]-templates`。
- [CONTACT_EMAIL] — 联系邮箱（默认："hello@example.com"）。用于 Pro 早鸟申请 mailto 按钮与页脚联系链接。
- [SPOTS_TOTAL] — Pro 早鸟总席位（默认："500"）。进度条虚构占位总数，非真实数据。
- [SPOTS_CLAIMED] — Pro 早鸟已领席位（默认："312"）。虚构占位数值，进度条填充比例为 `SPOTS_CLAIMED / SPOTS_TOTAL`。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/template-library-landing-page（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。若你的变量值不同，请按相同长度、语调与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需改动组件。

## 设计规范
### 色彩
- 深墨 Ink `#0a0b0a` — 页面背景；青柠按钮上的文字色
- 面板 Panel `#111311` — 区块面板、代码面板主体、卡片主体、眉标胶囊
- 浮层 Raised `#171a17` — 悬停背景、浏览器窗口顶栏、激活标签页
- 细线 Line `#232723` — 全局 1px 极细边框与分割线
- 强线 Line Strong `#2f342f` — 按钮描边、类输入框边框、浏览器三圆点、进度槽边框
- 骨白 Bone `#ecefe8` — 主文字与标题
- 暖灰 Ash `#9aa197` — 正文与次要文字
- 烟灰 Smoke `#6b7268` — 等宽标签、辅助注脚、代码注释、URL 胶囊
- 酸青柠 Acid `#c6f432` — 唯一强调色：主 CTA 填充、步骤大数字、进度条填充、光标、勾选图标、悬停描边（55% 不透明度）；绝不用于大面积铺底或正文文字
- 暗青柠 Acid Dim `#9fc426` — 主 CTA 悬停填充色
- 极光绿 Aurora Green `rgba(104,150,102,0.22)` — 仅首屏左上径向辉光
- 极光青 Aurora Teal `rgba(47,111,106,0.20)` — 仅首屏右上径向辉光
- 极光琥珀 Aurora Amber `rgba(170,126,52,0.12)` — 仅首屏中央径向辉光
- 语法青 Syntax Teal `#7fb8a8` — 代码键名与命令行参数
- 语法沙 Syntax Sand `#d8c08a` — 代码字符串

### 字体排版
- 展示字体：H1、H2、卡片标题、类型列表名、页脚巨型字标：Bricolage Grotesque Variable (`@fontsource-variable/bricolage-grotesque`) (OFL)，字重 500/600/700
- 正文字体：正文、导航、按钮、FAQ：Inter Variable (`@fontsource-variable/inter`) (OFL)，字重 400/500/600
- 等宽字体：眉标、步骤标签、分类标签、计数、URL 胶囊、代码面板、席位数字：JetBrains Mono Variable (`@fontsource-variable/jetbrains-mono`) (OFL)，字重 400/500

### 布局与动效
- 间距：8px 基础单位。容器最大宽度 1240px、居中、水平内边距 24px（640px 以下 20px）。区块纵向内边距桌面 128px、移动 88px。区块头部块：等宽标签 → 16px → H2 → 16px → 17px 暖灰导语（最大宽 620px）→ 48px → 正文内容。字阶：H1 72px/1.02、字重 600、字距 -0.03em（640px 以下 44px）；H2 48px/1.05、字重 600、-0.025em（移动 34px）；卡片标题 18px/1.3、字重 600；正文 17px/1.6；首屏副标 19px/1.55；等宽标签 12px 大写、字距 0.08em。网格间距：演示墙 16px，模板目录 20px。
- 圆角：浏览器框架卡与目录卡 10px；代码面板与 Pro 面板 14px；按钮 8px；标签、眉标与 URL 胶囊 999px；微型网站内部图形 2–4px。除胶囊外无大于 14px 的圆角。
- 动效：首屏跑马灯：演示墙每一行均为 Flex 轨道，内置两份重复卡片列表；每张卡片 `margin-right: 16px`，经 `translateX(0 → -50%)` 无缝循环。A、C 行向左移动，B、D 行向右移动（`animation-direction: reverse`）。周期分别为 A 64s、B 76s、C 58s、D 70s，linear 无限循环；悬停某行时设为 `animation-play-state: paused`。
- 动效：首屏极光：三枚绝对定位 60vw 圆盘，使用 `radial-gradient(closest-side, color, transparent)` 加 `filter: blur(80px)`，以 24s `ease-in-out infinite alternate` 缓慢漂移（位移 ±4% 并缩放 1 → 1.08），延迟错开为 0s、-8s、-16s。
- 动效：眉标酸青柠圆点在 2.4s 内做 `1 → 0.35 → 1` 透明度呼吸脉动。
- 动效：区块显现：Motion `whileInView`，`initial: {opacity:0, y:16}`、`animate: {opacity:1, y:0}`，时长 0.5s，缓动 `[0.22,1,0.36,1]`，`viewport: {once:true, margin:'-80px'}`，子项交错 0.06s。
- 动效：目录卡与演示卡悬停：200ms 内 `translateY(-2px)` 且边框转为 `rgba(198,244,50,0.55)`。筛选切换采用 Motion `AnimatePresence` 搭配 `layout`：卡片在 0.25s 内淡入并由 scale 0.98 → 1。
- 动效：类型列表行悬停（仅桌面端 ≥1024px）：底色变 `Raised`，`ArrowUpRight` 图标右移 6px 并转 `Acid`，下方缩略图带在 300ms 内从 height 0 展开至 76px。
- 动效：代码面板：末行尾部附加 8×16px 酸青柠方块光标，以 `1.1s steps(1)` 闪烁；复制图标在 Copy → Check 之间切换维持 1.6s。
- 动效：Pro 席位条：滚入视口时在 1.2s `ease-out` 内从 0 填充至已领百分比宽度。
- 动效：FAQ：答案借助 Motion 在 0.3s 内自动高度展开，展开时 `Plus` 图标旋转 45°。
- 动效：顶栏：当 `scrollY > 8` 时，200ms 内由透明过渡为 `rgba(10,11,10,0.78)` 配 `backdrop-filter: blur(10px)` 与底部 1px `Line` 边框。
- 动效：`prefers-reduced-motion: reduce` 下停止跑马灯（`animation: none`，静态展示首份卡片并允许轨道 `overflow-x: auto`）、停止极光漂移、眉标脉动与光标闪烁（光标常亮），通过 `useReducedMotion` 令 Motion 显现瞬时完成，进度条直接显示终态宽度。
- 图像与视觉：全站不使用任何照片或位图。全部视觉由代码生成：(1) CSS 径向渐变绘制的首屏极光；(2) 首屏上的微弱 64px 极细网格，由两条 `rgba(236,239,232,0.035)` 1px 线性渐变构成并配 `radial-gradient(ellipse at 50% 20%, black, transparent 70%)` 遮罩；(3) 十二套原创微型网站，每个皆为以百分比定位 div 与内联 SVG 绘制的 React 组件，可无损缩放至任意卡片尺寸。微型网站各自采用低饱和调色板（奶油、陶土、橄榄、青绿、沙色、铁锈、芥末、炭黑），绝不使用酸青柠，也绝不出现蓝紫或紫粉渐变；除浏览器顶栏 URL 胶囊外不含可读文字，也不含 Logo、人物或角色。

## 页面与区块
### [BRAND] — 附带提示词与在线演示的网站模板库（`/index.html`）
1. **文档头部** — `<title>[BRAND] — 附带提示词与在线演示的网站模板库</title>`、`theme-color` 为 `#0a0b0a`、`lang='zh-CN'`。图标 `public/favicon.svg`：32×32 圆角矩形（`rx="7"`）填 `#c6f432`，内嵌两条 `#0a0b0a` 竖柱（`x=10` 与 `x=18`，宽 4，高 14 与 9，底边对齐 `y=23`）。该图标同时作为品牌几何标志，纯属原创几何图形，非任何既有 Logo。
   布局：整页严格仅有一个 H1（首屏），每个区块含一个 H2。各区块为 `<main>` 内的 `<section id=...>` 地标，页眉与页脚分别使用 `<header>` 与 `<footer>`。
2. **粘性顶栏** — 左侧：22px 品牌标志（同 favicon SVG）加 18px Bricolage 600 `Bone` 文字字标 `'[BRAND]'`。中间导航（14px Inter 500 `Ash`，悬停 `Bone`）：「工作原理」（`#how`）、「本周热门」（`#trending`）、「按类型浏览」（`#types`）、「代理接入」（`#agent`）、「常见问答」（`#faq`）。右侧：幽灵链接「Pro 早鸟通道」（`#pro`，前附 6px `Acid` 圆点），以及主按钮「浏览模板」（`#trending`，`Acid` 填充、`Ink` 文字、14px Inter 600、高 36px、内边距 `0 14px`、圆角 8px、悬停 `Acid Dim`）。
   布局：`position: sticky; top: 0; z-50; height: 64px;` 全宽，内部容器 1240px，`flex justify-between items-center`。1024px 以下隐藏中间导航与幽灵链接，由 20px Lucide `Menu` 按钮展开顶栏下方全宽下拉面板（`Ink` 背景、`Line` 边框、纵向堆叠 48px 高链接项、底部放置主按钮），打开时图标换为 `X`，点击链接即收起。
   动效：页顶透明，`scrollY > 8` 后 200ms 过渡至模糊 `Ink` 底色与底部极细线。
3. **首屏与自动滚动演示墙** — 眉标胶囊（12px 等宽 `Smoke`、`Line Strong` 边框、`Panel` 底色、内边距 `6px 12px`）：脉动 6px `Acid` 圆点接「每周上新模板 · 附完整提示词与 DESIGN.md」。H1（`Bone`）：「专为 Vibe Coding 打造的网站模板，附带生成它的完整提示词。」副标（19px `Ash`，最大宽 640px）：「先点开在线演示实际体验，再一键复制完整提示词与 DESIGN.md，粘贴进 Claude Code、Codex 或 Cursor，编码代理一次运行即可复现高度一致的站点。」双行动按钮：主按钮「浏览模板」配 Lucide `ArrowRight`（高 48px、内边距 `0 22px`、`Acid` 底、`Ink` 字、16px Inter 600）链至 `#trending`；次按钮「工作原理」（高 48px、1px `Line Strong` 边框、`Bone` 字、悬停 `Raised`）链至 `#how`。按钮下方一行 12px 等宽 `Smoke` 说明：「适配工具  Claude Code · Codex · Cursor · Lovable」（纯文本，无 Logo）。

演示墙：12 套原创微型网站（`MiniSite` 组件，按 id 索引）。每张卡片皆为浏览器窗框：1px `Line` 边框、圆角 10px、`overflow: hidden`、`Panel` 背景；顶栏占卡高 9%（最小 18px）、`Raised` 底色，左侧三枚 5px `#3a3f3a` 圆点（间距 4px），居中 URL 胶囊（宽 46%、背景 `#0f110f`、8–9px 等宽 `Smoke`）显示虚拟域名；下方视口呈现代绘画面。12 套配方（坐标均为百分比）：
1 `fernhouse.demo`：底色 `#efe9dc`。顶栏左 6% 一条 `#1d1b17` 色条（18%×3%），右侧三条 6% 短条。主标题区左 6%、顶 24% 与 36% 处两条 `#1d1b17` 色条（宽 62% 与 44%、高 9%）。顶 52% 处 `#c8643b` 胶囊（16%×7%）。右侧两枚交叠圆：直径 30% 的 `#c8643b` 与直径 22% 的 `#d9c9a8`。
2 `quarry.demo`：底色 `#e8e4d8`。内缩 8% 的 2×2 块格，2px `#111` 边框；左上块填 `#e0b341`，右下块置两条粗 `#111` 横条。
3 `tidepool.demo`：底色 `#0f2a28`。顶 20% 与 31% 处两条居中 `#e6efe9` 条（宽 58% 与 40%、高 8%），45% 处居中 `#d39a3a` 胶囊（18%×8%），底部宽 `#163a37` 圆角面板（80%×30%）内含三条 `#5fb3a3` 短条。
4 `kiln.demo`：底色 `#1a1816`。顶条 `#d9c9a8`（20%×3%）。3×2 卡片网格（间距 4%），六格线性渐变依次为 `#b5653a→#7a3b22`、`#d9c9a8→#a8946c`、`#5b6b4a→#39432d`、`#c8643b→#e0b341`、`#3a3f3a→#1d1b17`、`#a8946c→#5b6b4a`。
5 `parceldocs.demo`：底色 `#f4f2ec`。左侧栏宽 22%（右边框 `#ddd8cb`）排布七条长短不一的 `#c9c4b6` 色条；主区含 `#1d1b17` 标题条、三条 `#c9c4b6` 正文线及 `#1b1d1b` 代码块（70%×34%，内含 `#7fb8a8`、`#d8c08a`、`#ecefe8` 短条）。
6 `stillwater.demo`：底色 `#121512`。三栏定价卡（各宽 26%，`Line` 边框），中栏上移 4% 并带 `#8fa05a` 边框与顶部色条；每栏含价格条、四条细线与按钮条。
7 `mothradio.demo`：底色 `#d8cfbd`。居中 `#efe8da` 窗口（70%×66%，2px `#2a2620` 边框），标题栏用 `#2a2620` 的 `repeating-linear-gradient` 条纹，窗内绘 SVG 折线波形（描边 `#2a2620`、宽 1.5）与小型播放三角。
8 `gridline.demo`：底色 `#f2f0ea`，每 12.5% 绘 1px `rgba(0,0,0,0.08)` 网格线。左侧 40% 覆盖 `#d9472b` 色块（满高减 10% 内边距），右侧纵向叠放三条 `#111` 横条（分别占剩余宽度的 80%、64%、48%）。
9 `saltmarsh.demo`：上部 60% 为 `#e9c88f→#7fa9a0` 天空渐变，左 62% / 顶 30% 处 18% 直径 `#f3e3b8` 太阳圆；下部 40% 为 `#2f5d58` 海面带，绘三条 1px `rgba(255,255,255,0.25)` 波纹线，左上两条白色短条。
10 `hexalabs.demo`：底色 `#0b0f0e` 配微弱点阵。居中 SVG 等距线框立方体（六边形外框加三条内棱，描边 `#5fb3a3`、宽 1），左下置 `#ecefe8` 标题短条。
11 `pocketarcade.demo`：底色 `#10170f`。10×6 方形网格（`#1a2419`），9 格亮起 `#9bd36a` 构成贪吃蛇路径，1 格 `#e0b341` 为食物，右上置得分条。
12 `copperline.demo`：底色 `#111311`。左 14% `#171a17` 侧轨含四条短条；顶行三张 KPI 卡片（`Line` 边框），各含 `#ecefe8` 数字条与 `Ash` 标签条；下方 SVG 折线图（描边 `#d39a3a`、宽 1.5）配 `#d39a3a` 20% 至 0 面积渐变填充。
四行排列顺序（每轨渲染两份循环）：A = `1,2,3,4,5,6,7,8,9,10,11,12`；B = `7,12,9,1,10,4,11,3,6,8,2,5`；C = `10,5,8,11,2,9,6,12,1,7,3,4`；D = `4,9,6,2,12,11,8,5,7,3,10,1`。
   布局：区块 `position: relative; overflow: hidden`，顶部内边距 152px（移动 120px）。底层为极光层（`z-0; pointer-events: none`）与带遮罩的极细网格：绿光中心位于 18% / 8%，青光位于 78% / 0%，琥珀光位于 55% / 38%。文字块居中：眉标、H1（最大宽 980px，上距 24px）、副标（上距 24px）、按钮组（上距 36px，间距 12px，允许换行）、适配工具行（上距 28px）。演示墙全出血（100vw），上距 72px，行距 16px；卡片尺寸 ≥1024px 为 280×184px，640–1023px 为 240×158px，640px 以下为 200×132px；≥1024px 显示 A–D 四行，1024px 以下显示 A–C 三行。每行施加 `mask-image: linear-gradient(90deg, transparent, #000 8%, #000 92%, transparent)`，演示墙底部 35% 覆盖由透明至 `Ink` 的渐变遮罩自然融入页面。极光仅存在于首屏。
   动效：跑马灯按动效规范运行，支持悬停暂停与卡片悬停微抬；首屏文案加载时交错显现；减弱动态效果下全静止。
4. **工作原理（`#how`）** — 等宽标签 `'工作原理'`。H2：「Vibe Coding 模板三步走：选样、复制、上线。」导语：「从相中在线演示到站点在本地跑通，只需三步。」
步骤 01 · 选样。标题：「挑选在线演示」。文案：「在决定动手之前，先打开任意模板亲自点击体验真实成品。所见即提示词所生成的效果。」产物行（12px 等宽 `Smoke`，`Panel` 底配 `Line` 边框，圆角 6px，内边距 `8px 10px`）：`'demo/fernhouse → index.html'`。
步骤 02 · 复制。标题：「复制提示词与 DESIGN.md」。文案：「每个模板都随附完整提示词与锁定色板、字体、间距与动效的 DESIGN.md，一键即可全部带走。」产物行：`'prompt.md  ·  DESIGN.md'`。
步骤 03 · 上线。标题：「交给编码代理直接构建」。文案：「粘贴进 Claude Code、Codex、Cursor 或 Lovable。提示词已明确写清技术栈、区块与文案，构建结果高度贴近演示。」产物行：`'$ npm run build  ✓ dist/'`。
   布局：≥768px 为三列网格（以下纵向堆叠），上下设 1px `Line` 边框，列间以 1px `Line` 竖线分隔（堆叠时改横线）。每列内边距 40px：顶部 40px JetBrains Mono 500 `Acid` 序号 `'01'`/`'02'`/`'03'`，同基线接 12px 大写 `Smoke` 标签 `' / 选样'` 等；其下 28px 处为 24px Bricolage 600 `Bone` 标题，12px 处为 16px `Ash` 文案，24px 处为产物行。
   动效：三列按 0.06s 交错显现。
5. **本周热门模板（`#trending`）** — 等宽标签 `'本周热门'`。H2：「本周最受欢迎的网站模板。」右侧对齐带 `ArrowRight` 的「全部模板类型」链接跳至 `#types`。筛选胶囊（12px 等宽、高 30px、`Line Strong` 边框；激活胶囊为 `Bone` 边框与 `Bone` 字，未激活为 `Smoke`）：全部、落地页、仪表盘、作品集、文档站、定价页、3D。六张卡片各自复用 `MiniSite` 预览：
- Fernhouse：预览 1，标签 `落地页 · 杂志风`，技术栈 `'Vite + React'`
- Copperline：预览 12，标签 `仪表盘 · 暗色`，`'React + Tailwind'`
- Gridline：预览 8，标签 `作品集 · 瑞士风`，`'Astro'`
- Parcel Docs：预览 5，标签 `文档站 · 极简`，`'Vite + React'`
- Stillwater：预览 6，标签 `定价页 · SaaS`，`'React + Tailwind'`
- Hexa Labs：预览 10，标签 `3D · WebGL`，`'three.js'`
每张卡片首个标签决定其所属筛选分组。卡片主体展示：名称（18px Bricolage 600）、11px 等宽标签胶囊（`Line` 边框、`Smoke` 字），以及底行左侧 12px 等宽 `Smoke` 技术栈与右侧「复制提示词」按钮（14px Lucide `Copy` 加文字，13px Inter 500，`Line Strong` 边框，高 30px）。点击按钮在 `try/catch` 内向剪贴板写入 `'# <Name> — 提示词预览\n按 [BRAND] 上记载的规范构建 <Name> 模板。'`，并切换为 `Check` 加「已复制」维持 1.6s。
   布局：头部行 `flex justify-between items-end`（移动端堆叠）。筛选胶囊间距 8px、上距 32px，移动端横向滚动。卡片网格 ≥1024px 三列、≥640px 两列、以下单列，间距 20px、上距 32px。每张卡片 `Line` 边框、圆角 10px、`Panel` 底色，顶部齐边嵌入 16/10 浏览器框架预览，主体内边距 18px。卡片使用 `<article>` 元素，整卡不为链接。
   动效：悬停微抬并显现 55% 不透明度青柠描边；筛选切换由 `AnimatePresence` + `layout` 完成淡入缩放。
6. **按类型浏览（`#types`）** — 等宽标签 `'按类型浏览'`。H2：「按站点类型浏览模板。」导语：「从单屏落地页到多面板数据后台，每种类型都有针对该形态调校的专属提示词。」八行条目，每行含类型名、一行简介、虚构计数与三枚悬停缩略图 id：
- 落地页：「首屏、背书、定价与行动召唤。」28 (1, 3, 9)
- SaaS 产品：「功能导览与特性矩阵。」19 (3, 6, 12)
- 作品集：「案例研究与视觉导向网格。」16 (4, 8, 1)
- 文档与博客：「侧边栏、代码块与长文排版。」11 (5, 2, 8)
- 定价页：「方案卡片、计费切换与对比表。」8 (6, 3, 12)
- 仪表盘：「图表、关键指标与高密度表格。」9 (12, 2, 6)
- 3D 与 WebGL：「画布场景与着色器首屏。」7 (10, 9, 11)
- 小游戏：「开箱即玩的轻量互动网页。」5 (11, 7, 10)
上述数量均为虚构示例数字。
   布局：≥1024px 采用 12 列网格：左侧 4 列放置粘性区块头（`position: sticky; top: 96px`），右侧 8 列为列表；1024px 以下上下堆叠。每行皆为 `<a href='#trending'>`，带 1px `Line` 底边框（首行加顶边框），内边距 `22px 8px`，三区布局：左侧为名称（28px Bricolage 500 `Bone`，移动 22px）与下方 15px `Ash` 简介；右侧为 36px JetBrains Mono 500 `Bone` 计数（悬停转 `Acid`）与 20px `Smoke` `ArrowUpRight`；名称区下方隐藏悬停缩略图条，内含三枚 116×76px 浏览器框缩略图（间距 8px），默认 `height: 0; overflow: hidden`，悬停展开。
   动效：行悬停展开见动效规范（仅桌面端），各行交错显现。
7. **接入你的编码代理（`#agent`）** — 等宽标签 `'代理接入'`。H2：「在编码代理中直接调用：CLI、MCP 或 Skill。」文案：「无需离开终端即可检索目录并拉取提示词，任选你的代理原生支持的接入方式。」三条要点各配 18px `Smoke` Lucide 图标：`Terminal` —「CLI — 一条命令检索并下载 `prompt.md`。」；`Plug` —「MCP — 让编码代理以工具形式查询模板。」；`BookOpen` —「Skill — 即插即用的技能指令文件，适配支持 Skill 的代理。」
代码面板标签页（图标加标签）：`CLI` | `MCP` | `Skill`。标签内容（13.5px/1.7 JetBrains Mono）：
CLI：
`$ npx [BRAND_SLUG] search "dark saas landing"`
`$ npx [BRAND_SLUG] get lumen-index --out ./prompt.md`
`$ claude "按 ./prompt.md 中的规范构建该网站"`
MCP（文件标签 `'mcp.json'`）：
`{
  "mcpServers": {
    "[BRAND_SLUG]": {
      "command": "npx",
      "args": ["-y", "[BRAND_SLUG]-mcp"]
    }
  }
}`
Skill（文件标签 `'SKILL.md'`）：
`---
name: [BRAND_SLUG]-templates
description: 检索网站模板并严格按其提示词完成构建。
---
# 1. 在模板库中检索契合需求的模板。
# 2. 获取对应的 prompt.md 与 DESIGN.md。
# 3. 严格遵循提示词规范并保留其指定的技术栈。`
语法配色：`$` 提示符为 `Acid`，命令为 `Bone`，参数与 JSON 键为 `Syntax Teal`，字符串为 `Syntax Sand`，`#` 注释行与 frontmatter 分隔线为 `Smoke`。复制按钮复制当前激活标签页的纯文本。
   布局：≥1024px 两栏（5/7 比例，间距 64px），以下堆叠。代码面板圆角 14px、`Line` 边框、`Panel` 底色；顶栏高 44px 带 `Line` 底边框，左侧为标签按钮（12px 等宽，激活态 `Raised` 底与 `Bone` 字，未激活 `Smoke`，配 `role='tablist'` 与 `aria-selected`），右侧为 11px 等宽 `Smoke` 文件标签与 16px 复制图标按钮（Copy → Check，`aria-label='复制代码片段'`）。主体内边距 24px，`<pre>` 允许横向滚动且 `min-height: 220px`，末行后附闪烁的酸青柠方块光标。
   动效：标签切换时内容以 0.15s 交叉淡化，光标持续闪烁，复制图标切换反馈。
8. **Pro 早鸟通道（`#pro`）** — 等宽标签 `'PRO · 早鸟通道'`。H2：「Pro 早鸟通道 —— 限量开放。」文案：「Pro 专为每周高频交付站点的创作者打造。我们分批放开名额，让每位早期成员都能直接投票决定下一批上架的模板。」四项权益（配 16px `Acid` Lucide `Check`）：「含完整提示词的多页站点模板」、「全新 Pro 模板上线当日即刻解锁」、「投票决定下一批开发的模板方向」、「支持将 DESIGN.md 导出为设计变量（Design Tokens）」。席位进度条：左侧 13px 等宽 `'已领取 [SPOTS_CLAIMED] / [SPOTS_TOTAL] 个席位'`，右侧 `Acid` 展示四舍五入百分比；轨道高 8px、底色 `#1d211d`、边框 `Line Strong`、圆角 999px，填充色 `Acid`。按钮：「申请早鸟资格」配 `ArrowRight`（主按钮样式，高 48px），为 `<a href='mailto:[CONTACT_EMAIL]?subject=Pro%20early%20access'>`。按钮下方 13px `Smoke` 提示：「现在无需付款，席位开放时我们将发邮件通知你。」
   布局：容器内单张面板：圆角 14px、`Line` 边框、`Panel` 底色，内边距 56px（移动 28px）。≥1024px 两栏布局：左侧文案与权益，右侧垂直居中的进度条、按钮与附注。面板顶部以伪元素加一条微弱的 1px 高光线：`linear-gradient(90deg, transparent, rgba(198,244,50,0.5), transparent)`。不加毛玻璃，不铺渐变底色。
   动效：进度条滚入视口时平滑填充，面板整体淡入上浮。
9. **常见问答（`#faq`）** — 等宽标签 `'常见问答'`。H2：「关于 [BRAND] 模板的常见问题。」六组问答：
1「什么是 Vibe Coding 模板？」——「一套完整的网站设计，加上能精准构建它的提示词。你只需把提示词交给 AI 编码代理生成代码，而不必面对空白目录从零摸索。」
2「提示词支持哪些编码代理？」——「任何能够读取长提示词并编辑文件的编码代理都适用，包括 Claude Code、Codex、Cursor、Lovable 及同类工具。提示词明确锁定了技术栈，代理无需猜测。」
3「最终生成的站点会和在线演示一模一样吗？」——「高度接近。提示词固定了色彩、字体、区块、文案与动效，我们的演示站本身就是由同一份提示词零额外手改生成的；不同次运行之间出现细微差异属正常现象。」
4「DESIGN.md 文件里包含什么？」——「模板背后的完整设计系统：色标及其职责、字阶、间距、圆角、动效规范与禁忌清单。将其留在代码仓库中，后续迭代也能始终维持统一风格。」
5「可以用这些模板搭建哪些类型的网站？」——「落地页、作品集、文档站、仪表盘与轻量互动小游戏。每个模板均为原创，选用宽松开源协议的依赖库与自托管开源字体，并在页面注明许可信息。」
6「使用模板需要后端或注册账号吗？」——「不需要。每个模板都会构建为可任意托管的纯静态文件；仅在 Pro 功能开放后使用 Pro 特性时才需要账号。」
   布局：≥1024px 两栏：左 4/12 为区块头，右 8/12 为手风琴。每项为带 `Line` 底边框与 `22px 0` 内边距的 `<button aria-expanded>` 行，问题 18px Inter 500 `Bone`，右侧 18px `Smoke` `Plus` 图标；答案 16px/1.65 `Ash`，最大宽 640px，`padding-bottom: 22px`。每次仅展开一项，默认展开第 1 项。
   动效：同动效规范中的高度动画与 `Plus` 旋转。
10. **页脚** — 顶行：品牌标志与 `'[BRAND]'` 字标、一行 15px `Ash` 简介「自带构建提示词的原创网站模板库。」，右侧 12px 等宽「返回顶部 ↑」链接至 `#top`。四列链接（列标题 12px 等宽大写 `Smoke`，链接 14px Inter `Ash` 悬停 `Bone`，行距 10px）：
模板分类 — 落地页、SaaS 产品、作品集、文档与博客、仪表盘（均指向 `#types`）
产品功能 — 工作原理（`#how`）、本周热门（`#trending`）、代理接入（`#agent`）、Pro 早鸟通道（`#pro`）
文档资源 — 常见问答（`#faq`）、提示词规范（`#how`）、DESIGN.md 指南（`#faq`）、更新日志（`./index.html`）
关于我们 — 关于（`./index.html`）、联系我们（`mailto:[CONTACT_EMAIL]`）、服务条款（`./index.html`）、隐私政策（`./index.html`）
巨型描边字标：`'[BRAND]'`（Bricolage 700，`clamp(64px, 16vw, 220px)`，字距 -0.04em，透明填充加 `-webkit-text-stroke: 1px` `Line Strong`，`aria-hidden`）。底行（12px 等宽 `Smoke`）：左侧 `'© 2026 [BRAND] · 原创模板，演示内容均为虚构。'`；右侧为本提示词 Credit 项定义的可选署名链接（若有）及 `'所有演示均为纯静态文件。'`
   布局：顶部 1px `Line` 边框，`padding-top: 72px`。顶行 `flex justify-between`。链接列在 ≥768px 为四列网格、以下两列，上距 56px。巨型字标居中、上距 72px、行高 0.8 并设 `overflow: hidden` 令底缘微裁。底行带 `Line` 顶边框、内边距 `20px 0`，`flex wrap justify-between`。

## 素材
- 字体：安装 `@fontsource-variable/bricolage-grotesque`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono` 并在 `src/main.tsx` 一次性引入。Tailwind `fontFamily`：`display: ['Bricolage Grotesque Variable', 'system-ui', 'sans-serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`、`mono: ['JetBrains Mono Variable', 'ui-monospace', 'monospace']`。woff2 字体由 Vite 打包进 `dist/`。
- 图标：仅使用 `lucide-react` 中的 ArrowRight、ArrowUpRight、Copy、Check、Plus、Menu、X、Terminal、Plug、BookOpen，描边 1.75，取色自色板。严禁使用任何 Emoji。
- 图标：按「文档头部」规范手写 `public/favicon.svg`：酸青柠圆角矩形配两条深墨竖柱，同时内联复用为页眉与页脚的品牌标志。
- 图像：无任何独立图片文件。全部视觉（极光、极细网格、十二套微型网站预览、线框立方体、折线图、音频波形）皆在 React 组件内以 CSS 或内联 SVG 生成（`src/components/MiniSite.tsx` 含 1–12 配方、`BrowserFrame.tsx`、`Aurora.tsx`）。

## 禁忌事项
- 严禁任何后端：无服务端代码、API 路由、数据库、鉴权、统计或第三方 API。Pro 按钮仅为 mailto 链接，无向外提交的表单。
- 严禁从 `fonts.googleapis.com`、`fonts.gstatic.com`、Adobe Fonts 或任何 CDN 加载字体，仅通过 Fontsource 自托管。
- 严禁 CDN `<script>` 或 `<link>` 标签，所有脚本、样式、字体与图标均本地打包。
- 生产构建不生成 Source Map（`build.sourcemap: false`），不得将 `src/` 复制到 `dist/`。
- 一律使用相对资源路径（Vite `base: './'`）。所有站内链接均为本页 Hash 锚点或指向具体文件名如 `./index.html`，不得指向裸目录。
- 除非用户明确要求，否则不得更换技术栈（Vite + React + TypeScript + Tailwind 3.4 + Motion + Lucide + Fontsource）。
- 严禁抄袭任何真实模板市场的 Logo、字标、主页文案、标题或口号。品牌仅以 `[BRAND]` 纯文本搭配本文原创几何标志呈现。
- 严禁使用真实模板截图、演示缩略图、照片或位图；每张演示卡均为纯 CSS/SVG 绘制的虚构微型网站。
- 演示墙与全站均不得出现真实品牌 Logo、产品名、真实人物、吉祥物或游戏/动漫角色。微型网站域名统一使用虚构后缀 `'.demo'`。
- 切勿将定价、席位数或模板计数宣称为真实事实；所有数字均为变量或本规范虚构的占位值，且页面不展示具体价格。
- 严禁蓝紫或紫粉渐变、霓虹发光、泛滥毛玻璃卡片（仅粘性顶栏允许背景模糊）以及 Emoji 图标。
- 酸青柠（`#c6f432`）是唯一强调色，仅用于 CTA、步骤数字、进度条填充、勾选图标、光标、`$` 提示符与悬停描边，绝不用于大面积铺底或正文文字；微型网站内绝不使用青柠色。
- 极光辉光仅限首屏，除 Pro 面板顶部 1px 高光线外，其他区块一律不加背景渐变。
- 禁用商业或自定义字体，仅使用 Bricolage Grotesque、Inter 与 JetBrains Mono（OFL）。
- 严禁引入超出 MIT、ISC、BSD、Apache-2.0、0BSD、CC0、Unlicense（字体为 OFL）许可范围的依赖；禁止使用 Aceternity UI、Tailwind Plus/Tailwind UI 或付费模板代码，跑马灯与所有动效均须从零编写。
- 严格尊重 `prefers-reduced-motion`：停止跑马灯、极光漂移、脉动与光标闪烁，并令区块显现瞬时完成。
- 在 1440×900 与 390×844 下必须正常渲染，控制台零报错且无整页横向滚动条（仅跑马灯轨道与筛选胶囊可在各自容器内横向溢出）。
- `dist/` 体积保持在 20 MB 以内。
- 禁止注水文案、Lorem Ipsum 或夸大热词，严格采用本文给出的标题与行动按钮，全页仅设一个 H1。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/template-library-landing-page · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 许可） · 申请下架：https://vibefather.ai/takedown
