> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 帮助中心知识库

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
为 [BRAND]（[PRODUCT]）构建一套帮助中心知识库：以搜索为核心的首页、六个分类列表页以及十六篇带侧栏目录导轨、有用性投票、相关文章与联系面板的帮助文章。页面结构为 index.html、category.html?c=<slug>、article.html?a=<slug>（未传参数时默认展示首个分类或首篇文章）。所有功能均在浏览器本地运行，不向任何服务端提交数据。

- 受众：正在手机上处理事务、略显焦躁的客户：他们希望第一条搜索结果就能给出答案，或者点两下就能找到人工支持。每一篇文章都必须一目了然、便于速览。
- 目标：高效自助解惑。五秒内即可聚焦搜索框并看清六大分类；三十秒内即可打开文章定位所需操作步骤。
- 语调：客服台般的温和实在：说人话、列清编号步骤，杜绝官方套话与推诿。每个分类至多带一句轻巧的幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 'motion/react' 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/figtree (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 npm create vite@latest 的 react-ts 模板初始化（若最新模板升级到大版本则锁定相应版本）。项目根目录包含三个真实 HTML 页面：index.html（入口 src/main-index.tsx）、category.html（入口 src/main-category.tsx）、article.html（入口 src/main-article.tsx）。
  - vite.config.ts：设置 base 为 './'，plugins 为 [react()]，build 为 { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions { input { index: resolve(__dirname, 'index.html'), category: resolve(__dirname, 'category.html'), article: resolve(__dirname, 'article.html') } } }。不要将 src/ 复制到 dist/。
  - 通过 PostCSS 配置 Tailwind 3.4，content 设为 ['./index.html', './category.html', './article.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」的全部色彩按 kebab-case 键名加入 theme.extend.colors（warmwhite、panel、line、ink、softink、blue、blue-deep、blue-mist、good、warn），设置 fontFamily 为 sans ['Figtree Variable', 'system-ui', 'sans-serif']、mono ['IBM Plex Mono', 'ui-monospace', 'monospace']，默认圆角 borderRadius DEFAULT 为 8px，并添加 maxWidth { container: '1160px', read: '720px' }。
  - 在 src/fonts.ts 中导入 '@fontsource-variable/figtree' 及 '@fontsource/ibm-plex-mono/400.css'、'500.css'；在三个入口文件中均导入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（以类型化对象保存全部文案、分类、文章、小节、步骤与相关链接——categories: { slug, name, blurb, icon }，articles: { slug, category, title, summary, sections: { heading, body: string[] }[], related: string[] }；十六篇文章全部完整写就）；src/lib/brand.ts（brandSlug 为 [BRAND] 转小写并将连续非字母数字替换为 '-'，emailDomain 为去掉连字符的 brandSlug + '.com'，supportMail = 'support@' + emailDomain）；src/lib/route.ts（读取 ?c= / ?a= 解析分类或文章，无匹配时回退第一项，永不出现 404）；src/lib/search.ts（对标题、摘要与小节标题运行 score(query)，返回排序后的文章 slug 与命中的小节标题）；src/lib/storage.ts（带 try/catch 保护的 localStorage 读写，键名以 brandSlug + ':' 为前缀）。
  - 状态管理：src/store/helpfulness.ts 为轻量外部存储（useSyncExternalStore），按文章保存 { articleSlug, vote: 'up' | 'down' | null } 并持久化到 brandSlug + ':vote'；src/store/contact.ts 保存 { name, email, message, sent } 并持久化到 brandSlug + ':contact'。
  - src/components/ 组件：Header.tsx、SearchCard.tsx（含 InstantResults.tsx）、Footer.tsx、Breadcrumbs.tsx、CategoryCard.tsx、ArticleRow.tsx、ContactPanel.tsx（共用表单）；文章页专用：TocRail.tsx、VoteWidget.tsx、RelatedList.tsx。页面：src/pages/Home.tsx、Category.tsx、Article.tsx。
  - SearchCard：大号输入框（高 56px，带搜索图标），仅在首页自动聚焦；输入时 InstantResults 在其下方以带 Line 边框与柔和阴影的 Panel 卡片呈现最多七条排序结果（标题 + 命中小节 + 分类标签）；支持上下方向键移动高亮行、Enter 跳转（./article.html?a=<slug>）、Escape 清空。输入框下方设三个推荐搜索词胶囊（如「预约」「日历同步」「退款」——取材自 content.ts 中的真实文章主题）。零匹配时提示「没有找到匹配内容——试着减少关键词，或在下方给我们留言。」全程客户端完成。
  - 文章正文以结构化字符串存于 content.ts，直接渲染为语义化 HTML（h2/p/ol/li）——不引入 Markdown 解析器；文内键盘快捷键以等宽 kbd 标签胶囊呈现。
  - VoteWidget：「这篇文章有帮助吗？」配两个 lucide 按钮（ThumbsUp / ThumbsDown）——点击后本地持久化并切换为「感谢反馈——已记录在本浏览器中（本演示不会发送数据）。」，所选图标以 Good 绿色填充。
  - ContactPanel：包含姓名、邮箱、留言与提交按钮；行内校验（字段下方显示 Warn 红色提示）；提交成功后表单交叉淡变为带 Good 勾选的提示「留言已保存——本演示仅存储于本地；正式帮助中心会发送邮件至 」+ supportMail。
  - 按「素材」章节制作 public/favicon.svg。三个 HTML 文件均设置 lang en、<meta name='theme-color' content='#FBFAF7'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>。标题：首页 '<title>[BRAND] 帮助中心</title>'，分类页 '<title>分类 — [BRAND] 帮助</title>'（载入后按分类名更新），文章页 '<title>文章 — [BRAND] 帮助</title>'（载入后按文章标题更新）。
  - 按「素材」章节在项目根目录编写 ASSETS.md。
  - dist/ 仅含三个 HTML 文件、带哈希的 JS/CSS、woff2 字体与 favicon.svg，体积控制在 5 MB 以内。

## 变量
- [BRAND] — 产品名称（默认值：「素笺诊约」）。虚构的产品名称，简洁单一词。用于字标、页面标题、页脚、客服邮箱（support@ + 去连字符的 brandSlug + '.com'）与 localStorage 键名。绝不使用真实产品。
- [PRODUCT] — 产品定位（默认值：「面向小型诊所的预约排班工具」）。一段具体的简短定位短语，用来改写首页导语、分类简介与全部文章案例，使其贴合该产品。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/help-center-knowledge-base（默认值：yes；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语调与结构重写所有标题、段落、标签与视觉内容；布局、配色、字体与动效保持原样。
请将全部文案、图片路径与链接统一存放在单个内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 暖纸白 `#FBFAF7` — 全站页面背景。
- 卡片白 `#FFFFFF` — 搜索结果卡片、分类卡片、表单与投票面板。
- 细线灰 `#E7E4DC` — 全站 1px 细线、边框、表格行与分隔线。
- 墨灰黑 `#1E2126` — 标题、正文与图标。
- 柔炭灰 `#5D6167` — 摘要、图注、面包屑与眉标。
- 信赖蓝 `#2C55E0` — 唯一强调色：链接、输入框聚焦环、激活胶囊、主按钮与分类图标。
- 深信赖蓝 `#1F40B4` — 悬停与按压态。
- 雾蓝浅底 `#EDF1FD` — 激活胶囊、悬停结果行与投票选中底色。
- 畅通绿 `#3E8E5A` — 成功提示、有用投票与留言确认。
- 警示红 `#C24141` — 仅用于表单校验错误。

### 字体排版
- 正文与展示：H1、H2、正文、界面——亲和无衬线 Figtree：Figtree (OFL)，字重 400/500/600
- 等宽：kbd 快捷键胶囊、面包屑中的 slug：IBM Plex Mono (OFL)，字重 400

### 布局与动效
- 间距：8px 基础单位。容器最大宽度 1160px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px；阅读正文列最大 720px。区块上下内边距桌面端 88px、1024px 以下 64px、640px 以下 48px。字号层级：首页搜索 H1 为 34px Figtree 600；文章页 H1 为 30px 600；文内 H2 为 20px 600 配 28px 上外边距；正文 16px / 1.7 墨灰黑；摘要 15px / 1.65 柔炭灰；眉标 12px 600 大写字距 0.14em 柔炭灰；面包屑 13px 柔炭灰。按钮高 46px，Figtree 600 14px，主按钮信赖蓝底白字，次按钮卡片白底配 1px 细线灰边框。输入框高 46px（搜索框 56px），卡片白底、1px 细线灰边框，聚焦为信赖蓝边框加 2px 偏移环。全局聚焦环：2px 信赖蓝外框、3px 偏移。
- 圆角：卡片、输入框、按钮与投票区 8px；标签胶囊 999px。
- 动效：缓动曲线 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。帮助中心应当如拉开纸质档案抽屉般安静利落。
- 动效：首页搜索卡片载入时上移 12px（500ms）；分类卡片入场时以 60ms 错峰显现。
- 动效：InstantResults 结果面板以 160ms 淡入并下移 4px 落位；方向键激活行在 120ms 内柔和填充雾蓝浅底；推荐词胶囊悬停上浮 1px。
- 动效：分类页文章行以 40ms 错峰显现；悬停文章行时标题转为信赖蓝，且一枚 16px 细线灰箭头在 160ms 内自左侧滑入。
- 动效：文章页正文列载入时轻柔落位 8px；滚动时 TocRail 的激活圆点在 200ms 内沿小节标题滑动；锚点跳转为吸顶页眉预留偏移。
- 动效：VoteWidget 按钮图标点击时 1→1.15→1 轻弹（140ms）；感谢文案 200ms 交叉淡变。
- 动效：联系表单提交时在 240ms 内交叉淡变为确认态；错误文案在 160ms 内淡入字段下方。
- 动效：链接类 .link-draw 在悬停与 focus-visible 时于 240ms 内绘出 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce 下关闭所有入场动画、滑动圆点与箭头滑动，一切元素静止就位且功能完整。同时在 index.css 中使用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。
- 图像与视觉：不使用任何摄影图片、插画、人物或头像（文章署名统一为无头像的「[BRAND] 团队」）：视觉全靠排版、1px 细线以及置于雾蓝浅底上的 lucide 分类图标撑起。图标仅用 lucide-react，描边宽度 1.75。favicon 为代码绘制 SVG。

## 页面与区块
### 帮助中心首页（`index.html`）
1. **内容文件与文案规范** — 以下所有文案均按默认值编写（[BRAND] = 素笺诊约，[PRODUCT] = 面向小型诊所的预约排班工具）。将每一条文案、分类、文章与操作步骤统一放入 src/content.ts 并由此渲染。若变量发生变化，请重写导语、分类简介与全部十六篇文章，使其贴合新产品且真实可信，同时保持结构与数量一致（6 个分类、16 篇文章，每篇含 3–5 个带实际步骤的小节）。六大分类（slug · 名称 · 简介 · 图标 · 文章数）：'getting-started'「快速上手」「从接收邀请到完成首笔预约，一次搞定」Rocket 3；'bookings'「预约与日程」「修改、改期以及令人头疼的跨时区问题」CalendarDays 4；'payments'「收款与退款」「定金、打款周期与退款时效」CreditCard 3；'notifications'「通知提醒」「在真正需要之前准时送达的提醒」Bell 2；'team'「团队与权限」「前台、诊室以及谁能看到哪些信息」Users 2；'account'「账号与账单」「套餐、发票以及规范注销账号」Settings 2。十六篇文章（slug · 分类 · 标题）：'gs-invite' getting-started「接收团队邀请」；'gs-first-booking' getting-started「创建第一笔预约」；'gs-setup-checklist' getting-started「一页纸上线检查清单」；'bk-edit' bookings「修改已有预约」；'bk-reschedule' bookings「无需反复电话的自助改期」；'bk-no-show' bookings「爽约与临近取消处理」；'bk-sync' bookings「同步你的外部日历」；'pay-deposits' payments「收取预约定金」；'pay-payouts' payments「款项何时结算到账」；'pay-refunds' payments「在一个界面完成退款」；'nt-reminders' notifications「恰到好处的提醒发送时机」；'nt-custom' notifications「自定义提醒文案模板」；'tm-roles' team「角色区分：前台与坐诊医师」；'tm-rooms' team「诊室与设备资源排期」；'ac-plans' account「套餐方案与发票获取」；'ac-close' account「规范关闭账号」。每篇文章包含 3–5 个小节，有流程处列出编号步骤，可酌情点缀一句轻巧幽默（例如 pay-payouts 中：「结算批次每天下午四点准时发车，从不等迟到的订单。」）。
   布局：无
   动效：无
2. **页眉** — 左侧：字标「[BRAND]」（Figtree 600 18px）配一枚信赖蓝帮助小图形，下方一行小字「帮助中心」（10px 大写柔炭灰）。右侧（Figtree 500 14px）：「全部分类」→ ./index.html#categories、「联系我们」→ ./index.html#contact。720px 以下仅显示字标。
   布局：顶部吸顶，高 64px，95% 不透明度暖纸白配背景模糊，底部 1px 细线灰边框。
3. **搜索首屏** — 居中堆叠（最大宽度 680px，顶部内边距 96px）：眉标「[BRAND] 客户支持」；H1「有什么可以帮到你？」；含 InstantResults 与三个推荐词胶囊的 SearchCard；下方一行导语「面向 [PRODUCT] 的使用解答——由团队亲笔撰写，每篇约一分钟读完。」
   布局：暖纸白背景；搜索结果面板以绝对定位浮于下方内容之上（z-10），配柔和阴影。
4. **分类网格** — 区块 id='categories'。眉标「按主题浏览」；H2「六个抽屉，标签清晰。」3×2 网格呈现 CategoryCards，分别链接 ./category.html?c=<slug>：雾蓝浅底上的 lucide 图标、分类名称（Figtree 600 17px）、简介（14px 柔炭灰）及篇数行「3 篇文章」（12px 柔炭灰，等宽数字）。
   布局：3 列间距 24px（960px 以下 2 列，620px 以下 1 列）；卡片为卡片白底配 1px 细线灰边框，悬停上浮 2px 且边框转为信赖蓝。
5. **热门文章条** — 眉标「高频查阅」；H2「我们最常发给用户的五篇。」五条由细线分隔的 ArticleRows（标题 15.5px Figtree 500、分类胶囊、单行摘要 14px 柔炭灰），直达对应文章页。
   布局：单列最大宽度 720px，每行内边距 20px。
6. **联系面板与页脚** — 区块 id='contact'。一张顶部带 1px 信赖蓝边线的宽幅卡片白面板：左侧——眉标「还是没解决？」；H2「直接给真人写信。」；正文「本演示中表单仅保存于本地；正式帮助中心会将留言发至 」+ supportMail +「 并在一个工作日内回复。」；右侧——ContactPanel 表单。页脚：左侧为字标 + supportMail；右侧为「© [BRAND]。示例帮助中心与示例解答。」以及指向 https://vibefather.ai 的「Built with a VibeFather template」。
   布局：联系卡片最大宽度 1040px，两栏布局、内边距 40px（900px 以下上下堆叠）；页脚高 72px，顶部 1px 细线灰分隔线。

### 分类列表页（`category.html`）
1. **分类视图** — 读取 ?c=<slug>；若无查询参数则默认渲染首个分类（getting-started）。面包屑：「首页」→ ./index.html · 当前分类名。页头区：眉标「分类」；H1 分类名；分类简介；文章数量行。此处复用较紧凑的 SearchCard（高 48px），InstantResults 优先展示当前分类内匹配项（跨分类结果置于「来自其他抽屉」分隔线下）。下方以细线分隔、错峰入场的 ArticleRows 列出该分类全部文章（标题、摘要、小节数）。
   布局：暖纸白背景；居中最大宽度 720px 阅读列；面包屑顶部内边距 88px。

### 文章详情页（`article.html`）
1. **文章视图** — 读取 ?a=<slug>；若无查询参数则默认渲染首篇文章（gs-invite）。面包屑：「首页」→ ./index.html · 链接至 ./category.html?c=<slug> 的分类名 · 截断处理的文章标题。双栏布局：正文列（最大 620px）——分类眉标、H1 文章标题、柔炭灰摘要段、3–5 个以 h2 领衔的小节与正文（含样式化 ol 编号步骤）、底部的 VoteWidget，以及 RelatedList（「相关文章」，三条 ArticleRows）。右侧吸顶 TocRail（top 88px）：「本页目录」及各小节锚点行配滑动激活圆点。移动端将 TocRail 转为正文上方的可折叠「本页目录」摘要。载入时将 document.title 更新为文章标题。
   布局：暖纸白背景；网格中正文占 7 列、目录导轨占 3 列并偏移 2 列（1024px 以下隐藏导轨，改显示折叠摘要）。

## 素材
- image：不使用任何摄影图片或外部下载图片：整站以排版、细线与 lucide 图标构成，favicon 为代码绘制 SVG。严禁抓取或外链任何图片。
- image：在项目根目录编写 ASSETS.md，列出代码绘制元素（图标底块、胶囊、favicon——标注「代码原创绘制」）以及 npm 依赖包：@fontsource-variable/figtree、@fontsource/ibm-plex-mono (OFL-1.1) 与 lucide-react (ISC)。
- icon：仅使用 lucide-react：ArrowRight、Bell、CalendarDays、Check、ChevronDown、CreditCard、Rocket、Search、Settings、ThumbsDown、ThumbsUp、Users。描边宽度 1.75，尺寸 16–24px，颜色继承。public/favicon.svg：viewBox 0 0 32 32，#2C55E0 填充的 32×32 圆角方块内绘白色对话气泡与小问号圆点。不添加品牌标志。
- font：安装 @fontsource-variable/figtree 与 @fontsource/ibm-plex-mono，按「技术栈」配置在 src/fonts.ts 中导入，由 Vite 将 woff2 文件打包至 dist/。

## 禁忌事项
- 无后端、无表单提交、无 API 请求：搜索、投票与联系表单均为纯客户端运行并持久化至 localStorage，且文案须如实说明。
- 所有站内链接均指向明确文件名（./index.html、./category.html?c=bookings、./article.html?a=pay-refunds）——绝不指向裸目录；无参数打开 category.html 展示首个分类、打开 article.html 展示首篇文章，绝不出现报错页。
- 严禁使用真实帮助中心、SaaS 产品、客服聊天插件厂商或其文案；产品、文章与客服邮箱均须虚构并由变量派生。
- 页面任何位置不出现日期：不写「2 周前更新」或版本日期；如有统计数字或评分须为示例数据且不写入正文。
- 不使用照片、人物或头像；文章署名统一写「[BRAND] 团队」，不加首字母圆头像。
- 绝不使用任何 lorem 占位符：十六篇文章必须完整可信，并紧密扣合产品定位短语。
- 全部资源自托管：字体经由 Fontsource，图标采用 npm 包或内联 SVG。禁止 CDN <script> 或 <link> 标签、Google Fonts 及任何统计脚本。
- 生产构建：开启压缩、不生成 sourcemap、不将 src/ 复制到 dist/，一条命令 npm run build 完成构建，dist/ 小于 5 MB。
- 除页脚署名链接外，站内绝不提及 VibeFather；全部文案均为原创虚构内容。
- 遵循 prefers-reduced-motion：关闭入场动画、滑动圆点与胶囊上浮，所有内容静止呈现且功能无损。
- 在 1440×900 桌面端与 390×844 移动端下均零控制台报错；搜索、投票、表单、面包屑与目录锚点全部支持纯键盘操作并有清晰聚焦环。
- 无障碍要求：搜索结果配备 aria-activedescendant；投票按钮具备清晰自解释标签；文章内标题层级严格遵循 h1 后接 h2。

---
— Prompt by VibeFather · https://vibefather.ai/t/help-center-knowledge-base · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
