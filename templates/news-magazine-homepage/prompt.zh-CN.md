> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新闻杂志首页

请完全按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为聚焦 [CITY] 的 [BEAT] 报道的周报 [PAPER] 打造双页新闻杂志网站。首页包含报头、配大幅宽图的头版主稿、右侧要闻栏、三大板块导览（城事 / 文化 / 商业）与周报订阅框；文章页（`?a=<slug>`）提供舒适的阅读排版、事实资料框与相关报道。页面文件为 `index.html` 与 `article.html?a=<slug>`（无参数时默认展示首篇报道）。全部功能在浏览器本地运行，不向任何外部提交数据。

- 目标受众：仍然认真读报的读者——手端咖啡、拥有二十分钟闲暇的本地居民，以及想快速浏览头版主稿的速览读者。页面必须呈现权威报刊质感，而不是算法信息流。
- 核心目标：引导读者点开头版主稿并订阅周报。十秒内看清报头名牌、头版大标题与主图；两分钟内已沉浸于正文阅读。
- 语调风格：传统周报的克制与冷幽默：平实陈述、温和机智、绝不做标题党。用标题本身承载报刊声线。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/playfair-display (OFL-1.1)、@fontsource/pt-serif (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化（若最新模板指向更新主版本请锁定版本）。项目根目录配置两个真实 HTML 文件：`index.html`（入口 `src/main-index.tsx`）、`article.html`（入口 `src/main-article.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), article: resolve(__dirname, 'article.html') } } }`。切勿将 `src/` 复制进 `dist/`。
  - 通过 PostCSS 使用 Tailwind 3.4，`content: ['./index.html', './article.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部颜色以 kebab-case 键名添加到 `theme.extend.colors`（`paper`、`panel`、`line`、`line-2`、`ink`、`softink`、`red`、`red-deep`、`red-mist`、`slateink`、`good`），并配置 `fontFamily`：`display: ['Playfair Display', 'Georgia', 'serif']`、`serif: ['PT Serif', 'Georgia', 'serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `2px`，并新增 `maxWidth: { container: '1280px', read: '680px' }`。
  - 在 `src/fonts.ts` 中引入 `'@fontsource/playfair-display/700.css'`、`'@fontsource/playfair-display/900.css'`、`'@fontsource/pt-serif/400.css'`、`'@fontsource/pt-serif/700.css'`、`'@fontsource/pt-serif/400-italic.css'` 与 `'@fontsource-variable/inter'`；在两个入口文件中分别引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（整份报刊数据：报头名牌、栏目眉标、版次行、版块及文章数组——`{ slug, section, kicker, headline, standfirst, byline, photo?, photoAlt, body: string[]（段落数组）, pullQuote?, factBox: { title, rows: [label, value][] }?, related: string[] }`，全部强类型化）、`src/lib/brand.ts`（`paperSlug` 为 `[PAPER]` 转小写并将连续非字母数字替换为 `'-'`，`emailDomain` 为去连字符的 `paperSlug + '.com'`）、`src/lib/storage.ts`（带 `try/catch` 的 `localStorage` 读写封装，键名 `paperSlug + ':news'`）、`src/lib/route.ts`（读取 `?a=` 参数，解析对应文章或回退至第一篇——永不出现 404）。
  - 状态管理：`src/store/newsletter.ts` 为轻量外部存储（`useSyncExternalStore`），保存 `{ email, sent }` 并持久化至 `localStorage`。
  - `src/components/` 组件：`Masthead.tsx`（`Nameplate.tsx`、`SectionBar.tsx`）、`SlimBar.tsx`（报头滚出视口后滑入）、`Footer.tsx`、`NewsletterBox.tsx`；首页组件：`LeadStory.tsx`、`SecondaryRail.tsx`（`RailItem.tsx`）、`SectionFront.tsx`（`FrontCard.tsx`、`HeadlineRow.tsx`）；文章页组件：`ArticleHeader.tsx`、`ArticleBody.tsx`（`DropCap.tsx`、`PullQuote.tsx`、`FactBox.tsx`）、`RelatedList.tsx`。页面文件：`src/pages/Front.tsx`、`Article.tsx`。
  - `DropCap` 首字下沉：首段第一个字采用 Playfair 900、约 `3.4em`、左浮动、右侧距 8px、报刊红。`PullQuote` 摘录引言：PT Serif 斜体 24px 置于细线之间，顶部 3px 报刊红粗线。`FactBox` 事实资料框：文章流中的线框盒子（桌面端右浮动宽 300px），配等宽感 Inter 600 标签。
  - `SlimBar` 精简吸顶条：固定顶部，高 48px，95% 纸面暖白模糊底；当报头底边滚过视口顶部时出现（`translateY -100%→0`，200ms），包含缩小版报头、版块锚点与「订阅」按钮。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」下列出的全部图片下载至 `public/images/`。构建过程本身不发起任何网络请求。
  - 按「素材」说明绘制 `public/favicon.svg`。`index.html` 设置 `lang="zh-CN"`、`<meta name="theme-color" content="#FAF8F2">`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、`<title>[PAPER] — [CITY]周报</title>`；`article.html` 在加载时动态设置 `document.title`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含两个 HTML 文件、哈希 JS/CSS、woff2 字体、`favicon.svg` 及六张照片，总体积控制在 9 MB 以内。

## 变量
- [PAPER] — 报刊名称（默认值：「马洛纪事报」）。虚构报刊名称，适合沉稳的经典周报气质；用于报头名牌、标题、页脚与邮箱（`news@` + 去连字符的 `paperSlug` + `.com`）。绝不使用真实出版物名称。
- [CITY] — 报道城市（默认值：「马洛城」）。报刊聚焦的虚构城市名，驱动新闻标题、记者署名地电与眉标。使用虚构城市以保证演示安全。
- [BEAT] — 报道领域（默认值：「市政厅、河岸与穿梭其间的市民」）。概括报刊核心关注方向的短语，同步改写眉标、版块简介与订阅推介。保持具体实在。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/news-magazine-homepage 的小号「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中按区块组织，方便后续替换内容而无需改动组件代码。

## 设计规范
### 色彩
- 报纸暖白 `#FAF8F2` — 全站页面背景——温润的旧新闻纸色调。
- 卡片纯白 `#FFFFFF` — 周报订阅框与事实资料框。
- 细栏线 `#D9D4C7` — 1px 细线：版面网格、栏线与分隔线。
- 粗栏线 `#1E1B16` — 报头 2px 粗横线与各版块顶部压题线。
- 油墨黑 `#1E1B16` — 标题与正文主油墨色。
- 柔和墨灰 `#5D594E` — 导语、记者署名、图注与栏目眉标。
- 报刊红 `#B3282D` — 唯一强调色：眉标竖条、首字下沉、引言粗线、链接、主按钮与焦点环。
- 深报刊红 `#8E1F23` — 悬停与按压状态。
- 淡红雾 `#F6E7E4` — 版块标签底色与选中状态。
- 深褐墨 `#1A1210` — 红色填充表面上的深色文字。
- 订阅绿 `#3E7A52` — 周报订阅成功提示文案。

### 字体排版
- 展示字体：报头名牌、头版大标题、版块头条——厚重且具权威感的 Playfair Display：Playfair Display (OFL)，字重 700/900
- 正文衬线：文章正文、导语、摘录引言——PT Serif：PT Serif (OFL)，字重 400/700
- 无衬线界面：眉标、署名、版块导航栏、图注与界面控件——Inter：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基准单位。容器最大宽 1280px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px；文章阅读栏最大宽 680px 并控制行长约 34ch。首页为 12 栏网格，栏间距 24px，以真实的 1px 细栏线边框分隔而非单纯留白——还原大报气质。各版块纵向间隔 40px。字号阶梯：报头 Playfair 900 `clamp(44px, 7vw, 84px)` 字距 -0.01em；头版大标题 Playfair 900 `clamp(32px, 4.6vw, 56px)` 行高 1.04；版块主卡标题 Playfair 700 24px；标题列表行 PT Serif 700 17px；导语 PT Serif 斜体 17px 柔和墨灰；文章正文 PT Serif 18px / 1.75；眉标 Inter 600 11px 大写风格、字距 0.18em 报刊红；署名 Inter 500 12.5px 柔和墨灰；图注 Inter 400 12.5px 柔和墨灰。按钮：高 44px，Inter 600 13.5px；主按钮报刊红底配白字。输入框：高 44px，纯白底，1px 细栏线边框，聚焦切换报刊红边框 + 2px 偏移外环。全局焦点环：2px 报刊红轮廓、偏移 3px。
- 圆角：全站统一 2px——忠实于纸媒印刷而非应用界面。订阅框与事实资料框同样采用 2px。
- 动效：缓动曲线：`--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)`。纸张应沉稳落定，绝不弹跳。
- 动效：显现：报道区块进入视口时在 450ms 内轻升 8px 显现（Motion `whileInView`，仅一次）；首页按网格行错峰 60ms。
- 动效：头版主图：初始从 `scale 1.02` 用 1400ms 缓缓落定至 1.0，随后静止。
- 动效：标题行悬停：PT Serif 标题行左侧的报刊红索引竖条在 140ms 内向右轻移 4px，文字墨色保持不变——下划线仅通过 `.link-draw` 应用于链接。
- 动效：`SlimBar` 精简吸顶条：触发时用 200ms 从 `translateY -100%` 滑入至 `0`；报头回到视口后再次隐藏。
- 动效：订阅提交：用 240ms 交叉淡入为订阅绿成功提示（原内容 220ms 淡出）。
- 动效：文章页：文章头信息轻升 8px 落定；首字下沉与摘录引言随各自段落显现；事实资料框轻滑 6px 入位。
- 动效：`prefers-reduced-motion: reduce`——取消显现、主图落定与红条位移，一切保持静止。在 `index.css` 中使用 CSS `@media` 并在组件中配合 Motion 的 `useReducedMotion`。
- 图像与视觉：六张为本模板统一定制的纪实编辑摄影：自然环境光下的虚构城市抓拍——河岸晨市、市政厅楼梯间、铅字印刷厂压印机、昏暗小剧场观众（面孔模糊不可辨）、暮色商业主街、图书馆阅览室。无可读文字、无商标、无任何可识别人物（人群面孔保持模糊）。照片采用 `object-fit: cover`、2px 圆角、1px 细栏线描边；图注用 Inter 12.5px 柔和墨灰并附示例署名「纪事报摄影部（虚构）」。图标仅使用 `lucide-react`，描边宽度 1.75。favicon 为手绘 SVG。

## 页面与区块
### 首页 (`index.html`)
1. **内容文件与文案规范** — 以下文案均按默认值编写（`[PAPER]` = 马洛纪事报，`[CITY]` = 马洛城，`[BEAT]` = 市政厅、河岸与穿梭其间的市民）。将所有文案、文章与图注放入 `src/content.ts` 渲染。若变量值不同，请重写所有标题、导语、署名与正文以契合新报刊与新城市，保持结构与数量一致（1 篇头版主稿 + 2 篇右侧要闻 + 3 个版块 ×（1 张主卡 + 3 条标题行），共 6 篇含完整正文的报道、1 个周报订阅框、全部六篇均有独立文章页）。文章清单（`slug` · 版块 · 眉标 · 标题 · 导语 · 署名 · 配图）：`'ferry-morning'` 城事「河岸现场」「清晨 6:10 的渡轮，是马洛城最安静的公共客厅」「两百位通勤客、一只热水壶，以及记得每个人名字的水手」「文 / 罗莎·费尔德 · 本报记者」`ferry-morning.webp`；`'council-vote'` 城事「市政厅」「议会今夜表决河岸步道照明方案」「七年讨论、三次民调，迎来最后一次举手表决」「文 / 托马斯·鲁伊斯 · 本报记者」（无图）；`'press-room'` 文化「旧城手艺」「马洛城最后一台印刷机，依然满屋油墨香」「一间家族印厂、两台海德堡，与一份固执的纸张情结」「文 / 阿玛拉·奥塞 · 本报记者」`press-room.webp`；`'venn-club'` 文化「夜间文化」「维恩俱乐部把地下室改造成了静听空间」「收起手机、放下闲聊——只剩乐队与四十把木椅」「文 / 路易斯·帕克 · 本报记者」`venue-crowd.webp`；`'main-street'` 商业「商业主街」「四间新店开张，一个谨慎复苏的春天」「马洛城的主街正重新热闹起来——但每一步都很克制」「文 / 达娜·惠特菲尔德 · 本报记者」`main-street.webp`；`'reading-room'` 文化「静谧一角」「那间坚持深夜亮灯的阅览室」「一位馆员、一副国际象棋，和全城不成文的自习办公室」「文 / 罗莎·费尔德 · 本报记者」`reading-room.webp`。每篇文章正文为 5–7 段虚构但可信的周报深度报道；头版主稿与一篇版块主卡配备摘录引言与事实资料框（头版资料框：「表决一览」，含三行：今夜 19:00 / 议程 12-A / 席位 7 席；印刷厂资料框：「印厂数字」，含三行：印刷机 2 台 / 经营年数 41 年 / 员工 3 人）。所有人名、引语与数字均为虚构示例，不涉及真实人物或事件。报头下方版次行为静态示例文字：「第十二卷 · 周报版 · 马洛城」——绝不含日期或实时时钟。
   布局：无
   动效：无
2. **报头与版块导航栏** — `Nameplate` 报头名牌：居中大字「[PAPER]」（Playfair 900），上方眉标「关注 [BEAT]」（Inter 500 12px 柔和墨灰），下方版次行（Inter 400 12px 柔和墨灰），夹在两条相距 4px 的 2px 粗栏线之间（经典双横线报头）。下方紧接 `SectionBar`：「城事 / 文化 / 商业 / 订阅周报」（Inter 600 12px 大写风格链接，悬停呈现报刊红下划线），项间以 1px 细栏线竖杠分隔。
   布局：报纸暖白背景；报头区块高 96px 居中；版块导航栏高 40px，上下 1px 细栏线边框。
3. **头版主稿与右侧要闻栏** — 带竖向栏线的 8:4 分栏。左侧（8 栏）：`LeadStory`——眉标条（3px 报刊红左竖线 + Inter 600 眉标）、大标题（Playfair 900）、导语（PT Serif 斜体）、16:9 宽幅主图与图注、记者署名，以及两段正文导读，末尾以报刊红链接「继续阅读 →」跳转至文章页。右侧（4 栏，左侧 1px 细栏线边框）：`SecondaryRail`——眉标「本周要闻」；两条由细线分隔的 `RailItem`（标题 + 导语），底部嵌入 `NewsletterBox`。
   布局：报纸暖白背景；两栏之间由 1px 细栏线垂直分隔；上方纵向内边距 40px。
4. **三大版块导览** — 三个 `SectionFront` 纵向堆叠，各自以顶部 2px 粗栏线和版块顶栏开启（左侧 Playfair 700 20px 版块名，右侧 Inter 600 12px 报刊红「更多该版块报道 →」）。每个版块采用 5:7 分栏：`FrontCard`（4:3 或 3:2 照片、眉标、Playfair 700 24px 标题、导语、署名）与三条 `HeadlineRow`（报刊红 01–03 索引竖条、PT Serif 700 17px 标题、12px 柔和墨灰署名），以细线分隔。城事版块主卡为 `council-vote`（无配图：采用 4:3 细栏线浅底占位面板，内印版块字标与说明「配图待补——摄影师罢工中（示例）」）；文化版块主卡为 `press-room`；商业版块主卡为 `main-street`。三条标题行从其余文章中选取填充。
   布局：报纸暖白背景；版块间距 40px；共享 12 栏网格体系。
5. **周报订阅框与页脚** — `NewsletterBox`（亦用于文章页）：纯白面板、1px 细栏线边框、2px 圆角——眉标「纪事报周刊邮件」；简介「每周一封邮件：议会做了什么、河岸发生了什么，以及周六值得一去的一件好去处」；邮箱输入框 + 报刊红主按钮「订阅」；小字说明「示例表单——本演示不会向任何服务器保存信息。」；提交成功后切换为订阅绿提示「已订阅（仅保存在当前浏览器）——欢迎同行。」页脚分三栏：缩小版报头 + `news@` + `emailDomain`；重复版块导航链接；以及「© [PAPER]。本页所有报道均为虚构示例内容。」外加指向 https://vibefather.ai 的「Built with a VibeFather template」署名链接。
   布局：首页订阅框通栏置于页脚上方（文章页置于侧栏或底部）；页脚高 80px，顶部 1px 细栏线。

### 文章页 (`article.html`)
1. **文章阅读视图** — 读取 `?a=<slug>` 参数；无参数时默认渲染第一篇（`ferry-morning`）。顶部保持 `SlimBar` 精简吸顶条。`ArticleHeader`：眉标 + 所属版块链接、主标题（Playfair 900，最高 44px）、导语、署名信息行（Inter 12.5px 柔和墨灰：署名 ·「本报记者」·「约 6 分钟阅读（示例）」），以及带图注的配图（若该文有图）。`ArticleBody`：以 PT Serif 18px/1.75 及舒适行长排布正文段落；首段启用 `DropCap` 首字下沉；第三段后插入 `PullQuote` 摘录引言（或文章专属引言）；第二段后在桌面端右浮动 `FactBox` 事实资料框（移动端回归文流）；文内链接使用报刊红 `.link-draw`。正文结束后为 `RelatedList`（「更多纪事报报道」——将该文关联的三篇 slug 以 `HeadlineRow` 展示）与通栏 `NewsletterBox`。页面加载时自动将 `document.title` 设为当前文章标题。
   布局：报纸暖白背景；阅读栏最大宽 680px 居中；事实资料框桌面端右浮动宽 300px、外边距 20px；页脚与首页一致。

## 素材
- 图片：本设计专属定制照片（可随模板免费再分发），统一纪实风格，无可读文字、无商标、无可识别人脸。请使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/41e7e0bf-6d94-4267-9958-6e733113913d/ferry-morning.webp → `public/images/ferry-morning.webp`（头版主稿；alt「清晨河岸渡轮上的通勤人群，远景为城市天际线」）；https://media.vibefather.ai/assets/41e7e0bf-6d94-4267-9958-6e733113913d/city-hall.webp → `public/images/city-hall.webp`（城事卡片/要闻栏；alt「晨光洒入的市政厅楼梯间」）；https://media.vibefather.ai/assets/41e7e0bf-6d94-4267-9958-6e733113913d/press-room.webp → `public/images/press-room.webp`（文化版块主卡；alt「小印刷工坊内的一台老式印刷机」）；https://media.vibefather.ai/assets/41e7e0bf-6d94-4267-9958-6e733113913d/venue-crowd.webp → `public/images/venue-crowd.webp`（要闻栏配图；alt「昏暗灯光下的小型静听空间观众，面孔模糊不可辨」）；https://media.vibefather.ai/assets/41e7e0bf-6d94-4267-9958-6e733113913d/main-street.webp → `public/images/main-street.webp`（商业版块主卡；alt「暮色中亮起橱窗灯光的小城主街」）；https://media.vibefather.ai/assets/41e7e0bf-6d94-4267-9958-6e733113913d/reading-room.webp → `public/images/reading-room.webp`（文化列表项；alt「摆着国际象棋的宁静图书馆阅览室」）。共六个文件。
- 图片：在项目根目录撰写 `ASSETS.md`，以表格列出路径、来源 URL、作者与许可证——每张照片占一行（来源 `'media.vibefather.ai, made for this template'`，作者 `'VibeFather'`，许可证 `'Distributed with the template'`），另列 `@fontsource/playfair-display`、`@fontsource/pt-serif`、`@fontsource-variable/inter`（OFL-1.1）及 `lucide-react`（ISC）。并注明画面中人物均为面孔模糊的纪实背景路人，且所有报道均为虚构。
- 图标：仅使用 `lucide-react`：`ArrowRight`、`ArrowUpRight`、`Check`、`Mail`。描边宽度 1.75，尺寸 14–20px，颜色继承。`public/favicon.svg`：`viewBox="0 0 32 32"`，填充 `#1E1B16` 的 32×32 正方形，内含报纸暖白（`#FAF8F2`）折叠大报图形（带两道栏线）与一道细 `#B3282D` 顶条。不设品牌徽标。
- 字体：安装 `@fontsource/playfair-display`、`@fontsource/pt-serif` 与 `@fontsource-variable/inter`，按「项目配置」说明在 `src/fonts.ts` 中引入。Vite 会将 woff2 文件打包至 `dist/`。
- 图片：纯代码绘制：市政议会无图卡的占位面板、favicon、眉标竖条与索引竖条。除六张照片外无其他位图。

## 禁忌事项
- 严禁后端、表单外发或任何 API 请求：订阅框仅写入浏览器 `localStorage` 并在小字中如实说明；所有链接均指向静态文件或锚点。
- 所有站内链接均须指向明确文件名（`./index.html`、`./index.html#city`、`./article.html?a=ferry-morning`）——绝不指向裸目录；无参数访问 `article.html` 默认显示第一篇文章，绝不报错。
- 严禁使用真实出版物、真实报头、真实城市报纸或其版式识别；报刊名、城市、报道、引语、署名与数据均为虚构示例内容。
- 严禁涉及真实人物或真实事件；不做「突发新闻」或制造紧迫感的噱头；照片不得含可读文字、商标或可识别面孔（人群面孔保持模糊）。
- 严禁使用来自系统实时时钟的日期或时间戳：版次行与署名元数据为静态示例文字，页面绝不打印今天日期或年份。
- 全部资源自托管：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，照片下载至 `public/images/`。严禁 CDN `<script>` 或 `<link>`、Google Fonts 或统计埋点。
- 生产构建：压缩产物、无 source map、不将 `src/` 复制到 `dist/`、单条 `npm run build` 命令完成，`dist/` 体积控制在 9 MB 以内。
- 除页脚署名链接外，站内绝不提及 VibeFather；所有文案使用自然流畅的原创简体中文。
- 遵循 `prefers-reduced-motion`：取消显现与落定动画，一切保持静止。
- 站点必须在 1440×900 桌面端与 390×844 移动端零控制台报错正常运行（移动端网格收拢为带栏线的单列，右侧要闻紧随头版主稿，事实资料框回归文流）；订阅框、版块锚点与所有链接均支持纯键盘操作且具备清晰焦点环。
- 严格控制阅读行长：文章正文每列不超过 34ch 视觉宽度；信息密度保持大报风格，切勿做成数据仪表盘。

---
— Prompt by VibeFather · https://vibefather.ai/t/news-magazine-homepage · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 授权）· 移除请求：https://vibefather.ai/takedown
