> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑事务所作品集

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的值；其余内容保持不变。

## 简介
为位于 [CITY]、秉持「[APPROACH]」理念的建筑事务所 [PRACTICE] 打造一个四页式网站。整站阅读体验应如同一套精良的建筑施工图纸：首页呈现一个主推代表作与精选预告；十二个项目的作品索引页支持按建筑类型筛选；项目详情页配有大图摄影、项目参数栏与代码绘制的 SVG 平面图；事务所页面包含发展历程、设计方法、团队成员与获奖记录；并配有纯前端的项目咨询表单。页面结构：`index.html`、`projects.html`、`project.html?p=<slug>`（无查询参数时默认展示第一个项目）、`studio.html`。全部功能均在浏览器本地运行，不向任何服务器提交数据。

- 受众：潜在委托方（开发商、公共机构、私人业主）及建筑界同行。他们看重严谨度：每个项目清晰的数据事实、诚实透明的平面图纸，以及能用三句话讲清自身设计方法的事务所。
- 目标：促成项目咨询邮件。访客在十秒内即可感知事务所的水准门槛；在两分钟内完成对目标建筑类型的筛选并点开一个项目细看。
- 语气：精准而沉静，宛如一套建筑技术说明书。使用简短的陈述句和精确的数字（平方米、年份），除非涉及结构逻辑，否则不对光影大发诗意。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/archivo (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。在项目根目录创建四个真实 HTML 页面：`index.html`（入口 `src/main-home.tsx`）、`projects.html`（`src/main-projects.tsx`）、`project.html`（`src/main-project.tsx`）和 `studio.html`（`src/main-studio.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), projects: resolve(__dirname, 'projects.html'), project: resolve(__dirname, 'project.html'), studio: resolve(__dirname, 'studio.html') } } }`。不要将 `src/` 复制进 `dist/`。
  - 通过 PostCSS 使用 Tailwind 3.4，`content: ['./index.html', './projects.html', './project.html', './studio.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的所有颜色以 kebab-case 键名添加到 `theme.extend.colors`（`concrete`、`concrete-deep`、`paper`、`ink`、`ink-soft`、`rust`、`rust-deep`、`hairline`、`drawing`），并配置 `fontFamily`：`display: ['Archivo Variable', 'Arial', 'sans-serif']`、`sans: ['IBM Plex Sans', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `0px`——事务所只画方角——并添加 `maxWidth: { container: '1280px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/archivo'` 以及 `'@fontsource/ibm-plex-sans/300.css'`、`'@fontsource/ibm-plex-sans/400.css'`、`'@fontsource/ibm-plex-sans/500.css'`；在全部四个入口文件中均导入 `src/fonts.ts` 和 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型定义的全部文案、项目、参数、平面图房间标注、成员、奖项及图片路径）、`src/lib/brand.ts`（`practiceSlug` 为将 [PRACTICE] 转为小写并将每段连续非字母数字字符替换为 `'-'` 后的结果，`emailDomain` 为去除连字符的 `practiceSlug` + `'.com'`）、`src/lib/storage.ts`（以 `try/catch` 封装的安全 `localStorage` 读写，键名均以 `practiceSlug + ':'` 为前缀）、`src/lib/project.ts`（解析查询参数 `'project.html?p=<slug>'`，返回匹配的项目或默认返回第一个项目——绝不出现 404 页面）、`src/lib/filters.ts`（`applyTypology(projects, key)`）。
  - 状态管理：`src/store/inquiry.ts` 是一个轻量外部状态库（基于 `useSyncExternalStore`），保存 `{ name, email, typologyInterest, note, sent }` 并持久化到 `localStorage` 的 `practiceSlug + ':inquiry'` 键中。
  - `src/components/` 中的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装组件）、`SectionNumber.tsx`（编号标签系统）、`Footer.tsx`；首页组件：`Hero.tsx`、`Tease.tsx`（`ProjectCard.tsx`）、`ApproachStrip.tsx`；作品索引页组件：`IndexMasthead.tsx`、`TypologyBar.tsx`、`ProjectRow.tsx`、`EmptyIndex.tsx`；项目详情页组件：`ProjectHero.tsx`、`FactsBlock.tsx`、`PlanDrawing.tsx`（每个项目独立的内联 SVG 平面图）、`NextProject.tsx`、`InquiryCard.tsx`（与事务所页共用）；事务所页组件：`Story.tsx`、`People.tsx`（`PersonCard.tsx` 姓名缩写卡片）、`Awards.tsx`、`ContactBlock.tsx`。由 `src/pages/Home.tsx`、`Projects.tsx`、`Project.tsx`、`Studio.tsx` 组合拼装；每个页面均渲染 `Header` 和 `Footer`。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」下所列全部图片下载至 `public/images/`。构建过程本身绝不发起任何网络请求。
  - 按「素材」章节说明编写 `public/favicon.svg`。全部四个 HTML 文件均设置 `lang="zh-CN"`、`<meta name='theme-color' content='#F2F1EE'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`。页面标题：`index.html` 为 `<title>[PRACTICE] — 建筑设计，[CITY]</title>`，`projects.html` 为 `<title>作品 — [PRACTICE]</title>`，`project.html` 为 `<title>作品 — [PRACTICE]</title>`（项目详情页在加载后将 `document.title` 动态设为该项目名称），`studio.html` 为 `<title>事务所 — [PRACTICE]</title>`。
  - 按「素材」章节要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 目录仅包含四个 HTML 文件、带哈希值的 JS/CSS、`woff2` 字体、`favicon.svg` 以及六张图片，总体积控制在 12 MB 以内。

## 变量
- [PRACTICE] — 事务所名称（默认："矩度建筑"）。虚构的建筑事务所名称，用于文字标志、页面标题、页脚、邮箱（`studio@` + 去除连字符的 `practiceSlug` + `.com`）及 `localStorage` 键名。切勿使用真实事务所名称。
- [CITY] — 所在城市（默认："魁北克·蒙特利尔"）。事务所所在地，用于页面标题、简介故事、项目参数栏的地点（项目分布于该城市及周边）以及页脚。可使用真实城市名，项目街道地址须为虚构。
- [APPROACH] — 设计方法（默认："以克制材料清单构筑长寿建筑"）。一句概括事务所核心方法的简洁短语，用于首页方法条、事务所介绍的第二段及问答风格说明行。须具体且可复现，避免空泛诗意。
- [TYPOLOGIES] — 建筑类型（默认："居住、文化、教育与改造"）。事务所专注的四种建筑类型，用于驱动作品索引筛选栏及每个项目的类型标签。严格保持四种类型。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/architecture-firm-portfolio（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。若你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签及配图说明；布局、色彩、字体与动效保持不变。
将全部文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architecture-firm-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
