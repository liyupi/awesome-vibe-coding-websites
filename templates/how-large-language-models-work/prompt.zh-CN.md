> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 大语言模型如何工作

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造的单页长滚动交互式科普图解，标题为「[TOPIC]」。一句尚未写完的示例句 [EXAMPLE_SENTENCE] 将在固定于屏幕右侧的 SVG 舞台上分八步推进，同时左侧的简短解说卡片随滚动依次滑过：句子先拆分成词元（token）标签，再为每个词元分配数字编号，随后词元飞入带有分区标注的二维语义地图，接着由弧形注意力连线展示每个词依赖了前面的哪些词，柱状图列出概率最高的八个候选后续词，最后读者可通过温度滑块与带随机种子的掷骰采样生成结尾，并反复重新抽取。页面末尾配有五步图标回顾条、术语表、简短常见问题与页脚。浏览器中不运行任何真实模型：所有数值均为虚构示意，统一存放在单个内容文件中。

- 目标受众：[AUDIENCE]——在工作中使用过或听说过 AI 写作工具，希望不依赖数学公式和代码，就能直观、诚实地理解其内部运作原理的读者。
- 核心目标：读完页面后，读者能够用自己的话讲清楚五个核心阶段（分词、嵌入、注意力、预测、采样），并通过亲自调节温度滑块，理解为什么同一段提示词会得出不同的回答。
- 语气风格：沉静、准确而亲切，如同一本优秀的科普杂志。使用短句，每张卡片只讲一个概念，每个概念都配一个日常生活类比；不夸大渲染，不在缺乏行内解释的情况下堆砌术语。绝不提及任何真实 AI 产品、实验室或人物，始终统称为「语言模型」。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react、react-dom 18 (MIT)、vite 5、@vitejs/plugin-react (MIT)、typescript 5 (Apache-2.0)、tailwindcss 3.4、postcss、autoprefixer (MIT)、gsap 3（核心库 + ScrollTrigger）(GSAP Standard License，免费且允许商用)、lucide-react (ISC)、@fontsource-variable/fraunces (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite `react-ts` 模板初始化；单入口 `index.html`，设置 `<title>[BRAND] · [TOPIC]</title>` 和 `<link rel="icon" href="./favicon.svg">`。
  - `vite.config.ts`：设置 `base: './'`、`build.sourcemap: false`、`build.outDir: 'dist'`，保留默认压缩。
  - 在 `src/main.tsx` 中一次性引入三个 Fontsource 可变字体包，并在同一处调用 `gsap.registerPlugin(ScrollTrigger)` 注册 ScrollTrigger 插件。
  - 在 `src/index.css` 中将全部色彩定义为空格分隔的 RGB CSS 变量，分别置于 `:root`（浅色）与 `[data-theme="dark"]`（深色）下；在 `tailwind.config.ts` 的 `theme.extend.colors` 中映射为 `rgb(var(--x) / <alpha-value>)`。Tailwind 配置 `darkMode: ['selector', '[data-theme="dark"]']`。
  - `tailwind.config.ts` 字体家族：`display: ['Fraunces Variable', 'Georgia', 'serif']`，`sans: ['Inter Variable', 'system-ui', 'sans-serif']`，`mono: ['JetBrains Mono Variable', 'ui-monospace', 'monospace']`。
  - 将所有文案与数据集中在 `src/content.ts`：首屏文案、八步解说卡片（含类比与术语标签）、词元数组（text、id、category、mapX、mapY）、背景参考词（ghost words）、语义分区、注意力权重行、候选词（word、probability、continuation）、回顾条标签、术语表、常见问题与页脚文案。组件仅从该文件读取数据。当变量值变更时，需同步改写文案并重新生成该文件中的所有数据以适配新示例句，同时保持数据结构与条目数量不变。
  - 将采样逻辑放入 `src/lib/sampler.ts`：包含 `mulberry32(seed)` 伪随机数生成器、`applyTemperature(probs, T)`（计算 `softmax(ln(p_i) / T)`）以及 `sample(probs, r)`（返回累计概率首次超过 `r` 的索引）。
  - 组件拆分：`Header`、`Hero`、`Scrolly`（`StepCard` 列表 + `Stage`）、舞台各图层 `TokenLayer`、`MapLayer`、`AttentionLayer`、`BarsLayer`、`TemperatureControls`，随后是 `Recap`、`Glossary`、`Faq`、`Footer`。提供一个读取 `matchMedia('(prefers-reduced-motion: reduce)')` 的 `useReducedMotion` Hook。
  - 舞台动效模型：React 状态 `activeStep`（0–7）由每个 `StepCard` 各自绑定的一个 ScrollTrigger 控制（`start: 'top 60%'`，`end: 'bottom 60%'`，在 `onToggle` 中判断 `isActive`）。每次步骤切换触发一条 GSAP 时间轴，将 SVG 属性与变换从当前状态平滑补间到目标步骤状态（`overwrite: 'auto'`），确保向上回滚与向下滚动体验一致。
  - 主题切换：页面加载时在 `try/catch` 内读取 `localStorage` 的 `'theme'` 键，不存在时回退到 `prefers-color-scheme`，并将 `data-theme` 写入 `<html>`；页眉切换按钮同样在 `try/catch` 内写回状态。

## 变量
- [BRAND] — 出版品牌或栏目名称（默认值："灯笼图解"）。科普图解的虚构出版方，显示在页眉字标、首屏眉标和页脚中。
- [TOPIC] — 图解主标题（默认值："大语言模型如何选出下一个词"）。整页要回答的核心问题，用作首屏大标题及 `<title>`。
- [EXAMPLE_SENTENCE] — 未完成的示例句（默认值："在小雨里散步，困倦的小狗蜷缩着靠在"）。贯穿全部八个步骤的输入句。请选择可拆分为 12–16 个词元、至少包含一处可拆分词块，且后续词直观但不唯一的句子。
- [AUDIENCE] — 目标读者群（默认值："没有工程背景、充满好奇心的普通读者"）。决定每张解说卡片的用词与类比风格。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/how-large-language-models-work（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写所有标题、段落、标签与图示内容——保持相近的篇幅、语气与结构。布局、配色、排版与动效均保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块组织，以便日后在不修改组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/how-large-language-models-work?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
