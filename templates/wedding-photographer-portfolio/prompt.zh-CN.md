> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 婚礼摄影师作品集

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的值，其余设计与实现细节保持不变。

## 简介
为自 [FOUNDED] 年起常驻[REGION]的婚礼与人像摄影师 [BRAND] 打造一座四页式作品集网站；出于刻意克制，工作室每年仅承接[YEARLY]。整体气质应如同一册印刷精良的胶片作品集：近黑电影感首页呈现摄影师宣言；画廊索引页收录四场完整婚礼；故事详情页按场次展示每场婚礼（通过 URL 查询参数打开对应场次，无参数时默认展示第一场）；信息页包含三档套系方案、新人评价以及一套档期查询与预约咨询流程（档期校验比对虚构的已约日期列表）。页面包括：index.html、gallery.html、story.html、info.html。故事详情页全程支持带键盘导航的全屏灯箱。所有交互均在浏览器本地运行，不向任何服务器提交数据。

- 目标受众：深夜在笔记本电脑前浏览作品集的 26–38 岁备婚新人，以及收到转发链接的新娘母亲。他们已经看过五十套千篇一律的九宫格模板；他们渴望感受到作品的稀缺性（只精选寥寥数场完整婚礼）、数字的诚实透明（时长、成片数、价格），以及摄影师像真人一样诚恳回复邮件的态度。
- 核心目标：促成咨询通话预约。访客应在十秒内感受到画廊的电影质感与摄影师的克制挑剔；两分钟内即可顺畅浏览套系方案并查询婚期。
- 语气风格：沉静、具体、略带冷幽默，宛如凌晨一点正在修图的摄影师。短促直白的陈述句、确切数字，拒绝 SEO 废话，拒绝「定格您的专属浪漫时刻」式陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev，从 'motion/react' 导入) (MIT), lucide-react (ISC), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource/italiana (OFL-1.1), @fontsource-variable/manrope (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。在项目根目录放置四个真实 HTML 页面：index.html（入口 src/main-home.tsx）、gallery.html（src/main-gallery.tsx）、story.html（src/main-story.tsx）与 info.html（src/main-info.tsx）。
  - vite.config.ts：设置 base 为 './'，plugins 为 [react()]，build 配置为 { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions { input { index: resolve(__dirname, 'index.html'), gallery: resolve(__dirname, 'gallery.html'), story: resolve(__dirname, 'story.html'), info: resolve(__dirname, 'info.html') } } }。切勿将 src/ 复制进 dist/。
  - 通过 PostCSS 接入 Tailwind 3.4（tailwindcss + postcss + autoprefixer），content 覆盖 ['./index.html', './gallery.html', './story.html', './info.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 的 theme.extend.colors 中以短横线命名注册设计规范中的全部色彩（ink-black、charcoal、graphite、bone、milk、smoke、brass、brass-deep、fern），fontFamily 配置为 display ['Italiana', 'Georgia', 'serif']、sans ['Manrope Variable', 'system-ui', 'sans-serif']。将 borderRadius.DEFAULT 设为 4px——模拟近乎方正的胶片边角——并添加 maxWidth { container: '1240px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/italiana/400.css' 和 '@fontsource-variable/manrope'；四个页面入口文件均导入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（集中存放全部文案、数字、婚礼场次、画面、图注、套系、评价、已约日期、FAQ 回答与图片路径，具备完整类型定义）、src/lib/brand.ts（brandSlug 为 [BRAND] 的小写拼音或字母短横线标识，将连续非字母数字字符替换为 '-'；emailDomain 为去除短横线的 brandSlug + '.com'；mailto 为 'hello@' + emailDomain）、src/lib/storage.ts（使用 try/catch 封装的安全 localStorage 读写工具，键名统一以 brandSlug + ':' 为前缀）、src/lib/wedding.ts（从 location.search 解析故事页查询参数 'story.html?w=<slug>'，返回匹配 slug 的婚礼，若无匹配则回退至第一场婚礼——绝不显示未找到页面）。
  - 状态管理：src/store/inquiry.ts 为基于 useSyncExternalStore 的轻量外部状态库，保存咨询草稿 { names, email, date, venue, note } 及提交标志，持久化至 localStorage 键 brandSlug + ':inquiry'。灯箱状态提升至 src/store/lightbox.ts（在故事页内共享），结构为 { open, weddingSlug, index }。
  - src/components/ 组件目录：Header.tsx、Footer.tsx、Reveal.tsx（Motion whileInView 封装组件）、Eyebrow.tsx（两侧带细线的小型大写眉标）、Lightbox.tsx、WeddingCard.tsx、Frame.tsx（带宽银幕边框装饰与图注的照片组件）、Marquee.tsx；首页组件：Hero.tsx、Statement.tsx、Featured.tsx、KindWords.tsx、Approach.tsx；画廊组件：GalleryIndex.tsx；故事页组件：StoryHero.tsx、FrameSequence.tsx、StoryMeta.tsx、NextStory.tsx；信息页组件：Packages.tsx（含 TierCard.tsx）、Testimonials.tsx、Inquiry.tsx（含 DateCheck.tsx、BriefForm.tsx、SentCard.tsx）、Faq.tsx。src/pages/Home.tsx、Gallery.tsx、Story.tsx、Info.tsx 负责组合渲染，每个页面均包含 Header 与 Footer。
  - 首次构建前，使用 curl -L -o 将「素材」中列出的全部图片按指定文件名下载至 public/images/。构建过程本身不发起任何网络请求。
  - 按「素材」要求编写 public/favicon.svg。四个 HTML 文件均设置 lang 属性、<meta name='theme-color' content='#141311'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>。页面标题：index.html 为 '<title>[BRAND] — [REGION]婚礼摄影</title>'，gallery.html 为 '<title>完整婚礼 — [BRAND]</title>'，story.html 为 '<title>婚礼故事 — [BRAND]</title>'，info.html 为 '<title>套系与预约 — [BRAND]</title>'。无查询参数打开 story.html 时默认渲染第一场婚礼并同步更新标题。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 包含四个 HTML 文件、带哈希的 JS/CSS、woff2 字体文件、favicon.svg 与六张图片，总体积控制在 12 MB 以内。

## 变量
- [BRAND] — 摄影师姓名（默认值："林疏"）。摄影师在网站上展示的姓名（如「林疏」，字标可排印为「LIN SHU」或宽字距「林 疏」）。用于字标、页面标题、邮箱（hello@ + 去除短横线的 brandSlug + .com）及 localStorage 键名。必须为虚构人物，严禁使用真实摄影师或工作室。
- [REGION] — 常驻地区（默认值："浙北山谷"）。摄影师的工作区域（如「浙北山谷」「滇西北高原」）。驱动首屏标语、故事地名、差旅说明与 FAQ。可使用真实地理大区，但故事中的场地与村镇须为虚构。
- [FOUNDED] — 执业起始年份（默认值："2014"）。拍摄第一场商业婚礼的四位年份。驱动宣言区块、页脚「始于 [FOUNDED]」以及关于眉标。
- [YEARLY] — 年接单上限（默认值："每年 18 场婚礼"）。体现稀缺性的核心声明（「刻意克制，每年 18 场婚礼」）。驱动宣言、套系备注与咨询文案。数字请控制在 10–24 之间。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/wedding-photographer-portfolio（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写所有标题、段落、标签与图片说明；布局、色彩、字体与动效规范保持不变。
将全部文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/wedding-photographer-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
