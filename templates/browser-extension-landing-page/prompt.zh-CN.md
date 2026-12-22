> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器扩展落地页

请完全按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
用于发布 [BRAND] 的单页落地页——这是一款能 [JOB] 的浏览器扩展，通过 [SHORTCUT] 一键唤起。首屏放置纯代码绘制的浏览器模型，循环演绎扩展工作的脚本演示；下方配有同步联动的三步流程条、三项核心特性、隐私宣言、用户评价、代码绘制的安装按钮以及精简 FAQ。全站仅含单页 `index.html`，所有演示与交互均在浏览器本地运行，不提交任何数据。

- 目标受众：安装扩展前会逐条细看权限清单的人——开发者、文字创作者与标签页囤积者，他们希望先亲眼看到它如何工作，再决定是否给它留出一个工具栏席位。
- 核心目标：促成安装。访客在十秒内即可看到动态演示与安装按钮；两分钟内即可读完隐私承诺并点击下载。
- 语气风格：工坊式的坦诚直白：讲清它做什么、接触什么、绝不碰什么，再附上一句关于权限的冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/newsreader (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目，仅保留一个真实 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不得将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 集成 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线命名键名注册「设计规范」下的全部色彩（`graphite`、`panel`、`panel-2`、`line`、`paper`、`mist`、`amber`、`amber-deep`、`amber-mist`、`ink`、`good`），`fontFamily` 设为 `display: ['Newsreader Variable', 'Georgia', 'serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`、`mono: ['JetBrains Mono', 'ui-monospace', 'monospace']`。将 `borderRadius.DEFAULT` 设为 `10px`，并添加 `maxWidth: { container: '1180px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/newsreader'`、`'@fontsource-variable/inter'` 以及 `'@fontsource/jetbrains-mono/400.css'` 与 `'500.css'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带类型的全部文案、步骤、特性、评价、FAQ 行与演示文案）、`src/lib/brand.ts`（`brandSlug` 为将 [BRAND] 转小写并把连续非字母数字字符替换为 `'-'`，`downloadName = brandSlug + '-extension.zip'`，`emailDomain = 去除连字符的 brandSlug + '.com'`）。
  - 状态管理：`src/store/demo.ts` 为轻量外部状态库（`useSyncExternalStore`），保存演示步骤索引 `0–3` 与 `paused` 标志，由每 2.6s 触发一次的定时器驱动；鼠标悬停或聚焦在浏览器模型上时自动暂停，`prefers-reduced-motion` 下同样暂停并固定在第 3 步（整理完成的清爽状态）。
  - `src/components/` 下的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`、`InstallButtons.tsx`；`Hero.tsx`（含 `BrowserMock.tsx`）、`Steps.tsx`（`StepRow.tsx`）、`Features.tsx`（`FeatureCard.tsx`）、`Privacy.tsx`、`Reviews.tsx`（`ReviewCard.tsx`、纯 SVG 绘制的 `StarRow.tsx`）、`Faq.tsx`（`FaqRow.tsx`）。由 `src/pages/Home.tsx` 组合拼装。
  - `BrowserMock`：880×560px（`max-width: 100%`）的 CSS 浏览器窗口：顶栏含三颗细线灰窗口圆点、写着 `'longreads.example — 一篇极其杂乱的长文'` 的地址栏胶囊，以及工具栏区域（三枚灰色占位方块图标 + [BRAND] 扩展图标——22px 琥珀金圆角方块内嵌手绘纸页图形）。窗口内部为虚拟文章页（标题条、两列细线灰占位文本条，以及在第 0–1 步显示的四块广告位：带琥珀色斜叉线的灰色方框，内标 10px 等宽 `'AD'`）。演示循环：第 0 步杂乱网页静止待命（广告块轻微脉动）；第 1 步扩展图标轻弹一次，光标圆点移至图标上方；第 2 步从工具栏以弹簧缓动滑出弹出面板（260px 暖纸色卡片：品牌行、「阅读模式」开关、「栏宽」滑块以及浅灰提示「纯本地运行 — 无需账号」）；第 3 步页面瞬间蜕变：广告块在 300ms 内淡出并折叠消失，正文条扩展为宽敞易读的暖纸色阅读排版，弹出面板收起，工具栏图标上浮现一枚小巧的琥珀金「已完成」勾选标记。模型下方配 4 颗步骤圆点；悬停模型暂停轮播，点击或键盘操作圆点可跳转至对应步骤。
  - 虚拟网页内的全部内容均用 `div`/SVG 绘制——不使用截图、不放可读段落、不模仿任何真实网站布局。
  - 按「素材」要求创建 `public/favicon.svg`。`index.html`：`lang="zh-CN"`，`<meta name="theme-color" content="#15171C">`，`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`，`<title>[BRAND] — [JOB] 的浏览器扩展</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件与 `favicon.svg`，总体积控制在 5 MB 以内。

## 变量
- [BRAND] — 扩展名称（默认："静页"）。虚构浏览器扩展名，简洁凝练。用于字标、页面标题、工具栏图标提示、安装按钮、页脚与联系邮箱（`hello@` + 去除连字符的 `brandSlug` + `.com`）。严禁使用真实扩展品牌。
- [JOB] — 核心作用（默认："剔除网页干扰，还你干净易读的正文排版"）。以动词开头的具体短语，用于重写 H1、演示弹出面板、步骤与特性文案。保持务实精准。
- [SHORTCUT] — 快捷键（默认："Alt+Shift+H"）。用于唤起扩展的键盘快捷键，在首屏与步骤中以等宽字体呈现。纯属虚构，不照搬真实扩展默认键位。
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/browser-extension-landing-page（默认：是；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与演示文案——保持同等篇幅、语气与结构。布局、色彩、字体与动效保持原规范不变。
将所有文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块键名组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 石墨深灰 `#15171C` — 全局页面背景色。
- 面板深灰 `#1D2026` — 卡片、浏览器模型顶栏与 FAQ 行背景。
- 抬升炭灰 `#242830` — 悬停填充、抬升面板与地址栏胶囊底色。
- 细线灰 `#2E333C` — 1px 分割细线、卡片边框、占位文本条与输入框边框。
- 暖纸白 `#F1ECE1` — 主文字、弹出面板卡片、净化后正文条与标题色。
- 雾银灰 `#9BA1AC` — 次级文字、图注、眉标与占位文本条。
- 琥珀金 `#E2A13C` — 唯一强调色：扩展图标、主按钮、当前步骤圆点、开关控件、聚焦光环与星级图标。
- 深琥珀 `#C4842A` — 主按钮的悬停与按压态。
- 琥珀暗雾 `#3A2E1B` — 标签底色、选中态背景与浅染色面板。
- 深墨 `#191510` — 暖纸白或琥珀金填充上的文字色。
- 安心绿 `#7FB069` — 权限勾选、完成态与隐私确认对勾。

### 排版
- 展示字体：H1、H2、用户评价引语 —— Newsreader，温润的杂志编辑衬线体：Newsreader (OFL)，字重 400/600
- 正文与界面：正文、按钮、表单、图注、模型界面：Inter (OFL)，字重 400/500/600
- 等宽字体：快捷键、地址栏胶囊、模型内小标签：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：以 8px 为基础单位。容器最大宽度 1180px 并居中，侧边内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 100px、1024px 以下 76px、640px 以下 60px。字阶规范：H1 `clamp(40px, 5.4vw, 66px)` Newsreader 600、行高 1.06；H2 `clamp(26px, 3.5vw, 42px)` Newsreader 600；特性标题 Inter 600 17px；导语 Inter 400 17.5px / 1.65 暖纸白 90% 透明度；正文 15.5px / 1.7；眉标 Inter 600 12px 大写、字距 0.16em 雾银灰；图注 13px 雾银灰；等宽标签 JetBrains Mono 400 12.5px。按钮：高 50px，Inter 600 14px；主按钮琥珀金填充配深墨文字，次按钮 1px 细线灰边框配暖纸白文字。全局聚焦样式：2px 琥珀金外框，偏移 3px。
- 圆角：卡片、面板与按钮 10px；胶囊与步骤圆点 999px；浏览器模型窗口 14px。
- 动效：缓动曲线：`--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)` 用于入场显现；弹簧参数（`stiffness: 260, damping: 24`）用于扩展弹出面板，稳健如工坊器物。
- 动效：显现：由 `<Reveal>` 包裹的区块从 `opacity: 0`、`translateY(14px)` 起步，进入视口 15% 时经 700ms `--ease-out` 落位（Motion `whileInView` 单次触发），同级元素交错 70ms。
- 动效：浏览器模型脚本演示按「初始化配置」循环运行（每步 2.6s，悬停/聚焦暂停，点击圆点跳转）；在 `prefers-reduced-motion` 下停驻于完成态第 3 步且所有控件仍可操作。
- 动效：首屏：浏览器模型自 `translateY(20px) scale(0.98)` 入场；H1 逐行上升；快捷键帽以 40ms 交错轻弹入场。
- 动效：步骤条：激活步骤行左侧点亮琥珀金竖条，图标由雾银灰切换为琥珀金；状态变化以 200ms 交叉淡入淡出。
- 动效：隐私区块：四条承诺的安心绿对勾在首次可见时以 90ms 交错绘制 SVG 描边。
- 动效：评价区块：卡片以 70ms 交错显现；五颗琥珀星以 40ms 间隔逐颗填色。
- 动效：安装按钮：主按钮在悬停时浮现顶部 1px 琥珀金细亮边；版本标签始终静止不位移。
- 动效：FAQ：问答行 240ms 展开收起，加号图标旋转变为叉号。
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时于 260ms 内绘制出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` — 演示固定在完成态，关闭对勾描边绘制、关闭逐颗点星（直接呈琥珀色静态）、关闭弹窗弹簧（静态展开）；保留色彩与边框悬停效果。结合 `index.css` 的 `@media` 与 Motion 的 `useReducedMotion` 实现。
- 图像与视觉：全站不使用任何照片。所有视觉元素均由代码绘制：浏览器窗口与顶栏、虚拟文章页（仅用占位条，绝无可读段落）、广告占位块、弹出面板、步骤图标、星级行与站点图标。严禁任何浏览器厂商标识（不得出现 Chrome/Firefox/Edge/Safari 名称、Logo 或商店徽章）——安装按钮统一使用 lucide 图标与「安装至你的浏览器」文案通用绘制。图标仅使用 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 浏览器扩展落地页 (`index.html`)
1. **内容文件与文案规范** — 下文所有文案均按默认值编写（[BRAND] = 静页，[JOB] = 剔除网页干扰，还你干净易读的正文排版，[SHORTCUT] = Alt+Shift+H）。将全部文案、步骤、特性、评价、FAQ 行与演示标签统一存放在 `src/content.ts` 中并由此渲染。若任一变量变更，需相应重写 H1、步骤、特性、弹出面板标签与 FAQ，使之贴合新扩展且真实可信，同时维持相同的结构与数量（3 个步骤、3 项特性、3 条评价、4 条 FAQ）。步骤列表：「打开任意杂乱网页」「长文、菜谱或技术文档——[BRAND] 在工具栏里安静待命」；「按下 [SHORTCUT] 或轻点图标」「弹出面板就地展开，无需注册账号，不连云端」；「专注阅读」「页面瞬间沉静下来，噪声被真正请走，而不是藏在背后」。特性列表：「天生本地运行」「一切只在当前标签页完成，没有服务器也就无从泄露」；「趁手的快捷键」「一组快捷键，按站点记住偏好，栏宽随心调节」；「懂分寸的权限」「只向你要当前标签页权限，绝不打听你的浏览历史、钱包或家底」。评价列表（引语 · 姓名 · 身份）：「这是我装完之后第一个没卸载的扩展。」·「玛塔·科瓦尔斯卡」·「深度报道记者」；「过了四十岁，眼睛真的会感谢这个小工具。」·「德文·雷耶斯」·「博士研究生」；「不用登录账号，这本身就是最大卖点。」·「英格丽德·哈尔沃森」·「隐私极客」。FAQ：「支持哪些浏览器？」「支持各类主流现代浏览器；下方按钮保持克制诚实，不贴任何厂商徽章。」；「会把我看的网页发到别处吗？」「不会——压根没有所谓的『别处』，演示面板里写得清清楚楚。」；「需要申请什么权限？」「仅在点击时访问当前激活标签页，从不读取其他标签页。」；「真的完全免费吗？」「是的，菜单深处没有偷偷藏着付费专业版（示例文案）。」全站不展示虚假安装量或评分统计；用户评价为虚构示例内容。
   布局：不适用
   动效：不适用
2. **顶部导航栏** — 左侧：字标「[BRAND]」（Newsreader 600 20px 暖纸白），前配一枚小巧琥珀金方块图形；其下为「浏览器扩展」（10px 大写雾银灰）。右侧导航（Inter 500 14px）：「工作方式」→ `#how`、「核心特性」→ `#features`、「隐私承诺」→ `#privacy`，以及紧凑主按钮「立即安装」→ `#install`。720px 以下仅保留字标与按钮。
   布局：顶部粘性定位，高 68px，石墨深灰 92% 不透明度配背景虚化，底部 1px 细线灰边框。
3. **首屏** — 两列布局。左侧（5 列）：眉标「做好一件事，安安静静」；H1「只留正文，告别杂讯。」；导语「[BRAND] [JOB]——按下 [SHORTCUT] 即刻唤起，按站点记住你的习惯，关掉标签页便不留痕迹。」；行动行：主按钮「安装至你的浏览器」→ `#install`，次按钮「看它如何工作」→ `#demo`（平滑滚动至浏览器模型）；信任背书行（安心绿对勾）：「仅限当前标签页权限」「无需账号」「零遥测上报」；快捷键以两枚等宽键帽芯片呈现。右侧（7 列）：带步骤圆点的 `BrowserMock`，下方图注「脚本演示——你看什么网页，只属于你自己。」
   布局：石墨深灰背景，顶部内边距 120px；浏览器模型撑满所在列，最大宽度 880px。
4. **工作方式** — 区块 `id="how"`。眉标「工作方式」；H2「三步搞定，没有多余仪式。」此处以紧凑形态复用 `BrowserMock`（或衔接上方首屏模型，本页将其直接置于首屏下方并共享同一 `demo` 状态库）：模型下方排列三行 `StepRow`——序号（等宽 01–03 琥珀金）、标题（Inter 600 17px）与说明（Inter 15px 雾银灰）。激活步骤随脚本演示实时同步。
   布局：面板深灰微染背景；模型居中，下方三列横排步骤（800px 以下转为单列）。
5. **核心特性** — 区块 `id="features"`。眉标「你会得到什么」；H2「小巧工具，锋利趁手。」三张 `FeatureCard`（面板深灰底、细线灰边框）：琥珀暗雾底槽中的 lucide 图标（`Lock`、`Command`、`ShieldCheck`）、标题与内容清单说明。
   布局：石墨深灰背景；3 列间距 24px（860px 以下转为 1 列）。
6. **隐私承诺** — 区块 `id="privacy"`，面板深灰叠加琥珀暗雾浅染背景。眉标「隐私宣言」；H2「像权限弹窗一样直白，并且说到做到。」四条安心绿对勾承诺（SVG 描边绘制）：「无需账号」「没有要登录的门，自然没有丢数据的忧」；「零遥测上报」「唯一发出的网络请求，就是你自己打开的网页」；「仅限当前标签页」「只在唤起它的标签页生效，绝不翻看浏览记录」；「开放源码」「完整代码托管在代码仓库的 `[BRAND_SLUG]`（示例链接）」配静默 `'#'` 链接。图注：「虚构扩展的示例隐私声明。」
   布局：两列布局：左侧 4 列放标题，右侧 7 列（偏移 1 列）以细线分行展示四条承诺。
7. **用户评价** — 区块 `id="reviews"`。眉标「三位读者」；H2「简短评价，说点实在话。」三张 `ReviewCard`：`StarRow`（5 颗琥珀金 SVG 五角星）、引语（Newsreader 400 斜体 19px）、姓名（Inter 600 14px）与身份（13px 雾银灰）。
   布局：石墨深灰背景；3 列间距 24px（860px 以下转为 1 列）；卡片为面板深灰底配细线灰边框。
8. **下载安装** — 区块 `id="install"`。眉标「获取扩展」；H2「两个按钮，零诱导套路。」`InstallButtons`：主按钮「安装至你的浏览器」（lucide `Download` 图标）——静默锚点，附说明「演示提示：点击不会跳转商店」；次按钮「下载压缩包」（lucide `Package` 图标）并标注 `downloadName`。下方展示等宽信息行「v1.4 · 48 KB · 示例版本信息」以及小字说明「本页为模板演示；按钮仅作锚点，压缩包并不存在，但这份诚意是真的。」
   布局：面板深灰底色；居中纵向堆叠，最大宽度 560px。
9. **常见问题与页脚** — 四条 `FaqRow`（加号旋转变为叉号）置于面板深灰行容器内。页脚：左侧字标 + `'hello@' + emailDomain`；右侧「© [BRAND]。生于标签页，服务于标签页。」与指向 https://vibefather.ai 的「Built with a VibeFather template」链接。
   布局：FAQ 单列最大宽度 760px，石墨深灰背景；页脚高 76px，顶部细线灰边框。

## 素材
- 图像：无照片、无下载图片：所有视觉均由代码绘制（浏览器窗口、虚拟文章页、弹出面板、步骤图标、星级图标、站点图标）。切勿拉取或热链任何外部图片。
- 图像：在项目根目录编写 `ASSETS.md`，列出代码绘制素材（浏览器模型、虚拟页面、弹出面板、星级图标、站点图标——标注「代码原创绘制」）以及 npm 包：`@fontsource-variable/newsreader`、`@fontsource-variable/inter`、`@fontsource/jetbrains-mono` (OFL-1.1) 与 `lucide-react` (ISC)。
- 图标：仅使用 `lucide-react`：`ArrowDown`、`Check`、`Command`、`Download`、`Lock`、`MousePointerClick`、`Package`、`ShieldCheck`。描边宽度 1.75，尺寸 16–24px，颜色继承父级。`public/favicon.svg`：`viewBox="0 0 32 32"`，32×32 圆角方块填充 `#E2A13C`，内含深墨色（`#191510`）绘制的「静谧书页」图形（圆角矩形内含三条正文横线与一个画叉的微小干扰块）。严禁使用浏览器厂商标识或真实扩展图标。
- 字体：按「初始化配置」安装 `@fontsource-variable/newsreader`、`@fontsource-variable/inter` 与 `@fontsource/jetbrains-mono` 并在 `src/fonts.ts` 中导入，由 Vite 将 woff2 字体打包进 `dist/`。

## 禁忌事项
- 严禁后端、表单提交或 API 请求：安装按钮仅为带诚实说明的静默锚点；本页不设任何提交表单。
- 所有内部链接均指向具体文件名或页内锚点（`./index.html`、`#install`）——绝不指向裸目录；整站严格保持单页。
- 严禁出现浏览器厂商名称、标志或商店徽章（Chrome、Firefox、Edge、Safari 及其图形标志）；安装按钮必须通用绘制。
- 严禁模仿真实扩展程序、其界面或文案；浏览器模型内的示例网页仅允许使用通用占位条——绝不模仿可辨认网站、不放可读长段落、不展示真实广告。
- 严禁使用照片与人物图像；所有视觉元素均须由代码绘制；评价者仅列姓名，不配头像。
- 严禁将安装数、平均评分或商店排名作为真实数据展示；用户评价与版本号均为虚构示例并须明确标注。
- 全站完全自托管：字体经 Fontsource 打包，图标经 npm 包或内联 SVG 提供。严禁 CDN `<script>` 或 `<link>` 标签、严禁 Google Fonts、严禁统计脚本。
- 生产构建：代码压缩、无 sourcemap、不得将 `src/` 复制到 `dist/`，单条命令 `npm run build` 完成，输出目录 `dist/` 小于 5 MB。
- 全站不出现任何日期或年份；版本号清晰标注为示例。
- 除页脚署名链接外，站内文案不得提及 VibeFather；所有文案使用自然流畅的简体中文虚构编写。
- 严格遵循 `prefers-reduced-motion`：演示停驻在完成态且控件完整可用，关闭对勾描边动画、逐颗点星与弹窗弹簧；保留色彩与边框悬停效果。
- 页面必须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；步骤圆点、FAQ 与所有按钮均须支持纯键盘操作并带清晰聚焦光环。
- 保持工坊式平实语气：拒绝「颠覆体验」「增长黑客」等浮夸黑话；全部字符串集中存放在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-extension-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
