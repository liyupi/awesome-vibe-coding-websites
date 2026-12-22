> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手绘滚动讲解

严格按照以下说明构建此网站。仅将 `[VARIABLES]` 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND] 打造一个单页滚动驱动的手绘科普讲解网站，用六个手绘场景加一张总览图，生动讲清 [TOPIC] 的运作原理。一位名为 [NARRATOR_NAME] 的原创火柴人讲解员站在用胶带贴在横格笔记本纸上的索引卡片旁。随着滚动推进，每一笔 SVG 线条都会逐步勾勒出来（由 GSAP ScrollTrigger scrub 驱动 `stroke-dashoffset`）——画出场景涂鸦、荧光笔涂色、带弯箭头的标注，以及逐字浮现的对白气泡。六个场景按顺序对应六大 [KEY_PARTS]。结尾总览页将六幅涂鸦汇聚成一张完整流程图，并配上手绘按钮。全站视觉均由代码绘制，不含任何位图。

- 目标受众：[AUDIENCE]。带着好奇心点进来的访客，希望花大约三分钟搞懂一个原理，而不是啃一本厚厚的教科书。
- 核心目标：让访客循序渐进地理解 [TOPIC]，每幕只讲清一个核心概念，读完后脑中留下一张清晰的总览流程图。结尾按钮邀请访客重看动画或直接打印复习页。
- 语气风格：温暖、俏皮、平易近人，就像一位友善的哥哥姐姐在笔记本上边画边讲。句子简短，每个场景带一句轻松的小幽默，除非旁有标注解释，否则不抛晦涩术语。以下所有文案均按默认值编写。若任意变量不同于默认值，请按新值重写所有标题、说明、气泡、标注与总览句，保持相近字数与结构，全部文案集中存放在 `src/content.ts` 中。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：原生 CSS
- 依赖库：gsap（core + ScrollTrigger）（GSAP Standard License，免费且允许商用）、@fontsource/caveat-brush（OFL-1.1）、@fontsource/patrick-hand（OFL-1.1）、@fontsource/atkinson-hyperlegible（OFL-1.1）、vite（MIT）、typescript（Apache-2.0）
- 构建命令：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@5 . -- --template vanilla-ts` 初始化项目，随后删除默认生成的 `counter.ts`、默认 CSS 与默认 SVG。
  - 安装依赖：`npm i gsap@3 @fontsource/caveat-brush @fontsource/patrick-hand @fontsource/atkinson-hyperlegible`。
  - `vite.config.ts`：`export defineConfig({ base: './', build: { outDir: 'dist', sourcemap: false, minify: true, assetsInlineLimit: 0 } })`。
  - 目录结构：`src/content.ts`（变量 + 全站文案 + 场景数组）、`src/glyphs.ts`（12 枚手绘涂鸦图标库）、`src/narrator.ts`（火柴人 SVG + 姿态路径数据）、`src/draw.ts`（线条描绘辅助函数）、`src/scenes.ts`（构建场景 DOM 与时间轴）、`src/progress.ts`（进度轨迹）、`src/recap.ts`、`src/main.ts`、`src/styles.css`。
  - `src/content.ts` 导出 `VARS = { BRAND, TOPIC, AUDIENCE, KEY_PARTS, NARRATOR_NAME }` 与强类型 `scenes` 数组：`{ id: 1-6, part: string, glyph: GlyphKey, glyphText?: string[], accent: string, title: string, note: string, bubble: string, labels: [{ text, corner: 'tl'|'tr'|'bl'|'br' }, { text, corner }], pose: PoseKey }`，以及 `intro`、`recap`、`cheatSheet` 与 `footer` 文案对象。启动时由该文件动态构建 DOM，`index.html` 中不得硬编码文案。
  - 在 `src/main.ts` 中导入 `'@fontsource/caveat-brush/400.css'`、`'@fontsource/patrick-hand/400.css'`、`'@fontsource/atkinson-hyperlegible/400.css'` 与 `'@fontsource/atkinson-hyperlegible/700.css'`，随后导入 `'./styles.css'`。
  - 注册 `gsap.registerPlugin(ScrollTrigger)`。使用 `gsap.matchMedia()` 区分三种条件：桌面端 `'(min-width: 900px) and (prefers-reduced-motion: no-preference)'`、移动端 `'(max-width: 899px) and (prefers-reduced-motion: no-preference)'`、减弱动效 `'(prefers-reduced-motion: reduce)'`。
  - `draw.ts`：`prepStroke(path)` 读取 `path.getTotalLength()`，设置 `style.strokeDasharray = length` 与 `style.strokeDashoffset = length`。`drawTo(tl, paths, start, dur)` 添加 `strokeDashoffset` 归零的补间（`ease: 'none'`），并均匀错峰分布于各条路径。严禁使用 DrawSVG 付费插件。
  - 在 `document.fonts.ready` 完成后调用 `ScrollTrigger.refresh()`，并在防抖（200 ms）的窗口 `resize` 时再次调用。
  - 所有 CSS 自定义属性（颜色、字体、间距）均置于 `src/styles.css` 的 `:root` 中；全部 CSS `@keyframes`（滚动提示晃动、挥手、眨眼回退）也放在 `src/styles.css` 底部。
  - `index.html`：`<title>[BRAND] — [TOPIC]是如何运作的</title>`，`<link rel='icon' href='./favicon.svg'>`。`public/favicon.svg` 为 32×32 手绘墨迹圆圈，内部点缀一枚黄色 `#FFD84D` 圆点。
  - 添加打印样式表（`@media print`），隐藏顶栏、进度轨迹、导览与场景 1–6，仅在白纸上干净打印总览流程图与速记清单。
  - 在项目根目录编写 `ASSETS.md`，列出三个 Fontsource 字体包（OFL-1.1，来源 npm），并声明全站插画均为代码手绘的原创内联 SVG。

## 变量
- [BRAND] — 品牌 / 出品方名称（默认：「涂鸦工坊」）。发布此讲解页的虚构工作室或产品
- [TOPIC] — 被讲解的原理或流程（默认：「光合作用」）。任何能清晰拆解为六个步骤的过程
- [AUDIENCE] — 目标读者（默认：「9–13 岁充满好奇心的孩子，以及总被追问「这到底是为什么？」的大人们」）
- [KEY_PARTS] — 按场景顺序排列的六个核心环节（默认：「阳光, 叶片, 水分, 二氧化碳, 葡萄糖, 氧气」）。恰好六项，以逗号分隔，每项对应一个场景，并从涂鸦库中为其挑选一枚图形。
- [NARRATOR_NAME] — 讲解员名字（默认：「皮普」）
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/hand-drawn-scroll-explainer 的小号「Template by VibeFather」署名链接（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按新的主题重写所有标题、段落、标签与图片说明——保持相近的长度、语气与结构；布局、配色、字体与动效规范保持不变。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hand-drawn-scroll-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
