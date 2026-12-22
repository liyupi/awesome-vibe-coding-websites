> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 播客单集导读页

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余所有规范保持不变。

## 简介
为一期长篇播客单集打造的单页图文交互导读，按章节逐章阅读。默认故事：[BRAND] 第 47 期《[EPISODE_TITLE]》—— [SUBJECT]，讲述一家虚构的家族企业把冰封湖面锯成冰块、将寒意售往整座港城的兴衰往事。整体质感宛如印在暖色纸张上的杂志特稿：五幅水彩插画分别开启五个章节，四张公有领域历史档案照片如贴在剪贴簿上的老照片嵌入正文，十一件编号展品（手写 SVG 数据图表与轻交互微件）承载关键数字，六条提炼出的商业启示可一键收藏至笔记抽屉。侧边吸顶章节目录实时指示阅读进度与对应的播客时间戳，顶栏的「速览 / 精读」开关可隐藏叙事正文，满足只想快速看图表与启示的读者。

- 受众：长篇历史与商业播客听众，希望重温单集脉络、收听前快速预览，或将某一张图表与某条启示分享给朋友。
- 目标：让访客既能在五分钟内速览全局，也能花二十分钟沉浸精读，收藏对自己有启发的方法论，并在合适的时间戳跳回播客收听。
- 语气：温润、好奇而克制精准，宛如一篇上乘的杂志特稿。善用具体数字、年份与人名；多用短平陈述句；杜绝煽情热词、感叹号与 emoji。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/fraunces (OFL-1.1)、@fontsource-variable/source-serif-4 (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)、@fontsource-variable/caveat (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。单页 `index.html`，含锚点区块：`#top`、`#map`、`#ch-1` 至 `#ch-5`、`#recap`、`#credits`。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false }`。不要将 `src/` 复制到 `dist/`。
  - 通过 PostCSS（tailwindcss + autoprefixer）接入 Tailwind 3.4。在 `theme.extend.colors` 中以 kebab-case 添加下方全部色板色值（`paper`、`paper-deep`、`print`、`ink`、`graphite`、`pencil`、`rule`、`indigo`、`glacier`、`ochre`、`rust`、`moss`）。在 `theme.extend.fontFamily` 中添加：`display` `['Fraunces Variable', 'Georgia', 'serif']`、`serif` `['Source Serif 4 Variable', 'Georgia', 'serif']`、`mono` `['IBM Plex Mono', 'ui-monospace', 'monospace']`、`hand` `['Caveat Variable', 'cursive']`。
  - 在 `src/main.tsx` 中统一导入字体一次：`'@fontsource-variable/fraunces/full.css'`、`'@fontsource-variable/fraunces/full-italic.css'`、`'@fontsource-variable/source-serif-4/index.css'`、`'@fontsource-variable/source-serif-4/wght-italic.css'`、`'@fontsource/ibm-plex-mono/400.css'`、`'@fontsource/ibm-plex-mono/500.css'`、`'@fontsource-variable/caveat/index.css'`。
  - 全部文案、章节元数据（编号、标题、起止年份、以秒计的起止时间戳、章节主题色）、图表数据、启示卡片、图片路径、替代文本与鸣谢信息均集中存放于 `src/content.ts`，组件仅从中读取。
  - `src/components/` 目录下包含：`TopBar`、`Hero`、`EpisodeMap`、`ChapterRail`、`Chapter`、`Painting`、`Print`、`PullQuote`、`LessonCard`、`NotesDrawer`、`Recap`、`Credits`、`Footer`、`Watercolor`（导出 `WatercolorDefs`、`Blot`、`WatercolorScene`）以及 `charts/`（`BarChart`、`LineChart`、`UnitChart`、`WindowCard`、`ThicknessGauge`、`CrossingChart`）。所有图表均为手写 SVG，严禁引入图表库。
  - `src/hooks/` 目录下包含：`useActiveChapter`（对五个章节执行 `IntersectionObserver`，`rootMargin: '-35% 0px -60% 0px'`）、`useEpisodeTime`（将当前章节内的滚动比例映射为单集时间戳）、`useNotes`（已收藏启示 ID 存于 `localStorage` 键 `'companion-notes'`）、`useSkim`（布尔值存于 `localStorage` 键 `'companion-skim'`）。
  - `src/index.css` 包含 Tailwind 层声明、纸纹肌理背景、首字下沉与胶带样式、`.skim` 速览隐藏规则，以及禁用过渡与画作视差的 `prefers-reduced-motion` 媒体查询块。
  - 编写 `scripts/fetch-assets.sh`，为「素材」中的每张图片写一行 `curl -fL -o <target> <url>`，运行一次并将下载文件保存在 `public/images/`。网站运行时绝不外链盗图。
  - 预期 `dist/` 体积：6 MB 以内（含自托管 woff2 字体、六幅 webp 水彩画、四张档案 JPEG 照片）。

## 变量
- [BRAND] — 播客节目名（默认："长卷账本"）。本导读所属的播客（或读书会、专栏）名称。用于顶栏文字标、首屏眉标、`<title>`、鸣谢区与页脚。
- [EPISODE_TITLE] — 单集或书目名称（默认："冰封资产"）。作为首屏超大主标题与 `<title>`，以两至四个字（英文两三词）视觉效果最佳。
- [SUBJECT] — 故事主题（默认："哈尔沃森制冰公司的兴起与消融，1856–1934"）。位于主标题下方的一行副题，统筹全篇五章、十一件展品、六条启示与全部配图；若变更此项，需按同等结构重写五章内容、十一件展品与六条启示。
- [HOSTS] — 主播或讲述者（默认："玛伦·奥卡福 & 泰迪·林德奎斯特"）。虚构人名，用于首屏眉标、引文署名与鸣谢区。
- [RUNTIME] — 单集时长（默认："4 小时 12 分"）。展示于首屏眉标。各章时间戳总计与该时长一致（`04:12:00`），若变更时长需按比例重算各章时间戳。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/podcast-episode-companion-page（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图说明，保持相近的篇幅、语气与结构；布局、色彩、字体与动效规范保持不变。
将全部文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块分键组织，便于日后不改动组件即可替换内容。

## 设计规范
### 色彩
- 暖纸白 Paper `#F4EEE2` — 页面主背景，叠覆微弱纸纹肌理
- 深纸米 Paper Deep `#EAE1CF` — 总结回顾带、笔记抽屉、顶栏背景（94% 不透明度）、单集地图面板
- 相纸白 Print `#FBF7EE` — 历史照片相框白边、启示卡片、图表提示框、下期预告卡
- 浓墨蓝黑 Ink `#1F2430` — 标题、主文字、激活态、主按钮填充
- 石墨灰 Graphite `#4A5160` — 正文段落与章节导语
- 铅笔灰 Pencil `#8A8F98` — 图注、坐标轴标签、未激活目录项、鸣谢出处行
- 细线卡其 Rule `#D9CEBA` — 1px 发丝分割线、边框、图表网格线
- 湖靛蓝 Lake Indigo `#2F4B6E` — 主强调色：链接、阅读进度条、主折线、第 5 章主题色
- 冰川蓝 Glacier `#9DB7C9` — 水彩晕染、图表面积填充（35% 不透明度）、第 1 章主题色
- 赭石黄 Ochre `#C8963E` — 启示编号与书签填充、胶带条（28% 不透明度）、笔记计数角标、第 2 章主题色
- 铁锈红 Rust `#B5523B` — 警示与竞品：1890 年价位线、人造冰成本线、关于亏损的手写批注、第 4 章主题色
- 苔藓绿 Moss `#6F7F5A` — 第 3 章主题色及水彩晕染；绝不用于正文文字

### 字体排版
- 展示字体 — 首屏主标题、章节标题、巨型编号、引文、启示论断：Fraunces Variable (OFL)，字重 400/500/600/700
- 正文字体 — 正文、章节导语、图注、侧栏标题：Source Serif 4 Variable (OFL)，字重 400/600
- 等宽字体 — 眉标、时间戳、按钮、图表坐标轴、鸣谢文字：IBM Plex Mono (OFL)，字重 400/500
- 手写字体 — 仅用于图表批注与页边涂鸦：Caveat Variable (OFL)，字重 500/600

### 布局与动效
- 间距：8px 基准网格。页面容器最大宽度 1280px，左右内边距 40px（768px 以下 24px）。正文排布宽度 680px；宽幅插图与图表宽度 880px。桌面端区块间距 128px，移动端 88px；桌面端章节开篇上内边距 160px。正文 Source Serif 19px/1.7（移动端 17px/1.65），段间距 24px。
- 圆角：贴近纸质印刷品，整体方正克制：照片卡片、启示卡与面板 2px；按钮与提示框 6px；仅「速览/精读」胶囊切换器、移动端章节胶囊与笔记计数角标使用 999px 全圆角。
- 动效：元素入场：文字块、老照片、启示卡与图表进入视口 30% 时淡入并上浮 16px，耗时 600ms，缓动 `[0.22, 1, 0.36, 1]`，仅触发一次；列表项错峰 80ms。
- 动效：水彩晕开：每个 `Blot` 进入视口时由 `scale 0.85 → 1` 且不透明度从 0 渐变至设定值，耗时 900ms，仅触发一次。
- 动效：图表绘制（进入视口 40% 时触发一次）：折线路径 `pathLength 0 → 1` 绘制 1.4s（`ease-in-out`）；柱状与方格单元自基线生长 700ms，错峰 60ms；Caveat 手写批注与手绘箭头在数据绘制完毕后登场（箭头路径绘制 500ms，文字淡入 300ms）。
- 动效：画作视差（仅 ≥1024px）：章节水彩画穿过视口过程中，通过 `useScroll + useTransform` 从 `translateY(24px)` 平移至 `translateY(-24px)`。
- 动效：阅读进度条：顶栏底边一条 2px 湖靛蓝细条，`scaleX` 经 `useSpring`（`stiffness 120, damping 30`）绑定页面滚动进度。
- 动效：档案照片常态交替倾斜 `rotate(-1.5deg)` 或 `rotate(1.2deg)`，悬停时 250ms 内摆正至 `0deg`、上浮 `translateY(-4px)` 并加深投影。
- 动效：切换当前章节时，顶栏章节标题与侧栏时间戳以 200ms 完成交叉淡入淡出（透明度 + 6px 纵向位移）。
- 动效：笔记抽屉自右侧滑入（`x: 100% → 0`），耗时 320ms `ease-out`，覆于 30% Ink 遮罩之上；移动端改为底部抽屉自 `y: 100%` 升起。收藏启示时计数角标弹跳（`scale 1 → 1.25 → 1`，300ms）。
- 动效：`prefers-reduced-motion`：关闭所有浮现、晕开、视差与路径绘制动画；图表直接完整呈现；抽屉直接显现不滑动。
- 图像与视觉：三层视觉媒介，绝不在同一画框内混杂。(1) 六幅水彩插画（首屏 + 五章各一幅）使用 `mix-blend-mode: multiply` 让画纸白底自然融入暖纸页面，并用羽化遮罩 `mask-image: radial-gradient(ellipse 75% 72% at 50% 50%, #000 60%, transparent 100%)` 柔化边缘。(2) 四张公有领域档案照片呈现为剪贴簿老照片：Print 色相框边框（上左右 10px，底部 36px 留白），照片应用 `filter: grayscale(1) sepia(0.3) contrast(1.05)`，顶部两角斜贴两段赭石黄胶带（72×22px，旋转 ±6°，28% 不透明度，通过 `clip-path` 做出锯齿撕边），投影 `0 14px 24px -14px rgba(31,36,48,0.35)`。(3) 代码绘制的水彩晕斑（`Blot` 组件），垫于章节编号、引文、首屏大标题与图表之后。整页背景叠加一层纸纹肌理：内联 SVG data-URI，内含 `feTurbulence`（`baseFrequency 0.9, numOctaves 2`），不透明度 5%，240px 平铺于 Paper 背景色之上。

## 页面与区块
### [EPISODE_TITLE] —— [BRAND] 单集导读（`/index.html`）
1. **页面头部与共享图形组件** — `<title>[EPISODE_TITLE] — [BRAND] 单集导读</title>`，`lang="zh-CN"`，`theme-color #F4EEE2`。Favicon `public/favicon.svg`：32×32 不规则赭石黄水彩斑点（`#C8963E` 85% 不透明度）配向左上方偏移 2px 的 2px 湖靛蓝圆环，这一原创印记同时以 22px 尺寸复用于顶栏与页脚。`WatercolorDefs` 在 `<body>` 顶部渲染一次，作为隐藏 SVG 提供三个滤镜：`#wc-bleed`（`feTurbulence fractalNoise baseFrequency 0.011, numOctaves 3, seed 7` → `feDisplacementMap scale 26` → `feGaussianBlur 0.6`）、`#wc-soft`（相同噪点，位移 `scale 10`）以及 `#wc-edge`（`feMorphology erode 1` 后 `composite 'out'` 形成水彩干涸后的细深边缘）。`Blot({color, size, seed, opacity=0.5})` 绘制 48 点闭合路径，极半径 `r(θ) = R·(1 + 0.08·sin(3θ+seed) + 0.05·sin(5θ+2·seed) + 0.03·sin(9θ+3·seed))`，经 `#wc-bleed` 填充底色，再叠加一层缩放 0.82、偏移 `(6px, −4px)`、70% 不透明度的水彩层，外加一层 1.5px 描边、25% 不透明度经 `#wc-edge` 处理的水渍收边。相同 `seed` 始终生成完全一致的形状。
   布局：单个 `<main>` 按顺序包裹：首屏、单集脉络图、章节主体（侧栏目录 + 五个章节）、总结回顾、鸣谢出处，其后为页脚。开启速览模式时向 `<main>` 添加 `skim` 类；所有标记 `data-skim="hide"` 的元素在该模式下设为 `display: none`。
2. **吸顶顶栏 Top bar (sticky)** — 左侧：22px 水彩印记、`[BRAND]`（Fraunces 600 18px Ink）与 `「单集导读 COMPANION」`（IBM Plex Mono 500 11px Pencil，字距 `0.12em`）。中部（≥1024px，仅在 `#ch-1` 滚至视口顶部后显现）：当前章节，如 `「第 2 章 — 木屑才是真正的商业模式」`（Source Serif italic 15px Graphite）。右侧：「精读 / 速览」胶囊分段切换器（两个按钮「精读 Read」与「速览 Skim」，等宽 500 12px 大写；激活段 Ink 填充配 Paper 字色，未激活透明底配 Graphite 字色；1px Rule 描边；高 32px）以及「笔记」按钮（Lucide `BookmarkCheck` 16px + 「笔记」等宽 12px + 18px 赭石黄圆形计数角标配 Ink 字色，数量为 0 时隐藏）。
   布局：`position: sticky; top: 0; z-index: 40`，全宽、高 60px；内层 1280px 容器水平两端对齐居中。背景为 Paper Deep 94% 不透明度；向下滚动超过 40px 后底部浮现 1px Rule 细线。2px 进度条贴合在顶栏最底边。视口小于 1024px 时，一旦 `#ch-1` 滚至顶部即在顶栏下浮现第二条 44px 吸顶栏（同背景）：横向可滚动的五枚胶囊 `01`–`05`（等宽 500 13px、36×28px、圆角 999px），后接截断显示的当前章节名（Source Serif italic 14px）；激活胶囊以该章主题色 60% 填充配 Ink 文字。480px 以下隐藏「笔记」文字，仅留图标与角标。
   动效：进度条 `scaleX` 通过 `useSpring` 跟随页面滚动；章节标题切换时 200ms 交叉淡入淡出。
3. **首屏 Hero** — 眉标（等宽 500 12px Pencil 大写，字距 `0.12em`）：`「第 47 期 · [RUNTIME] · 主播 [HOSTS]」`。H1 `「[EPISODE_TITLE]」`（默认「冰封资产」）使用 Fraunces 600，`font-variation-settings: 'opsz' 144, 'SOFT' 50`，字号 `clamp(64px, 10vw, 136px)`，行高 `0.92`，字距 `-0.02em`，Ink 色。下方副题（Fraunces italic 400 28px Graphite）：`「[SUBJECT]」`（默认「哈尔沃森制冰公司的兴起与消融，1856–1934」）。导语（Source Serif 21px/1.6 Graphite，最大宽 560px）：`「整整 79 个冬天，一家家族企业把封冻的湖面锯成方冰，把寒意卖给整座城市。这是我们四小时长篇单集的图文导读：五个章节、十一件数据展品，以及六条可以带回日常工作的商业启示。」` 操作按钮：主按钮「从第一章开始阅读」（Ink 填充、Paper 文字、等宽 500 13px 大写、字距 `0.08em`、高 48px、左右内边距 22px、圆角 6px、配 Lucide `ArrowDown` 16px，锚点 `#ch-1`）；次按钮「直达六条核心启示」（1px Ink 描边、Ink 文字、同尺寸，锚点 `#recap`）。首屏水彩画：`/images/watercolor/hero-lake.webp`，图注（等宽 11px Pencil）：`「破晓时分的瓦尔登湖，冰上采冰季的清晨。」` 四栏核心数据行，每栏数字用 Fraunces 600 44px Ink、说明用 Source Serif 15px Graphite：`「79」` — `「在瓦尔登湖连续采冰的冬季」`；`「134,000」` — `「1906 年巅峰期的单季采冰吨数」`；`「31,400」` — `「1898 年马车配送覆盖的家庭厨房」`；`「$6.40」` — `「1890 年盛夏每吨天然冰的市价」`。
   布局：`id="top"`。桌面端内边距 `96px 0 72px`，移动端 `56px 0 48px`。桌面端 12 列网格，间距 32px：文字占第 1–6 列，水彩画跨第 6–12 列并下沉 40px，与文字区微微叠交（层级位于文字下方）。H1 背后垫一块 520px 冰川蓝 `Blot`（`seed 3, opacity 0.45`），向左偏 `-80px`、向上偏 `-40px`。移动端单列排布，按钮下方铺开全出血水彩画。数据行位于其下 72px 处，占满容器宽度，四等分列间以 1px Rule 竖线分隔，内边距 24px；768px 以下转为 2×2 网格配横竖细线。
   动效：H1、副题、导语、按钮依次浮现（错峰 80ms）。冰川蓝水彩斑先晕开，水彩画 900ms 淡入并从 `scale 1.02 → 1` 收拢。四组数据进入视口后在 1.2s 内从 0 递增至目标值（`ease-out`，保留千分位逗号与 `$` 符号）。
4. **单集脉络图 Episode map** — 眉标（等宽）：`「单集脉络一览 · 5 个章节 · 04:12:00」`。H2（Fraunces 600 40px）：`「七十九个冬天，浓缩于五章」`。一条涵盖 1856–1934 年的时间轴（每 10 年一个刻度，等宽 11px），五个章节以色块水彩条（填充章节色 45% 经 `#wc-soft` 滤镜）排布，奇数章居上行、偶数章居下行，确保重叠年份依然清晰可读，每条标注序号与章名（Source Serif 600 14px）：`01`「自生自长的庄稼」1856–1871（冰川蓝 Glacier）；`02`「木屑才是商业模式」1872–1888（赭石黄 Ochre）；`03`「五十磅，窗前挂牌」1880–1898（苔藓绿 Moss）；`04`「从未降临的寒冬」1889–1890（铁锈红 Rust，视觉宽度至少 48px）；`05`「地下室里的机器」1901–1934（湖靛蓝 Lake Indigo）。下方紧跟一条 `0:00:00–4:12:00` 单集时长条，按比例分为五段同色区块，下方以等宽 11px 标注各段起始时间：`00:00:00`、`00:41:20`、`01:29:05`、`02:14:40`、`02:58:15`，末尾标注 `04:12:00`。第 4 章色块旁加 Caveat 600 22px 铁锈红手写批注与手绘箭头：`「一个暖冬」`。
   布局：`id="map"`。容器内全宽 Paper Deep 面板，圆角 2px，内边距 40px，1px Rule 边框。时间轴 SVG 使用 `viewBox="0 0 1200 180"`、`width: 100%`。768px 以下替换为五条纵向列表行（每行高 64px，Rule 分割线）：40px 章节色 `Blot` 上叠 Fraunces 600 20px 序号、Source Serif 600 17px 章名、等宽 12px Pencil 年份与时间段，以及右侧 Lucide `ChevronRight` 16px。
   动效：水彩条自左向右错峰 120ms 晕开。悬停任意年份条或时长段时，对应两者同时提亮至 70% 不透明度并在指针旁浮现时间区间；点击任一区域平滑滚至对应章节（减弱动效下直接跳转）。
5. **章节通用结构与侧边目录栏** — 五个章节均按以下顺序组织：(a) 开篇头 — 等宽 500 12px Pencil 大写眉标，如 `「第 1 章 · 00:00:00–00:41:20 · 1856–1871」`；大号序号 `01`（Fraunces italic 600 160px，移动端 96px，章节主题色）压在 260px 同色 `Blot`（`opacity 0.4`）之上；H2 标题（Fraunces 600 56px/1.02，移动端 36px，Ink 色）；导语（Source Serif italic 21px Graphite）；(b) 章节水彩画；(c) 叙事正文段落（`data-skim="hide"`），首段带首字下沉：`::first-letter` 使用 Fraunces 600、4.4em、左浮动、行高 0.85、`margin: 6px 10px 0 0`、章节主题色；(d) 摘录引文（`data-skim="hide"`）；(e) 本章展品（图表、微件、档案照片）；(f) 启示卡片。速览模式下，导语下方出现等宽 12px Pencil 提示：「当前为速览模式 —— 已隐藏叙事正文。」后接带下划线的「阅读本章正文」按钮，点击切回精读模式并保持当前章节在视口内。侧栏目录内容：顶部标签 `「章节目录」`（等宽 500 11px Pencil）；五项章节入口，含序号（Fraunces 600 20px）、标题（Source Serif 15px/1.35）与时间段（等宽 11px）；下方以分割线隔出 `「当前对应单集进度」`（等宽 11px Pencil），显示实时时间戳如 `01:24:10`（等宽 500 22px Ink）与 `/ 04:12:00`（等宽 13px Pencil）。摘录引文：Fraunces italic 400 32px/1.3（移动端 26px）Ink 色，最大宽 620px，左内边距 40px，左上角置于小水彩斑之上的 120px Fraunces 600 章节色（60% 不透明度）左引号，署名用等宽 12px Pencil，如 `「— 泰迪·林德奎斯特 · 00:18:42」`。启示卡片：Print 填充、1px Rule 边框、圆角 2px、内边距 `28px 32px`、最大宽 680px、微倾 `rotate(0.4deg)`，顶边居中贴一段赭石黄胶带；左上角 `「启示 1」`（等宽 500 12px Ochre）与压在 120px 赭石黄 `Blot` 上的 Fraunces italic 600 64px 编号；核心论断 Fraunces 500 26px/1.25 Ink；一句阐释 Source Serif 17px Graphite；右上角收藏开关（Lucide `Bookmark` 20px，收藏后切换为赭石黄实心 `BookmarkCheck`，含 `aria-pressed` 与 `aria-label="收藏本条启示到笔记"`）。通用图表规范：全部为手写响应式 SVG（固定 `viewBox`、`width: 100%`）；坐标轴标签与刻度采用 IBM Plex Mono 11px Pencil；网格线为 1px Rule 虚线（`3 3`）；折线 2.25px 圆角端点与拐点；面积与柱状填充应用 `#wc-soft` 柔和水彩滤镜；图表标题采用 Source Serif 4 600 17px Ink，上方等宽展品编号（如 `「展品 1.2」`）；鼠标悬停（或触屏点击）吸附至最近数据点并弹出提示卡（Print 底、1px Rule 边框、6px 圆角、等宽 12px，上行年份、下行 Ink 500 数值）。
   布局：1024px 以下不渲染侧边栏（由顶栏章节胶囊替代）。1024px 及以上为两列 CSS 网格：`220px minmax(0, 1fr)`，列距 64px。侧栏 `<aside>` 吸顶 `top: 96px`；当前激活章节呈 Ink 字色、左侧 3px 章节色竖条，下方一条 2px 进度线按本章阅读比例从 0–100% 填充；未激活项为 Pencil 色，悬停变 Graphite；点击滚动至对应章节。右侧内容列内正文居中宽 680px，水彩画、图表与档案照片可延展至 880px 宽。每个章节为 `<section id="ch-N">`，上内边距 160px（移动端 96px），内容列顶边加 1px Rule 分割线。实时时间戳按 `start + (end − start) × progress` 计算，`progress` 为视口中心穿过当前章节的进度（限 `0–1`）。
   动效：编号水彩斑先晕开，随后数字淡入；桌面端画作随滚动视差移动；段落与展品逐一入场。
6. **第 1 章 — 自生自长的庄稼** — 眉标 `「第 1 章 · 00:00:00–00:41:20 · 1856–1871」`。主题色：冰川蓝 Glacier。导语：`「安德斯·哈尔沃森发现，每年一月瓦尔登湖都会长出一茬免费的收成。难的是，如何让人们愿意为此掏钱。」` 水彩画 `/images/watercolor/ch1-lake-grid.webp`，图注：`「瓦尔登湖北岸，切好待运的冰块整齐码在冰面上。」` 第 1 段：`「1856 年冬天，定居在科尔德布鲁克的造船木匠安德斯·哈尔沃森，借来一把横切锯和一架雪橇，独自走上了瓦尔登湖面。冰层厚达 19 英寸，清澈得能透过它读报。到三月开冻前，他和四位邻居合力采下 1,200 吨冰，堆在北岸的松枝底下。」` 第 2 段：`「真正棘手的是卖出去。下游 40 英里外埃勒里港的鱼贩们早已习惯用盐腌鱼，根本不觉得需要改变。哈尔沃森连夜把头十吨冰运到港口免费送出，让清晨开市的鲜鱼依旧透凉，随后才对下一百吨开口报价。到 1871 年，他的年采冰量跃升至 31,000 吨，建起三座冰库，冬季雇工达到 64 人。」` 引文：`「没人播种，也没人浇水。湖面每年自己长出一茬庄稼，唯一的问题是谁肯扛起锯子走上去。」— 泰迪·林德奎斯特 · 00:18:42`。展品 1.1（档案照片，`rotate(-1.5deg)`）：`/images/archive/ice-sawing.jpg`，图注：`「展品 1.1 — 锯开冰块。马拉冰犁先在湖面划出网格，最后几英寸由人工手锯锯断。」` 来源：`「摄影：Brown Bros.，1914 年。公有领域。」` 展品 1.2，柱状图 `BarChart`「历年冬季采冰量（吨），1856–1871」：1856 年 1,200；1858 年 2,900；1860 年 5,400；1863 年 8,800；1866 年 14,500；1869 年 22,000；1871 年 31,000。柱体以冰川蓝经 `#wc-soft` 填充，顶端配 1.5px 湖靛蓝描边；y 轴 `0–35,000`，每 10,000 一刻度（标注 `10k`）。湖靛蓝 Caveat 手写批注配箭头指向 1866 年柱体：`「通往埃勒里港的铁路支线通车」`。启示 1：`「免费的原料不是护城河。真正的壁垒在于采收之后你所做的一切。」` 阐释：`「任何人拿把锯子都能去瓦尔登湖切冰。哈尔沃森胜在比所有人都早一步，把保鲜的冷鱼送进了早市。」`
   布局：开篇头、水彩画（880px，4:3）、两段正文、摘录引文、展品 1.1 档案照片（640px 宽，桌面端左偏 40px）、展品 1.2 图表（880px，`viewBox="0 0 880 360"`）、启示卡片。
   动效：柱体自基线生长并错峰 60ms；最后一根柱子到位后绘制批注箭头。
7. **第 2 章 — 木屑才是真正的商业模式** — 眉标 `「第 2 章 · 00:41:20–01:29:05 · 1872–1888」`。主题色：赭石黄 Ochre。导语：`「公司真正出售的商品其实是时间：从二月到八月，究竟能保住多少吨冰不化。」` 水彩画 `/images/watercolor/ch2-icehouse.webp`，图注：`「四号冰库与其提升机，码头边一艘纵帆船正在装货。」` 第 1 段：`「冰终究会融化。最初露天堆放时，哈尔沃森每采一百吨，入夏前就会化掉 61 吨。此后的每一座新冰库，本质上都是围绕墙体展开的工程较量：从木板棚，到中间填满科尔德布鲁克锯木厂八英寸厚木屑的双层夹墙，再到 1879 年落成的四号冰库——长达 180 英尺，带空气夹层、条板滤水地板与蒸汽提升机。」` 第 2 段：`「四号冰库的百吨损耗降到了仅 9 吨。同样一冬采下的冰，如今可交付的吨数翻了一倍不止，而且能稳稳存到价格最高的八月再卖。到 1886 年，公司拥有七座总库容 96,000 吨的冰库，并包租纵帆船，在塞满木屑的货舱里将冰块一路运往南方。」` 引文：`「外人以为他们在做卖冰生意。其实他们做的是仓储生意，而木屑就是核心技术。」— 玛伦·奥卡福 · 00:57:10`。展品 2.1，方格单元图 `UnitChart`「每采 100 吨冰，有多少吨送到了客户手中」：四段式按钮切换（等宽 12px）：「露天堆放，1856」`39`、「木板棚，1860」`61`、「双层墙 + 木屑，1868」`82`、「四号冰库，1879」`91`。左侧为 10×10 共 100 格方阵（每格 22px 间距 6px，移动端 18px）：送达吨数为轮廓清晰的冰块方格（1.5px 湖靛蓝描边配浅冰川蓝填充），融化吨数为经 `#wc-bleed` 滤镜处理的 25% 冰川蓝水洼。右侧（移动端下方）以 Fraunces 600 72px Ink 显示送达吨数、等宽标注「吨成功送达」，附一行 Source Serif 16px 说明（如四号冰库：「入夏至八月前仅融化 9 吨。」）。默认选中「露天堆放」。展品 2.2（档案照片，`rotate(1.2deg)`）：`/images/archive/ice-elevator.jpg`，图注：`「展品 2.2 — 冰块顺水道漂至提升机底部，被源源不断运上冰库高层。」` 来源：`「摄影：Brown Bros.，1914 年。公有领域。」` 启示 2：`「储存本身就是产品。将融损从 61% 压到 9%，让每一个冬天的价值翻倍有余。」` 阐释：`「湖面赐给每家竞争对手的冰并无二致，唯有墙体决定了八月时你手里还有多少货可卖。」`
   布局：开篇头、水彩画、两段正文、摘录引文、展品 2.1（880px 宽，桌面端左网格右读数 `1fr/260px` 分栏，768px 以下堆叠）、展品 2.2 档案照片（640px 宽，桌面端右偏 40px）、启示卡片。
   动效：切换存储方式时，100 个方格按阅读顺序以 6ms 错峰变形：由送达转为融化的格子在 200ms 内晕散为水洼，反之则重新锐利成形；大号数字在 400ms 内平滑插值过渡。
8. **第 3 章 — 五十磅，窗前挂牌** — 眉标 `「第 3 章 · 01:29:05–02:14:40 · 1880–1898」`。主题色：苔藓绿 Moss。导语：`「送冰上门把一门看天吃饭的季节性批发买卖，变成了 31,400 户厨房的每日习惯。」` 水彩画 `/images/watercolor/ch3-route.webp`，图注：`「清晨七点前，一辆送冰马车停在埃勒里港坦纳街边。」` 第 1 段：`「1880 年，哈尔沃森购入六辆马车，在埃勒里港开辟了居民配送路线。制胜巧思是一张四边分别印着 25、50、75、100 的方形厚纸卡：哪户人家要多少磅冰，就把那个数字朝上摆在前窗玻璃后。车夫坐在车座上扫一眼街道就能记清订单，连门都不用敲。」` 第 2 段：`「家用冰柜越来越便宜，配送路线随之滚雪球般壮大。到 1898 年，公司已有 212 辆马车、31,400 户签约家庭，城里几乎每家肉铺都签了长期供冰单。批发让公司做大，而那张窗前挂牌让它融入了整座城市的清晨。」` 引文：`「它本质上就是今天的订阅制。你不必每天决定要不要买冰，只要把卡片留在窗台上就行。」— 泰迪·林德奎斯特 · 01:48:30`。展品 3.1，互动窗卡 `WindowCard`「转动订冰卡」：240px 正方形纸卡（Print 填充、2px 湖靛蓝边框、圆角 2px），四条边朝外各印 Fraunces 600 28px 数字 `25`、`50`、`75`、`100`；配「向左转」「向右转」两个按钮（Lucide `RotateCcw` / `RotateCw` 16px，等宽 12px），点击卡片本身亦可旋转 90°。朝上的数字即为当日订单，旁侧读数实时切换：`25 磅` — `「1898 年售价 5 美分 · 够两口之家用一天」`；`50 磅` — `「9 美分 · 够五口之家用两天」`；`75 磅` — `「13 美分 · 街角杂货铺的冷柜」`；`100 磅` — `「16 美分 · 肉铺的每日大块冰」`。默认 `50` 朝上。展品 3.2，折线图 `LineChart`「配送路线覆盖家庭数，1880–1898」：1880 年 2,100；1883 年 4,600；1886 年 9,800；1889 年 15,300；1892 年 20,700；1895 年 26,100；1898 年 31,400。湖靛蓝折线配 5px Print 填充湖靛蓝描边圆点，下方叠 30% 苔藓绿水彩面积晕染；y 轴 `0–35,000`。苔藓绿 Caveat 批注：`「1882 年印制窗前挂牌」`。展品 3.3（档案照片，`rotate(-1.5deg)`）：`/images/archive/ice-tools.jpg`，图注：`「展品 3.3 — 随车工具：冰钳、冰锯、冰凿，以及每位送冰员标配的弹簧秤。」` 来源：`「摄影：Brown Bros.，1914 年。公有领域。」` 启示 3：`「让复购毫不费力。窗前一张小卡片，胜过任何推销员。」` 阐释：`「十八年间配送客户翻了十五倍，全程未做过一次上门硬推销。」`
   布局：开篇头、水彩画、两段正文、摘录引文、展品 3.1（880px Paper Deep 面板，左卡右读数，移动端堆叠）、展品 3.2 图表（880px，`viewBox="0 0 880 340"`）、展品 3.3 档案照片（600px 宽左偏）、启示卡片。
   动效：纸卡旋转使用弹簧物理效果（`stiffness 220, damping 22`），右侧读数 200ms 交叉淡换；折线先绘制，随后数据点以 40ms 错峰弹出。
9. **第 4 章 — 从未降临的寒冬** — 眉标 `「第 4 章 · 02:14:40–02:58:15 · 1889–1890」`。主题色：铁锈红 Rust。导语：`「瓦尔登湖的冰层始终没能超过六英寸。那家专卖确定性的公司，手里第一次没了确定性可卖。」` 水彩画 `/images/watercolor/ch4-thaw.webp`，图注：`「1890 年一月仍未封冻的湖面，与门扉敞开的空冰库。」` 第 1 段：`「1889 年十二月异常温和，次年一月更暖。工人们守在岸边，湖冰却始终到不了马队安全通行的十二英寸厚度。最终整个冬季仅采到 31,000 吨，远低于前一年的 96,000 吨，而且大多又薄又浑浊。」` 第 2 段：`「此前哈尔沃森已按每吨 $2.10 签下远期合同。到了六月，现货市场飙升至每吨 $6.40。公司咬牙履约了每一份家庭与医院的订单，亏本从北方调运高价冰，年底背上了 $41,000 的债务。也是这一年，他们建起了足以囤下两年用冰量的八号冰库——这是行业里第一座有意识修建的战略储备库。」` 引文：`「每一门生意都有它的气候周期，而他们的周期，就是字面意义上的天气。」— 玛伦·奥卡福 · 02:31:05`。展品 4.1，折线图 `LineChart`「埃勒里港每吨批发价，1889 年 10 月 – 1890 年 9 月」（逐月，x 轴 `'10月'` … `'9月'`）：`2.10, 2.10, 2.35, 3.20, 4.60, 5.40, 5.90, 6.20, 6.40, 6.40, 5.80, 4.70`。铁锈红折线；在 `2.10` 处画一条湖靛蓝虚线，等宽 11px 标注「合同锁定价」；两线之间以 20% 铁锈红经 `#wc-soft` 填充亏损面积；y 轴 `$0–$7`。铁锈红 Caveat 批注：六月峰值处带箭头注「合同价的三倍」，阴影区内注「每履约一吨都在亏损」。展品 4.2，冰厚标尺 `ThicknessGauge`「那个冬天冰到底结了多厚」：一把 0–20 英寸纵向标尺（每 5 英寸主刻度、每 1 英寸次刻度，等宽 11px），仿造木质折尺风格（Paper Deep 底配 Ink 刻度），设三条水平延长标记与说明：`19 英寸` — `「1856 年首次采冰厚度」`（冰川蓝）；`12 英寸` — `「马车队安全通行线」`（Ink 虚线）；`6 英寸` — `「1890 年一月最厚纪录」`（铁锈红）。标尺从 0 至 6 英寸填充冰川蓝水彩晕染。右侧以 SVG 绘制两摞等距透视冰块对比：`「1889 年 · 96,000 吨」`（十块冰）与 `「1890 年 · 31,000 吨」`（三块冰），标签用等宽体。启示 4：`「如果供给取决于老天爷的脸色，库存储备就不是浪费，而是战略。」` 阐释：`「多存一整个冬天的冰，在寻常年份里像是多余开销；在非常年份里，它就是整家公司的命脉。」`
   布局：开篇头、水彩画、两段正文、摘录引文、展品 4.1（880px，`viewBox="0 0 880 360"`）、展品 4.2（880px 两栏面板，左标尺 220px、右冰块对比，移动端堆叠）、启示卡片。本章不放历史档案照片。
   动效：价格折线 1.4s 绘制完毕后，亏损阴影区 500ms 淡入。标尺水彩在 900ms 内自 0 升至 6 英寸；冰块自上方 12px 处以 70ms 错峰落位。
10. **第 5 章 — 地下室里的机器** — 眉标 `「第 5 章 · 02:58:15–04:12:00 · 1901–1934」`。主题色：湖靛蓝 Lake Indigo。导语：`「人造冰起初贵得离谱，后来不再昂贵。公司却花了十年争辩冰有多纯净，而非价格与稳定。」` 水彩画 `/images/watercolor/ch5-plant.webp`，图注：`「暮色中的埃勒里港制冰厂，湖对岸是老旧的木冰库。」` 第 1 段：`「1901 年，埃勒里港第一家机制冰厂开业：一间红砖厂房里装了氨压缩机和一排排钢制冰模，两天就能冻出 300 磅大冰块。起初它的成本高于天然湖冰。哈尔沃森大打广告宣扬“冬天亲手造出的天然冰”，却无视了工厂真正的优势：无论暖冬寒冬，它交付的冰块分毫不差。」` 第 2 段：`「1911 年，机制冰成本正式跌破天然湖冰，并一路下行。湖面年采冰量从 1906 年的 134,000 吨萎缩至 1934 年的 3,800 吨——那是工人们最后一次走上瓦尔登湖。公司最终活了下来，靠的是把那批保温极佳的老冰库改租为苹果与黄油冷库。直到 1952 年，八号冰库依然在收租。」` 引文：`「他们坐拥全州最好的仓库，却花了整整十年去捍卫那片湖。」— 泰迪·林德奎斯特 · 03:41:20`。展品 5.1，交汇趋势图 `CrossingChart`「每吨交付成本：天然湖冰 vs. 机制厂冰，1895–1930」，附年份滑块。湖冰（湖靛蓝线）：1895 年 `1.90`；1900 年 `2.05`；1905 年 `2.20`；1910 年 `2.45`；1915 年 `2.80`；1920 年 `3.40`；1925 年 `3.70`；1930 年 `3.95`。厂冰（铁锈红线）：1895 年 `4.60`；1900 年 `3.70`；1905 年 `3.05`；1910 年 `2.55`；1915 年 `2.20`；1920 年 `2.05`；1925 年 `1.85`；1930 年 `1.70`。节点之间线性插值。图表下方配有 `range` 滑块（`1895–1930`，步长 `1`，样式为 2px Rule 轨道配 16px Ink 圆形滑块，默认 `1915`），拖动时驱动一条纵向 Ink 细线扫过图表，上方等宽 13px 读数同步更新为 `「1915 · 湖冰 $2.80 · 厂冰 $2.20」`（配双色圆点）。1911 年交汇点以 10px 赭石黄圆环标出，旁附赭石黄 Caveat 批注：`「1911 年，成本线交叉」`。右端直接标注等宽 12px 线名：「天然湖冰」与「机制厂冰」。直接在图表区域内拖拽同样可控制滑块。展品 5.2（档案照片，`rotate(1.2deg)`）：`/images/archive/ice-factory.jpg`，图注：`「展品 5.2 — 制冰厂剖面版画：右侧压缩机，中部冷冻槽，左侧储冰间。」` 来源：`「版画，《大众科学月刊》第 39 卷，1891 年。公有领域。」` 启示 5：`「面对一个更稳定且越来越便宜的新对手，不要只顾着争论品质。先追平可靠性。」` 阐释：`「顾客从未要求过更纯净的冰，他们要的是八月也能准时送到的冰。」` 启示 6：`「核心资产的寿命，往往长于原有产品。」` 阐释：`「在最后一次采冰结束十八年后，那些老冰库依然在源源不断地收取租金。」`
    布局：开篇头、水彩画、两段正文、摘录引文、展品 5.1（880px，`viewBox="0 0 880 380"`，滑块宽度与绘图区对齐并紧贴 x 轴下方）、展品 5.2 档案照片（640px 右偏），随后启示 5 与启示 6 并排置于 880px 双列网格中（间距 24px，768px 以下堆叠）。
    动效：两条折线同步用 1.4s 绘制，完成后 1911 年交汇环以轻弹效果从 0 缩放显现；滑块参考线零延迟紧跟输入。
11. **全篇总结 Recap** — 眉标等宽 `「全篇回顾」`。H2（Fraunces 600 64px，移动端 40px）：`「七十九个冬天的六条启示」`。副标题（Source Serif 19px Graphite）：`「把打动你的几条存下来，它们会一直保存在本机笔记里。」` 六张摘要卡片，每条启示一张：赭石黄编号（Fraunces italic 600 44px）、核心论断（Fraunces 500 21px/1.3 Ink）、湖靛蓝等宽 12px 链接「源自第 N 章 →」（点击滚至对应章节），以及与正文卡片状态实时同步的书签按钮。下方为「完整兴衰曲线」—— 880px 全宽折线图 `LineChart`「历年冬季采冰总量，1856–1934」：1856 年 1,200；1861 年 6,500；1866 年 14,500；1871 年 31,000；1876 年 52,000；1881 年 74,000；1886 年 96,000；1889 年 96,000；1890 年 31,000；1896 年 118,000；1901 年 127,000；1906 年 134,000；1911 年 121,000；1916 年 88,000；1921 年 54,000；1926 年 22,000；1931 年 7,500；1934 年 3,800。折线背后铺设五个章节对应年份的 22% 不透明度主题色水彩色带（第 3 章与第 2 章重叠处以半高色带铺于下半部）。Caveat 手写批注：`「1906 年巅峰」`（Ink）、`「暖冬骤降」`（铁锈红，指向 1890 年）、`「1934 年末季采冰」`（湖靛蓝）。底部为六项关键数字行（数字 Fraunces 600 44px Ink、说明 Source Serif 15px Graphite）：`「134,000 吨」` — `「1906 年巅峰采冰量」`；`「91 / 100」` — `「四号冰库每百吨留存量」`；`「31,400」` — `「1898 年配送家庭数」`；`「$6.40」` — `「1890 年六月每吨市价」`；`「1911」` — `「机制冰成本反超之年」`；`「3,800 吨」` — `「1934 年最后一次采冰」`。
    布局：`id="recap"`。全出血 Paper Deep 背景带，顶边设计为手撕纸边缘：一条高 24px、通栏宽度的 SVG 路径，采用 `content.ts` 中定义的固定不规则坐标点（非随机）。上下内边距 `120px 0 128px`。1280px 容器内：标题块左对齐宽 680px；六张启示卡片 3 列网格（768–1023px 2 列，以下 1 列），间距 24px，Print 填充、1px Rule 边框、2px 圆角、内边距 24px；兴衰曲线居中宽 880px，上边距 80px；关键数字 6 列一行（1024px 以下 3×2，640px 以下 2×3），以 1px Rule 细线分隔。
    动效：卡片以 80ms 错峰入场；兴衰曲线色带自左向右晕开后，主折线用 1.8s 绘制完成；六组关键数字进入视口后触发计数递增。
12. **笔记抽屉 Notes drawer** — 标题「我的笔记」（Fraunces 600 28px），下方等宽 12px Pencil：`「[EPISODE_TITLE] · 已收藏启示」`。每条已存启示：赭石黄编号（Fraunces italic 600 28px）、论断（Source Serif 600 17px Ink）、「前往第 N 章」链接（湖靛蓝等宽 12px，点击关闭抽屉并滚动至对应章）以及 Lucide `X` 14px 移除按钮。空状态：96px 冰川蓝 `Blot` 配 Source Serif 17px Graphite 文案「尚未收藏任何启示。点击任意启示卡片右上角的书签图标即可存入此处。」底部双按钮：「复制为纯文本」（Lucide `Copy` 14px，向剪贴板写入 `「[EPISODE_TITLE] — 启示摘录」` 加逐条编号行，复制后 1.5s 内显示 Lucide `Check` +「已复制」）与「全部清空」（铁锈红文字按钮）。
    布局：由顶栏「笔记」按钮呼出。桌面端右侧固定抽屉，宽 400px、通高、Paper Deep 底、1px Rule 左边、内边距 32px、独立滚动。768px 以下切换为底部弹出抽屉，全宽、最大高 `80vh`、顶部圆角 `12px 12px 0 0`、顶中设 36×4px Rule 拖拽条。点击 30% Ink 遮罩或按 Esc 均可关闭；打开时焦点移至右上角 Lucide `X` 20px 关闭按钮并锁定在抽屉内，关闭后焦点回到「笔记」按钮。
    动效：320ms `ease-out` 滑入（移动端自底部升起）；列表项 40ms 错峰淡入；删除条目时高度在 200ms 内平滑折叠。
13. **鸣谢与资料来源 Credits and sources** — H2（Fraunces 600 40px）：`「鸣谢与资料来源」`。第 1 列「单集制作」（等宽 500 12px Pencil 栏标）：`「主播：[HOSTS]」`；`「资料研究与撰稿：英格丽德·索尔贝格（Ingrid Solberg）」`；`「水彩插画为本导读定制绘制」`；`「所有图表均据公司采冰账簿整理」`。第 2 列「文献档案」：`「哈尔沃森制冰公司采冰账簿（1856–1934），科尔德布鲁克历史学会，第 3–19 卷宗」`；`「埃勒里港港务长日志，1870–1910」`；`「《瓦尔登湖畔的冷库》，《科尔德布鲁克公报》，1952 年 3 月 12 日」`；`「创始人曾孙女索尔维格·哈尔沃森·伯恩（Solveig Halvorsen Byrne）专访录音」`。第 3 列「历史档案影像」：`「展品 1.1、2.2、3.3 — Brown Bros.，载于《The New Student's Reference Work》，1914 年。公有领域，来源 Wikimedia Commons。」`；`「展品 5.2 — 《Popular Science Monthly》第 39 卷，1891 年。公有领域，来源 Wikimedia Commons。」` 三列下方附一行 Source Serif italic 15px Pencil 说明：`「哈尔沃森制冰公司、瓦尔登湖、科尔德布鲁克与埃勒里港均为本导读虚构设定；所附历史档案照片与铜版画为真实公有领域藏品。」` 下期预告卡：Print 填充、1px Rule 边框、一角衬 140px 苔藓绿 `Blot`；眉标等宽 12px Pencil `「下期预告 · 第 48 期」`；标题 Fraunces 600 32px `「报童专线」`；简介 Source Serif 17px `「一群送报少年如何在 1902–1961 年间搭起城市第一张包裹递送网。」`；底部等宽 12px Pencil 标注 `「导读制作中」`。
    布局：`id="credits"`。内边距 `120px 0 96px`。≥1024px 三列布局（列距 48px），以下单列；每条列表项 Source Serif 16px/1.5 Graphite，项间距 12px。下期预告卡左对齐置于下方，最大宽 560px，上边距 64px。
    动效：三列以 80ms 错峰浮现。
14. **页脚 Footer** — 左侧：22px 水彩印记 + `[BRAND]`（Fraunces 600 20px），下方 Source Serif italic 15px Graphite：`「长篇播客，慢火细读。」` 中部导航（等宽 12px 大写 Graphite，悬停转 Ink）：`「回到顶部」`（`#top`）、`「全部章节」`（`#ch-1`）、`「核心启示」`（`#recap`）、`「鸣谢来源」`（`#credits`）。右侧：等宽 12px Pencil `「© [BRAND]」`，若保留 `[CREDIT]`，紧随其后放置小号等宽 12px Pencil `「Template by VibeFather」` 链接。
    布局：1px Rule 顶边，内边距 `48px 0 64px`，1280px 容器内三段式水平两端对齐；768px 以下纵向左对齐堆叠，间距 24px。

## 素材
- 字体：通过 Fontsource npm 包自托管：`@fontsource-variable/fraunces`（`full.css` + `full-italic.css`，保留 `opsz` 与 `SOFT` 可变轴）、`@fontsource-variable/source-serif-4`（`index.css` + `wght-italic.css`）、`@fontsource/ibm-plex-mono`（`400.css`、`500.css`）、`@fontsource-variable/caveat`（`index.css`）。Vite 会自动将 woff2 打包至 `dist/`。
- 图标：仅使用 `lucide-react`，描边宽 `1.75`，取色自页面色板：`ArrowDown`、`ChevronRight`、`Bookmark`、`BookmarkCheck`、`RotateCcw`、`RotateCw`、`Copy`、`Check`、`X`。禁用 emoji。
- 图标：手写 `public/favicon.svg`：即页面头部所述的不规则赭石黄水彩斑配湖靛蓝圆环，并以内联 SVG 复用于顶栏与页脚的 22px 品牌印记。
- 图像：下载 https://media.vibefather.ai/assets/f1078151-24ba-4743-8f74-3d6057d292f1/hero-lake.webp 保存至 `public/images/watercolor/hero-lake.webp`。Alt：「黎明时分冰封湖面的水彩画，冰面已划出采冰网格，岸边矗立着高大的木质冰库。」用于：首屏。为本模板定制生成，可随模板一同分发。
- 图像：下载 https://media.vibefather.ai/assets/f1078151-24ba-4743-8f74-3d6057d292f1/ch1-lake-grid.webp 保存至 `public/images/watercolor/ch1-lake-grid.webp`。Alt：「冰封湖面上摆放着冰锯、冰钳与刚切好的方冰的水彩画。」用于：第 1 章开篇。
- 图像：下载 https://media.vibefather.ai/assets/f1078151-24ba-4743-8f74-3d6057d292f1/ch2-icehouse.webp 保存至 `public/images/watercolor/ch2-icehouse.webp`。Alt：「一座高大无窗木冰库的水彩画，侧面架有倾斜提升机，码头停泊一艘纵帆船。」用于：第 2 章开篇。
- 图像：下载 https://media.vibefather.ai/assets/f1078151-24ba-4743-8f74-3d6057d292f1/ch3-route.webp 保存至 `public/images/watercolor/ch3-route.webp`。Alt：「清晨港城街道的水彩画，路边停着一辆朴素的送冰马车。」用于：第 3 章开篇。
- 图像：下载 https://media.vibefather.ai/assets/f1078151-24ba-4743-8f74-3d6057d292f1/ch4-thaw.webp 保存至 `public/images/watercolor/ch4-thaw.webp`。Alt：「冬日仍未结冰的湖面与门扉大开的空冰库水彩画。」用于：第 4 章开篇。
- 图像：下载 https://media.vibefather.ai/assets/f1078151-24ba-4743-8f74-3d6057d292f1/ch5-plant.webp 保存至 `public/images/watercolor/ch5-plant.webp`。Alt：「暮色中带烟囱的红砖制冰厂与湖对岸旧冰库的水彩画。」用于：第 5 章开篇。
- 图像：下载 https://upload.wikimedia.org/wikipedia/commons/d/d2/NSRW_Ice_Harvesting_-_sawing.jpg 保存至 `public/images/archive/ice-sawing.jpg`。Alt：「工人在冰封湖面上锯开冰块，身后停着马匹与雪橇。」用于：展品 1.1。来源页面 https://commons.wikimedia.org/wiki/File:NSRW_Ice_Harvesting_-_sawing.jpg — Brown Bros.，《The New Student's Reference Work》，1914 年，公有领域。
- 图像：下载 https://upload.wikimedia.org/wikipedia/commons/b/be/NSRW_Ice_Harvesting_-_ice_elevator.jpg 保存至 `public/images/archive/ice-elevator.jpg`。Alt：「倾斜式冰块提升机正将方冰沿大型冰库外墙运往高层。」用于：展品 2.2。来源页面 https://commons.wikimedia.org/wiki/File:NSRW_Ice_Harvesting_-_ice_elevator.jpg — Brown Bros.，1914 年，公有领域。
- 图像：下载 https://upload.wikimedia.org/wikipedia/commons/1/18/NSRW_Ice_Harvesting_-_tools.jpg 保存至 `public/images/archive/ice-tools.jpg`。Alt：「木板上整齐陈列的冰钳、冰锯、冰凿与弹簧秤。」用于：展品 3.3。来源页面 https://commons.wikimedia.org/wiki/File:NSRW_Ice_Harvesting_-_tools.jpg — Brown Bros.，1914 年，公有领域。
- 图像：下载 https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/PSM_V39_D031_Interior_of_an_ice_factory.jpg/1280px-PSM_V39_D031_Interior_of_an_ice_factory.jpg 保存至 `public/images/archive/ice-factory.jpg`。Alt：「制冰厂内部剖面版画，展示压缩机、冷冻槽与储冰室。」用于：展品 5.2。来源页面 https://commons.wikimedia.org/wiki/File:PSM_V39_D031_Interior_of_an_ice_factory.jpg — 《Popular Science Monthly》第 39 卷，1891 年，作者佚名，公有领域。
- 图像：其余一切图形均由代码绘制：水彩晕斑与色带（`Blot` + SVG 滤镜）、全部十一件展品、木质标尺、等距冰块、撕纸边缘与纸纹肌理。不再引入其他位图。
- 图像：项目根目录的 `ASSETS.md` 需逐一列出全部第三方文件：本地路径、来源地址（下载 URL 与 Wikimedia Commons 文件页）、作者与协议 —— 四张档案照片注明「Public domain」，六幅水彩画注明「Generated for this template, redistributable with it」，四套 Fontsource 字体注明 `OFL-1.1`。
- 图像：如果 `[EPISODE_TITLE]` 或 `[SUBJECT]` 与默认值不同，切勿沿用上述六幅水彩文件或四张档案照片（它们专属于制冰故事）。请改用 `WatercolorScene` 绘制每个画作位置：输出同比例 SVG，由三层叠加的同章色系 `Blot` 色带（天空、陆地、水面或街道）加三至五个贴合新主题的简洁剪影构成，统一经 `#wc-bleed` 滤镜与同款羽化遮罩处理。档案照片位则改用 Wikimedia Commons 上对应新主题的公有领域或 CC0 图片（仅限标注 Public domain 或 CC0 且验证可下载的文件），或以带简短标注的单色调 SVG 印片替代，并同步更新 `ASSETS.md`。

## 禁忌事项
- 无后端：严禁服务端代码、API 路由、数据库、认证、统计分析或第三方 API。收藏笔记与速览状态仅保存在 `localStorage` 中。不包含音频播放器，也不包含任何对外提交的表单。
- 严禁从 fonts.googleapis.com、fonts.gstatic.com、Adobe Fonts 或任何 CDN 加载字体，必须通过所列 Fontsource 包本地自托管。
- 严禁任何 CDN `<script>` 或 `<link>` 标签。所有脚本、样式、字体、图标与图片必须随项目打包或下载到本地，运行时绝不外链热加载图片 URL。
- 生产构建禁用 source map（`build.sourcemap: false`），不要将 `src/` 复制到 `dist/`。
- 仅使用相对资源路径（Vite `base: './'`）。页内链接仅使用本页锚点（`#top`、`#map`、`#ch-1` … `#ch-5`、`#recap`、`#credits`）或 `./index.html`，禁止裸目录链接。
- 未经用户要求不得更换技术栈（Vite + React + TypeScript + Tailwind 3.4 + Motion + Lucide + Fontsource）。严禁引入任何图表库：所有图表必须手写 SVG。
- 严禁挪用任何真实播客的节目名、主播名、单集名、品牌或文案，也不要以真实公司作为默认故事主体。默认故事、人物、地名与数据均为虚构并应保持虚构。
- 严禁使用真实人物肖像：不得放主播或创始人照片，水彩画中不得出现可辨认的人脸，首屏图不得使用人物头像。
- 页面及图片中严禁出现品牌 Logo、真实产品名、AI 工具标识、招牌文字或公司标牌。
- 严禁使用 Unsplash、Pexels、Pixabay 等图库网站照片、占位图服务，以及任何 CC BY-NC 或 CC BY-SA 图片。仅限使用上述指定生成水彩与公有领域 / CC0 档案图，并全部登记在 `ASSETS.md` 中。
- 禁止蓝紫渐变、霓虹光晕、毛玻璃卡片或带发光投影的按钮。全页色彩仅来自暖纸色板与水彩晕染。
- 严禁将正文段落拉宽到图表宽度：正文严格保持 680px 栏宽，展品图表保持 880px，不允许出现通栏宽文本块。
- 在 1440×900 与 390×844 下必须零控制台报错且无水平滚动条，并严格遵循上述 `prefers-reduced-motion` 规则。
- 无需添加额外 SEO 元标签（meta description、Open Graph、JSON-LD、sitemap），保留简洁 `<title>` 与 favicon 即可。

---
灵感源自 @bcherny 的《Illustrated interactive companion to a long podcast episode (Claude artifact showcase)》— https://claude.ai/artifact/RdE6uE7WozcP2MLfx3BDky
— Prompt by VibeFather · https://vibefather.ai/t/podcast-episode-companion-page · CC BY-NC 4.0（非商业用途；商业使用需获取 VibeFather Pro 许可） · 撤下请求：https://vibefather.ai/takedown
