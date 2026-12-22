> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动物收容所领养网站

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余所有规范均保持不变。

## 简介
为位于 [CITY]、现有 [PETS] 只待领养小动物的零安乐死收容所 [SHELTER] 打造一个两页式网站。整体须真诚温暖：包含可按物种、年龄、体型筛选的待领养网格、带有生动故事与领养申请表的宠物详情页、清晰说明善款去向的捐赠档位、标注时间投入的志愿者岗位，以及带「示例」标识的统计数据。页面结构：`index.html`、`pet.html?pet=<slug>`（无参数时默认展示第一只宠物）。一切均在浏览器本地运行，不向任何地方提交或扣款。

- 受众：正在考虑领养的家庭与独居人士、周末志愿者，以及被某个小动物故事打动后愿意捐出 $25 的爱心捐赠人。他们通常用手机浏览、被某一只小家伙瞬间击中，希望下一步指引清晰直观。
- 目标：促成领养申请并让数据持续向好。访客在十秒内即可看见小动物与机构理念，两分钟内完成筛选并点开其中一只的故事。
- 语气：温暖、谈起小动物风趣有爱、谈起照护严肃负责。每只毛孩子都有鲜活的性格描写，而非冷冰冰的品种参数表；绝不搞道德绑架或卖惨施压。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/quicksand (OFL-1.1)、@fontsource-variable/nunito-sans (OFL-1.1)
- 构建：`npm run build` → 输出静态文件到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。项目根目录设两个真实 HTML 页面：`index.html`（入口 `src/main-index.tsx`）与 `pet.html`（入口 `src/main-pet.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), pet: resolve(__dirname, 'pet.html') } } }`。严禁将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 配置 Tailwind 3.4，`content: ['./index.html', './pet.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名注册设计规范里的全部色彩（`cream`、`sand`、`card`、`meadow`、`meadow-deep`、`meadow-mist`、`ink`、`bark`、`tangerine`、`tangerine-deep`、`rule`），设置 `fontFamily`：`display: ['Quicksand', 'system-ui', 'sans-serif']`、`sans: ['Nunito Sans Variable', 'system-ui', 'sans-serif']`。将默认 `borderRadius.DEFAULT` 设为 `16px`，并新增 `maxWidth: { container: '1180px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/quicksand/500.css'`、`'@fontsource/quicksand/700.css'` 与 `'@fontsource-variable/nunito-sans'`；两个入口文件均导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（所有文案、宠物、性格标签、捐赠档位、志愿岗位、统计项与图片路径，强类型定义）；`src/lib/brand.ts`（`shelterSlug` 将 [SHELTER] 转为小写并把连续非字母数字字符替换为 `'-'`，`emailDomain` 为去掉连字符的 `shelterSlug + '.org'`）；`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写，键名以 `shelterSlug + ':'` 为前缀）；`src/lib/pet.ts`（解析查询参数 `'pet.html?pet=<slug>'`，返回匹配宠物或默认第一只——绝不显示 404）；`src/lib/filters.ts`（`applyFilters(pets, { species, age, size })`）。
  - 状态管理：`src/store/application.ts` 为轻量外部存储（`useSyncExternalStore`），维护 `{ petSlug, name, email, home, experience, note, sent }`，按 `shelterSlug + ':application:' + petSlug` 持久化到 `localStorage`。
  - `src/components/` 组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 包裹器）、`Eyebrow.tsx`、`Footer.tsx`、`PawGlyph.tsx`（代码绘制 SVG）；首页组件：`Hero.tsx`、`StatsStrip.tsx`、`AdoptGrid.tsx`（`FilterChips.tsx`、`PetCard.tsx`）、`DonateTiers.tsx`、`VolunteerRoles.tsx`、`VisitStrip.tsx`；宠物页组件：`PetHero.tsx`、`StoryBlock.tsx`、`TraitsList.tsx`、`Application.tsx`（`Confirmed.tsx`）、`NextPet.tsx`。由 `src/pages/Home.tsx` 与 `Pet.tsx` 组合渲染，两页共享 `Header` 与 `Footer`。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」中的全部图片下载至 `public/images/`。构建过程本身不发起任何网络拉取。
  - 按「素材」规范创建 `public/favicon.svg`。两个 HTML 文件均配置 `lang="zh-CN"`、`<meta name='theme-color' content='#FBF8F2'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`。标题分别为：`index.html` 为 `<title>[SHELTER] — 在[CITY]领养一位毛孩子</title>`，`pet.html` 为 `<title>领养 — [SHELTER]</title>`（加载后由宠物页将 `document.title` 动态更新为当前宠物名）。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含两个 HTML 文件、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与六张图片，总大小控制在 10 MB 以内。

## 变量
- [SHELTER] — 收容所名称（默认：「暖鼻小站收容所」）。虚构收容所名，用于文字标识、标题、页脚、邮箱（`hello@` + 去连字符的 `shelterSlug` + `.org`）与 `localStorage` 键名。绝不可使用真实收容所或救助机构名称。
- [CITY] — 所在城市（默认：「威斯康星州麦迪逊」）。用于首屏、探访条与页脚。可使用真实城市名，但街道地址必须虚构。
- [PETS] — 待领养宠物数量（默认：「12」）。纯数字表示当前待领养动物总数，驱动首屏文案、网格实时计数与一项统计数据。保持在 8–20 之间（`content.ts` 默认含 12 只；变动时按比例增删名录）。
- [FOCUS] — 主要收容品类（默认：「猫咪与狗狗」）。收容所主要接收的动物类别，驱动首屏导语、筛选默认项与两项统计。以猫狗为主，名录中可包含一只小型毛绒宠物。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/animal-shelter-adoption-website（默认：保留；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效保持如下规范不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 奶油米白 Cream `#FBF8F2` — 两页通用的页面背景色。
- 暖沙色 Sand `#F2EBDD` — 交替区块背景（捐赠、志愿）、悬停填充与标签底色。
- 纯白卡片 Card `#FFFFFF` — 宠物卡片、申请面板、提交确认卡与捐赠档位卡。
- 草甸绿 Meadow `#3F7A52` — 主色：标题强调、主按钮、已选筛选标签与焦点环。
- 深草甸绿 Meadow Deep `#2E5E3E` — 主色悬停态与页脚背景。
- 浅草雾绿 Meadow Mist `#E5EFE5` — 宠物详情点缀、筛选标签填充与性格标签底色。
- 暖炭黑 Ink `#2C2A24` — 标题、正文与图标颜色。
- 树皮棕灰 Bark `#6E675B` — 辅助文本、图注、眉标与筛选标签文字。
- 柑橘橙 Tangerine `#E8833A` — 唯一暖色强调：捐赠按钮、领养费、统计数字、爱心图标与聚焦细节。
- 深柑橘橙 Tangerine Deep `#C96A25` — 柑橘橙悬停与按下状态。
- 浅褐细线 Rule `#E5DCCB` — 1px 细线、卡片边框、输入框边框与分隔线。

### 字体排版
- 展示字体：H1、H2、H3、宠物名字、捐赠金额与文字标识：Quicksand (OFL)，字重 500/700
- 正文与界面：正文、眉标、按钮、表单、图注；统计与费用使用等宽数字：Nunito Sans (OFL)，字重 400/600/700

### 布局与动效
- 间距：8px 基础单位。容器 `max-width: 1180px` 居中，桌面端左右内边距 48px、平板 32px、640px 以下 20px。12 栏网格、列间距 24px。区块纵向内边距：桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶：H1 `clamp(42px, 6.4vw, 80px)` Quicksand 700、行高 1.04；H2 `clamp(28px, 3.8vw, 46px)` Quicksand 700；H3 21px Quicksand 700；宠物名 Quicksand 700 22px；导语 Nunito 400 17.5px / 1.65 90% Ink；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Nunito 700 12px 大写、`letter-spacing: 0.16em` Bark 色，前置手绘爪印图标；图注 13px Bark。按钮：高 50px、Nunito 700 14px，主按钮 Meadow 底配 Card 字，捐赠按钮 Tangerine 底配 Card 字，次按钮 1px Meadow 描边配 Meadow 字。输入框：高 50px、1px Rule 边框、Card 底色、聚焦 Meadow 边框。全局焦点环：2px Meadow 外轮廓偏移 3px。
- 圆角：卡片、按钮、输入框、标签与照片统一 16px，处处圆润友好；999px 仅用于筛选胶囊、标签药丸、统计圆点与爪印圆点。
- 动效：缓动曲线：`--ease-out: cubic-bezier(0.22, 0.61, 0.36, 1)` 用于显现与网格重排；`--ease-io: cubic-bezier(0.65, 0, 0.35, 1)` 用于申请提交切换，温柔自然。
- 动效：`<Reveal>` 包裹的区块从透明度 0、`translateY(14px)` 起始，进入视口 15% 时以 700ms `--ease-out` 落位（Motion `whileInView` 仅触发一次），同级错峰 75ms。
- 动效：首屏照片在 2400ms 内从 1.04 缓缩至 1.0；标题轻升；三枚爪印沿理念文案依次走入（错峰 200ms，减弱动效模式下关闭）。
- 动效：网格筛选卡片使用 Motion `layout` 配合 `AnimatePresence mode='popLayout'`；退场卡片 180ms 淡出，保留卡片 380ms `--ease-io` 滑移；实时计数交叉淡变；无匹配时显示「没有完全吻合的小伙伴——放宽一个条件吧，它们全都很乖。」并附「重置筛选」按钮。
- 动效：宠物卡片悬停上浮 3px、照片微缩至 1.03，单行性格介绍由 Bark 变为 Meadow。
- 动效：宠物详情页故事首行伴随 Meadow 下划线绘制显现；性格标签错峰 40ms；「相处友好」对勾绘制一次。
- 动效：申请表单中预选宠物标签轻脉冲一次；无效提交轻晃 4px 并显示行内提示；提交后以 300ms `--ease-io` 切至确认态——绘制爱心爪印印章缩放落印，显示「已收到领养申请」与「收容所会在两天内回复——通常还会顺手多发几张照片。」
- 动效：统计数字在显现时递增计数一次（600ms）；「（示例）」标注永不动画。
- 动效：捐赠档位卡悬停上浮 2px，柑橘橙金额或对应说明提亮。
- 动效：`.link-draw` 链接在悬停与 `focus-visible` 时用 280ms 生长 1px `currentColor` 下划线。
- 动效：在 `prefers-reduced-motion: reduce` 下移除所有缩放、错峰、数字递增与印章动画，所有元素静止呈现。需在 `index.css` 的 `@media` 与组件内 Motion `useReducedMotion` 中双重生效。
- 图像风格：六张为本模板专属打造的温暖实拍动物摄影，风格高度统一：柔和自然光、奶油与暖灰背景、放松且光线通透的小动物——涵盖肖像、动态与收容所角落；绝不出现人物（无人脸、无人手），无清晰文字或招牌。每张照片均采用 `object-fit: cover` 与「素材」指定的 `object-position`，16px 圆角、无阴影；Cream 背景上的照片加 1px Rule 细边。图注用 Nunito 13px Bark。代码绘制元素包括爪印图标、爱心印章、性格标签、筛选胶囊与 favicon。图标仅用 `lucide-react`，线宽 1.75。

## 页面与区块
### 领养首页 (`index.html`)
1. **内容文件与文案规则** — 下述所有文案均按默认值编写（[SHELTER] = 暖鼻小站收容所，[CITY] = 威斯康星州麦迪逊，[PETS] = 12，[FOCUS] = 猫咪与狗狗）。将所有文案、费用与名录集中写入 `src/content.ts` 并由此渲染；两页共享同一份内容文件。若任一变量变更，请完整改写首屏、全部宠物故事与一句话简介、捐赠档位、志愿岗位、统计项与探访信息，保持具体可信且数量结构不变（12 只宠物：7 只狗、4 只猫、1 只兔；3 档捐赠；4 个志愿岗位；4 项统计）。所有动物、工作人员与统计数字均为虚构，统计项标注「（示例）」。12 只宠物名录（slug · 名字 · 物种 · 年龄 · 体型 · 一句话简介 · 对应图片）：`'biscuit'` 饼干 狗 2y 中型「一只金毛串串，坚信每个路人都是还没来得及闻过的老朋友」`hero-dog`；`'mochi'` 麻薯 猫 3y 小型「圆滚滚的灰色膝头猫，呼噜声像远处施工队」`cat-gray`；`'waffles'` 华夫 狗 5y 大型「自带巴吉度式体面，散步永远按自己的新闻播报速度走」`dog-basset`；`'pickle'` 酸黄瓜 猫 1y 小型「一只橘色小霸王，拥有你必须尊重的袜子收藏馆」`cat-orange`；`'rosa'` 罗莎 狗 7y 中型「全员最爱：沉稳通透，早已看淡别家毛孩子的胡闹」`dog-brindle`；`'turnip'` 小萝卜 兔 2y 小型「垂耳、会用厕所，还会认真评判你的沙拉配菜」`rabbit-lop`；`'gus'` 古斯 狗 4y 大型「拉布拉多大丹串大宝宝，至今没遇上过一扇合心意的门框」`dog-bigpup`；`'sesame'` 芝麻 猫 8y 小型「高龄狸花猫；领养费减半、爱心满分、窗台解说功力一流」`cat-senior`；`'juniper'` 杜松 狗 1y 小型「牧牛犬串幼犬：聪明闲不住，需要一份正经工作和一位搭档」`dog-puppy`；`'olive'` 橄榄 猫 2y 小型「绿眼小黑猫，对你今天发生的所有八卦都兴致勃勃」`cat-black`；`'maple'` 枫糖 狗 3y 中型「拍照会露出真心实意大笑脸的比特串串」`dog-smile`；`'clover'` 三叶草 猫 5y 小型「讲究礼貌距离、按预约时间接受贴贴的三花猫」`cat-calico`。
   布局：无
   动效：无
2. **页头（全站共享）** — 左侧为文字标识：爪印图标 + 「[SHELTER]」（Quicksand 700 18px），下方小字「零安乐死 · [CITY] · 志愿者共建」（10px 大写 Bark），链接 `./index.html`。右侧导航（Nunito 600 14px）：「领养」→ `#adopt`、「捐赠」→ `#donate`、「志愿」→ `#volunteer`、「探访」→ `#visit`，再加一枚小号 Meadow 按钮「申请领养」→ `./pet.html`（默认第一只）。820px 以下仅留文字标识与「捐赠」胶囊。
   布局：吸顶，高 72px，Cream/94% 半透明模糊背景配 Rule 底边框。
3. **首屏主视觉** — 两栏布局。左侧：带爪印眉标「零安乐死收容所 · [CITY]」；H1「十二位小家伙」/「*正想认识你。*」；导语（最大宽 520px）：「[SHELTER] 接纳无家可归的 [FOCUS]，给它们充裕的时间——慢慢康复、学习相处，并亲手挑中属于自己的那个人。没有期限，不找借口，零食管够。」；主按钮「认识小动物们」→ `#adopt`，柑橘橙按钮「捐赠 $25」→ `#donate`；信任要点行：「始终零安乐死」「全员体检并完成疫苗」「随时欢迎退回，绝不追问」。右侧：`hero-dog.webp`（4:3）配图注「饼干，正在应聘占满你整颗心的岗位」。照片列相对文字垂直居中（或采用 4:5 竖构图）；H1 最多占两行；三枚爪印与理念行对齐并排。
   布局：Cream 底色，顶部内边距 104px；左占 6 栏，右占 5 栏偏移 1 栏。
4. **数据条** — 上下细线界定的横带：「1,280」/「开站以来找到新家的毛孩子（示例）」；「96%」/「领养前已完成绝育手术」；「4%」/「退回率——我们随时乐意接它们回家」；「[PETS]」/「今天仍在等待新家」。数字用 Quicksand 700 32px Tangerine 等宽数字，说明用 Nunito 12px Bark。
   布局：通宽横带，上下 Rule 边框，纵向内边距 32px，四等分单元格以细竖线分隔。
5. **待领养动物网格** — 区块 `id='adopt'`。眉标「开放领养」与 H2「十二位新朋友，按你的节奏挑选。」筛选胶囊：物种（全部 · 狗狗 · 猫咪 · 小型毛绒）；年龄（全部 · 2 岁以下 · 2–7 岁 · 7 岁以上高龄）；体型（全部 · 小型 · 中型 · 大型）；右侧实时计数「12 位朋友」。网格：4x3 宠物卡片（照片、名字、一句话简介、年龄/物种/体型标签、Tangerine 领养费——狗狗 $180、猫咪 $90、兔兔 $60、高龄半价），链接至 `./pet.html?pet=<slug>`。空状态遵循动效规范。网格下方附注：「领养费包含体检、疫苗与芯片植入，爱意免费附赠。」用六张照片展示十二只宠物时绝不让人觉得重复：每张卡片采用不同裁切与缩放（全身、近景大头、偏心构图），使同一素材不会像同只动物换名出场，若为同胎兄妹则刻意成对展示并坦诚说明。
   布局：Cream 背景。筛选栏随滚动吸顶于顶栏下方（`top: 72px`，Cream/96% 模糊）。卡片桌面 4 列 20px 间距（1024px 下 2 列，640px 下 1 列）；照片顶部 1:1 方形、16px 圆角。
6. **捐赠档位** — 区块 `id='donate'`。眉标「让灯一直亮着」与 H2「你的每一分善款，都去往这里。」三张档位卡：「$25」—「够一只狗狗吃上一周好饭，或换一根顶棒的磨牙玩具」— Tangerine 按钮「捐赠 $25」；「$100」—「为一只小动物补齐一整套疫苗接种」—「捐赠 $100」；「$250」—「一次绝育手术，外加一顶伊丽莎白圈（它们会原谅你的）」—「捐赠 $250」。下方附注：「本演示站不收取任何费用——真实收容所页面会完成捐赠并开具清晰收据。」附带按月勾选行：「设为每月捐赠——随时可取消，小动物们都会理解。」善款说明用 Ink 正文字色，仅金额使用 Tangerine，并确保白底上的 Tangerine 文字满足无障碍对比度。
   布局：Sand 背景。三列 24px 间距；卡片用 Card 底配 Rule 边框，价格 Quicksand 700 40px Tangerine，按钮 Tangerine 实心填充。
7. **志愿者岗位** — 区块 `id='volunteer'`。眉标「献出一个下午」与 H2「四种加入方式。」岗位卡（图标、名称、频次、一句话）：`Footprints`「遛狗搭档」—「2 小时班次，上午」—「站里最抢手的岗位，也是尾巴摇得最欢的。」；`HeartHandshake`「猫舍陪玩官」—「1 小时班次」—「帮胆小猫咪建立信任，耐心与逗猫棒站里管够。」；`Camera`「拍照日帮手」—「每月周六」—「好照片能帮毛孩子更快回家，负责零食调度与抓拍。」；`Truck`「爱心接送司机」—「随叫随到」—「往返医院与接回新成员，需要一辆车和一颗柔软的心。」下方附注：「岗前培训一小时，含认识全站毛孩子——其实这才是重点。」
   布局：Cream 背景。2x2 网格 20px 间距；卡片用 Card 底，图标置于 44px Meadow Mist 圆角方框中。
8. **探访条与页脚** — `VisitStrip`（`id='visit'`）：Card 面板展示开放时间与路线：「周二至周日 12:00–17:00 · 周一闭馆深度清洁」·「山茱萸巷 2109 号，[CITY]」·「`hello@` + `emailDomain`」·「参观免预约；现场即可递交领养申请。」页脚：Meadow Deep 深绿底色；三栏结构：1）爪印标识 + 「[SHELTER]」下配「零安乐死收容所 · [CITY]」；2）「联系我们」：地址、邮箱、`(608) 555-0162`；3）「快速跳转」：领养、捐赠、志愿、探访锚点。底行：「© [SHELTER]。统计数据为示例内容，摇尾巴全是真的。」
   布局：探访条为两栏 Card；页脚纵向内边距 64px、3 栏布局，底行位于 15% 透明度 Card 细线下方 32px。768px 以下纵向堆叠。

### 宠物详情页 (`pet.html`)
1. **宠物主视觉与故事** — 解析 `?pet=<slug>`；无参数时完整渲染 `biscuit`（标题变为「饼干 — 带我回家」）。两栏布局：左侧为 3:4 大幅照片、名字与标签胶囊（年龄/物种/体型，Tangerine 领养费）；右侧为眉标「认识 [NAME]」、三段鲜活故事（在 `content.ts` 中为全部 12 只撰写原创故事——饼干示例：「饼干刚来时是一只毛发乱得像洗车刷的流浪狗，对汽车毫无概念。三周饱饭加两周耐心之后，它认定人类棒极了，而每一扇门都是发给它的邀请函。」/「它会听懂『坐下』，正在苦练『等待』（有点难），出门最适合配胸背带和一路碎碎念解说。」/「它的理想新家有个小院子、一张能让它占个角的沙发，以及常在家的陪伴。八岁以上小朋友很合适，对猫咪态度未知但它本人很乐观。」）；`TraitsList` 标签：「最爱揉肚皮」「已学会定点如厕」「坐车很乖」「磨牙玩具学者」「相处友好：狗狗、8 岁以上儿童」；主按钮「申请领养 [NAME]」→ `#apply`。
   布局：Cream 背景，顶部内边距 104px；照片占 5 栏，故事占 6 栏偏移 1 栏；性格标签以 Meadow Mist 胶囊自动换行。
2. **领养申请表** — 区块 `id='apply'`。眉标「领养申请」与 H2「真的只要两分钟。」Card 面板：顶部预选宠物胶囊（「正在申请：饼干 — $180 领养费」，可通过小下拉框切换任意宠物）；姓名 + 邮箱；居住环境选择（带院住宅 / 公寓 / 农场 / 其他）；养宠经验选择（「新手铲屎官」/「以前养过宠物」/「老手，放马过来」）；备注文本框（占位符「聊聊你的居住环境、日常作息，以及家里正在等它的两位腿或四条腿成员吧。」）；主按钮「提交申请」，配附注「仅保存在当前浏览器——真实网站会发邮件给收容所，此处不会对外发送。」提交确认态：绘制爱心爪印印章、「已收到领养申请。」「收容所会在两天内回复——通常还会顺手多发几张 [NAME] 强烈要求附上的照片。」以及保留原填写内容的「再申请另一位」按钮。按每只宠物分别持久化到 `localStorage`。
   布局：Sand 背景；面板最大宽 640px、内边距 28px、Rule 边框；下拉框通栏；姓名/邮箱双栏在 560px 以下纵向堆叠。
3. **下一只宠物与安心保障** — `NextPet`：通栏宽幅卡片展示名录中的下一只宠物（末位循环回第一位）：「下一位朋友 — [NAME]」+ 一句话简介 + `ArrowUpRight` → `./pet.html?pet=<next-slug>`。安心保障条：三行带 Meadow 对勾承诺——「每只动物均已完成体检、疫苗与芯片植入」「两周磨合试养期，不合拍绝不勉强」「无论何时，我们终身欢迎毛孩子回家。」
   布局：Cream 背景；`NextPet` 为容器同宽 Card 配 Rule 边框；安心保障条为其下方三栏细线带，内边距 48px。

## 素材
- 图片：为本设计专属制作的模板摄影图（可随模板免费再分发）。使用 `curl -L -o` 逐一下载到 `public/images/`：https://media.vibefather.ai/assets/d4af93fd-65bf-4fd9-8a9b-1fd75cfd748b/hero-dog.webp → `public/images/hero-dog.webp`（首屏、饼干卡片与详情；`object-position: 50% 50%`；Alt「阳光草坪上微笑的金毛串串」）；https://media.vibefather.ai/assets/d4af93fd-65bf-4fd9-8a9b-1fd75cfd748b/cat-gray.webp → `public/images/cat-gray.webp`（麻薯、芝麻；Alt「在温暖窗台打盹的圆润灰猫」）；https://media.vibefather.ai/assets/d4af93fd-65bf-4fd9-8a9b-1fd75cfd748b/dog-basset.webp → `public/images/dog-basset.webp`（华夫、罗莎；Alt「站在草地上的长耳巴吉度犬」）；https://media.vibefather.ai/assets/d4af93fd-65bf-4fd9-8a9b-1fd75cfd748b/cat-orange.webp → `public/images/cat-orange.webp`（酸黄瓜、三叶草；Alt「正在玩逗猫玩具的小橘猫」）；https://media.vibefather.ai/assets/d4af93fd-65bf-4fd9-8a9b-1fd75cfd748b/dog-puppy.webp → `public/images/dog-puppy.webp`（杜松、古斯、枫糖；Alt「在柔软草地上专注坐着的牧牛犬串幼犬」）；https://media.vibefather.ai/assets/d4af93fd-65bf-4fd9-8a9b-1fd75cfd748b/rabbit-lop.webp → `public/images/rabbit-lop.webp`（小萝卜；Alt「坐在毛巾上的奶油色垂耳兔」）。共六个文件。
- 素材清单：在项目根目录编写 `ASSETS.md`，以表格列出路径、来源 URL、作者与许可证——六张摄影图逐行登记（来源 `'media.vibefather.ai, made for this template'`，作者 `'VibeFather'`，许可证 `'Distributed with this template'`），并登记 `@fontsource/quicksand` 与 `@fontsource-variable/nunito-sans`（OFL-1.1）及 `lucide-react`（ISC）。切勿替换为图库照片或包含人物、人脸、人手或清晰标牌的图像。
- 图标：仅使用 `lucide-react`：`Dog`、`Cat`、`Rabbit`、`Footprints`、`HeartHandshake`、`Camera`、`Truck`、`Check`、`ArrowUpRight`、`MapPin`、`Mail`、`Clock`、`Heart`，线宽 1.75、尺寸 16–24px、继承文字色。爪印图标、爱心爪印印章、标签与 favicon 均由代码绘制 SVG。`public/favicon.svg`：`viewBox="0 0 32 32"`，32x32 圆角 `rx="9"` 填充 `#3F7A52`，内绘 Card（`#FFFFFF`）爪印并在上方点缀 Tangerine（`#E8833A`）小爱心。不设其他 Logo，收容所名始终以排版文字呈现，绝不放置真实支付标识。
- 字体：安装 `@fontsource/quicksand` 与 `@fontsource-variable/nunito-sans` 并按配置说明在 `src/fonts.ts` 中导入，由 Vite 将 woff2 文件打包进 `dist/`。
- 代码绘图：爪印图标与眉标符号、爱心爪印印章、性格标签、筛选胶囊与 favicon 均在代码中绘制。除上述六张照片外不使用其他位图、插画或地图瓦片。

## 禁忌事项
- 严禁后端、表单远程提交、任何 API 请求或真实扣款：领养申请与捐赠点击仅在浏览器本地保存或确认（`localStorage`），捐赠区须注明本演示站不收取任何费用。
- 所有站内链接均指向明确文件名（`./index.html`、`./index.html#adopt`、`./pet.html`、`./pet.html?pet=mochi`、`./pet.html#apply`）——绝不使用裸目录路径；不带参数的 `pet.html` 始终展示第一只宠物，绝不报错。
- 全部资源自托管：字体通过 Fontsource，图标使用 npm 包或内联 SVG，图片下载到 `public/images/`。严禁 CDN `<script>` 或 `<link>` 标签、Google Fonts 或统计分析。
- 生产构建须压缩代码、不生成 source map、不将 `src/` 复制到 `dist/`，通过单条 `npm run build` 完成，输出目录 `dist/` 小于 10 MB。
- 严禁使用真实收容所、救助机构、工作人员或真实动物信息；图片不得包含人物、人脸或手部；统计数据须标注示例；全站不放真实支付图标。
- 全站不出现任何日期或年份；宠物年龄以岁数表示（如「2 岁」或 `'2y'`）且不含出生日期；网站绝不显示当天日期。
- 除可选的页脚署名链接外，站内任何位置不得提及 VibeFather 或其他品牌；所有文案均为原创自然表达。
- 严格遵循 `prefers-reduced-motion`：移除缩放、错峰、数字计数与印章动画，筛选网格即时切换，保留颜色与边框悬停反馈。
- 在 1440x900 桌面端与 390x844 移动端下零控制台报错；筛选、胶囊、下拉与申请表单均支持纯键盘操作并带清晰焦点环。
- 文案具体而善意：绝不使用 lorem 占位文本，不搞愧疚感施压；所有费用、性格标签与故事均集中存放在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/animal-shelter-adoption-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
