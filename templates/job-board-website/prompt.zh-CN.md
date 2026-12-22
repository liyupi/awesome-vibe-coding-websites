> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 招聘网站

请严格按照以下说明构建此网站。用你自己的内容替换 [VARIABLES]；其余部分保持不变。

## 简介
为 [BOARD] 打造的垂直招聘网站，专注 [FOCUS]：支持对十二个职位进行关键词搜索与多维筛选，包含职位详情页、四家雇主公司主页、带实时预览的发布职位表单，以及已收藏职位横栏。页面结构：index.html、job.html?j=<slug>（未传参时展示首个职位）、company.html?c=<slug>（未传参时展示首家公司）、post.html。全部功能均在浏览器本地运行，不向任何外部接口提交数据。

- 受众：在通勤路上用手机快速刷岗位的求职者——点两下就能筛出目标岗位，一眼扫过薪资区间，随手收藏三个心仪职位留待稍后细看。
- 目标：提升投递发起率与职位发布率。十秒内访客就能筛出年薪 $100k 以上的远程职位；两分钟内打开一个职位详情、加入收藏并顺手查看对应公司主页。
- 语调：大报分类广告般的平实干练：句子简短、薪资区间透明实在，绝不出现「全能大神」「狼性忍者」之类的浮夸词。空状态里藏一句冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev, import from 'motion/react') (MIT), lucide-react (ISC), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource/fraunces (OFL-1.1), @fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目（若最新版模板指向更高主版本，请锁定对应版本）。在项目根目录放置四个真实 HTML 页面：index.html（入口 src/main-index.tsx）、job.html（入口 src/main-job.tsx）、company.html（入口 src/main-company.tsx）、post.html（入口 src/main-post.tsx）。
  - vite.config.ts：base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions { input { index: resolve(__dirname, 'index.html'), job: resolve(__dirname, 'job.html'), company: resolve(__dirname, 'company.html'), post: resolve(__dirname, 'post.html') } } }。不要将 src/ 复制到 dist/。
  - 通过 PostCSS 集成 Tailwind 3.4，content 为 ['./index.html', './job.html', './company.html', './post.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的全部色值添加到 theme.extend.colors，使用短横线命名键（warmwhite, panel, line, ink, softink, fern, fern-deep, fern-mist, ochre, clay, slateink, good），fontFamily 设为 display ['Fraunces', 'Georgia', 'serif']、sans ['Inter Variable', 'system-ui', 'sans-serif']。将 borderRadius DEFAULT 设为 10px，并添加 maxWidth { container: '1200px', read: '760px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/fraunces/400.css'、'@fontsource/fraunces/600.css' 与 '@fontsource-variable/inter'；在四个入口文件中均导入 src/fonts.ts 和 src/index.css。
  - 文件结构：src/content.ts（存放站点名与定位语、公司列表、职位列表、标签词表及全部文案，完整类型定义——companies: { slug, name, monogram, blurb, facts: { label, value }[], teamNote }，jobs: { slug, company, title, roleType, location, remote, salaryMin, salaryMax, tags[], posted: 静态相对时间文本, summary, description: string[], requirements: string[] }；用户发布的职位从 localStorage 合并展示），src/lib/brand.ts（boardSlug = [BOARD] 转小写并将连续非字母数字字符替换为 '-'，emailDomain = 去除连字符的 boardSlug + '.com'，helloMail = 'hello@' + emailDomain），src/lib/route.ts（读取 ?j= / ?c=，匹配不到时回退至第一条，永不出现 404），src/lib/filters.ts（applyFilters(jobs, { q, roleType, location, remoteOnly, salaryMin })），src/lib/storage.ts（使用 try/catch 包裹的安全 localStorage get/set，键名为 boardSlug + ':saved' 与 ':posted'）。
  - 状态管理：src/store/saved.ts 是一个轻量外部状态库（useSyncExternalStore），将已收藏职位的 slug 持久化至 saved 键；src/store/posted.ts 将用户发布的职位保存于 posted 键（每条为与 jobs 同构的对象，带 'yours' 标记与由职位名生成的 slug）。
  - src/components/ 下的组件：Header.tsx（Wordmark.tsx、SavedChip.tsx）、Footer.tsx、JobCard.tsx（MonogramTile.tsx、SalaryBand.tsx、TagChip.tsx、PostedLabel.tsx、SaveButton.tsx）、FiltersPanel.tsx（SearchInput.tsx、RoleSelect.tsx、LocationSelect.tsx、RemoteToggle.tsx、SalarySlider.tsx）、EmptyState.tsx；职位页：ApplyPanel.tsx、RequirementList.tsx、RelatedJobs.tsx；公司页：FactRow.tsx；发布页：PostForm.tsx（Field.tsx）、PreviewCard.tsx。页面文件：src/pages/Home.tsx、Job.tsx、Company.tsx、Post.tsx。
  - SalarySlider：带自定义样式的原生 range 滑块（蕨绿强调色），配等宽读数「$100k+」；档位映射 0/60/80/100/120/140/160k，筛选时与 salaryMin 比较。
  - SaveButton：Bookmark 图标在实心/空心间切换并伴随 140ms 缩放弹出；Header 中的 SavedChip 数量在变化时触发动效；首页的已收藏横栏以横向滚动排布收藏的职位（为空时隐藏）。
  - PostForm：字段包括公司、职位名称、雇佣类型下拉、工作地点、远程开关、最低/最高年薪（数值校验 min<max）、标签（从词表芯片中最多选三个）、一句话简介、职位详情文本域、任职要求（每行一条文本域）。失焦时行内校验（陶土色提示）。PreviewCard 实时将草稿渲染为真实 JobCard 样式并附「未发布」标签。提交后写入 posted 存储，弹出提示「已发布 —— 仅在当前浏览器可见」并附上列表链接（该职位排在最前，附赭黄「你发布的」徽标）。
  - 按「素材」章节说明编写 public/favicon.svg。四个 HTML 文件均设 <meta name='theme-color' content='#FBFAF6'> 与 <link rel='icon' href='./favicon.svg' type='image/svg+xml'>。页面标题：首页 '<title>[BOARD] — [FOCUS]</title>'；职位/公司/发布页在加载时动态设置 document.title。
  - 按「素材」章节说明在项目根目录编写 ASSETS.md。
  - dist/ 包含四个 HTML 文件、带哈希的 JS/CSS、woff2 字体及 favicon.svg。总体积控制在 6 MB 以内。

## 变量
- [BOARD] — 招聘站名称（默认：「案头职选」）。虚构招聘站名，简短易记。用于字标、标题、页脚、邮箱（hello@ + 去除连字符的 boardSlug + .com）及 localStorage 键名。切勿使用真实招聘网站名。
- [FOCUS] — 细分领域（默认：「设计与产品岗位」）。具体的领域短语，决定首屏副标、全部十二个职位名称、标签及公司简介，确保全站语境一致。
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/job-board-website（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写每一处标题、段落、标签和图片描述——保持相同长度、语调与结构。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 暖白（Warm White） `#FBFAF6` — 全站页面主背景。
- 卡片白（Panel） `#FFFFFF` — 卡片、表单与投递面板底色。
- 细线（Line） `#E6E2D8` — 1px 细分割线：横线、边框、分隔符与列表行界。
- 墨黑（Ink） `#20211C` — 标题、正文与图标主色。
- 柔墨（Soft Ink） `#63645C` — 摘要、图注、发布时间标签与眉标。
- 蕨绿（Fern） `#3E7A52` — 唯一强调色：链接、主按钮、薪资区间、收藏态、焦点环与激活筛选项。
- 深蕨绿（Fern Deep） `#2F5F3F` — 主按钮悬停与按压态。
- 蕨雾（Fern Mist） `#E8F0E9` — 标签芯片、远程标记、首字母方块底色与行悬停背景。
- 赭黄（Ochre） `#C08A1E` — 「你发布的」/「未发布」徽标及用户发布标记。
- 陶土（Clay） `#C0603A` — 表单校验报错与警示提示（默认不出现）。
- 板岩墨（Slate Ink） `#12271B` — 蕨绿浅底上的深色文字。
- 成功绿（Good） `#3E7A52` — 表单提交成功与收藏确认提示。

### 字体排版
- 展示标题：H1、H2、职位标题与字标——有分量的墨印衬线体 Fraunces：Fraunces (OFL)，字重 400/600
- 正文与界面：正文、筛选器、卡片与表单；薪资数字启用等宽数字：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1200px，居中对齐，左右内边距桌面端 48px、平板 32px、640px 以下 20px；阅读栏最大宽度 760px。区块垂直内边距桌面端 88px、1024px 以下 64px、640px 以下 48px。字阶：H1 clamp(34px, 4.6vw, 54px) Fraunces 600，行高 1.08；H2 28px Fraunces 600；职位标题 19px Fraunces 600；导语 17px Inter 400 / 1.65（90% 不透明度）；正文 15.5px / 1.7；眉标 12px 600 大写 字距 0.14em 柔墨；图注与发布时间 13px 柔墨；薪资区间 15px Inter 600 等宽数字。按钮：高 46px，Inter 600 14px；主按钮蕨绿填充配白字，次按钮卡片白底配 1px 细线边框。输入框/下拉框：高 46px，卡片白底、1px 细线边框，聚焦时蕨绿边框加 2px 偏移外环。全局焦点环：2px 蕨绿外轮廓，偏移 3px。
- 圆角：卡片、面板、输入框与按钮为 10px；标签芯片与收藏计数为 999px。
- 动效：缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。大报节奏：安静克制，绝不弹跳。
- 动效：显现动画：区块与卡片进入视口时上移 10px 历时 500ms（Motion whileInView，once），同级错峰 50ms——职位列表按行依次浮现，不做杂乱洗牌动画。
- 动效：筛选过渡：被筛除的卡片先淡化 20% 并下沉 2px（180ms），同时计数行交叉淡入淡出——保持行序稳定；被移除的卡片在淡出后再折叠高度（总时长 240ms）。
- 动效：SaveButton：点击填充图标伴随 140ms 缩放弹出；SavedChip 数量切换时以 160ms 滑动更新。
- 动效：职位详情页：右侧投递面板加载时轻落 8px；投递按钮保持坦诚（「邮件投递 —— 打开本地邮件客户端」，由公司 slug 拼接 mailto: 链接）。
- 动效：发布职位表单：PreviewCard 随每次输入批量微淡 120ms 实时刷新；校验错误 160ms 淡入；成功提示上浮 8px。
- 动效：链接：.link-draw 在悬停与 focus-visible 时历时 240ms 展开 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce —— 关闭显现、淡化（筛除卡片立即隐藏）与缩放弹出；全部交互静止稳定运行。在 index.css 中用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。
- 图像风格：仅用一张定调摄影图 hero-office.webp，展现开放式工作室办公场景（背影或柔和侧影的工位人物，面部不可辨识），叠加墨黑渐变作为首屏背景。其余全部用代码绘制：公司首字母方块 MonogramTile、标签芯片与细线。图标仅用 lucide-react，描边宽度 1.75。网站图标由代码 SVG 绘制。

## 页面与区块
### 招聘首页（`index.html`）
1. **内容文件与文案规范** — 以下全部文案按默认值编写（[BOARD] = 案头职选，[FOCUS] = 设计与产品岗位）。所有字符串、公司、职位与标签统一写入 src/content.ts 并由此渲染。若变量改动，须同步重写首屏文案、十二个职位、标签与公司简介以贴合目标领域，保持相同结构与数量（4 家公司、12 个职位、每职位 3–4 个标签）。四家公司（slug · 名称 · 首字母 · 简介 · 概况）：'larkspur-studio'「飞燕草设计室」'LS'「专注食品与农场品牌的九人品牌工作室」——概况：「团队 9 人」「节奏 慢工出细活」「远程 大部分可远程」，备注「擅长做出经得起农夫市集人潮考验的品牌视觉（示例）。」；'pemberly'「彭伯里阅读」'PE'「专注阅读类应用的产品设计团队」——「团队 23 人」「远程 双城混合办公」「备注 读者优先，拒绝无效会议（示例）。」；'oakhollow-labs'「橡谷实验室」'OH'「研究驱动的交互界面工作室」——「团队 14 人」「远程 全员远程」「备注 团队一半成员曾是图书馆员（示例）。」；'cadence-co'「节拍设计咨询」'CA'「专注设计系统的小型咨询团队」——「团队 7 人」「远程 完全远程」「备注 打造比作者寿命更长的设计系统（示例）。」。十二个职位（职位名 · 公司 · 雇佣类型 · 地点 · 远程态 · 薪资区间 · 标签 · 发布时间）：「资深品牌设计师」larkspur-studio 全职 波特兰 混合 $95–120k ['品牌', '工作室', '混合'] 2天前；「产品设计师（阅读体验）」pemberly 全职 远程 远程 $110–135k ['产品', '远程', '阅读'] 5小时前；「设计系统负责人」cadence-co 全职 远程 远程 $130–160k ['系统', '负责人', '远程'] 1天前；「用户体验研究员」oakhollow-labs 全职 芝加哥 混合 $100–125k ['用研', '混合'] 3天前；「视觉设计师（包装方向）」larkspur-studio 全职 波特兰 坐班 $78–95k ['包装', '工作室'] 4天前；「产品经理」pemberly 全职 远程 远程 $120–145k ['产品', '远程', 'PM'] 6天前；「初级产品设计师」cadence-co 全职 哥伦布 混合 $65–80k ['初级', '产品'] 1天前；「动效设计师」oakhollow-labs 合同制 远程 远程 $70–90k ['动效', '合同'] 2天前；「设计工程师」cadence-co 全职 远程 远程 $125–150k ['系统', '代码', '远程'] 8小时前；「内容设计师」pemberly 全职 远程 远程 $95–115k ['文案', '远程'] 2天前；「工作室制片」larkspur-studio 全职 波特兰 坐班 $70–88k ['制片', '工作室'] 5天前；「服务设计师」oakhollow-labs 全职 芝加哥 混合 $105–130k ['服务', '用研'] 6天前。标签词表：品牌、工作室、混合、产品、远程、阅读、系统、负责人、用研、包装、PM、初级、动效、合同、代码、文案、制片、服务。所有薪资均为虚构示例区间；发布时间为静态相对文案。
   布局：无独立布局
   动效：无
2. **顶部导航** — 左侧：字标「[BOARD]」（Fraunces 600 20px），下方附「[FOCUS]，坦诚直列」（10px 大写柔墨）。右侧（Inter 500 14px）：SavedChip（Bookmark 图标 + 数量，链接 #saved，数量为 0 时隐藏），以及主按钮「发布职位」→ ./post.html。720px 以下仅保留字标与发布职位按钮。
   布局：顶部吸顶，高 64px，95% 暖白底配毛玻璃模糊，底部细线边框。
3. **首屏与筛选面板** — 全宽首屏背景图 hero-office.webp（16:9，object-position 50% 40%），覆盖自左向右的墨黑渐变遮罩（左侧 rgba(32,33,28,.82) 过渡至右侧 .25）确保文字清晰易读；桌面端首屏高 440px。眉标「十二个精选岗位，不玩套路」；H1「找一份拿得出手的好工作。」；导语一行：「每条岗位都标明真实薪资区间与远程方式——人工精选的[FOCUS]（示例招聘站）。」下方卡片白面板中置入 FiltersPanel：SearchInput（「搜索职位或公司…」）、RoleSelect（全部 / 全职 / 合同制）、LocationSelect（全部 / 波特兰 / 芝加哥 / 哥伦布 / 远程优先）、RemoteToggle（「仅看远程」）、带数值读数的 SalarySlider，以及实时统计行「显示 12 / 12 个岗位」。筛选即时生效。筛选面板与职位列表之间嵌入一条代码绘制的薪资分布横带：十二条纤细水平条（每岗一条，展示最低到最高薪资区间，普通岗位为 70% 蕨绿，远程岗位为实色蕨绿），等宽坐标刻度 $60k / $100k / $160k，图注「十二条薪资带，虚构示例数据」；横带随筛选条件实时联动更新。
   布局：暖白背景；首屏文字最大宽度 680px；筛选面板通栏占满容器，桌面端单行排布（900px 以下堆叠）。
4. **职位列表** — 十二张 JobCard（用户发布的排在最前，附赭黄「你发布的」徽标）：MonogramTile + 公司名（链接公司页）· 职位标题（Fraunces 600 19px，链接职位页）· SalaryBand（「$95–120k」，蕨绿等宽数字）· 地点与发布时间（13px 柔墨）· TagChips（蕨雾底色）· 右侧 SaveButton。行间以细线分隔（非盒状卡片）——呈现报刊般的利落密度。EmptyState：「没有岗位符合这些筛选条件——连我们都编不出这种神仙工作。放宽一项再试试吧。」
   布局：单列列表，行内边距 22px，细线分隔；列表紧接筛选栏下方（筛选栏不吸顶，统计行吸顶）。
5. **已收藏横栏与页脚** — 区块 id='saved'（无收藏时隐藏）：眉标「你收藏的岗位」；横向滚动排列紧凑版已收藏 JobCard（职位名、公司、薪资、取消收藏）。页脚：左侧字标 + helloMail；右侧「© [BOARD]。示例招聘站，所有职位与薪资均为虚构。」及链接至 https://vibefather.ai 的「Built with a VibeFather template」。
   布局：收藏行配细线风格滚动条；页脚高 72px，顶部细线边框。

### 职位详情（`job.html`）
1. **职位视图** — 读取 ?j=<slug>；未带参数时渲染首个职位。面包屑：「岗位列表」→ ./index.html · 公司名 → ./company.html?c=<slug>。头部信息块：职位标题（H1）、带 MonogramTile 的公司行、概况栏（雇佣类型 · 地点 · 远程/混合/坐班标签 · 发布时间）、醒目 SalaryBand（18px）、TagChips，以及位于投递面板旁的 SaveButton。正文（阅读栏）：眉标「岗位介绍」、职责段落；眉标「我们期待你具备」、RequirementList（五条任职要求配勾选行）；RelatedJobs（「其他在招岗位」——三条共享标签或同公司的岗位）。ApplyPanel（桌面端吸顶）：小字提示「本演示站不接收真实投递」，坦诚的主按钮「邮件投递」（mailto:jobs@ + 公司邮箱 slug，主题自动填入职位名），以及幽灵按钮「先收藏」。
   布局：暖白底；栅格：正文 7 列、面板 4 列偏移 1 列且吸顶（900px 以下纵向堆叠）。

### 公司主页（`company.html`）
1. **公司视图** — 读取 ?c=<slug>；未带参数时渲染首家公司。头部：MonogramTile（56px）、公司名称（H1）、简介导语、FactRow 四项概况网格、以静谧引文样式排布的 teamNote。下方：眉标「在招岗位」；复用首页 JobCard 展示该公司所有职位。底部幽灵按钮「查看全部岗位」→ ./index.html。
   布局：暖白底；头部最大宽度 760px；在招岗位与首页同为单列。

### 发布职位（`post.html`）
1. **发布视图** — 眉标「发布职位」；H2「一页填写，实时预览，无需注册。」双栏布局：左侧 PostForm（6 列），右侧吸顶实时 PreviewCard（5 列偏移 1 列），呈现与首页列表完全一致的预览效果并附赭黄「未发布」徽标。表单下方小字：「本演示仅将职位保存在当前浏览器中——发布后将置顶显示并标注「你发布的」。」提交成功后弹出成功绿提示，按钮变为「返回岗位列表」→ ./index.html，所发职位同步出现在列表中。
   布局：暖白底；900px 以下堆叠，预览卡片置顶且取消吸顶。

## 素材
- image: 使用 curl -L -o 下载至 public/images/：https://media.vibefather.ai/assets/ddb2b902-6cce-459e-8ba3-e55803da4603/hero-office.webp -> public/images/hero-office.webp（首屏背景；alt「开放式设计工作室中正在工位上专注办公的身影」）。全站仅此一张照片；其余全部视觉均由代码绘制（MonogramTile、标签芯片、薪资分布条、favicon）。
- image: 在项目根目录编写 ASSETS.md，列出代码绘制的视觉资产（首字母方块、标签芯片、薪资分布条、favicon —— 'drawn in code, original'）以及 npm 包：@fontsource/fraunces 与 @fontsource-variable/inter (OFL-1.1)、lucide-react (ISC)。
- icon: 仅使用 lucide-react：ArrowRight, Bookmark, Check, Mail, MapPin, Search, SlidersHorizontal, Upload。描边宽度 1.75，尺寸 16–24px，颜色继承。public/favicon.svg：viewBox 0 0 32 32，32x32 圆角方块填充 #3E7A5A，内绘白色卡片矩形与一条蕨绿竖线（迷你岗位卡图形）。不使用任何品牌 Logo。
- font: 安装 @fontsource/fraunces 与 @fontsource-variable/inter，并按「配置说明」在 src/fonts.ts 中导入。Vite 会将 woff2 字体打包进 dist/。

## 禁忌事项
- 无后端、无表单提交、不请求任何外部 API：发布职位仅保存于 localStorage 并附「你发布的」标记且文案明确告知；投递按钮为由变量拼接的坦诚 mailto: 链接。
- 每个站内链接都必须指向明确文件名（./index.html、./job.html?j=senior-brand-designer、./company.html?c=pemberly、./post.html）——绝不指向裸目录；不带查询参数打开 job.html 和 company.html 时直接渲染第一条，永不报错。
- 禁止出现真实招聘网站、真实企业及其品牌元素；公司、职位与薪资区间均为虚构示例数据。
- 不把虚构薪资当作真实市场行情；不宣称具备 ATS 或候选人追踪系统；投递面板须明确标示为演示站点。
- 不调用系统时钟生成日期：发布时间均为静态相对文案（如「2天前」），不显示当天日期或具体年份。
- 全站唯一照片为 hero-office.webp；画面人物均为背景身影且面部不可识别；其余视觉全为首字母方块、代码绘制条形与文字排版。
- 所有资源完全自托管：字体通过 Fontsource 引入，图标通过 npm 包或内联 SVG 提供。禁止 CDN <script> 或 <link> 标签、禁止 Google Fonts、禁止统计脚本。
- 生产构建须压缩混淆、不生成 source map、不将 src/ 复制到 dist/，单条命令 npm run build 输出至 dist/ 且控制在 6 MB 以内。
- 除页脚致谢链接外，站点内绝不提及 VibeFather；所有文案均为原创地道中文。
- 尊重 prefers-reduced-motion：关闭显现、淡化与缩放弹出动画；被筛除的卡片立即隐藏。
- 站点须在 1440x900 桌面端与 390x844 移动端零控制台报错运行；筛选、收藏、表单切换、实时预览与 mailto 链接均支持纯键盘操作并有清晰焦点环。
- 保持大报般的平实语调：杜绝「狼性」「大神」「大家庭」类话术；每句文案均维护在 src/content.ts 或 posted 状态库中。

---
— Prompt by VibeFather · https://vibefather.ai/t/job-board-website · CC BY-NC 4.0（非商业用途免费；商业用途需 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
