> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 时尚型录网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
打造一座单页高级时装视觉型录网站：巨幅窄体字压覆在全出血廓形封面之上，纵向滚动顺滑驱动吸附锁定的横向章节画卷——画面中造型大片依次掠过，章节标题以更舒缓的速度错速漂移；并配备代码绘制的造型详情浮层与服装材质清单、诚实标注的广告短片占位区、纯粹排版的系列手记插页，以及虚构买手店名录。

- 目标受众：独立时装设计师品牌、时尚编辑与视觉企划工作室，以及希望按章节叙事呈现作品集的时尚摄影师。
- 核心目标：读起来像一本独立刊物而非传统网页：随滚轮横向展开整季系列，点击任意造型即可细读单品工艺说明，最后在访客记忆中深印品牌之名。
- 语气风格：冷峻、笃定、杂志版面般克制——图注如演职员表般精炼，系列手记如宣言般掷地有声；不用感叹号，字句间毫无软糯修饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：tailwindcss (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/oswald (OFL)、@fontsource/manrope (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest fashion-lookbook-website -- --template react-ts 初始化项目；安装 tailwindcss@3.4、postcss 与 autoprefixer 为开发依赖；安装 motion、lucide-react、@fontsource/oswald 与 @fontsource/manrope 为生产依赖。
  - vite.config.ts：设置 base 为 './'，build.sourcemap 为 false，输出目录为 dist/。
  - tailwind.config.js：扩展色彩 ink `#111214`、graphite `#1B1D21`、fogline `#2E3136`、bone `#EDEDEA`、ash `#6E7176`，以及 accent `var(--accent)`（在 :root 中从 content.ts 绑定 `--accent`）；fontFamily 设定 display 为 'Oswald'、sans 为 'Manrope'；全局默认圆角为 0。
  - postcss.config.js：配置 tailwindcss + autoprefixer。
  - src/hooks/useHorizontalChapters.ts：核心横向滚动编排——挂载与窗口缩放时通过 refs 测量轨道总宽，将外层包裹容器高度设为 `calc(100vh + (trackWidth - viewportWidth) px)`；内部 sticky 100vh 子容器固定住横向轨道；通过 Motion 的 useScroll 监听外层进度，以 `useTransform(scrollYProgress, [0,1], [0, -(trackWidth - viewportWidth) px])` 线性驱动轨道的 translateX（严禁加弹簧惯性）；章节标题插页以 0.6 倍速独立变换；每张画框内的照片随所属章节进度执行 -6%→6% 的内部 translateX 视差。
  - src/components/LookOverlay.tsx：全屏固定浮层（96% 不透明度 graphite 底色，z-50）——左侧 3:4 造型大图（max-h 78vh），右侧单品规格卡（graphite 底配 bone 字与 fogline 细分割线）、强调色造型编号与右上角关闭 X；点击任意画框打开，支持点击 X、按 Escape 键与点击遮罩关闭。
  - 广告短片占位区纯代码绘制：graphite 画框配一枚 64px 强调色 SVG 播放三角形、主注「形象短片 — 占位区」与副注「此影片位为代码绘制占位图；本演示不包含视频文件。」点击时不播放视频，仅让播放三角形微移 2px。
  - src/lib/motion.ts：显现动效变体（opacity 0→1，y 30→0，900ms cubic-bezier(0.16,1,0.3,1)，错峰 120ms，whileInView 仅触发一次）；在 useReducedMotion 下退化为纯淡入，且横向章节退化为无吸顶、无位移变换的纵向堆叠排版。
  - 将全部用户可见文案与数据集（品牌名、系列名、季别、强调色十六进制值、chapters 数组 `{number, title, frames[{image, look, caption, credits[]}]}`、系列手记、买手店与页脚文案）集中保存于 src/content.ts；各区块统一从中读取，方便一处替换。
  - index.html：`<title>[BRAND] — [COLLECTION]</title>` 及代码绘制的 favicon.svg（ink 底色上一枚小巧的强调色方块）；不做其他多余 meta 配置。

## 变量
- [BRAND] — 品牌名称（默认："静默廓形"）。虚构独立时装品牌名，用于顶栏字标、页面标题与页脚。
- [COLLECTION] — 系列名称（默认："巨石（MONOLITH）"）。以超大号字体横跨封面并贯穿章节与手记的系列名。
- [SEASON] — 季别标签（默认："秋冬系列"）。紧邻品牌名展示的静态季别标签（不含年份，不含真实日期）。
- [ACCENT] — 系列强调色（默认："#D8461F"）。全站唯一强调色，以 CSS 变量注入：用于章节编号、进度条、播放三角、链接悬停与造型编号标签。改一个值即可为整本刊物重新着墨。
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/fashion-lookbook-website（默认：开启；删除此行即可移除）

下方「页面与区块」中的文案均按默认值撰写。如果你使用了不同的变量值，请同步重写所有标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块分组键值，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fashion-lookbook-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
