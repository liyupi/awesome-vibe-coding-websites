> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 会议演讲幻灯片

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [SPEAKER] 的 20 分钟主题演讲《[TALK]》打造的网页幻灯片：共 9 页涵盖 7 种版式，全程键盘驱动，内置总览网格、演讲者备注抽屉、单页深链接与打印讲义排版。单页 `index.html`，全部功能在浏览器本地运行。

- 目标受众：在书桌前排练的演讲者，以及会后通过分享链接回看幻灯片的听众。两者都需要醒目的大字号、一目了然的进度提示，以及零鼠标点击的顺畅体验。
- 核心目标：从容流畅地完成演示。五秒内即可凭一次按键顺畅翻页；一分钟内访客就能呼出总览网格并精准跳转至任意一页。
- 语调风格：舞台级自信从容：短句有力，每一句掷地有声的论断都在下一页得到印证。每三页自然埋入一个冷幽默笑点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境搭建：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目（若最新模板升级至更高大版本则按需锁定版本），根目录仅保留一个真实 HTML 文件：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：配置 `base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部色彩以短横线命名加入 `theme.extend.colors`（`stage`、`stage-2`、`line`、`bone`、`mist`、`spotlight`、`spotlight-deep`、`spotlight-mist`、`good`），并配置 `fontFamily`：`display: ['Bricolage Grotesque Variable', 'system-ui', 'sans-serif']`，`sans: ['Inter Variable', 'system-ui', 'sans-serif']`，`mono: ['JetBrains Mono', 'ui-monospace', 'monospace']`。将 `borderRadius.DEFAULT` 设为 `8px`，并扩展 `maxWidth: { deck: '1180px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/bricolage-grotesque'`、`'@fontsource-variable/inter'` 以及 `'@fontsource/jetbrains-mono/400.css'`、`'500.css'`；从入口文件导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（完整演讲数据：演讲者、标题、会场行、幻灯片数组——以可辨识联合类型定义 7 种版式且全部文案强类型化；每页自带演讲者备注）、`src/lib/brand.ts`（`speakerSlug` 为 `[SPEAKER]` 转小写并将连续非字母数字字符替换为 `'-'`，`talkSlug` 派生自 `[TALK]`）、`src/lib/highlight.ts`（代码页轻量词法分词器：用正则匹配字符串、数字、注释、关键字与函数——返回 React 安全的 token 数组，严禁使用 `dangerouslySetInnerHTML`）。
  - 状态管理：`src/store/deck.ts` 为轻量外部状态仓库（`useSyncExternalStore`），保存 `{ index, overviewOpen, notesOpen }` 并与 URL Hash（`#/3`）双向同步（监听 `hashchange` + 翻页时调用 `replaceState`）。
  - 键盘控制：仅使用一个全局 `window` `keydown` 监听器——`ArrowRight`/`ArrowLeft`/`Space`/`Backspace` 控制翻页（当幻灯片处于焦点语境时 `preventDefault` 防止空格与退格滚动页面），`Home`/`End` 跳至首末页，数字键 `1–9` 直达对应页，`G` 切换总览网格，`S` 切换演讲者备注，`Escape` 关闭浮层。所有镜像按键功能的界面按钮均配有等宽字体快捷键提示胶囊。
  - `src/components/` 中的组件：`Deck.tsx`（含 `ProgressBar.tsx`、`Counter.tsx`、`KeyHints.tsx` 的 `SlideFrame.tsx`）、`slides/TitleSlide.tsx`、`AgendaSlide.tsx`、`StatementSlide.tsx`、`BulletsSlide.tsx`（`BulletRow.tsx`）、`CodeSlide.tsx`（`CodeBlock.tsx`、`FocusHint.tsx`）、`TwoColSlide.tsx`、`ClosingSlide.tsx`；`OverviewGrid.tsx`（`MiniSlide.tsx`）、`NotesDrawer.tsx`。由 `src/pages/DeckPage.tsx` 组合渲染。
  - `CodeSlide`：代码示例占左侧 7 列，采用 JetBrains Mono 400 `20px / 1.7` 置于次舞台黑（`Stage 2`）面板上；词法分词器按调色板为各类 token 着色；右侧 4 列展示本页核心观点与 `FocusHint`（「↑ ↓ 逐行聚焦」）：当代码页激活且无浮层打开时，按 `ArrowUp`/`ArrowDown` 可在带行号的代码行间移动一道 `2px` 聚光灯金下划线，其余行柔和压暗至 40%。逐行聚焦仅为可选演示装饰——完整代码始终保持可见。
  - `OverviewGrid`：按 `G` 打开——在幻灯片上方铺开遮罩并呈现 3 列 `MiniSlide` 网格（等比微缩实时渲染，每块带幻灯片标题 `aria-label`）；方向键移动聚光灯金选中框，`Enter` 立即跳转，`Escape`/`G` 关闭。
  - `NotesDrawer`：按 `S` 打开——底部 `240px` 抽屉展示当前页演讲备注（Inter `15px` 柔灰雾）、一行提示「备注仅为您可见，不会展示给听众」以及上一页/下一页快捷按钮。
  - 翻页过渡：新进入页面原地淡入（透明度 + `8px` 位移缩放 `0.995→1`，`320ms --ease-out`）；离开页瞬间退出。在 `prefers-reduced-motion` 下改为瞬间切换，移除所有过渡动效。
  - 打印样式表（`index.css` 中的 `@media print`）：一页幻灯片对应一页纸张（每个 `SlideFrame` 独立分页，通过 `print-color-adjust: exact` 保留深色背景），自动隐藏进度条与浮层；`@page` 页边距 `12mm`。页码计数旁提供一枚低调的「打印讲义」幽灵按钮（`Printer` 图标）。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html`：设置 `lang="zh-CN"`、`<meta name="theme-color" content="#0C0D10">`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、`<title>[TALK] — 演讲幻灯片</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 内仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体与 `favicon.svg`，总大小控制在 3 MB 以内。

## 变量
- [SPEAKER] — 演讲者姓名（默认：「林知行」）。虚构的演讲者姓名，用于封面页、致谢尾页与页脚信息行。严禁使用真实演讲者姓名。
- [TALK] — 演讲标题（默认：「小步发布，安然入眠」）。演讲主题标题，驱动封面页、`document.title` 以及整套幻灯片的叙事口吻。须为虚构演讲。
- [CREDIT] — 在页脚保留一枚小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/conference-talk-slide-deck（默认：yes；删除此行即可移除）。

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请按相同长度、语调与结构重写每一句标题、段落、标签与配图描述。布局、色彩、字体与动效严格按规范保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中，并按区块键值组织，便于日后无需修改组件即可替换内容。

## 设计规范
### 色彩
- 舞台黑 `#0C0D10` — 整套幻灯片的全局画布底色。
- 次舞台黑 `#131519` — 代码面板、总览微缩卡片与备注抽屉底色。
- 舞台暗线 `#23262D` — 1px 极细分割线：进度条底轨、代码面板边框与抽屉顶边。
- 骨白 `#F2EFE9` — 幻灯片主文字——标题、要点与宣言金句。
- 柔灰雾 `#8E939D` — 元信息文字：页码计数、快捷键提示、辅助说明与演讲者备注。
- 聚光灯金 `#E8B44A` — 全站唯一暖色强调：进度条填充、当前选中框、快捷键提示胶囊、代码聚焦下划线与链接。
- 深聚光金 `#C99633` — 按钮按压态。
- 聚光暗底 `#2E2712` — 选中态总览卡片底色与代码关键字高亮底晕。
- 舒绿 `#7FB069` — 代码字符串高亮与尾页致谢圆点。

### 排版
- 展示字体：封面标题、金句宣言、要点领起句 — Bricolage Grotesque，硕大而富有温度：Bricolage Grotesque (OFL)，字重 400/600
- 正文与界面字体：议程、双栏正文、演讲备注、页码计数：Inter (OFL)，字重 400/500/600
- 等宽字体：代码片段、快捷键提示、页码编号：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：幻灯片撑满整个视口（`100dvh`），桌面端左右内边距 `72px`、`640px` 以下 `24px`；每页内容垂直居中。舞台字号铁律：如果最后一排观众看不清，那就是字太小。封面主标题 `clamp(56px, 9vw, 120px)` Bricolage 600；金句页 `clamp(44px, 7vw, 96px)`；要点领起句 `34px`；议程条目 `26px`；双栏正文 `20px / 1.65`；代码 `20px / 1.7`；元信息与快捷键提示 `13px` 等宽/Inter。按钮高 `40px`，Inter 600 `13px`；幽灵按钮配 `1px` 舞台暗线边框。全站焦点环：聚光灯金 `2px` 轮廓外扩 `3px` 偏移。
- 圆角：代码面板与总览微缩卡采用 `8px`；快捷键提示胶囊与页码胶囊采用 `999px`。
- 动效：缓动曲线：`--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)`。投影仪级克制从容：每次操作只做一处明确位移。
- 动效：翻页过渡按上述规范执行：原地淡入 `320ms`；要点行与议程行在单页入场时以 `60ms` 错峰显现；金句页关键词下方一次性绘出下划线（`400ms`）。
- 动效：代码行聚焦：聚光灯金下划线以 `160ms ease` 在行间移动；非聚焦行在 `180ms` 内柔暗。
- 动效：总览网格：遮罩 `160ms` 淡入；微缩卡片以 `30ms` 错峰上浮 `8px`；选中环以 `160ms ease` 平滑移动。
- 动效：备注抽屉：`200ms` 向上滑出；按 `Escape` 反向收起。
- 动效：顶部进度条：填充宽度随页码索引以 `260ms ease` 伸展；页码数字切换时交叉淡化。
- 动效：`prefers-reduced-motion: reduce` —— 瞬间切页、关闭错峰延迟、取消选中环缓动（即时跳变）、关闭下划线自绘；确保全部内容清晰可读且完整可用。在 `index.css` 中使用 CSS `@media` 并结合 Motion 的 `useReducedMotion` 实现。
- 图像风格：零图片设计：整套幻灯片完全以纯黑舞台上的凌厉字体与聚光灯金点缀构筑；代码语法配色严格取自调色板（字符串为舒绿、关键字带聚光暗底晕染、数字为亮雾灰、注释为暗雾灰）。图标仅限 `lucide-react`，描边宽度 `1.75`。favicon 为手绘 SVG。严禁照片、商标或赞助商横幅。

## 页面与区块
### 幻灯片演示界面 (`index.html`)
1. **内容文件与文案规则（Content file and copy rules）** — 下方所有文案均按默认值编写（`[SPEAKER]` = 林知行、`[TALK]` = 小步发布，安然入眠）。将每一句幻灯片文字与演讲备注集中写入 `src/content.ts` 并由此渲染。若变量值变化，请重写全部 9 页内容以可信地呈现新演讲，同时保留完全一致的结构与版式序列。9 页完整编排：第 1 页 `TITLE`（封面）—— 巨幅呈现 `[TALK]` 标题，下方为 `[SPEAKER]` 与柔灰雾会场行「示例技术大会 · 主会场（示例）」；第 2 页 `AGENDA`（议程）——「三次坦诚的翻车经历」，含三项议程（「一次惨痛的上线」、「那场并未发生的重写」、「我现在如何发布」）；第 3 页 `STATEMENT`（金句）——「小步上线的人，睡得最沉。」；第 4 页 `BULLETS`（要点）——「所谓『小步』究竟指什么」，含四条领起句（「只改一个界面」、「少引一个依赖」、「只做一项诚实承诺」、「先写好回滚预案」），每条附一行精炼阐释；第 5 页 `CODE`（代码）——「整套发布前检查，毫不掺水」，展示一段 12 行 TypeScript 代码片段（一个包含字符串、数字与注释的精巧 `deployCheck` 函数），右侧核心观点为「装得进一页幻灯片的逻辑，才装得进你的脑子」；第 6 页 `TWO-COL`（双栏）——「那次惨痛的上线」（左栏：三段简短复盘叙述；右栏：等宽字体呈现的 4 行「精简版事故复盘」清单）；第 7 页 `STATEMENT`（金句）——「无聊稳妥，本身就是你交付给用户的特性。」；第 8 页 `BULLETS`（要点）——「周一回到工位就能做的三件事」（「删掉一处冗余代码」、「先把回滚步骤写在前头」、「对一位用户说句大实话」）；第 9 页 `CLOSING`（尾页）——「感谢聆听。」+ `[SPEAKER]` +「幻灯片永久留存在此链接（示例）」+ 舒绿致谢圆点。每页均附带 1–2 句演讲者备注（例如第 3 页备注：「在这里停顿一下，让这句话在空气里留三秒。」）。所有会议名称与案例结果均为虚构示例；笑点巧妙分布在第 2、6、9 页。
   布局：n/a
   动效：n/a
2. **幻灯片外框控件（Deck chrome）** — `SlideFrame` 包裹每一页：顶部固定一条 `2px` 进度条（舞台暗线底轨、聚光灯金填充）；左下角为等宽字体页码胶囊（「3 / 9」）；右下角为 `KeyHints`（「← → 翻页 · G 总览 · S 备注」，配等宽按键胶囊）以及「打印讲义」幽灵按钮。打印时自动隐藏所有外框控件。
   布局：固定四周控件；幻灯片主体内容在其间垂直水平居中。
3. **交互浮层（Overlays）** — `OverviewGrid`（按 `G`）：3 列微缩 `MiniSlide` 网格，标注页码与标题；方向键控制聚光灯金选中框，`Enter` 立即跳转，`Escape` 关闭。`NotesDrawer`（按 `S`）：展示当前页演讲者备注、上一页/下一页切换按钮，以及提示语「备注仅为您可见，不会展示给听众。」
   布局：总览为全视口遮罩（88% 舞台黑）；备注为底部 `240px` 抽屉，顶部配 `1px` 舞台暗线边框。

## 素材
- 图片：零图片素材：整套幻灯片完全由代码绘制的字体排版、代码高亮与强调色构成，不拉取或外链任何图片。
- 图片：在项目根目录编写 `ASSETS.md`，列出纯代码绘制的视觉元素（进度条、快捷键提示胶囊、代码词法高亮、favicon —— 标注「代码原创绘制」）以及 npm 依赖包：`@fontsource-variable/bricolage-grotesque`、`@fontsource-variable/inter`、`@fontsource/jetbrains-mono`（OFL-1.1）与 `lucide-react`（ISC）。
- 图标：仅使用 `lucide-react`：`ArrowLeft`、`ArrowRight`、`Grid3x3`、`NotebookPen`、`Printer`、`X`。描边宽度 `1.75`，尺寸 `14–18px`，颜色继承父级。`public/favicon.svg`：`viewBox="0 0 32 32"`，`32x32` 圆角方块填充 `#0C0D10`、配 `1.5px` `#E8B44A` 边框，正中一枚 `#E8B44A` 向右尖括号。无任何品牌标志。
- 字体：按「环境搭建」说明安装 `@fontsource-variable/bricolage-grotesque`、`@fontsource-variable/inter` 与 `@fontsource/jetbrains-mono` 并在 `src/fonts.ts` 中导入，由 Vite 将 woff2 字体文件直接打包进 `dist/`。

## 禁忌事项
- 严禁后端、表单提交、API 请求或第三方快捷键库：仅由单个全局 `window` `keydown` 监听器统一处理所有键盘交互；URL Hash 是唯一的持久化状态。
- 所有站内链接均指向本幻灯片自身的 Hash 路径（`./index.html#/4`）——绝不使用裸目录；无 Hash 打开时默认显示第 1 页。
- 严禁出现真实技术大会、真实演讲、真实讲者或其幻灯片内容；演讲主题、会场信息与复盘故事均为虚构示例。
- 严禁引入 `reveal.js`、`Spectacle` 或任何现成幻灯片框架；严禁引入第三方语法高亮库——代码高亮须使用手写分词器且不得使用 `dangerouslySetInnerHTML`。
- 严禁任何位图、照片、品牌 Logo 或赞助商横幅；一切视觉表现均由代码排版与色彩呈现。
- 全站不出现任何具体日期或年份；会场行仅为静态示例文本。
- 全部资源本地自托管：字体经 Fontsource 打包，图标通过 npm 包或内联 SVG 引入。严禁任何 CDN `<script>` 或 `<link>` 标签、严禁 Google Fonts、严禁第三方统计脚本。
- 生产构建规范：开启压缩、关闭 source maps、不得将 `src/` 复制到 `dist/`，单条命令 `npm run build` 完成，输出目录 `dist/` 控制在 3 MB 以内。
- 除尾页角落一枚小巧的「Built with a VibeFather template」注记链接至 https://vibefather.ai 外，站点内部绝不提及 VibeFather。
- 完整遵循 `prefers-reduced-motion`：瞬间翻页、关闭错峰动画；幻灯片保持完整键盘可操作性。
- 幻灯片须在 1440x900 桌面端与 390x844 移动端下以零控制台报错流畅运行（触屏端支持轻点屏幕左/右半区翻页；快捷键提示同时注明键盘与触屏操作）；全部键盘路径畅通，所有外框按钮均有清晰焦点环，且按空格键绝不触发页面滚动。
- 无障碍规范：每页幻灯片须为带 `aria-label` 的语义区域（region）；页码计数与进度条通过 `aria-live="polite"` 温和播报更新；总览卡片均为带幻灯片标题的按钮。

---
— Prompt by VibeFather · https://vibefather.ai/t/conference-talk-slide-deck · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 授权） · 移除申请：https://vibefather.ai/takedown
