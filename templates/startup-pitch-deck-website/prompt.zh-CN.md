> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创业路演网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余所有规范保持不变。

## 简介
一款面向投资人的 12 页单页路演网站，为虚构的种子轮初创公司 [BRAND] 打造，该公司提供 [PRODUCT]。全屏幻灯片支持方向键、空格键、Page Up/Down、鼠标滚轮、触控滑动与右侧圆点导航栏切换；每一页均拥有独立的哈希链接（`#/1` 至 `#/12`）。市场规模、增长趋势、商业模式与财务预测图表均为手写 SVG，在对应页面打开时播放入场动画。按下 `P` 键可打开演讲者视图窗口，包含当前页与下一页缩略图、演讲备注、计时器与实时时钟，并通过 `BroadcastChannel` 与观众窗口保持同步。按下 `O` 键可展开总览网格。打印时会自动切换为浅色纸张主题，以横向每页一张幻灯片输出，并将所有图表渲染为最终完成状态。

- 目标受众：在会议前后通过笔记本电脑或手机查看路演链接的投资人，以及在第二块屏幕上现场演示的创始人。公司服务于 [AUDIENCE]。
- 核心目标：让创始人只需发送一条链接，即可直达任意页面、在手机上清晰阅读、配合备注与计时器顺畅演示，并可一键打印成整洁的 PDF 放入资料室（Data Room），从而让投资人充分理解市场机会，并就 [ROUND] 回复邮件至 [CONTACT_EMAIL]。
- 语调风格：冷静、笃定且言之有物，宛如一场反复打磨的种子轮路演：简短直白的陈述句标题、扎实的数字，不使用空洞热词或感叹号。采用编辑杂志感深色视觉，搭配充裕留白与唯一一抹电光强调色。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react、react-dom 18 (MIT)、vite 5、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、tailwindcss 3.4、postcss、autoprefixer (MIT)、@tailwindcss/container-queries (MIT)、motion（motion.dev，从 `motion/react` 导入）(MIT)、lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite 的 `react-ts` 模板初始化；`package.json` 脚本：`dev = vite`、`build = tsc -b && vite build`、`preview = vite preview`。
  - `vite.config.ts`：`base: './'`、`build.sourcemap: false`、`build.outDir: 'dist'`，不将 `public`/`src` 拷贝至产物。
  - `tailwind.config.ts`：`content: ['./index.html', './src/**/*.{ts,tsx}']`，`plugins: [require('@tailwindcss/container-queries')]`，从 CSS 变量扩展色彩（`ink`、`surface`、`raised`、`rule`、`paper`、`muted`、`faint`、`accent`、`accent-deep`），并将 `fontFamily` 扩展为：`display` 使用 `'Instrument Serif'`、`sans` 使用 `'Inter Variable'`、`mono` 使用 `'JetBrains Mono Variable'`。
  - 在 `src/styles/globals.css` 的 `:root` 上将所有颜色定义为 CSS 变量（深色值），并在 `src/styles/print.css` 的 `@media print` 中将其覆盖为浅色打印值。
  - 在 `src/main.tsx` 中一次性引入三个 Fontsource 字体包（`@fontsource/instrument-serif/400.css` 与 `400-italic.css`、`@fontsource-variable/inter`、`@fontsource-variable/jetbrains-mono`）。
  - 将全部幻灯片文案、图表数据、演讲备注和单页目标时长集中保存在单一文件 `src/content/deck.ts` 中，导出变量值（`brand`、`product`、`audience`、`round`、`contactEmail`）以及包含 12 个幻灯片对象的数组 `{ id, label, notes, targetSeconds, ...slide-specific data }`。各幻灯片组件仅从中读取数据。
  - 目录结构：`src/slides/Slide01Title.tsx` … `Slide12Closing.tsx`、`src/components`（`Chrome`、`DotRail`、`Toolbar`、`Overview`、`Thumbnail`、`CountUp`、`Presenter`）、`src/lib`（`useDeckNavigation.ts`、`useHashRoute.ts`、`sync.ts`）、`src/styles`（`globals.css`、`print.css`）。
  - 每个幻灯片组件接收 `{ active: boolean, isStatic: boolean }` 属性：`active` 触发入场动画，`isStatic` 以无动效方式直接渲染最终状态（用于缩略图、打印以及减少动态效果模式）。
  - 编写 `CountUp` 组件：在 `active` 时使用 Motion 的 `animate()` 将数值从 0 递增至目标值，同时保留原始字符串的前缀、后缀和小数位（例如 `¥96亿`、`7.8%`、`¥285万`），在 `isStatic` 时直接渲染最终字符串。
  - 所有图表均为带 `viewBox` 坐标的手写 SVG 组件；将 HTML 文本标签置于绝对定位的叠层中，确保文字永不拉伸变形。
  - 使用 Motion 的 `useReducedMotion` 读取 `prefers-reduced-motion`，并启用类似 `isStatic` 的行为：切页改为瞬切，所有图表直接渲染为完整绘制状态。
  - 在项目根目录创建 `ASSETS.md`，列出所使用的字体和图标库，注明包名、来源 URL 和开源协议。

## 变量
- [BRAND] — 初创公司名称（默认：「运核审计」）。虚构公司名称，显示为文字标志、页面 `<title>` 标题及页脚署名。
- [PRODUCT] — 一句话产品简介（默认：「付款前自动审计货运账单，精准拦截承运商多收费用」）。用作封面页副标题；其余页面文案与图表数据均围绕该产品改写。
- [AUDIENCE] — 目标客户群体（默认：「年运费支出在 1,500 万至 3.5 亿元之间的中型货主企业」）。显示在封面页与解决方案页的受众说明短语中。
- [ROUND] — 本轮融资金额与轮次（默认：「2,300 万元种子轮」）。包含金额与阶段，展示在封面页、融资需求页与结尾页。
- [CONTACT_EMAIL] — 创始人联系邮箱（默认：「founders@yunheaudit.example」）。在结尾页作为 `mailto` 链接展示；演示请保留 `.example` 域名。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/startup-pitch-deck-website（默认：yes；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的篇幅、语调和结构改写每一条标题、段落、标签与数据。布局、配色、字体与动效保持原规范不变。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），并按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/startup-pitch-deck-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
