> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态玻璃产品页

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为您自己的值；其余部分保持不变。

## 简介
为小批量打造的 [PRODUCT_KIND]——[BRAND] [PRODUCT] 构建一个单页预售网站。页面以沉静柔和的暖米白色为舞台，所有界面承载面均采用液态玻璃质感：带有背景模糊、微弱折射与明亮边缘高光的玻璃面板悬浮在大幅产品摄影之上。页面以数字计数加载器开场，首屏全幅呈现产品并配有随光标移动的放大折射镜，随后通过四幕吸顶滚动章节娓娓道来产品故事，依次展开材质工艺、居家实景、完整规格表、三款定价版本、带实时总价的预订面板、常见问题以及页脚。整体必须呈现出真实独立硬件工作室开放首批预订的质感：详实的数字、虚构的工作室地址、虚构的媒体评语以及精准的规格参数。

- 目标受众：钟爱设计导向居家硬件并愿意预订首批产品的消费者——他们看重材质细节、置入真实空间的观感与精确参数，并会在支付定金前认真阅读常见问题。
- 核心目标：促使访客支付可退还的 $50 定金预订一台产品。全站主 CTA 统一为「预订 / 锁定名额」（平滑滚动至 `#preorder`）；次级引导为「聆听居家表现」（`#sound`）与「查看规格参数」（`#specs`）。
- 语气风格：克制、精准且富有触感，宛如匠人器物目录。短句为主，用真实数字说话，杜绝空洞营销词（如革命性、颠覆性、划时代、释放潜能等）。每条主标题含有一处斜体强调短语。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 'motion/react' 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/newsreader (OFL-1.1)、@fontsource-variable/geist (OFL-1.1)、@fontsource-variable/geist-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。单页面结构，仅含 `index.html`。各区块通过哈希锚点跳转：`#top`、`#story`、`#design`、`#sound`、`#specs`、`#editions`、`#preorder`、`#faq`。
  - `vite.config.ts` 配置：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不要将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 集成 Tailwind 3.4（tailwindcss + postcss + autoprefixer）。在 `tailwind.config.ts` 中将「设计规范」中的所有色彩加入 `theme.extend.colors`（`paper`、`paper-deep`、`ink`、`graphite`、`muted`、`line`），配置 `fontFamily`：`display` 为 `['Newsreader Variable', 'Georgia', 'serif']`，`sans` 为 `['Geist Variable', 'system-ui', 'sans-serif']`，`mono` 为 `['Geist Mono Variable', 'ui-monospace', 'monospace']`。
  - 在 `src/main.tsx` 中导入 `'@fontsource-variable/newsreader/opsz.css'`、`'@fontsource-variable/newsreader/opsz-italic.css'`、`'@fontsource-variable/geist'` 与 `'@fontsource-variable/geist-mono'`。
  - 文件结构：`src/content.ts`（全部文案、价格、规格、FAQ、图片路径与 alt 文本）、`src/styles/glass.css`（`.glass` 配方、边缘光环、镜面高光及降级样式）、`src/index.css`（Tailwind 图层、加载器与脉冲关键帧、减弱动效覆盖）、`src/lib/liquidMap.ts`（置换贴图生成器）、`src/lib/pointer.ts`（全局共享指针状态存储）、`src/state/order.ts`（通过轻量 React Context 管理所选版本、底座材质与数量）。
  - 组件清单：`Glass.tsx`、`LiquidFilter.tsx`、`Loader.tsx`、`Nav.tsx`、`Hero.tsx`、`Lens.tsx`、`Press.tsx`、`Story.tsx`、`Materials.tsx`、`Room.tsx`、`Specs.tsx`、`Elevation.tsx`（SVG 工程立面图）、`Editions.tsx`、`Preorder.tsx`、`Faq.tsx`、`Footer.tsx`、`Cursor.tsx`、`Magnetic.tsx`。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」中列出的所有图片下载到 `public/images/`。构建过程本身不发起任何网络请求。
  - 按「头部与站点图标」区块说明手写 `public/favicon.svg`。页面 `<title>[BRAND] [PRODUCT] — [PRODUCT_KIND]</title>`，`lang="zh-CN"`，`theme-color` 为 `#f2f0eb`。
  - `dist/` 仅包含 `index.html`、带哈希值的 JS/CSS、woff2 字体、`favicon.svg` 及九张图片，整体体积控制在 8 MB 以内。

## 变量
- [BRAND] — 品牌名称（默认：「珠贝声学」）。工作室名称，用于导航、加载器与页脚的文字标识、页面标题及页脚版权（「[BRAND]声音工作室」）。
- [PRODUCT] — 产品名称（默认：「潮汐」）。简短产品名，在首屏眉标、预订标题和版本名中始终紧跟品牌名显示（如「珠贝声学 潮汐」）。
- [PRODUCT_KIND] — 产品品类（默认：「手工吹制玻璃居家音箱」）。简洁名词短语，驱动每一章节、规格、FAQ 回答与产品图像。请选择具有鲜明材质故事的实体硬件。
- [PRICE] — 起售价格（默认：「$649」）。基础版（澄明版）价格。默认文案中其余两个版本与总价均以此为基准换算；修改此变量时须同步重算。
- [SHIP_WINDOW] — 发货窗口（默认：「初春启运」）。显示于首屏芯片、版本卡片与预订面板的简短发货周期短语。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/liquid-glass-product-page 的小号「Template by VibeFather」链接（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果您的变量值不同，请按相同的字数篇幅、语气和结构改写每一处标题、段落、标签与图片；布局、配色、字体排版与动效保持不变。
请将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/liquid-glass-product-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
