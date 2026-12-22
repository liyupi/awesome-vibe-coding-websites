> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态图形解说落地页

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND]（[PRODUCT]）构建单页落地页。首屏是一座完整的播放器画框，内置一部长达 60 秒的动态图形解说短片，全部在浏览器中通过内联 SVG 加一块轻量 Canvas 实时绘制而成：无视频文件、无图片文件、无音频文件。短片在单一主时间轴上按五个章节（[CHAPTERS]）分镜编排，外围配有一套真实可用的播放器控件：播放 / 暂停、带五段章节刻度的可拖拽时间轴、字幕、带静音切换的实时合成配乐、重播与键盘快捷键控制。暂停状态下的第 0 帧本身即是一幅完成度极高的平面海报（含主标题、几何图形与产品名称），即便在点击播放之前，首屏静态截图也已完整自洽。首屏之下设有四个功能板块，各自复用短片中的对应场景作为循环插画，且仅在进入视口时运行；随后依次呈现内测数据、定价方案、常见问题手风琴与抢先体验预约表单，通篇统一采用四色平涂丝网海报语言：番茄红、钴蓝、奶油白与墨黑。先围绕以下默认变量值撰写全站文案；若变量值发生变化，须将全部文案（包括短片画面内文字、字幕与任务卡片）同步改写贴合新主题，同时保持同等字数、条目数与时间节奏。所有文案集中存放在单一内容文件中。

- 目标受众：[AUDIENCE]。大多数访客通过手机上的分享链接进入页面，只给首屏一眼的时间，并据此决定是否按下播放键。
- 核心目标：用一分钟短片让访客彻底理解产品，或让不按播放的访客单凭首屏海报帧一眼看懂价值，随后收集邮箱以加入抢先体验名单。
- 语气风格：明快、笃定、略带幽默。短句为主，动词直白，不用感叹号，拒绝官腔套话。短片文案应像动态设计师的分镜脚本：一拍一个想法，说完即止。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：gsap 3.13 或更新版本（core、ScrollTrigger、MorphSVGPlugin）(GSAP standard license (free, commercial use allowed))、lucide-react (ISC)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/instrument-sans (OFL-1.1)、@fontsource/dm-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境与工程配置：
  - `vite.config.ts`：设置 `base: './'`、`build.outDir: 'dist'`、`build.sourcemap: false` 以及默认代码压缩。仅单个入口 `index.html`。不得将 `src/` 中的任何文件复制进 `dist/`。
  - `tailwind.config`：直接替换默认调色板（修改 `theme.colors` 而非 `extend`），严格限定为番茄红 `tomato #FF5A36`、钴蓝 `cobalt #2341FF`、奶油白 `cream #FFF4E0`、墨黑 `ink #14110F`，外加 `transparent` 与 `currentColor`。配置 `fontFamily`：`display`（`'Bricolage Grotesque Variable'`）、`text`（`'Instrument Sans Variable'`）与 `mono`（`'DM Mono'`）。严禁对颜色使用透明度修饰符（如 `bg-ink/50`），也禁止使用任何阴影、模糊或渐变工具类。
  - 所有字体均通过 Fontsource 包本地自托管。正文与等宽字体：在 `main.tsx` 中引入 `'@fontsource-variable/instrument-sans'` 以及 `'@fontsource/dm-mono/400.css'` 和 `'500.css'`。展示字体：在 `src/styles/fonts.css` 中自行声明 `@font-face`，指向 Fontsource 包内的 `files/bricolage-grotesque-latin-wdth-normal.woff2`（`font-family: 'Bricolage Grotesque Variable'`、`font-weight: 200 800`、`font-stretch: 75% 100%`、`font-display: block`），并在 `index.html` 中使用 `<link rel="preload" as="font" crossorigin>` 预加载同一份 woff2 文件，确保仅请求一次，且海报主标题首帧即以展示字体绘制，绝不闪现回退字体。
  - `index.html` 通过内联样式将 `html` 与 `body` 的背景色设为 `#FFF4E0`，确保从首个字节起页面即为奶油白，绝不闪白或闪黑。全站禁止任何加载动画、开屏页、骨架屏或旋转指示器。
  - 在 `main.tsx` 中一次性注册插件：`gsap.registerPlugin(ScrollTrigger, MorphSVGPlugin)`，分别从 `'gsap/ScrollTrigger'` 与 `'gsap/MorphSVGPlugin'` 引入。所有需要变形（morph）的图形均须以 `<path>` 元素编写。
  - 目录文件布局：`src/content.ts`（存放页面与短片中的全部字符串：带起止时间的字幕、章节标签、漫谈碎词、转写稿、任务、定价与 FAQ）；`src/film/Stage.tsx`（三层舞台结构）；`src/film/scenes/`（Poster、Ramble、Tap、Words、Sort、Sting：各自导出对应的 SVG `<g>` 与向时间轴添加补间的 `build` 函数）；`src/film/timeline.ts`（`buildFilm` 返回暂停状态的主时间轴，时长精确为 60 秒，并在 0、12、22、36 和 50 秒处打上 `ch1` 至 `ch5` 标签）；`src/film/wave.ts`（Canvas 声波绘制）；`src/film/Player.tsx`（播放器控件、字幕与键盘交互）；`src/audio/`（乐谱数据与 Web Audio 引擎）；`src/sections/`（首屏以下的全部页面区块）。
  - 时间轴时间是唯一真理来源。SVG 元素、Canvas 声波、数字计数、字幕、当前高亮章节与配乐进度全部由主时间轴当前时间派生。短片内部严禁使用 `setTimeout`、CSS keyframes 或自由运行的 `requestAnimationFrame` 循环。无论通过正常播放还是拖拽定位到达任意时刻 `t`，画面都必须精确一致；对时间轴末端进行补齐，确保总时长精确等于 60 秒。
  - 功能板块的循环动画通过同一套场景 `build` 函数传入 `loop` 选项构建独立的 GSAP 时间轴，绝不复制粘贴场景绘制代码。
  - 音频完全基于浏览器原生 Web Audio API。`AudioContext` 与音频模块仅在访客首次点击「播放」时懒加载创建，绝不在页面加载时提前初始化。
  - 初始 JavaScript 体积经 gzip 压缩后不超过 200 KB。海报帧直接包含在 React 首次渲染结果中（静态 SVG 属性即等同于第 0 帧状态），无需等待 GSAP 初始化后才显现。
  - 添加 `public/favicon.svg`（番茄红圆形内嵌墨黑对勾）以及纯文本页面标题：`[BRAND] - [HEADLINE]`。在项目根目录编写 `ASSETS.md`，列出三款字体、图标集与 GSAP 的来源、作者及许可证。

## 变量
- [BRAND] — 应用名称（默认：「絮语」）。简短原创名称，作为海报帧字标与片尾 Logo 定版。
- [PRODUCT] — 一句话产品定义（默认：「一款把凌乱语音备忘录整理成清晰待办清单的应用」）。用于补全「[BRAND] 是……」句式。短片按五拍展开：凌乱输入、一键采集、语音转字、归类排周、收束回报。
- [AUDIENCE] — 目标人群（默认：「习惯边说边思考的人：日程排满的自由职业者、家长与团队负责人」）。用于挑选示例、任务名称与用户证言。
- [HEADLINE] — 海报主标题（默认：「随口乱说。井然有序。」）。严格为两句极短陈述句，每句不超过 14 个字符。在海报帧与片尾定版中第一行用墨黑，第二行用钴蓝。
- [CHAPTERS] — 五个章节标签（默认：「漫谈, 轻按, 成字, 归类, 清单」）。以逗号分隔，按短片顺序排列（痛点、采集、转写、归类、成果），每个标签不超过 14 个字符。
- [PRO_PRICE] — 中档方案月费（默认：「¥42」）。包含货币符号。
- [CREDIT] — 在页脚保留一枚小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/motion-graphics-explainer-landing-page（默认：开启；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签和图片描述——保持同等篇幅、语气与结构。布局、色彩、字体与动效保持原样不变。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/motion-graphics-explainer-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
