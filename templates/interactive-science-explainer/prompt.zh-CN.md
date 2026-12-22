> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式科学解说页

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容；其余所有规范均保持不变。

## 简介
这是一篇名为《以声消声》的单页滚动叙事（scrollytelling）科学解说专题，由虚构杂志 [BRAND] 出版。全文分四个章节解释 [DEVICE] 如何消除 [NOISE_SOURCE]：（1）声音即压力波：一个吸顶实时画布会随每一步滚动切换状态。（2）反相声波实验室：读者可拖动珊瑚色反相声波或操作 0–360° 滑块，当相位偏移至 180° 时叠加波形趋于平坦，同时实时读数显示最终声级。（3）耳罩内部构造：手绘风格内联 SVG 剖面图按步骤逐一绘制部件并配以编号标注。（4）降噪的边界：一组带动画的 SVG 堆叠柱状图，按频段展示主动降噪与被动隔音的效果差异。页面末尾设有一组 4 题即时反馈测验。所有图形均使用 Canvas 2D 或内联 SVG 绘制，不含任何音频、麦克风调用或位图图片。

- 受众：[READER]——充满好奇心的非专业读者，喜欢制作精良的杂志深度专题，习惯通过亲手交互而非阅读公式来理解原理。
- 目标：让一个核心概念豁然开朗——叠加一列与噪声相位完全相反的声波，就能让噪声消失。让读者通过滑块亲自验证这一现象，看清它在设备内部发生的位置，并通过测验检验理解。
- 语气：冷静、精准、温润，如同一篇上乘的科学杂志特稿。使用简短的陈述句，不用感叹号，不夸大渲染，不留未加解释的专业术语。配有图号、图注与克制的笃定感。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：纯 CSS（CSS 自定义属性）
- 依赖库：vite (MIT)、typescript (Apache-2.0)、@fontsource-variable/newsreader (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@5 quietwave -- --template vanilla-ts` 初始化项目。除上述三个 Fontsource 字体包外，不添加任何前端框架或运行时库。
  - `vite.config.ts`：设置 `base: './'`、`build.outDir` 为 `'dist'`、`build.sourcemap` 为 `false`、`build.minify` 为 `true`，不使用任何插件。
  - 在 `src/main.ts` 中导入字体：`'@fontsource-variable/newsreader/wght.css'`、`'@fontsource-variable/newsreader/wght-italic.css'`、`'@fontsource/ibm-plex-sans/400.css'`、`'/500.css'`、`'/600.css'`、`'@fontsource/ibm-plex-mono/400.css'`、`'/500.css'`。
  - 目录结构：`src/content.ts`（存放所有可见文案、测验数据与变量值）、`src/styles/tokens.css`（以 CSS 自定义属性定义色彩、字号层级与间距）、`src/styles/base.css`、`src/styles/sections.css`、`src/lib/canvas.ts`（适配 DPR 并集成 ResizeObserver 的画布工具）、`src/lib/motion.ts`（`prefers-reduced-motion` 检测及 lerp/ease 缓动工具）、`src/figures/pressure.ts`（图 1）、`src/figures/phaseLab.ts`（图 2）、`src/figures/earcup.ts`（生成图 3 的 SVG）、`src/figures/bands.ts`（图 4）、`src/scrolly.ts`（基于 IntersectionObserver 的分步滚动引擎）、`src/quiz.ts`、`src/main.ts`。
  - 在 `src/content.ts` 顶部以 `const VARS` 对象定义变量（`BRAND`、`DEVICE`、`NOISE_SOURCE`、`READER`、`ISSUE_LABEL`），并使用模板字符串构建所有文案。若变量值与默认值不同，请同步改写各章节文案，使其自然契合新设备与噪声源，同时保持原有结构、步骤数与测验题量不变。
  - `index.html` 仅保留语义化骨架（`header`、`main` 内包含 `id` 为 `hero`、`chapter-1`、`chapter-2`、`chapter-3`、`chapter-4`、`quiz` 的区块，以及 `footer`）。由 `main.ts` 从 `content.ts` 注入文案并挂载所有图表。
  - 每个画布须将 `width`/`height` 设为 CSS 尺寸 × `devicePixelRatio`（DPR 上限为 2），缩放绘图上下文，在 `ResizeObserver` 触发时重绘，并通过 `IntersectionObserver` 仅在画布进入视口时运行 `requestAnimationFrame`，离开视口即取消动画帧。
  - 所有关键帧与过渡效果集中在 `src/styles/sections.css` 中。JS 仅通过 data 属性（`data-step`、`data-active`、`data-state`）与 CSS 自定义属性切换状态。
  - `public/favicon.svg`：一个 32×32 的 `#F6F2EA` 方形底，内含一条青绿（`#1F7A7A`）正弦波与一条珊瑚红（`#E0654A`）反相正弦波相交，中央贯穿一条墨色（`#1B1E23`）平直线。在 `index.html` 中引用该图标。文档 `<title>` 为：`'[BRAND] — [DEVICE]的工作原理'`。
  - `package.json` 脚本：`dev = vite`，`build = tsc --noEmit && vite build`，`preview = vite preview`。

## 变量
- [BRAND] — 刊物名称（默认值："隼羽评论"）。出版该解说专题的虚构杂志名称，显示在刊头与页脚。
- [DEVICE] — 解说的设备（名词短语）（默认值："降噪耳机"）。用于标题、副题与章节正文，例如「[DEVICE]的工作原理」。
- [NOISE_SOURCE] — 被消除的稳态噪声（默认值："客机舱内的低频嗡鸣"）。用于句中描述的短语，应为平稳、低频的声音。
- [READER] — 目标读者群体（默认值："爱琢磨原理的通勤族"）。用于首屏署名行与收尾步骤。
- [ISSUE_LABEL] — 期号 / 栏目标签（默认值："第 14 期 · 声学专题"）。显示在刊头中品牌名旁的简短标签。
- [CREDIT] — 在页脚保留一个轻量的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/interactive-science-explainer（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值有所不同，请据此改写所有标题、段落、标签与图示说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范不变。
请将所有文案、资源路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-science-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
