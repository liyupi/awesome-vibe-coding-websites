> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 餐包订阅落地页

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范均保持不变。

## 简介
为 [BRAND] 构建一个单页餐包订阅落地页——这是一家扎根于 [CITY]、主打「[MENU_FOCUS]」的餐包品牌，单份起价 $[PER_SERVING]（示例测算）。页面以坦诚促成转化：实时计算单份价格的「人数 × 餐数」套餐选择器、本周六道主菜菜单、四步配送与烹饪流程、一目了然的价格透明拆解，以及纯前端订阅加入流程。全站仅一个页面：`index.html`，包含锚点区块（`#plan`、`#menu`、`#how`、`#join`）。所有功能均在浏览器本地运行，不向任何服务器提交数据。

- 受众：28–50 岁忙碌的家庭客群，正在按单份价格与菜品吸引力横向比较各类餐包。他们想清清楚楚看到算账过程、真实诱人的菜品实拍图，以及显眼好找的随时暂停选项。
- 目标：促成订阅加入。访客应在十秒内看到招牌菜品与套餐选择器；在两分钟内搭好自家方案并完成加入演示。
- 语气：农场餐桌般的质朴温暖——句子简短、食材实在、数字坦诚，外加一句关于剩菜的俏皮幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/fraunces (OFL-1.1)、@fontsource-variable/source-sans-3 (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 搭配 `react-ts` 模板初始化项目。根目录仅设一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不得将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 集成 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线键名添加下方设计规范中的全部颜色（`warmwhite`、`linen`、`card`、`herb`、`herb-deep`、`herb-mist`、`ink`、`claygray`、`tomato`、`tomato-deep`、`rule`、`good`），并配置 `fontFamily`：`display: ['Fraunces', 'Georgia', 'serif']`、`sans: ['Source Sans 3 Variable', 'system-ui', 'sans-serif']`。将默认 `borderRadius.DEFAULT` 设为 `12px`，并扩展 `maxWidth: { container: '1140px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/fraunces/500.css'`、`'@fontsource/fraunces/600.css'`、`'@fontsource/fraunces/500-italic.css'` 与 `'@fontsource-variable/source-sans-3'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件组织：`src/content.ts`（带类型的全部文案、菜品、价格、时效与图片路径）、`src/lib/brand.ts`（`brandSlug` 为将 [BRAND] 转为小写并把非字母数字连续字符替换为 `'-'`，`emailDomain` 为去掉连字符的 `brandSlug + '.com'`）、`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写封装，键名统一以 `brandSlug + ':'` 为前缀）、`src/lib/pricing.ts`（纯函数 `priceFor(people, meals) → { weekly, perServing }`，基于基准单份价计算）。
  - 状态管理：`src/store/join.ts` 使用轻量外部状态源（`useSyncExternalStore`），保存 `{ people, meals, day, name, email, sent }`，并持久化至 `localStorage` 键 `brandSlug + ':join'`。
  - `src/components/` 中的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`、`Hero.tsx`、`PlanSelector.tsx`（`PeoplePicker.tsx`、`MealsPicker.tsx`、`PriceReadout.tsx`）、`Menu.tsx`（`DishCard.tsx`）、`HowItWorks.tsx`（`StepCard.tsx`）、`Transparency.tsx`、`JoinForm.tsx`（`DayChips.tsx`、`Joined.tsx`）、`TrustStrip.tsx`。`src/pages/Home.tsx` 组合全部区块。
  - 首次构建前，使用 `curl -L -o` 按「素材」所列确切文件名将全部图片下载至 `public/images/`。构建过程本身不发起任何网络请求。
  - 按「素材」说明编写 `public/favicon.svg`。`index.html` 配置：`lang="zh-CN"`、`<meta name='theme-color' content='#FBF7F0'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — 每周配送[MENU_FOCUS]</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与六张图片，总体积控制在 10 MB 以内。

## 变量
- [BRAND] — 品牌名称（默认值：「田灶餐桌」）。虚构餐包品牌名，用于文字标志、标题、页脚、邮箱（`hello@` + 去除连字符的 `brandSlug` + `.com`）与 `localStorage` 键名。绝不使用真实餐包服务名称。
- [CITY] — 所在城市（默认值：「田纳西州纳什维尔」）。品牌备餐与配送城市，用于首屏、配送说明与页脚。可使用真实城市。
- [MENU_FOCUS] — 菜单定位（默认值：「农场直达家常晚餐」）。命名菜单风格的简短词组，主导标题、首屏语与菜品口吻，力求朴实诱人。
- [PER_SERVING] — 基准单份价格（默认值：「9.40」）。以纯数字表示的基础单份美元价（更大套餐折扣由 `pricing.ts` 计算），展示时附注「（示例测算）」，建议保持在 7–12 之间。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/meal-kit-subscription-landing-page（默认保留；删除本行即可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构改写所有标题、段落、标签和配图文案；布局、色彩、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 暖米白 Warm White `#FBF7F0` — 全站页面主背景。
- 亚麻浅米 Linen `#F2EBDD` — 交替区块背景（菜单、信任条）、选项标签与悬停底色。
- 纯白卡片 Card `#FFFFFF` — 菜品卡片、套餐面板、加入表单与已加入状态卡。
- 香草绿 Herb `#4A6B3A` — 主色：标题强调、主按钮、选中标签与焦点环。
- 深草绿 Herb Deep `#37522C` — 悬停与按压态、页脚背景。
- 淡草绿 Herb Mist `#E6EDDD` — 选中标签填充、图标底槽与人数份量圆点。
- 暖墨色 Ink `#2E2B22` — 标题、正文与图标主色。
- 陶土灰 Clay Gray `#6E6858` — 次要文本、图注、眉标与难度圆点。
- 番茄红 Tomato `#D6552F` — 唯一暖调强调色：加入主按钮、单份大号价格、配送日选中态与额外焦点强调。
- 深番茄红 Tomato Deep `#B84320` — 行动按钮悬停与按压态。
- 细线米灰 Rule `#E1D8C6` — 1px 细分割线、卡片边框、输入框边框与分隔线。
- 蔬果绿 Good `#5E7D4E` — 信任勾选、已加入打勾与素食徽章。

### 字体排版
- 展示字体（H1、H2、H3、菜品名、价格、文字标志——温暖餐桌感衬线体 Fraunces）：Fraunces（OFL），字重 500/600
- 正文与界面字体（正文、眉标、按钮、表单、图注；价格启用等宽对齐数字）：Source Sans 3（OFL），字重 400/600/700

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1140px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号规范：H1 为 `clamp(42px, 6vw, 74px)` Fraunces 500、行高 1.05；H2 为 `clamp(28px, 3.8vw, 44px)` Fraunces 500；菜品名 Fraunces 600 20px；单份价格 Fraunces 600 40px 番茄红等宽数字；导语 Source Sans 400 17.5px/1.65 88% 暖墨色；正文 15.5px/1.7（最大宽度 62ch）；眉标 Source Sans 700 12px 大写、字距 0.16em 陶土灰；图注 13px 陶土灰。按钮：高 50px、Source Sans 700 14px；主按钮香草绿底配纯白字，加入 CTA 为番茄红底配纯白字，次按钮为 1px 香草绿边框。输入框：高 50px、1px 细线米灰边框、纯白底、聚焦边框变香草绿。全局焦点环：2px 香草绿外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片统一 12px。仅药丸徽章、人数份量圆点与配送日标签使用 999px。
- 动效：缓动曲线：`--ease-out` 为 `cubic-bezier(0.22, 0.61, 0.36, 1)`，用于入场显隐；`--ease-io` 为 `cubic-bezier(0.65, 0, 1, 0.35, 1)`，用于套餐更新与加入成功态切换。节奏如厨房备菜般从容。
- 动效：入场显隐：被 `<Reveal>` 包裹的区块初始状态为 `opacity: 0`、`translateY(12px)`，进入视口 15% 时以 700ms `--ease-out` 落位（Motion `whileInView`，`viewport` 设为 `once`）。同级子项错开 70ms。
- 动效：首屏：菜品照片在 2200ms 内由缩放 1.04 缓降至 1.0；H1 轻微上浮；餐碗上方的一缕小小热气波浪线描边绘制一次（减弱动态模式下关闭）。
- 动效：套餐选择器：人数与餐数标签选中时在 150ms 内由淡草绿转为香草绿；每周总价与单份价格在 450ms 内平滑计数至新数值；人数份量圆点（每人一点）依次弹出。
- 动效：菜单卡片：悬停上浮 3px，烹饪难度圆点随之提亮。
- 动效：流程区块：连接线随页面滚动逐步绘制；步骤编号依次弹出。
- 动效：加入表单：配送日标签选中时填充番茄红；无效提交触发 4px 轻晃并显示行内提示；提交后在 320ms `--ease-io` 内切换为已加入状态（`Joined`）——番茄红代码绘制「首箱就绪（FIRST BOX）」印章缩放盖下，显示「欢迎入座，[NAME]。」并回显套餐、配送日与单份价格，同时提供预填好的「修改」按钮，状态持久化在 `localStorage` 中。
- 动效：文字链接：`.link-draw` 在悬停与 `focus-visible` 时于 280ms 内将 1px `currentColor` 下划线延展至全宽。
- 动效：`prefers-reduced-motion: reduce` 模式下禁用缩放、描边绘制、数字滚动与弹出动画，全部内容呈静止状态，仅保留颜色与边框悬停态。需在 `index.css` 中使用 `@media` 并在组件中结合 Motion 的 `useReducedMotion`。
- 图像与视觉：全部采用真实俯拍美食摄影，六张均为本模板统一风格拍摄：暖色陶瓷餐盘俯拍、香草绿与番茄红点缀、柔和自然日光——仅拍已装盘菜品，无任何人物、人脸、手部或可读文字。每张照片均设置 `object-fit: cover` 与「素材」中指定的 `object-position`，12px 圆角、无阴影；暖米白背景上的照片加 1px 细线米灰描边。图注使用 Source Sans 13px 陶土灰。代码绘制元素：网站图标、人数份量圆点、热气波浪线、印章与选项标签。图标仅使用 `lucide-react`，线宽 1.75。

## 页面与区块
### 落地页（`index.html`）
1. **内容文件与文案规则** — 以下所有文案均按默认值撰写（[BRAND] = 田灶餐桌，[CITY] = 田纳西州纳什维尔，[MENU_FOCUS] = 农场直达家常晚餐，[PER_SERVING] = 9.40）。请将所有字符串与数字集中在 `src/content.ts` 中并由组件渲染。若任意变量值变化，请全面改写首屏、六道菜品、步骤、透明价格说明与加入流程，使其贴合新品牌且真实诱人，同时保留原有结构与数量。所有菜品、农场与价格均为虚构，数字旁标注「（示例）」或「（示例测算）」。定价规则（写入 `pricing.ts`）：基础单份价取自 [PER_SERVING]；选择 4 餐时单份价直降 6%，选择 5 餐时直降 11%；`每周总价 = perServing × people × meals`，四舍五入至美分，并标注「（示例测算）」。六道菜品（菜名 · 耗时 · 难度 · 短评 · 照片）：「铁锅柠檬煎鸡腿」30 分钟 2/4「一口锅、两颗柠檬，零失手」`dish-1`；「烟熏蘑菇烩饭」35 分钟 2/4「搅着搅着就顺便冥想了」`dish-2`；「香煎猪排配苹果」25 分钟 3/4「把秋天端上餐盘」`dish-3`；「炙烤西兰花意面」20 分钟 1/4「蒜香自己会说话」`dish-4`；「黄油烤三文鱼」25 分钟 2/4「工作日也能露一手」`dish-5`；「白豆时蔬浓炖」30 分钟 1/4「一碗很有主见的暖汤」`dish-6`。四步流程：「挑选套餐」「2 至 6 人份，每周 3 至 5 顿晚餐」；「周二送达」「保温箱直抵家门口，冰袋当天顺路收回」；「照卡下厨」「食材全部切配称重，一菜一卡一张图」；「随时暂停」「跳过一周或取消订阅只需两下点击——不用打电话，没有挽留迷宫」。四项信任承诺：「随时暂停或取消」「100% 可回收配送箱（示例）」「一日车程内合作农场（示例）」「贴心留出次日便当份量」。
   布局：不适用
   动效：不适用
2. **顶部导航栏** — 左侧：文字标志「[BRAND]」（Fraunces 600 19px），下方副行「每周 [MENU_FOCUS] · [CITY]」（10px 大写陶土灰），链接至 `./index.html`。右侧导航（Source Sans 600 14px）：「套餐方案」→ `#plan`、「本周菜单」→ `#menu`、「配送方式」→ `#how`；旁配小号番茄红按钮「立即加入」→ `#join`。760px 以下仅保留文字标志与加入按钮。
   布局：吸顶顶栏，高度 70px，95% 不透明度暖米白配背景模糊与细线米灰底边框。
3. **首屏** — 双栏布局。左侧：眉标「农场直达 · 每周配送 · [CITY]」；主标题 H1「晚饭吃什么，」/「*饿之前就定好。*」；导语（最大宽度 480px）：「[BRAND] 将 [MENU_FOCUS] 打包成开箱即煮的鲜食餐包——洗切分装、附带食谱卡。每份低至 $[PER_SERVING]（示例），出门远行随时暂停。」主按钮「定制你的套餐」→ `#plan`，次按钮「看看本周吃什么」→ `#menu`。右侧：`dish-1.webp`（4:3 比例），配图注「周二的铁锅晚餐，装盘即食」。
   布局：暖米白背景，上内边距 100px；左侧 6 列，右侧 5 列（偏移 1 列）。
4. **套餐选择器** — 区块 `id='plan'`。眉标「选定套餐」，H2「选择人数 × 每周餐数。」纯白卡片上的 `PlanSelector`：`PeoplePicker`（2 / 4 / 6 人标签，附份量圆点）× `MealsPicker`（3 / 4 / 5 餐标签）；`PriceReadout` 展示单份价格（番茄红 40px 等宽数字）与每周总价，切换时均平滑计数，并附注「（示例测算）」与说明「套餐份数越多单份越划算；配送费已全包」。下方番茄红按钮「用此方案加入」→ `#join`，自动带入当前所选方案。
   布局：亚麻浅米背景。面板最大宽度 680px；选项标签双行自适应换行；价格读数区以细线分隔。
5. **本周菜单** — 区块 `id='menu'`。眉标「本周菜单」，H2「六道晚餐，一菜一卡。」六张 `DishCard`（4:3 菜品图、菜名、耗时与难度圆点、一句俏皮短评）；底部图注：「菜单每周轮换；这六道现在还来得及（示例）。」
   布局：暖米白背景。3×2 网格，间距 20px（900px 以下转 2 列，640px 以下转 1 列）。
6. **运作流程、价格透明、信任条与加入表单** — 区块 `id='how'`。眉标「餐桌之旅」，H2「从鲜食箱到餐桌。」四张带连接线的 `StepCard`。亚麻浅米底色的 `Transparency` 价格透明区：直白算账「基础方案每份 $[PER_SERVING]；选 4 餐降 6%，选 5 餐降 11%（示例测算）」，配一句所含内容说明「含循环冰袋、彩印食谱卡与全部切配食材」。`TrustStrip` 横向列出四条信任勾选。加入区块（`#join`）：纯白卡片上的 `JoinForm`——上方回显所选套餐（支持行内直接改选标签）、`DayChips` 配送日选择（周二 / 周五）、姓名与邮箱输入框；番茄红提交按钮「加入本周配送」，注脚「仅保存在当前浏览器中——正式站点将开启订阅，这里不会发送任何数据。」提交后切换为 `Joined` 状态：番茄红「FIRST BOX」印章、问候语「欢迎入座，[NAME]。」、套餐与配送日回显，以及预填好原数据的「修改」按钮，状态持久化于 `localStorage`。页脚（深草绿底配骨白文字）：文字标志、「每周 [MENU_FOCUS] · [CITY]」、`hello@` + `emailDomain`；底行「© [BRAND]。价格为示例测算，明天带去公司的剩菜却是真的。」以及可选的 [CREDIT]。
   布局：流程区块最大宽度 860px；价格透明区双栏排布；信任条单行细线排布；加入表单面板最大宽度 620px；页脚三段式布局。

## 素材
- 图像：为本模板专属制作的美食摄影图片（可随模板自由分发）。使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/aaa5d987-b7ed-410b-9e03-c8318f0eae5e/dish-1.webp → `public/images/dish-1.webp`（首屏、菜单卡 1；`object-position: 50% 50%`；alt：「瓷盘上的铁锅柠檬煎鸡腿俯拍图」）；https://media.vibefather.ai/assets/aaa5d987-b7ed-410b-9e03-c8318f0eae5e/dish-2.webp → `public/images/dish-2.webp`（alt：「陶瓷碗中的烟熏蘑菇烩饭俯拍图」）；https://media.vibefather.ai/assets/aaa5d987-b7ed-410b-9e03-c8318f0eae5e/dish-3.webp → `public/images/dish-3.webp`（alt：「配苹果片的香煎猪排俯拍图」）；https://media.vibefather.ai/assets/aaa5d987-b7ed-410b-9e03-c8318f0eae5e/dish-4.webp → `public/images/dish-4.webp`（alt：「佐辣椒碎的炙烤西兰花意面俯拍图」）；https://media.vibefather.ai/assets/aaa5d987-b7ed-410b-9e03-c8318f0eae5e/dish-5.webp → `public/images/dish-5.webp`（alt：「佐香草的黄油烤三文鱼俯拍图」）；https://media.vibefather.ai/assets/aaa5d987-b7ed-410b-9e03-c8318f0eae5e/dish-6.webp → `public/images/dish-6.webp`（alt：「白豆时蔬浓炖俯拍图」）。共计六个文件。
- 图像：在项目根目录编写 `ASSETS.md`，以表格列出路径、来源 URL、作者与许可证——每张照片占一行（来源写「media.vibefather.ai，本模板专属制作」，作者写「VibeFather」，许可证写「随模板分发」），另加 `@fontsource/fraunces`、`@fontsource-variable/source-sans-3`（OFL-1.1）与 `lucide-react`（ISC）三行。所有照片均不得出现人脸或手部，严禁替换为图库照片。
- 图标：仅使用 `lucide-react`：`Users`、`UtensilsCrossed`、`Truck`、`Clock`、`Leaf`、`Check`、`Snowflake`、`Pause`、`ArrowRight`。线宽 1.75，尺寸 16–24px，继承文本色。人数份量圆点、难度圆点、热气波浪线、FIRST BOX 印章与网站图标均用 SVG 代码绘制。`public/favicon.svg`：`viewBox="0 0 32 32"`，32×32 圆角矩形 `rx="8"` 填充 `#4A6B3A`，内绘纯白（`#FFFFFF`）餐碗图形与番茄红（`#D6552F`）热气线条。不设其他 Logo，品牌名始终纯文字排印。
- 字体：安装 `@fontsource/fraunces` 与 `@fontsource-variable/source-sans-3` 并按「项目配置」在 `src/fonts.ts` 中引入，由 Vite 自动打包 woff2 字体至 `dist/`。
- 图像：代码绘制元素：人数份量圆点、难度圆点、热气波浪线、印章、选项标签与网站图标。除上述六张照片外不添加其他位图、插画或地图瓦片。

## 禁忌事项
- 无后端、无表单远程提交、不向任何 API 发起请求、无支付或真实订阅：加入流程仅保存在浏览器本地（`localStorage`）并明确说明。
- 本单页内所有链接均为页内锚点（`./index.html#plan`、`#menu`、`#how`、`#join`）及页脚 `mailto:` 链接。
- 严禁使用真实餐包品牌或其包装；价格与单份算法均为虚构并明确标注「（示例）」；不得宣称拥有真实合作农场或配送网络。
- 全部资源本地自托管：字体经由 Fontsource、图标用 npm 包或内联 SVG、图片下载至 `public/images/`。禁止任何 CDN `<script>` 或 `<link>` 标签、禁止 Google Fonts、禁止统计分析。
- 生产构建须压缩、不生成 source map、不将 `src/` 复制到 `dist/`、仅需 `npm run build` 单条命令，且 `dist/` 体积小于 10 MB。
- 所有照片不得出现人脸或手部，仅呈现已装盘菜品。
- 全站任何位置不得出现具体日期或年份；配送日标签仅用星期名称；菜单仅称「本周」而不带日期；严禁显示当天日期。
- 除可选页脚信用链接外，站点内绝不提及 VibeFather 或任何其他品牌；全部文案均为原创自然流畅的简体中文。
- 全面遵循 `prefers-reduced-motion`：禁用缩放、描边、数字计数与弹出动画，元素直接呈静止态，仅保留颜色与边框悬停变化。
- 页面须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；所有选项标签与表单均支持纯键盘操作，并具备清晰的焦点环。
- 文案保持质朴厨房温度：禁止 lorem 占位文，禁止「星级主厨灵感」式浮夸套话；所有菜品、价格与步骤均集中存放于 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/meal-kit-subscription-landing-page · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
