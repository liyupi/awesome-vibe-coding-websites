> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态字体作品集

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为常驻 [CITY] 的 [DISCIPLINE] [BRAND] 构建一个四页式作品集网站，以超大号可变字体本身作为核心视觉艺术。首屏由设计师姓名铺满，字母内部透出工作室实景照片；随着页面滚动，字母沿宽度轴分裂、拉伸并重新聚合。作品索引页是一组超大尺寸标题列表，悬停时字重与字宽动态演变，并伴随跟随光标移动的预览静帧。点击进入任意项目时，先播放全屏字体转场，再呈现案例详情。页面结构包含：`index.html`（首页）、`work.html`（带筛选的全部作品）、`case.html?slug=…`（案例详情页，无参数或未知参数时默认渲染首个项目）以及 `about.html`（关于页）。所有文案、项目列表与客户名单均集中存放在单一文件 `src/content.ts` 中。当变量值与默认值不同时，请重写全部标题、段落、项目与客户数据以契合新的人物与专业方向，同时严格保留既定的布局、动效与配色。

- 目标受众：来自广告代理机构、设计工作室、广播电视台与艺术节的艺术总监、制片人与品牌负责人，正在寻找擅长创作 [SPECIALTIES] 的合作者。他们浏览节奏很快，会在首屏即刻判断工艺水准，并在联系前点开两三个案例深入查看。
- 核心目标：让访客在五秒内感受到设计师对动态节奏的精准掌控，引导其进入至少一个案例详情页，并在页面末尾提供清晰的预约方式：包含 `mailto` 链接、一键复制邮箱按钮，以及预约状态说明 [AVAILABILITY]。
- 语调风格：自信、克制且精确。多用简短的陈述句与第一人称单数，杜绝空洞营销词。让字体负责发声，让文案保持冷静。演职表与数字必须具体：真实可信的周期时长、团队规模与电影节/艺术节名称，且全部为虚构。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript，多页面架构
- 样式：Tailwind CSS 3.4
- 依赖库：vite (MIT)、typescript (Apache-2.0)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、gsap（核心 + ScrollTrigger + Flip）(GSAP Standard License，免费且允许商业使用)、lenis (MIT)、lucide (ISC)、@fontsource-variable/anybody (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite 的 `vanilla-ts` 模板初始化项目。在项目根目录放置四个 HTML 入口文件：`index.html`、`work.html`、`case.html` 和 `about.html`，并在 `vite.config.ts` 的 `build.rollupOptions.input` 中注册全部四个入口。
  - `vite.config.ts` 配置：`base: './'`、`build.sourcemap: false`、`build.outDir: 'dist'`，并使用默认的 esbuild 压缩。不要将 `src/` 复制到 `dist/`。
  - `package.json` 脚本：`"dev": "vite"`、`"build": "tsc --noEmit && vite build"`、`"preview": "vite preview"`。
  - 字体：在 `src/styles/main.css` 中导入 `'@fontsource-variable/anybody/wdth.css'`（字体族 `'Anybody Variable'`，字重 100–900，字宽 50%–150%）、`'@fontsource-variable/inter'` 与 `'@fontsource-variable/jetbrains-mono'`。严禁从 CDN 加载字体。
  - `tailwind.config.ts`：`content: ['./*.html', './src/**/*.ts']`。扩展颜色：`ink` `#0B0B0C`、`ink-2` `#141416`、`paper` `#F2EFE8`、`paper-dim` `#A9A59C`、`line` `#2A2A2D`、`hot` `#FF4A1C` 与 `hot-deep` `#C7330F`。扩展 `fontFamily`：`display: ['Anybody Variable', 'sans-serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`、`mono: ['JetBrains Mono Variable', 'ui-monospace', 'monospace']`。
  - 所有展示型大字均通过 CSS 自定义属性驱动：`.vf { font-variation-settings: 'wght' var(--w, 800), 'wdth' var(--x, 100); }`。由 GSAP 对每个元素或单字 span 的 `--w` 与 `--x` 进行补间动画，切勿直接对 `font-weight` 或 `font-stretch` 做动画。
  - `src/content.ts` 导出以下数据：`site`（包含 `brand`、`discipline`、`city`、`specialties`、`availability`，以及由 `'hello@'` + 去除空格与变音符号后的小写品牌名（或对应拼音/英文标识）+ `'.studio'` 拼接而成的 `email`）、`services[]`、`clients[]`、`stats[]`、`experience[]`、`awards[]` 与 `projects[]`。每个项目包含 `slug`、`title`、`client`、`year`、`category`、`role`、`duration`、`team`、`tools[]`、`summary`、`brief`、`approach`、`outcome`、`quote {text, name, title}`、`stillSeed` 与 `accent`。所有页面均从此文件渲染。
  - `src/lib/split.ts`：编写一个零依赖的字符拆分器，将元素内的每个字符包裹进容器内的 `<span class="ch vf" aria-hidden="true">`，并在容器上通过 `aria-label` 设置完整文本。不要使用任何付费 GSAP 插件，无需 SplitText。
  - `src/lib/fit.ts`：`fitText(el)` 在 `font-size: 100px` 下测量元素宽度，并据此精确计算 `font-size`，使该行文字恰好撑满容器宽度。在窗口尺寸变化（防抖 150 ms）以及 `document.fonts.ready` 之后重新执行。
  - `src/lib/stills.ts`：`drawStill(canvas, seed, variant, t)` 用于绘制「素材」部分所述的代码生成动态静帧。纯 Canvas 2D 实现，按 `devicePixelRatio` 缩放且上限为 2。
  - `src/lib/transition.ts`：所有页面共用的全屏案例转场遮罩层。
  - `src/lib/smooth.ts`：以 `lerp: 0.1` 启动 Lenis。在 `lenis.on('scroll')` 中调用 `ScrollTrigger.update`，通过 `gsap.ticker` 驱动 `lenis.raf`，并将 `gsap.ticker.lagSmoothing(0)`。在 `prefers-reduced-motion` 下完全跳过 Lenis。
  - 在 `src/lib/gsap.ts` 中统一注册一次插件：`gsap.registerPlugin(ScrollTrigger, Flip)`，其余文件全部从此处导入 `gsap`。
  - 在 `main.css` 中添加 `@view-transition { navigation: auto; }`，让支持的浏览器在页面跳转间实现淡入淡出过渡；GSAP 遮罩仍为主转场效果，且必须在不支持 View Transitions 的浏览器中独立正常工作。
  - 网站图标：在 `public/favicon.svg` 编写手写内联 SVG，底色为炽橙 `#FF4A1C` 正方形，中央绘制近黑色的 [BRAND] 首字母/首字（采用粗壮宽体几何路径或文字）。每个页面的 `<title>` 格式为 `'[BRAND] — [DISCIPLINE]'`，内页前加页面名，例如 `'作品 — [BRAND]'`。
  - 在项目根目录创建 `ASSETS.md`，列出每一张图片文件的路径、来源 URL、作者与许可协议。

## 变量
- [BRAND] — 设计师或工作室名称（默认值："欧达 布伦纳"）。两个简短词组（若使用拉丁可变字形建议总长 8–14 个字母，以空格分隔）作为超大号字体最具视觉张力，用于首屏主视觉、文字标识与邮箱推导。
- [DISCIPLINE] — 专业方向（默认值："动态设计师与字体动画师"）。显示在姓名下方及页面标题中。
- [CITY] — 常驻城市（默认值："鹿特丹"）。显示在首屏元信息行、页脚与关于页。
- [SPECIALTIES] — 擅长领域（默认值："片头字幕、品牌动效与动态识别系统"）。用于串联开场宣言、服务列表及虚构作品集列表。
- [AVAILABILITY] — 预约档期说明（默认值："2027 年 2 月起接受项目预约"）。显示在首屏旋转徽章与联系区块中。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」署名链接，指向 https://vibefather.ai/t/kinetic-typography-portfolio（默认值：yes；删除本行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调与结构重写所有标题、段落、标签与图片说明；布局、色彩、字体与动效保持如下规范不变。
请将所有文案、图片路径和链接集中在同一个内容文件中（例如 `src/content.ts`），按区块建立键名，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kinetic-typography-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
