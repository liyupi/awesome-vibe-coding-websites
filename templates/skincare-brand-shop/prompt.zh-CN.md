> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 护肤品牌商店

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造一座单页护肤品牌官网——专注于「[SKIN_FOCUS]」，以「[HERO_NOTE]」著称。整体体验须如同一座宁静克制的草本药房专柜：包含定制护肤流程小测试（四个问题 → 匹配三步护肤方案）、六款标明核心活性成分的产品、带成分表与使用步骤的商品详情、两款精选套组、活性成分词典，以及纯客户端确认的购物车抽屉。全站仅单一页面：index.html，内置锚点区块（#quiz、#products、#bundles、#ingredients）；商品详情通过查询参数打开（?p=<slug>，未传参数时默认展示首款产品）。一切均在浏览器本地运行，不向外部提交或扣款。

- 目标受众：22–45 岁懂成分、看配方表、不轻信营销噱头的护肤消费者：他们直奔活性成分、浓度百分比与作用机理而来，愿意为一套精简有效的日常流程买单，而非虚无缥缈的「奇迹」。
- 核心目标：卖出整套护肤流程。访客在十秒内感受到质地之美并看到测试入口；两分钟内答完四个问题，将三款定制单品一键加入购物车。
- 语气风格：药房专柜般的沉静克制：短句直陈事实，坦然报出活性成分与浓度比例，顺便冷幽默地调侃一句繁复的十二步护肤法。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 'motion/react' 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource-variable/work-sans (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。项目根目录仅保留一个 HTML 页面：index.html（入口 src/main.tsx）。
  - vite.config.ts：设置 base 为 './'，plugins 为 [react()]，build 为 { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。严禁将 src/ 复制进 dist/。
  - 通过 PostCSS 配置 Tailwind 3.4，content 设为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中将「设计规范」下的全部色彩按短横线命名加入 theme.extend.colors（bone、clay、card、olive-ink、olive-deep、olive-mist、ink、umber、blush、blush-deep、rule、good），fontFamily 配置 display 为 ['Cormorant Garamond', 'Georgia', 'serif']，sans 为 ['Work Sans Variable', 'system-ui', 'sans-serif']。将 borderRadius.DEFAULT 设为 2px，并添加 maxWidth { container: '1120px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/cormorant-garamond/500.css'、'@fontsource/cormorant-garamond/600.css'、'@fontsource/cormorant-garamond/500-italic.css' 与 '@fontsource-variable/work-sans'；从入口文件引入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（所有文案、产品、成分、测试题、套组、营业信息与图片路径，均带完整类型）、src/lib/brand.ts（brandSlug 为 [BRAND] 转小写并将连续非字母数字字符替换为 '-'，emailDomain 为去掉连字符的 brandSlug 加上 '.com'）、src/lib/storage.ts（以 try/catch 包裹的安全 localStorage 读写封装，键名统一带 brandSlug + ':' 前缀）、src/lib/quiz.ts（recommend({skin, concern, time, scent}) → 按配方规则返回三款产品 slug）、src/lib/product.ts（读取 ?p=<slug>，返回对应产品或默认首款——绝不出现 404）。
  - 状态管理：src/store/cart.ts 为轻量级外部状态库（useSyncExternalStore），持有商品行 { slug, qty } 及抽屉开关状态，持久化至 localStorage 键名 brandSlug + ':cart'。
  - src/components/ 目录下的组件：Header.tsx（含 CartButton）、Reveal.tsx（Motion whileInView 封装）、Eyebrow.tsx、Footer.tsx、CartDrawer.tsx（LineRow.tsx）；Hero.tsx、Quiz.tsx（QuestionStepper.tsx、ResultPanel.tsx）、Products.tsx（ProductCard.tsx）、ProductDetail.tsx（IngredientList.tsx、HowToUse.tsx、TextureFigure.tsx）、Bundles.tsx（BundleCard.tsx）、Glossary.tsx（ActiveCard.tsx）、Promise.tsx。由 src/pages/Home.tsx 组合渲染。
  - 首次构建前，使用 curl -L -o 按「素材」中给出的精确文件名将所有图片下载至 public/images/。构建过程本身不发起任何网络请求。
  - 按「素材」说明创建 public/favicon.svg。index.html 设置 lang 为 zh-CN（或 en），包含 `<meta name='theme-color' content='#F6F1E7'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — [SKIN_FOCUS]，化繁为简</title>`。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 与六张图片，总大小控制在 10 MB 以内。

## 变量
- [BRAND] — 品牌名称（默认："子午植研"）。虚构护肤品牌名称，用于字标、页面标题、页脚、邮箱（hello@ + 去连字符的 brandSlug + '.com'）及 localStorage 键名。绝不使用真实品牌。
- [CITY] — 所在城市（默认："俄勒冈州波特兰"）。品牌调配与发货所在城市，用于首屏眉标、品牌简介条与页脚。可使用真实城市名。
- [SKIN_FOCUS] — 护肤理念（默认："屏障优先的精简护肤"）。一句平实短语，概括品牌核心理念，驱动首屏文案、测试语调与成分词典导语。保持直白易懂。
- [HERO_NOTE] — 首屏信任短句（默认："六种成分，个个念得出名字"）。简短具体的信任背书（[HERO_NOTE]），用于首屏主标题下方及品牌简介条中，保持具体可感。
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/skincare-brand-shop（默认：开启；删除此行即可移除）

下方「页面与区块」中的文案均按默认值撰写。如果你使用了不同的变量值，请同步重写所有标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块分组键值，方便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 暖骨白 `#F6F1E7` — 全站页面底色。
- 陶土浅灰 `#EDE5D6` — 交替区块底色（产品区、成分词典）、标签芯片与悬停填充。
- 瓶标白 `#FFFEFA` — 产品卡片、测试面板与购物车抽屉底色。
- 橄榄墨 `#3B4231` — 标题与正文主色、主按钮底色、焦点轮廓。
- 深橄榄 `#2B3125` — 悬停与按压态、页脚底色。
- 橄榄薄雾 `#E5E9DD` — 选中标签填充、图标底槽、当前测试步骤底色。
- 炭墨 `#2C2A24` — 次级标题文字与图标色。
- 赭褐 `#6E6656` — 次要正文、图注、眉标与成分尾注。
- 暖腮红 `#D9A795` — 全站唯一暖色强调：价格数字、测试高亮、活性成分圆点与 focus-visible 点缀。
- 深腮红 `#C08A75` — 暖腮红的悬停与按压态。
- 细线灰 `#DFD7C5` — 1px 细分割线、卡片边框、输入框边框、抽屉分隔线。
- 植萃绿 `#5F7D5A` — 购物车勾选标记、纯素徽章、现货提示。

### 字体排版
- 展示标题：H1、H2、产品名称、价格、品牌字标 — Cormorant Garamond 药房风衬线体：Cormorant Garamond (OFL)，字重 500/600
- 正文与界面：正文、眉标、按钮、测试选项、表单、图注；价格启用等宽数字：Work Sans (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基础网格。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块纵向内边距桌面端 100px、1024px 以下 76px、640px 以下 60px——保有药房专柜般的松弛宁静。字阶：H1 为 clamp(42px, 6.2vw, 78px) Cormorant 500，行高 1.05；H2 为 clamp(28px, 3.8vw, 44px) Cormorant 500；产品名 Cormorant 600 24px；价格 Cormorant 600 26px 暖腮红等宽数字；导语 Work Sans 400 17.5px / 1.65 88% 不透明度橄榄墨；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Work Sans 600 12px 大写字距 0.18em 赭褐；图注 13px 赭褐。按钮：高 50px，Work Sans 600 14px；主按钮橄榄墨底配瓶标白字；测试行动按钮深腮红底配瓶标白字；次按钮 1px 橄榄墨边框。输入框：高 50px，1px 细线灰边框，瓶标白底，聚焦为橄榄墨边框。全局焦点环：2px 橄榄墨外轮廓，偏移 3px。
- 圆角：卡片、按钮、输入框、标签与照片均为 2px——如药瓶贴签般规整的边角。仅胶囊标签与购物车角标使用 999px。
- 动效：缓动曲线：显现与测试切换使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；抽屉与详情切换使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。沉稳而笃定——如一滴顺滑的乳液。
- 动效：区块显现：被 `<Reveal>` 包裹的内容以 opacity 0、translateY(12px) 起步，进入视口 15% 时以 750ms --ease-out 落定（Motion whileInView，viewport once）；同级元素错峰 75ms。
- 动效：首屏：质地特写照片在 2400ms 内由 1.04→1.0 缓落；H1 缓缓上浮；眉标旁代码绘制的枝叶线条单次描边成形。
- 动效：定制测试：步骤间水平滑动 16px，耗时 280ms --ease-io（AnimatePresence mode 'wait'）；选项芯片选中时 150ms 由橄榄薄雾过渡为橄榄墨；ResultPanel 中的三款推荐产品错峰 90ms 显现，价格数字同步滚动计数。
- 动效：产品卡片：悬停上浮 3px 同时活性成分圆点微亮；点击原地交叉淡入展开详情面板。
- 动效：产品详情：成分表各行错峰 40ms 显现；质地特写图平滑交叉淡入。
- 动效：购物车：加购时角标 1→1.3→1 轻弹；抽屉自右侧以 420ms --ease-out 滑出；增减数量时小计在 300ms 内滚动更新；模拟结账提交后盖上一枚代码绘制的暖腮红「ORDER NOTES」印章（本演示仅本地保存）。
- 动效：链接：.link-draw 在悬停与 focus-visible 时用 280ms 生长出一条 1px currentColor 下划线。
- 动效：prefers-reduced-motion: reduce —— 关闭缩放、错峰显现与数字滚动；所有元素直接呈现静止态；保留色彩与边框悬停反馈。结合 index.css 中的 CSS @media 与组件中的 Motion useReducedMotion 实现。
- 图像风格：真实感棚拍质感，六张图专为本模板统一制作：骨白柔光药房美学、玻璃瓶与陶土质感、深灰岩板上的质地微距。绝不出现人脸或皮肤特写——仅呈现瓶器、滴管、水滴与膏体抹色。无任何可读文字或 Logo。每张图使用 object-fit cover 并遵循「素材」中指定的 object-position，2px 圆角、无投影；铺于暖骨白底上的照片加 1px 细线灰描边。图注采用 Work Sans 13px 赭褐。代码绘制元素包括：站点图标、枝叶点缀、活性圆点、测试步骤标记、印章与标签。图标仅限 lucide-react，描边宽度 1.75。

## 页面与区块
### 品牌商店（`index.html`）
1. **内容文件与文案规范** — 以下全部文案按默认值编写（[BRAND] = 子午植研，[CITY] = 俄勒冈州波特兰，[SKIN_FOCUS] = 屏障优先的精简护肤，[HERO_NOTE] = 六种成分，个个念得出名字）。将全部文案与数字集中在 src/content.ts 中渲染。若任意变量改变，请同步重写首屏、全部六款产品及其成分、测试问题与推荐方案、套组、成分词典与购物车文案，使之贴合新品牌且真实可信，同时维持原有结构与数量（4 道测试题、6 款单品、3 步流程、2 个套组、5 种核心活性成分）。所有产品、活性成分与价格均为虚构；严格采用化妆品外观护理措辞——绝不做医疗或治疗功效宣称。六款产品（slug · 名称 · 价格 · 核心活性成分 · 简介）：'gentle-milk' 柔润燕麦洁面乳 $24 ·「3% 燕麦脂质」·「凝乳质地，卸去白日负担而不带走夜间滋润」；'barrier-serum' 屏障修护精华液 $38 ·「5% 烟酰胺」·「低调的当家主力；舒缓可见泛红，稳固肌肤屏障」；'petal-mist' 花瓣蒸馏柔肤喷雾 $22 ·「玫瑰纯露」·「八重花瓣凝萃；精华前的一口清润呼吸」；'day-veil' 日间轻纱物理防晒乳 $34 ·「12% 氧化锌」·「纯物理防晒，各肤色上脸皆清透，妆前服帖不搓泥」；'night-balm' 夜间角鲨烷修护霜 $36 ·「8% 角鲨烷」·「比看上去更丰润；清晨照镜子便懂它的分寸」；'eye-cream' 周日咖啡因眼霜 $28 ·「2% 咖啡因」·「献给每一个被迫过早醒来的清晨」。两款套组：「核心三步组」$84 ·「洁面、精华、日间防晒——立省 $12」·「一套搞定日常护肤」；「全系列六件套」$158 ·「全部六款单品，立省 $24」·「给认真护肤派与成分探索者」。五种活性成分词典：「烟酰胺」·「舒缓并匀净肤色；这里的 5% 正是温和与高效的黄金浓度」；「角鲨烷」·「橄榄来源，近似皮脂的柔润触感」；「氧化锌」·「物理防护却不泛假白；12% 浓度，清透服帖」；「燕麦脂质」·「温和亲肤的脂质成分，帮助维护肌表屏障」；「咖啡因」·「淡化晨起浮肿感；靠配方科学，不靠奇迹」。四道测试题：肤质（「干性」「油性」「敏感肌」「中性」）、关注点（「泛红敏感」「肤质粗糙」「暗沉倦容」「偶发闭口」）、日常耗时（「3 分钟极简」「10 分钟从容」「愿意慢慢来」）、香调偏好（「无香型」「清淡植萃」「温润草本」）。
   布局：不适用
   动效：不适用
2. **页眉** — 左侧：字标「[BRAND]」（Cormorant 600 19px），下方小字「调配于 [CITY]」（10px 大写赭褐），链接至 ./index.html。右侧导航（Work Sans 500 14px）：「定制流程」→ #quiz、「全部单品」→ #products、「精选套组」→ #bundles、「成分词典」→ #ingredients；最右侧为 CartButton（lucide ShoppingBag + 暖腮红数字角标）。760px 以下仅保留字标与购物车按钮。
   布局：顶部粘性定位，高 70px，95% 不透明度暖骨白底配背景模糊，底部细线灰边框。
3. **首屏** — 双列布局。左侧：眉标「屏障优先 · 小批量鲜调 · [CITY]」；H1「肌肤记得一切。」/「*给它最坦诚的配方。*」导语（最大宽度 480px）：「[BRAND] 专注[SKIN_FOCUS]——[HERO_NOTE]。没有令人精疲力竭的十二步晚间仪式，没有拗口难懂的化学术语，也没有会让皮肤科医生挑眉的浮夸承诺。」暖腮红行动按钮「定制你的护肤流程」→ #quiz，次按钮「浏览全部单品」→ #products；下方信任行：「可选无香配方」·「纯素零残忍」·「可回收玻璃瓶」。右侧：texture-drop.webp（4:3），配图注「角鲨烷精华，缓缓滴落」。
   布局：暖骨白背景，顶部内边距 104px；左侧占 6 列，右侧占 5 列且右偏 1 列。
4. **护肤流程小测试** — 区块 id='quiz'。眉标「护肤流程定制器」与 H2「四个问题，三款单品。」铺于瓶标白卡片上的 Quiz 组件：四个步骤配选项标签芯片；完成最后一题后切换为 ResultPanel：展示三步精简流程（清洁 → 修护 → 防护）及对应推荐单品、单价与合计数（支持一键将三款同时加入购物车）；附注「如实作答就好——敏感肌只是一种性格，不是缺陷。」点击「重新测试」可从头再来。
   布局：陶土浅灰底色。面板最大宽度 720px；选项芯片两两折行；步骤平滑横滑；结果错峰显现。
5. **产品陈列与详情** — 区块 id='products'。眉标「药房货架」与 H2「六款单品，毫无保留。」每张 ProductCard（3:4 摄影图、产品名、暖腮红活性成分胶囊、价格）点击打开 ProductDetail（同步 URL ?p=<slug>，无参数默认首款）：详情面板含大图、名称、价格、完整 INCI 风格易读成分表、三步使用指南 HowToUse、对应质地特写图（按品类复用 texture-cream.webp 或 texture-serum.webp）及「加入购物车」按钮。
   布局：暖骨白背景。3x2 网格（900px 以下 2 列）；详情在网格下方以通栏瓶标白卡片展开并平滑滚动至视野内，关闭则返回网格。
6. **套组、成分词典与页脚** — 区块 id='bundles'。眉标「精选套组」与 H2「一整套流程，更温和的价格。」两张 BundleCard（列明内含单品、折算立省金额、「整套加入购物车」按钮）。区块 id='ingredients'。眉标「坦诚的活性成分」与 H2「加了什么，又为什么加。」五张 ActiveCard（圆点、成分名、一句话作用说明），配图注「完整 INCI 成分表均印在每款产品详情页——欢迎和我们一起念出它们的名字。」页脚（深橄榄底配暖骨白字）：品牌字标、「调配于 [CITY]」、hello@ + emailDomain；底部说明行「© [BRAND]。仅作化妆品外观护理描述；你的肌肤才是最懂自己的专家。」及可选的 [CREDIT] 链接。
   布局：套组区用陶土浅灰底、成分词典用暖骨白底；套组两列间距 24px；成分词典为 5 枚可折行卡片；页脚三段式排版。

## 素材
- 图像：专为本设计制作的模板摄影图（可随模板自由再分发）。请使用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/9f750afb-4612-4b76-9e55-06a55b28cd69/texture-drop.webp → public/images/texture-drop.webp（首屏；object-position 50% 50%；alt「一滴精华液从玻璃滴管滴落至深灰岩板上的特写」）；https://media.vibefather.ai/assets/9f750afb-4612-4b76-9e55-06a55b28cd69/product-cleanser.webp → public/images/product-cleanser.webp（柔润燕麦洁面乳卡片；alt「贴有素白纸签的极简乳液瓶」）；https://media.vibefather.ai/assets/9f750afb-4612-4b76-9e55-06a55b28cd69/product-serum.webp → public/images/product-serum.webp（屏障修护精华卡片；alt「置于陶土浅灰台面上的玻璃滴管精华瓶」）；https://media.vibefather.ai/assets/9f750afb-4612-4b76-9e55-06a55b28cd69/product-spf.webp → public/images/product-spf.webp（日间轻纱防晒乳卡片；alt「静置于暖骨白石面上的小巧物理防晒软管」）；https://media.vibefather.ai/assets/9f750afb-4612-4b76-9e55-06a55b28cd69/texture-cream.webp → public/images/texture-cream.webp（洁面/晚霜/眼霜详情质地图；alt「深灰岩板上的一抹乳霜质地特写」）；https://media.vibefather.ai/assets/9f750afb-4612-4b76-9e55-06a55b28cd69/texture-serum.webp → public/images/texture-serum.webp（精华/喷雾详情质地图；alt「深灰岩板上的一抹清透凝露精华质地特写」）。共六个文件。花瓣喷雾、夜间修护霜与周日眼霜卡片可复用最贴近的瓶器图，并配合差异化的 object-position 与裁切构图。
- 图像：在项目根目录编写 ASSETS.md，以表格记录路径、来源 URL、作者与许可协议——每张图片一行（来源 'media.vibefather.ai, made for this template'，作者 'VibeFather'，许可 'Distributed with the template'），并补充字体与图标条目。瓶身贴签须保持素白无可读文字；严禁替换为商业图库素材或含有人脸、皮肤的图片。
- 图标：仅限使用 lucide-react：Droplets、Leaf、Sun、FlaskConical、ShoppingBag、Plus、Minus、Check、X、ArrowRight。描边宽度 1.75，尺寸 16–24px，颜色继承父级。枝叶点缀、活性圆点、测试步骤标记、ORDER NOTES 印章与站点图标均用 SVG 代码绘制。public/favicon.svg：viewBox 0 0 32 32，32x32 圆角矩形（rx 6）填充 `#3B4231`，居中绘制瓶标白（`#FFFEFA`）水滴图形。不使用其他 Logo：品牌名始终以文字排版呈现。
- 字体：安装 @fontsource/cormorant-garamond 与 @fontsource-variable/work-sans，并按「项目配置」在 src/fonts.ts 中导入，由 Vite 将 woff2 文件打包进 dist/。
- 图像：代码绘制元素：枝叶点缀、活性圆点、测试步骤标记、标签芯片、印章与站点图标。除上述六张照片外不再引入其他位图、插画或地图瓦片。

## 禁忌事项
- 无后端、无表单提交、无 API fetch 请求、无真实支付：测试结果、购物车与模拟结账仅保存在浏览器 localStorage 中，且结账占位提示须如实说明。
- 商品详情在同一页面内通过查询参数 ?p=<slug>（缺失时默认首款）展开，绝不出现报错状态页。
- 单页内所有导航链接均为页内锚点（./index.html#quiz、#products、#bundles、#ingredients）加页脚 mailto 邮箱链接。
- 严禁任何医疗、治疗或治愈功效宣称——仅可使用化妆品外观护理表述（例如「舒缓可见泛红」，绝不说「治疗湿疹」）；浓度百分比仅作为配方事实陈述。
- 全面自托管资源：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，图片下载至 public/images/。禁用任何 CDN `<script>` 或 `<link>` 标签、禁用 Google Fonts、禁用统计埋点。
- 生产构建：代码压缩、无 source map、不将 src/ 复制进 dist/，通过单条命令 npm run build 完成，dist/ 控制在 10 MB 以内。
- 严禁出现真实护肤品牌、其包装或标志性瓶身设计；任何照片中均不得出现人脸或皮肤特写；瓶身标签必须保持空白。
- 全站不出现任何日期或年份；页面绝不显示当天日期。
- 除可选的页脚署名链接外，站内正文绝不提及 VibeFather 或其他真实品牌；所有文案均为原创虚构内容。
- 严格尊重 prefers-reduced-motion：关闭缩放、计数滚动、错峰显现与描边动画；一切处于静止可读状态；保留颜色与边框悬停反馈。
- 页面须在 1440x900 桌面端与 390x844 移动端均实现零控制台报错；测试题、芯片、详情与购物车均支持纯键盘操作并有清晰可见的焦点轮廓。
- 保持药房专柜般的克制语调：无占位乱文、不使用「奇迹」类夸大词；每一项成分、价格与百分比均集中维护于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/skincare-brand-shop · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
