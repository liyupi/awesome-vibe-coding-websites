> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 香水产品页

请完全按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
专为一款虚构香水打造的单页产品站：采用腮红粉与琥珀金交织的柔美感官视觉识别，包含铺陈于粉调丝绸上的玻璃瓶微距首屏、杂志风情绪图带、随滚动逐层展开前中后调的动态 SVG 香调金字塔、穿香建议、实时变价的容量选择器与试香礼盒推荐卡片，以及克制温润的示例香评。

- 目标受众：独立沙龙香氛品牌、美妆个护单品品牌、香薰蜡烛与调香工作室，以及为其设计首发页面的设计师。
- 核心目标：在介绍香材分子之前先传递情绪氛围——借由静物摄影与渐次展开的香调金字塔引领访客沉浸浏览，再通过容量选择器与试香礼盒轻柔转化，同时用演示按钮坦诚说明不涉及真实交易。
- 语气风格：柔和、感性、略带文学气息——以简短诗句描摹气味引发的感受而非化学成分，并如实注明示例文案属性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：tailwindcss (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL)、@fontsource/josefin-sans (OFL)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 使用 `npm create vite@latest perfume-product-page -- --template react-ts` 脚手架初始化项目；安装 `tailwindcss@3.4`、`postcss` 与 `autoprefixer` 作为开发依赖；安装 `motion`、`lucide-react`、`@fontsource/cormorant-garamond` 与 `@fontsource/josefin-sans` 作为运行时依赖。
  - `vite.config.ts`：`base: './'`，`build.sourcemap: false`，构建输出目录为 `dist/`。
  - `tailwind.config.js`：扩展色彩 `blush` `#F7E4E0`、`blushdeep` `#EFCFC9`、`silk` `#FDF8F5`、`amber` `#C9863B`、`amberlight` `#E0B273`、`iris` `#9C7F96`、`cocoa` `#4A3833`、`rosesmoke` `#A98F88`；`fontFamily` 中 `display` 设为 `'Cormorant Garamond'`，`sans` 设为 `'Josefin Sans'`；圆角定义 `pill: 999px` 与 `panel: 18px`。
  - `postcss.config.js`：配置 `tailwindcss` + `autoprefixer`。
  - `src/components/ScentPyramid.tsx`：用 SVG 绘制的香调金字塔，`viewBox="0 0 600 420"`——顶点位于 `(300,30)`，底边从 `(120,390)` 延伸至 `(480,390)`，在 `y=150` 与 `y=270` 处以细线切分为三层：前调（TOP）填充腮红粉 `#F7E4E0`，中调（HEART）填充深腮红 `#EFCFC9`，后调（BASE）填充从浅琥珀 `#E0B273` 到琥珀金 `#C9863B` 的线性渐变；每一层均以 40% 不透明度的琥珀金细线描边；每层两侧各悬浮两枚香材胶囊标签（丝绸白底、可可棕字），并以 1px 琥珀金引线相连。
  - `src/lib/motion.ts`：共享动效变体——`reveal`（`opacity` 0→1，`y` 22→0，800ms `cubic-bezier(0.16,1,0.3,1)`，100ms 交错，`whileInView` 仅触发一次）、`unfold`（`scaleX` 0→1，中心为轴，900ms ease-out）——配合 `useReducedMotion`，减弱动效时金字塔直接静态全展开，其余区块改为 200ms 纯透明度淡入。
  - 在 `src/index.css` 中定义丝绸渐变工具类 `.bg-silk`——柔和的 `linear-gradient(150deg, #FDF8F5 0%, #F7E4E0 55%, #EFCFC9 100%)`，用作页面各区块背后的底色渲染。
  - 将所有面向用户的文案（香氛屋名称、香水名、标语、情绪图注、香调层级、规格与价格、试香礼盒文案、香评、穿香建议）集中保存在 `src/content.ts` 中，由各区块统一读取。
  - `index.html`：`<title>[BRAND] — [PERFUME] 淡香精</title>`，外加代码绘制的 `favicon.svg`（腮红粉底上的单滴琥珀金香露）；不做其他 meta 优化。

## 变量
- [BRAND] — 香氛屋名称（默认："微岚香氛屋"）。虚构香氛品牌名，用于字标、页面标题与标签行。
- [PERFUME] — 香水名称（默认："琥光"）。本页主推的单一香水名——用于首屏主标题、选购区与页面标题。
- [PRICE_MID] — 中容量价格（默认："¥980"）。容量选择器中默认 50 ml 规格的价格；小容量与大容量价格在 `content.ts` 中围绕它设定。
- [SET_PRICE] — 试香礼盒价格（默认："¥220"）。推荐卡片中三支装试香礼盒的示例价格，购买正装时可全额抵扣。
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/perfume-product-page（默认：是；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持同等篇幅、语气与结构。布局、色彩、字体与动效保持原规范不变。
将所有文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块键名组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 腮红粉 `#F7E4E0` — 页面底色——柔润粉瓷调，铺就全站底蕴。
- 深腮红 `#EFCFC9` — 交替区块表面、香调金字塔中调层、芯片悬停态。
- 丝绸白 `#FDF8F5` — 面板、卡片、香材胶囊与未选中的容量标签——温暖近白色。
- 琥珀金 `#C9863B` — 主强调色：主 CTA、选中态容量标签、纤细金线、金字塔后调底边与引线。
- 浅琥珀 `#E0B273` — 悬停态、渐变终点与链接下划线点缀。
- 鸢尾紫灰 `#9C7F96` — 辅助强调色：克制链接、中调标签与图注悬停态。
- 可可棕 `#4A3833` — 主文字色——温润深褐色，绝不使用纯黑。
- 玫瑰烟灰 `#A98F88` — 次级文字色：导语、图注与示例提示。

### 排版
- 展示字体 — 香水名、大标题、价格（轻盈衬线体，常以斜体呈现）：Cormorant Garamond (OFL)，字重 500/600
- 正文字体 — 正文、标签、胶囊芯片（通透几何无衬线体，标签采用大写加宽字距）：Josefin Sans (OFL)，字重 300/400

### 布局与动效
- 间距：柔缓而充裕：区块上下内边距桌面端 `py-32`（128px）/ 移动端 `py-20`；内容区 `max-w-5xl` 营造亲密修长的阅读栏；首屏香水瓶周围留出 120px 呼吸空间；正文行宽上限 48ch；分割细线采用 35% 不透明度的琥珀金。
- 圆角：圆润温和：按钮、芯片与容量选择器采用 999px 全胶囊圆角；面板、图片与礼盒推荐卡采用 18px 圆角；全站无生硬直角。
- 动效：首屏：香水瓶摄影以 0.06 系数随滚动产生轻柔视差，加载时在 2.5s 内由 1.03 缓缓缩回 1；香水名滞后 300ms 向上淡现。
- 动效：香调金字塔：各层越过视口 40% 位置时以中心为轴 `scaleX` 0→1 展开（900ms ease-out），按前调、中调、后调依次铺开；每层的香材标签于 150ms 后滑入两侧，并由 500ms 绘制渐现的引线连接。
- 动效：情绪图带：三张照片按 120ms 交错向上淡现，并带有 0.04 轻视差漂移；图注最后淡入。
- 动效：容量选择器：切换标签时价格行在 300ms 内交叉淡入切换，选中标签在 250ms 内填充为琥珀金配丝绸白文字；演示购物袋按钮点击后以 300ms 淡入显示行内提示。
- 动效：显现：区块、引言与卡片向上淡入（`y` 22→0，800ms `cubic-bezier(0.16,1,0.3,1)`），经 Motion `whileInView` 单次触发并带 100ms 交错。
- 动效：`prefers-reduced-motion`：金字塔直接完全静态展开并显示全部香材标签，关闭视差与加载缩放，所有显现动效降级为 200ms 透明度淡入。
- 图像与视觉：同一场暖调棚拍：柔美杂志感静物摄影——贴有纯空白标签的厚重玻璃香水瓶置于褶皱腮红丝绸之上、垂坠粉调缎面褶皱、粗粝金色琥珀原矿、单朵鸢尾花、琥珀色瓶塞微距特写、三支试香小瓶——全部保持一致的腮红与琥珀色温，柔和暖调漫射光、轻盈玫瑰投影、通透高调暖意、细腻胶片柔光与浅景深。画面中无人物、无任何可读文字、无品牌标志。六张照片均由 VibeFather 生成并下载至 `public/images`。

## 页面与区块
### [BRAND] — [PERFUME] 淡香精 (`index.html`)
1. **顶部导航栏** — 顶部固定导航，高 64px，首屏之上呈透明态。左侧：[BRAND] 字标，采用 Cormorant Garamond 600 18px 可可棕、大写、字距 0.22em。右侧（桌面端）：锚点链接「气息」「香调」「穿香指南」「香评」，Josefin Sans 300 13px 大写、字距 0.14em，玫瑰烟灰悬停转为可可棕；随后为柔和胶囊按钮「选购正装」（琥珀金底、丝绸白字）→ `#buy`。移动端：字标 + 按钮 + lucide `menu`/`x` 切换按钮，展开丝绸白面板纵向排列四个链接。
   布局：`position: fixed`，`z-40`；向下滚动超过 80px 后，导航栏渐显 85% 不透明度的丝绸白底色、柔焦模糊以及底部 1px 深腮红细线（300ms）。
   动效：过阈值后底色与细线渐入；移动端面板 250ms 滑落展开；链接悬停 200ms 变色。
2. **首屏 — 香水瓶身** — 左右分屏首屏。左侧：眉标 Josefin Sans 300 12px 大写、字距 0.2em 鸢尾紫灰：「淡香精 · [BRAND]」；香水名采用 Cormorant Garamond 500 斜体，`clamp(4.5rem, 10vw, 8rem)`，可可棕：「[PERFUME]」；意境短句 Cormorant Garamond 500 24px 玫瑰烟灰：「先轻语，后升温的一抹琥珀。」；正文 Josefin Sans 300 16px 玫瑰烟灰，最大宽度 44ch：「鸢尾根脂与羊绒木轻轻裹入暖琥珀——贴肤而息，余韵姗姗来迟。小批量手工灌装；本页所有香调与价格均为演示用示例文案。」行动按钮：「选择容量」（琥珀金胶囊，丝绸白字）→ `#buy`；「细读香调」（鸢尾紫灰文字链接配浅琥珀下划线）→ `#notes`。右侧：`public/images/bottle-hero.webp`，置于垂坠腮红丝绸之上、折射琥珀微光的厚重玻璃瓶，装入 24px 圆角画框并出血延伸至右侧视口边缘。
   布局：12 列网格，`min-h 92vh`：文案占第 1–6 列（垂直居中），摄影图占第 7–12 列全高（`object-cover`，3:4 裁切）。移动端：照片置顶（高 420px），文案在下方。
   动效：香水瓶照片在 2.5s 内由 1.03 缩回 1 并带 0.06 视差；眉标、香水名、意境短句、正文与行动按钮从 300ms 起按 100ms 交错淡升；减弱动效下照片静止、整体单次淡入。
3. **情绪图带** — 眉标「气味意象」琥珀金；一行诗意导语 Cormorant Garamond 斜体 24px 可可棕：「关上门一小时后，灯影落在丝绸上。」三张静物摄影并排陈列，每张下方配微型 Josefin Sans 图注：`mood-silk.webp` —「丝绸」；`mood-amber.webp` —「琥珀原脂」；`mood-iris.webp` —「鸢尾」。以细琥珀金线收束图带。
   布局：3 列网格（移动端纵向堆叠），间距 24px；图片比例 4:3，18px 圆角；图注 12px 大写加宽字距、玫瑰烟灰居中。
   动效：三张照片按 120ms 交错淡升并带 0.04 轻视差；图注最后淡入；减弱动效下改为纯淡入。
4. **香调解析 — 香调金字塔** — `id="notes"`。眉标「香调结构」；标题 Cormorant Garamond 26px 可可棕：「三小时，三重交响。」`ScentPyramid` 居中呈现，每一层激活时在侧边显现对应香材与诗意短句：前调（TOP）—「最初十分钟」—「粉红胡椒 · 佛手柑雪纺 · 梨皮清香 —— 明亮，带一点俏皮。」中调（HEART）—「随后的数小时」—「鸢尾黄油 · 暖调玫瑰 · 藏红花丝 —— 贴肤温润，灯影婆娑。」后调（BASE）—「留在围巾上的余温」—「琥珀树脂 · 羊绒木 · 香草荚壳 —— 静谧微甜，令人不舍。」脚注 Josefin Sans 12px 玫瑰烟灰：「淡香精示例浓度；香调与香材均为虚构示例文案。」
   布局：金字塔宽 600px 居中；三条诗意短句置于左侧列随滚动与金字塔呼应（每层对应标签 + 短句并与该层激活对齐）；移动端金字塔在上，三条短句依次叠于下方。
   动效：各层越过视口 40% 时按前调→中调→后调依次展开（每层 900ms）；香材胶囊 150ms 后随引线绘制滑入；对应诗意行在所属层级激活时由玫瑰烟灰提亮至可可棕；减弱动效下金字塔静态全展开、全部文案直接呈可可棕。
5. **穿香指南** — 眉标「穿香方式」；两条细线分隔的静谧建议，标题 Cormorant Garamond 22px 可可棕，下方说明 Josefin Sans 14px 玫瑰烟灰：「手腕轻喷一下，耳后轻喷一下——切莫揉搓。」—「体温会唤醒琥珀，摩擦则会压扁层次。」/「在肌肤上停留二十分钟，再下评判。」—「清梨退场，鸢尾浮现，琥珀留驻。」文末细线小注 Josefin Sans 12px 玫瑰烟灰：「演示用示例穿香建议。」
   布局：左右各 6 列，中间以 35% 不透明度 1px 琥珀金线分隔；移动端纵向堆叠。
   动效：两条建议按 150ms 交错向上淡入；无其他多余动画。
6. **正装选购 — 容量选择与试香礼盒** — `id="buy"`。眉标「瓶身与容量」；标题 Cormorant Garamond：「选择你的容量。」左侧：三枚容量胶囊标签（丝绸白胶囊，选中态为琥珀金底配丝绸白字）：「10 ML — ¥320」/「50 ML — [PRICE_MID]」（默认选中）/「100 ML — ¥1,480」；下方随选择实时刷新的 Cormorant Garamond 600 32px 可可棕价格行，以及带 lucide `shopping-bag` 图标的琥珀金胶囊按钮「加入购物袋 — 演示」；点击后显示行内提示（300ms 淡入，Josefin Sans 13px 玫瑰烟灰）：「演示按钮——本模板不含结账功能，页面商品并不真实售卖。」标签旁配 1:1 的 `bottle-detail.webp` 琥珀瓶塞微距图（18px 圆角）。右侧为丝绸白底、18px 圆角的试香礼盒推荐卡：Cormorant Garamond 24px 标题「试香体验装」、三支小瓶 1:1 摄影 `set-trio.webp`、Josefin Sans 300 15px 玫瑰烟灰文案「三支 2 ml 便携喷雾，[SET_PRICE]——购买首瓶正装时可全额抵扣。」以及轻巧链接「加入试香礼盒 — 演示」（点击显示同一行内提示）。
   布局：12 列网格：容量选择器与细节图占 1–7 列（其中细节图占 4 列），试香推荐卡占 8–12 列。移动端依次堆叠选择器、细节图与推荐卡。
   动效：切换芯片时价格行 300ms 交叉淡入、芯片 250ms 填充琥珀金；行内提示淡入并常驻；推荐卡向上淡现；减弱动效下仅保留颜色过渡。
7. **香评 — 佩戴印象** — 眉标「穿香手记」；三条轻柔引语，Cormorant Garamond 斜体 22px 可可棕，各配 Josefin Sans 13px 玫瑰烟灰署名：「闻起来像打开一只尘封已久的丝绒首饰盒。」— 林若温 /「温暖而不喧哗——是我整个冬天的签名香。」— 沈安澜 /「前调的梨香让人眼前一亮，随后化作柔软琥珀。」— 顾澄。脚注：「虚构香评——示例文案。」
   布局：三条引语单列居中，最大宽度 `max-w-3xl`，彼此以 1px 琥珀金细线分隔；全端纵向排列。
   动效：引语按 160ms 交错向上淡现。
8. **页脚** — 顶部 1px 深腮红细线。左侧：[BRAND] 字标与一行 Josefin Sans 300 13px 玫瑰烟灰说明：「本页为虚构香氛屋——所有香调、价格与香评均为示例文案。」右侧：可可棕锚点链接「气息 · 香调 · 穿香指南 · 正装选购」；可选 [CREDIT] 链接。不显示日期，无社交媒体图标行。
   布局：`py-12`，`max-w-5xl`，桌面端横向排列，移动端折行纵向排列。
   动效：无。

## 素材
- 图像：下载 https://media.vibefather.ai/assets/e7e77a1e-73d7-4e50-b9fb-043f3dbc5115/bottle-hero.webp 至 `public/images/bottle-hero.webp`。Alt：「一支贴有空白标签的厚重玻璃香水瓶立于垂坠的腮红粉丝绸上，瓶身折射出暖调琥珀微光。」用作首屏视觉锚点（3:4 裁切）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板分发。
- 图像：下载 https://media.vibefather.ai/assets/e7e77a1e-73d7-4e50-b9fb-043f3dbc5115/mood-silk.webp 至 `public/images/mood-silk.webp`。Alt：「暖光下自然倾泻铺展的腮红粉丝绸缎面褶皱。」用于情绪图带（4:3）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板分发。
- 图像：下载 https://media.vibefather.ai/assets/e7e77a1e-73d7-4e50-b9fb-043f3dbc5115/mood-amber.webp 至 `public/images/mood-amber.webp`。Alt：「象牙白台面上散发蜜色微光的粗粝金色琥珀原矿块。」用于情绪图带（4:3）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板分发。
- 图像：下载 https://media.vibefather.ai/assets/e7e77a1e-73d7-4e50-b9fb-043f3dbc5115/mood-iris.webp 至 `public/images/mood-iris.webp`。Alt：「一朵静卧于腮红丝绸之上的鸢尾花，呈现淡紫灰与琥珀暖调。」用于情绪图带（4:3）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板分发。
- 图像：下载 https://media.vibefather.ai/assets/e7e77a1e-73d7-4e50-b9fb-043f3dbc5115/bottle-detail.webp 至 `public/images/bottle-detail.webp`。Alt：「琥珀色玻璃瓶塞与瓶肩的微距特写，隐约可见空白标签边缘。」用于容量选择器旁（1:1）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板分发。
- 图像：下载 https://media.vibefather.ai/assets/e7e77a1e-73d7-4e50-b9fb-043f3dbc5115/set-trio.webp 至 `public/images/set-trio.webp`。Alt：「三支贴有空白标签的小巧玻璃试香瓶并排静置在腮红丝绸上。」用于试香礼盒卡片（1:1）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板分发。
- 图标：通过 npm 使用 `lucide-react` (ISC)——演示购物袋按钮上的 `shopping-bag`、首屏次按钮中的 `arrow-down`、链接中的 `arrow-right`，以及移动端导航的 `menu` 与 `x`。不使用其他图标体系：不用 emoji、不用星级评分图标、不用瓶身标志。
- 字体：`@fontsource/cormorant-garamond` (OFL，字重 500、600 及 500 斜体) 与 `@fontsource/josefin-sans` (OFL，字重 300、400)，在 `src/main.tsx` 中引入；严禁从 fonts.googleapis.com 或任何 CDN 加载。在项目根目录的 `ASSETS.md` 中列出两套字体与六张照片的路径、来源、生成工具或作者及许可协议。

## 禁忌事项
- 严禁后端、网络调用、统计脚本、结账或支付功能：购买按钮仅为演示锚点，点击后展示行内「并不真实售卖」提示，所有价格均为虚构示例文案。
- 严禁使用任何 CDN 资源：字体通过 Fontsource 本地打包，图标来自 `lucide-react`，照片存放在 `public/images`；严禁热链，严禁使用 Unsplash/Pexels/Pixabay 或占位图服务。
- 生产构建：单条命令即可完成，代码压缩，无 sourcemap，输出目录不得包含 `src/`，使用相对路径（Vite `base: './'`）；将每张照片压缩为 ≤ 350 KB 的 WebP，确保 `dist/` 总大小小于 20 MB。
- 单页结构仅配合锚点导航；必须在 1440×900 与 390×844 分辨率下渲染清晰且控制台零报错，并严格遵循 `prefers-reduced-motion`（金字塔静态全展开，关闭视差与加载缩放，改为纯淡入）。
- 严禁出现真实香氛屋、香水品牌、调香师或香材注册商标：香氛屋、香水名、香调、价格与香评全部虚构，凡涉及名称处均使用 [BRAND]/[PERFUME]。
- 严禁做出任何成分功效、皮肤科认证或留香表现承诺：文案保持诗意与示例诚实——避免「超长留香」「低敏」「纯净配方」等临床或营销宣称，浓度说明须注明为示例。
- 照片仅呈现香水瓶、丝绸与植物静物——严禁出现人物；所有瓶身与小瓶标签均须严格留白（无任何可读文字），全画面无 Logo；若生成图片意外出现人脸或文字，必须替换。
- 严禁出现真实日期或年份：香评不带日期，全站不显示发布或上市日期。
- 严格锁定柔美感官视觉方向：腮红粉底色配丝绸渐变、唯一琥珀金主强调色、鸢尾紫灰辅助色、可可棕文字、Cormorant Garamond 搭配 Josefin Sans、全胶囊与 18px 柔圆角；禁止暗黑模式、禁止霓虹色、禁止硬阴影、界面过渡时长不得短于 300ms。
- 所有文案、标签、示例数据与 alt 文本使用自然流畅的简体中文并集中存放在 `src/content.ts` 中；当 [BRAND]、[PERFUME]、[PRICE_MID] 或 [SET_PRICE] 变更时，需同步重写香调、情绪图注与香评以匹配新产品，避免在香薰蜡烛品牌下残留琥珀香水文案。
- 在项目根目录的 `ASSETS.md` 中完整列出所有第三方文件（两套 Fontsource 字体、lucide 图标、六张照片）：路径、来源、许可协议。

---
— Prompt by VibeFather · https://vibefather.ai/t/perfume-product-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
