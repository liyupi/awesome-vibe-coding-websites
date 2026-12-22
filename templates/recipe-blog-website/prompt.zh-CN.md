> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 食谱博客网站

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为专注书写 [ANGLE] 的家庭料理人 [COOK] 打造一座双页食谱博客：包含可筛选的首页食谱网格，以及带实时份量换算器、食材勾选清单、分步计时器、打印视图、作者介绍与坦诚订阅栏的食谱详情页（`?r=<slug>`）。页面为 `index.html` 与 `recipe.html?r=<slug>`（缺少参数时默认展示第一道食谱）。所有交互完全运行在浏览器本地，不向任何服务器提交数据。

- 目标受众：今晚正把手机靠在面粉罐旁照着做饭的人——轻点两下换算份量、买菜时逐项勾选食材，无需离开页面就能开启步骤计时器。
- 核心目标：立刻下厨做出这道菜。访客在十秒内便能看到想吃的家常好菜；两分钟内即可把份量换算成四人份并启动第一个计时器。
- 语气风格：餐桌般的温暖平实：每道菜附一段小故事、精确到克的配方、绝不啰嗦，再顺手抖一个关于洗碗的小包袱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/fraunces (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 `npm create vite@latest` 配合 `react-ts` 模板初始化项目（如最新模板指向更新的主版本，请锁定对应版本）。项目根目录建两个真实 HTML 页面：`index.html`（入口 `src/main-index.tsx`）与 `recipe.html`（入口 `src/main-recipe.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), recipe: resolve(__dirname, 'recipe.html') } } }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 配置 Tailwind 3.4，`content: ['./index.html', './recipe.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名添加「设计规范」下的全部色彩（`cream`、`panel`、`line`、`ink`、`softink`、`tomato`、`tomato-deep`、`tomato-mist`、`sage`、`slateink`、`good`），配置 `fontFamily`: `display: ['Fraunces', 'Georgia', 'serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`。设置 `borderRadius.DEFAULT` 为 `12px`，新增 `maxWidth: { container: '1200px', read: '760px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/fraunces/400.css'`、`'@fontsource/fraunces/600.css'`、`'@fontsource/fraunces/400-italic.css'` 与 `'@fontsource-variable/inter'`；在两个入口文件中分别导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（强类型保存作者档案与食谱数据——`{ slug, title, blurb, course: 'mains'|'pasta'|'salads'|'baking', diets: string[], time: minutes, difficulty: 'easy'|'medium', serves, heroImage, heroAlt, story: string[], ingredients: { qty?: number, unit?: string, item: string }[], steps: { text, minutes?: number }[] }`）；`src/lib/brand.ts`（`cookSlug` 为 [COOK] 转小写并将连续非字母数字字符替换为 `'-'`，`emailDomain` 为去掉连字符的 `cookSlug + '.com'`）；`src/lib/storage.ts`（带 `try/catch` 的安全 `localStorage` 读写，键名为 `cookSlug + ':checks:<recipe>'` 与 `':sub'`）；`src/lib/scale.ts`（`scaleQty(qty, factor)` 执行合理取整——克与毫升向近 10 整数取整、勺类取半勺、可数食材取整，绝不渲染 `0.87 个鸡蛋`）；`src/lib/route.ts`（读取 `?r=` 参数并匹配食谱，缺失或无效时回退到第一道食谱——永不 404）。
  - 状态管理：`src/store/checks.ts` 为轻量外部 store（`useSyncExternalStore`），按食谱存储已勾选食材索引并持久化到 `localStorage`；`src/store/timers.ts` 维护各步骤计时器 `{ remaining, running }`，由单一 1s 定时器驱动（倒计时读数属于实用信息，减弱动态模式下仍正常走时但关闭动画）；`src/store/sub.ts` 管理订阅栏状态。
  - `src/components/` 组件：`Header.tsx`、`Footer.tsx`、`SubscribeLine.tsx`；首页：`LeadCard.tsx`、`FiltersBar.tsx`（`CourseChips`、`DietChips`）、`RecipeGrid.tsx`（`RecipeCard.tsx` 含 `TimeChip.tsx`、`DifficultyDots.tsx`、`DietTag.tsx`）、`AboutCook.tsx`；详情页：`RecipeHero.tsx`、`ServingsScaler.tsx`（`−` / `+` 步进器）、`IngredientList.tsx`（`CheckRow.tsx`）、`MethodList.tsx`（`StepRow.tsx` 含 `StepTimer.tsx`）、`PrintButton.tsx`、`RelatedRecipes.tsx`。页面文件：`src/pages/Home.tsx`、`Recipe.tsx`。
  - `ServingsScaler`：提供 `− / 人份数 / +` 步进器（范围 1–12）及实时标签「4 人份」；增减人份时每条食材用量均经 `scaleQty` 即时重算；不可拆分的整数食材向上取整时，对应数字轻弹一次（140ms pop）。
  - `StepTimer`：当步骤包含分钟数时，步骤旁显示「12 分钟」计时芯片，点击后化作等宽数字倒计时（`mm:ss`）并附暂停/重置；归零时翻转为香草绿成功态「时间到——去看看锅」并伴随一次轻柔光环脉冲（减弱动态模式下跳过）。
  - 打印视图：在 `index.css` 中编写专属 `@media print` 样式表，隐藏导航栏、筛选条、计时器界面、份量步进器与页脚，仅输出整洁单页食谱：标题、元信息行、双栏食材清单与编号步骤，页边距 15mm。`PrintButton`（调用 `window.print()`）置于食谱页眉右侧。
  - 首次构建前，使用 `curl -L -o` 按「素材」中给出的精确文件名将全部图片下载至 `public/images/`。构建过程本身绝不发起网络请求。
  - 按「素材」要求创建 `public/favicon.svg`。`index.html` 设置 `lang`、`<meta name='theme-color' content='#FBF6EC'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>` 与 `<title>[COOK] — 家常食谱</title>`；`recipe.html` 加载后同步设置 `document.title`。
  - 按「素材」说明在项目根目录创建 `ASSETS.md`。
  - `dist/` 包含两个 HTML 文件、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与六张图片，总大小控制在 9 MB 以内。

## 变量
- [COOK] — 作者姓名（默认：「琼·哈洛兰」）。虚构的家庭料理人名字，用于品牌字标、关于作者区、页脚与邮箱（`hello@` + 去除连字符的 `cookSlug` + `.com`）。绝不使用真实厨师或美食作家。
- [ANGLE] — 博客主题定位（默认：「撑得住周二晚上的工作日家常菜」）。一句具体直白的短语，用于同步改写首屏文案、作者简介与每道食谱的小故事。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/recipe-blog-website（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一处标题、段落、标签和图片描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分组，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 奶油暖白 `#FBF6EC` — 全站主背景色，如温暖的厨房自然光。
- 面板纯白 `#FFFFFF` — 食谱卡片、食材面板与份量换算器。
- 纸线米黄 `#E7DECB` — 1px 细分隔线：卡片边框、分隔线与已勾选行。
- 炭墨深棕 `#26221A` — 标题、正文与图标主色。
- 柔墨灰褐 `#6E6656` — 简介、元信息、图注与眉标。
- 番茄红 `#C8442E` — 唯一主强调色：主按钮、激活芯片、勾选对号、运行中计时器、焦点环与链接。
- 深番茄红 `#A63623` — 主按钮悬停态与按压态。
- 番茄浅雾 `#F9E8E1` — 选中芯片底色、饮食标签与计时完成浅底。
- 鼠尾草绿 `#7C8A5A` — 素食饮食标签绿、难度圆点实心填充态。
- 岩墨深褐 `#231109` — 番茄底色上的深色文字。
- 鲜叶绿 `#4C8A54` — 计时完成、订阅成功与勾选状态。

### 字体排版
- 展示字体（H1、食谱标题、品牌字标、斜体故事段落——温暖厨房衬线体 Fraunces）：Fraunces (OFL)，字重 400/600
- 正文与界面（正文、步骤、表单、计时器；份量与倒计时采用等宽数字）：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基础网格。主容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px；阅读栏最大宽度 760px。区块上下内边距桌面端 88px、1024px 以下 64px、640px 以下 48px。字号体系：H1 `clamp(34px, 4.8vw, 58px)` Fraunces 600、行高 1.06；食谱页标题 `clamp(28px, 3.8vw, 44px)` Fraunces 600；卡片标题 Fraunces 600 20px；导语 Inter 400 17px / 1.65（90% 不透明度）；正文 15.5px / 1.7；故事段落 Fraunces italic 18px / 1.7；眉标 12px 600 全大写、字距 0.14em、柔墨灰褐；元信息与图注 13px 柔墨灰褐；食材用量 Inter 600 15px 等宽数字。按钮：高 46px，Inter 600 14px，主按钮番茄红填充配白字，幽灵按钮面板纯白底配 1px 纸线米黄边框。输入框：高 46px，面板纯白底、1px 纸线米黄边框，聚焦时番茄红边框配 2px 偏移环。全局焦点环：2px 番茄红轮廓、3px 偏移。
- 圆角：卡片与面板 12px；按钮、输入框与芯片 10px；胶囊与计时器芯片 999px。
- 动效：缓动曲线 `--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)`，如厨房般从容轻捷。
- 动效：区块显隐——卡片与区块进入视口时上移 10px、500ms 显现（Motion `whileInView`，仅一次）；网格卡片按 50ms 逐张交错。
- 动效：`LeadCard`——主推食谱大图首次加载时从 scale 1.02 在 1200ms 内轻缓落位。
- 动效：筛选——芯片以 140ms 柔和填充番茄浅雾；被筛出的卡片在 180ms 内变淡 20% 并下沉 2px；计数行交叉淡变。
- 动效：`ServingsScaler`——用量数值变化 120ms 交叉淡变；向上取整的食材用量单次轻弹（140ms）。
- 动效：`CheckRow`——勾选对号以 SVG 描边 160ms 绘出，食材文字加上柔和删除线；取消勾选则反向还原。
- 动效：`StepTimer`——倒计时数字无跳动直接切换（等宽数字保持宽度稳定）；归零「时间到」翻转至番茄浅雾底并伴随单次光环脉冲（减弱动态模式下跳过）。
- 动效：订阅栏——240ms 交叉淡变为鲜叶绿成功提示行。
- 动效：链接——`.link-draw` 在悬停与 `focus-visible` 时用 240ms 展开 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce`——关闭显隐、缩放落位、轻弹与光环脉冲；计时器继续读秒（属实用信息）；保留色彩与边框悬停状态。在 `index.css` 中结合 CSS `@media` 与 Motion 的 `useReducedMotion` 实现。
- 图像与视觉：六张风格统一的厨房编辑实拍摄影图：自然日光、亚麻桌布与手作陶盘、烹好的家常成品菜——番茄黄油意面、烤柠檬整鸡、法罗麦青蔬沙拉、一锅青菜煎蛋，以及李子蛋糕切片。除作者肖像外绝不出现人物，无可读文字、无 Logo、无品牌包装。作者肖像为 AI 生成的虚构人物（三十多岁女性在厨房台面自然忙碌的实拍感，不神似任何真实个人）。照片统一 `object-fit: cover`、12px 圆角，卡片加 1px 纸线米黄边框。图标仅用 `lucide-react`（描边宽度 1.75），favicon 为纯代码 SVG。

## 页面与区块
### 食谱首页（`index.html`）
1. **内容文件与文案规范** — 以下全部文案按默认值编写（[COOK] = 琼·哈洛兰，[ANGLE] = 撑得住周二晚上的工作日家常菜）。将所有文案、食谱与步骤统一放在 `src/content.ts` 并由此渲染。若变量改变，须重写首屏文案、作者介绍与全部食谱（标题、故事、食材、步骤），使其贴合新定位且真实可信，同时保持结构与数量（5 道食谱，每道 6–9 项食材、4–6 个步骤，且至少 4 个步骤带计时分钟数）。五道食谱（slug · 标题 · 餐类 · 饮食标签 · 耗时 · 难度 · 人份 · 配图）：`'tomato-butter-pasta'`「写给疲惫大人的番茄黄油意面」`pasta` `['vegetarian']` 25 分钟 简单 4 人份 `pasta.webp`；`'sheet-pan-chicken'`「双柠檬烤盘鸡」`mains` `[]` 50 分钟 简单 4 人份 `chicken.webp`；`'farro-salad'`「满眼翠绿法罗麦沙拉」`salads` `['vegetarian']` 35 分钟 中等 4 人份 `salad.webp`；`'greens-eggs'`「一锅青菜煎蛋」`mains` `['vegetarian','gluten-free']` 20 分钟 简单 2 人份 `skillet.webp`；`'plum-cake'`「焦化黄油李子蛋糕」`baking` `['vegetarian']` 65 分钟 中等 8 人份 `cake.webp`。每道食谱附 2 段 Fraunces 斜体口吻小故事（例如意面开头：「菜名本身就是配方。」）。食材采用克/毫升/可数单位以便份量换算大展身手（如 `400 g 粗管意面`、`60 g 黄油`、`3 瓣蒜`、`1 个柠檬`）。需要计时的步骤标注分钟数（如意面：「煮意面 11 分钟」「小火融化焦香黄油 3 分钟」）。所有用量、时间与故事均为虚构示例内容。`AboutCook`：作者肖像、「[COOK]」（Fraunces 600 22px）、「家庭料理人，专注书写[ANGLE]。」及两句话（「我在一间小厨房里，用一把好刀和对周二晚餐的执念做饭。」/「这里的每道菜至少试做过两次——一次给我们自己，一次留给你（示例内容）。」），以及 `SubscribeLine`。
   布局：不适用
   动效：不适用
2. **导航栏** — 左侧：[COOK] 文字标识（Fraunces 600 20px），下方小号全大写柔墨灰褐字「食谱 · [ANGLE]」（10px）。右侧（Inter 500 14px）：「全部食谱」→ `#recipes`、「关于作者」→ `#about`。720px 以下仅保留品牌字标。
   布局：顶部吸顶、高 64px、95% 不透明度奶油暖白配背景模糊与纸线米黄底边。
3. **首屏与主推食谱卡** — 眉标「本周开火」；H1「好好吃顿晚饭，不必折腾。」；导语「五道尊重工作日晚间的食谱——精确到克、诚实标注耗时，能用一口锅绝不洗两口。」`LeadCard`（`tomato-butter-pasta`）：左侧 7 栏宽幅 16:9 照片，右侧 5 栏食谱信息——餐类芯片、标题（Fraunces 600 34px）、简介、元信息行（`TimeChip` 25 分钟 · `DifficultyDots` 简单 · 4 人份 · `DietTag` 素食）、主按钮「就做这道」→ `./recipe.html?r=tomato-butter-pasta`，以及幽灵按钮「查看全部食谱」→ `#recipes`。
   布局：奶油暖白底色；`LeadCard` 为面板纯白卡片配纸线米黄边框与 16px 圆角；顶部内边距 96px。
4. **可筛选食谱网格** — 区块 `id='recipes'`。眉标「食谱盒」；H2「五道常备好菜，随心筛选。」`FiltersBar`：`CourseChips`（全部 / 主菜 / 意面 / 沙拉 / 烘焙，单选）与 `DietChips`（素食 / 无麸质，可多选）；实时计数行「当前显示 5 / 5 道」。`RecipeGrid`：3 栏 `RecipeCard`（共 5 张，含 4:3 照片、餐类芯片、标题、简介，以及 `TimeChip`、`DifficultyDots` 与 `DietTag` 元信息行），点击跳转对应食谱详情页。
   布局：奶油暖白底色；3 栏网格、间距 24px（1000px 以下 2 栏，640px 以下 1 栏）。
5. **关于作者与页脚** — 区块 `id='about'`：左侧 4 栏 3:4 肖像，图注「琼正在试味（虚构料理人，真实好胃口）」；右侧 7 栏（偏移 1 栏）作者简介与 `SubscribeLine`（「有新私房菜上线时发一封邮件给你」——输入框 +「订阅」，小字「演示：仅保存于本浏览器」，提交后显示鲜叶绿成功行）。页脚：左侧字标 + `hello@` + `emailDomain`；右侧「© [COOK]。食谱为虚构示例内容——照样放心做吧。」及指向 https://vibefather.ai 的「基于 VibeFather 模板构建」链接。
   布局：关于作者区为两栏排布；页脚高 72px，顶部设纸线米黄分隔线。

### 食谱详情页（`recipe.html`）
1. **食谱视图** — 读取 `?r=<slug>`，若无参数默认渲染第一道食谱（`tomato-butter-pasta`）。`RecipeHero`：面包屑「← 返回全部食谱」→ `./index.html#recipes`；食谱标题（H1）；元信息行（`TimeChip` · `DifficultyDots` · 默认人份 · `DietTag`）；故事段落（Fraunces 斜体）；右对齐的幽灵 `PrintButton`（「打印本食谱」）。下方为 5:7 分栏：左侧 `IngredientList`（桌面端吸顶）——顶部为 `ServingsScaler`，其下为可勾选 `CheckRow`（如等宽数字 `400 g` + 食材名）、「清除勾选」幽灵链接与小注「勾选状态保存于本浏览器」；右侧 `MethodList`——编号 `01`–`06` 的 `StepRow`（含步骤文案与对应分钟数的 `StepTimer` 芯片），最后一行以洗碗小玩笑收尾（「完成。不过碗还是得洗——抱歉啦。」）。底部 `RelatedRecipes`：「同样值得一试」——展示其余食谱中的 3 张 `RecipeCard`。页面加载后按当前食谱标题更新 `document.title`。
   布局：奶油暖白底色；食材区占 5 栏（吸顶面板纯白卡片），步骤区占 7 栏；900px 以下堆叠且食材区在前；页脚同首页。

## 素材
- image：本设计专属模板摄影图（可随模板自由再分发），统一厨房编辑风格：自然日光、亚麻与陶瓷器皿，无可读文字、无 Logo、无人物。请用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/d17895a8-3d7c-4ccb-aa04-bff0648842dc/pasta.webp → `public/images/pasta.webp`（主推卡与食谱首图；alt「盛在陶瓷碗中的番茄黄油意面」）；https://media.vibefather.ai/assets/d17895a8-3d7c-4ccb-aa04-bff0648842dc/chicken.webp → `public/images/chicken.webp`（双柠檬烤盘鸡卡片与首图；alt「烤盘上的双柠檬烤鸡」）；https://media.vibefather.ai/assets/d17895a8-3d7c-4ccb-aa04-bff0648842dc/salad.webp → `public/images/salad.webp`（法罗麦沙拉卡片与首图；alt「点缀香草与绿叶的法罗麦谷物沙拉」）；https://media.vibefather.ai/assets/d17895a8-3d7c-4ccb-aa04-bff0648842dc/skillet.webp → `public/images/skillet.webp`（一锅青菜煎蛋卡片与首图；alt「铸铁煎锅里的青菜与煎蛋」）；https://media.vibefather.ai/assets/d17895a8-3d7c-4ccb-aa04-bff0648842dc/cake.webp → `public/images/cake.webp`（李子蛋糕卡片与首图；alt「陶瓷盘中的一块焦化黄油李子蛋糕」）；https://media.vibefather.ai/assets/d17895a8-3d7c-4ccb-aa04-bff0648842dc/cook-portrait.webp → `public/images/cook-portrait.webp`（关于作者区；alt「立于厨房操作台旁的料理人肖像」）。共六张文件；肖像为 AI 生成的虚构人物，不神似任何真实个人。
- image：在项目根目录编写 `ASSETS.md`，以表格列出 path、source URL、author、license——每张照片占一行（source 填 `'media.vibefather.ai, made for this template'`，author 填 `'VibeFather'`，license 填 `'Distributed with the template'`），外加 `@fontsource/fraunces`、`@fontsource-variable/inter`（OFL-1.1）与 `lucide-react`（ISC）记录，并注明作者肖像为 AI 生成虚构人物、食谱均为原创虚构内容。
- icon：仅使用 `lucide-react`：`ArrowLeft`、`Check`、`Clock`、`Minus`、`Pause`、`Play`、`Plus`、`Printer`、`RotateCcw`、`Timer`。描边宽度 1.75，尺寸 14–22px，颜色继承。`public/favicon.svg`：`viewBox='0 0 32 32'`，32×32 圆角方块填充 `#C8442E`，内绘带锅盖把手的白色汤锅图标。无外部品牌 Logo。
- font：安装 `@fontsource/fraunces` 与 `@fontsource-variable/inter`，并按「技术栈」说明在 `src/fonts.ts` 中导入。Vite 会将 woff2 字体打包进 `dist/`。
- image：纯代码绘制元素包括：勾选对号、难度圆点、计时器芯片与 favicon。除上述照片外不再引入其他位图。

## 禁忌事项
- 无后端、无表单提交、无 API 请求：食材勾选、计时器状态与订阅栏仅保存在 `localStorage`，且文案如实说明；打印视图通过纯 CSS 样式表实现，不依赖任何服务。
- 所有内部链接均指向具体文件名或锚点（`./index.html`、`./index.html#recipes`、`./recipe.html?r=plum-cake`）——绝不使用裸目录链接；无查询参数访问 `recipe.html` 时展示第一道食谱，绝不报错。
- 禁止使用真实美食博主、主厨、出版物及其食谱；全部食谱、故事、用量与时间均须为采用日常技法的原创虚构内容。
- 禁止做出营养或健康功效宣称，禁止使用医疗术语；「无麸质」仅作为不含麸质原料食谱的饮食标签出现。
- 作者肖像须为不神似任何真人的 AI 生成虚构人物；其余照片不得出现人物、可读文字、Logo 或品牌包装。
- 禁止渲染来自真实时钟的日期或时间戳（「本周开火」为静态示例文案）；任何地方均不打印今日日期或年份。
- 所有资源本地托管：字体通过 Fontsource 引入，图标使用 npm 包或内联 SVG，图片下载至 `public/images/`。禁止 CDN `<script>` 或 `<link>` 标签、Google Fonts 及任何统计分析。
- 生产构建须压缩代码、不输出 source map、不将 `src/` 复制到 `dist/`，通过单条 `npm run build` 输出至 `dist/` 且总大小小于 9 MB。
- 除页脚署名链接外，站内绝不提及 VibeFather；所有文案保持虚构且地道的简体中文。
- 尊重 `prefers-reduced-motion`：关闭显隐、轻弹与脉冲动画；计时器仍保持读秒与数字刷新（属有效信息）；保留色彩与边框悬停状态。
- 站点须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；份量换算器、勾选清单、计时器、打印与筛选均支持纯键盘操作及清晰焦点环。
- 换算份量时保持用量合乎常识：绝不出现 `0.87 个鸡蛋` 或 `13 g 藏红花`——`scaleQty` 将可数食材取整，并对微量香料合理封顶；所有文案统一存于 `src/content.ts`。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/recipe-blog-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
