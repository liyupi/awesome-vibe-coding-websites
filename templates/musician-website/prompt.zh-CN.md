> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 音乐人网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为来自 [HOMETOWN] 的 [GENRE] 音乐人 [ARTIST] 打造的单页官网，主打最新专辑「[RELEASE]」。页面须像一处真实的暗灯舞台：内置基于本地打包、构建期生成示例循环音频的自定义 Web Audio 播放器（绝无版权音频）、专辑曲目区、五场带虚构场地与售票状态的巡演日程、带购物袋计数的周边网格、含占位下载项的媒体资料包，以及邮件订阅列表。单页 `index.html` 包含五个锚点区块（`#music`、`#tour`、`#merch`、`#press`、`#join`）。全部交互运行于本地浏览器，不向任何服务器提交数据。

- 目标受众：午夜戴耳机听歌的乐迷与快速浏览页面的厂牌 A&R：他们想第一时间听到音乐、紧接着查看巡演排期，并找到留下邮箱的理由。主要使用手机与耳机访问。
- 核心目标：让人按下播放键并留下邮箱。五秒内映入眼帘的是播放按钮；一分钟内访客已经试听了音频并查过巡演城市。
- 语气风格：像黑胶内页文案一样克制凝练：短句、松弛笃定、每个区块带一句冷幽默。严禁出现「音乐之旅」「声景画卷」之类的陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), motion (motion.dev, import from 'motion/react') (MIT), lucide-react (MIT), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), @fontsource/oswald (OFL-1.1), @fontsource-variable/work-sans (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与实现要点：
  - 使用 `npm create vite@latest` 搭配 `react-ts` 模板初始化。项目根目录仅设单个 HTML 页面：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。严禁将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 配置 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线命名添加「设计规范」下的全部色彩（`stage-black`、`curtain`、`smoke`、`cream`、`ash`、`amber-light`、`amber-deep`、`wine`、`rule-dark`），配置 `fontFamily`：`display: ['Oswald', 'Arial Narrow', 'sans-serif']`、`sans: ['Work Sans Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `4px`，并添加 `maxWidth: { container: '1120px' }`。
  - 在 `src/fonts.ts` 中引入 `'@fontsource/oswald/400.css'`、`'@fontsource/oswald/600.css'` 与 `'@fontsource-variable/work-sans'`；在入口文件导入 `src/fonts.ts` 与 `src/index.css`。
  - 音频合成：编写 `scripts/make-sample.mjs`（Node 脚本），在初始化时运行一次并提交生成结果：合成一段 12 秒无缝循环音频（柔和正弦波配指数衰减的 Am 五声音阶拨弦琶音 + 踩在拍点上的闷实底鼓 + 低增益滤波底噪营造黑胶质感），写入 `public/audio/sample-loop.wav`（约 1.5 MB，16-bit 44.1kHz 单声道）。全站仅播放此文件。播放器逻辑位于 `src/lib/player.ts`：Web Audio 节点链路（`source → gain → analyser → destination`），支持播放/暂停/进度跳转（循环区间）、音量调节，以及供频谱可视化调用的 `getLevels()`。
  - 文件结构：`src/content.ts`（带完整类型的所有文案、曲目、巡演日期、周边商品、媒体资料行、乐评与图片路径）、`src/lib/brand.ts`（`artistSlug` 为 [ARTIST] 转小写并将连续非字母数字字符替换为 `'-'`，`emailDomain` 为去连字符的 `artistSlug + '.com'`）、`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写，键名以 `artistSlug + ':'` 为前缀）。
  - 状态管理：`src/store/listener.ts` 为轻量外部 store（`useSyncExternalStore`），保存邮件列表 `{ email, joined }` 与购物袋 `bag: string[]`（周边 slug 列表），持久化到 `localStorage` 键 `artistSlug + ':listener'`。顶栏显示购物袋数量；侧边购物袋抽屉列出商品、数量加减与合计，并注明结账并非本演示功能。
  - 组件结构 `src/components/`：`Header.tsx`（文字标志 + 导航 + `BagButton`）、`Reveal.tsx`（Motion `whileInView` 包装器）、`Eyebrow.tsx`、`Footer.tsx`、`Marquee.tsx`（代码绘制灯泡跑马灯）；`Hero.tsx`、`Player.tsx`（`PlayButton.tsx`、`SeekBar.tsx`、`Visualizer.tsx`、`VolumeControl.tsx`）、`Release.tsx`（`TrackRow.tsx`）、`Tour.tsx`（`DateRow.tsx`）、`Merch.tsx`（`MerchCard.tsx`、`BagDrawer.tsx`）、`Press.tsx`、`JoinStrip.tsx`。由 `src/pages/Home.tsx` 组合。
  - 首次构建前运行 `node scripts/make-sample.mjs` 生成 wav 音频，并用 `curl -L -o` 按给定精确文件名将「素材」中的全部图片下载至 `public/images/`。构建过程本身绝不发起网络请求。
  - 按「素材」要求编写 `public/favicon.svg`。`index.html`：设置 `<meta name='theme-color' content='#0C0A09'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[ARTIST] — [GENRE]，[HOMETOWN]</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg`、wav 示例音频与六张照片。总大小控制在 12 MB 以内。

## 变量
- [ARTIST] — 音乐人名称（默认：「海潮玛丽索」）。虚构音乐人/乐队名，用于文字标志、标题、页脚、邮箱（`list@` + 去连字符的 `artistSlug` + `.com`）及 `localStorage` 键名。严禁使用真实音乐人。
- [GENRE] — 音乐风格（默认：「氛围灵魂乐」）。简短风格词，驱动页面标题、首屏眉标、一条乐评与周边口吻。保持独特且真实可信。
- [HOMETOWN] — 家乡城市（默认：「路易斯安那州新奥尔良」）。音乐人出身地，用于标题、首屏副标题与媒体资料简介。可使用真实城市。
- [RELEASE] — 最新发行（默认：「慢噪波」）。虚构专辑/EP 名称，驱动专辑区块标题、首屏副标题及某场巡演的「专辑专场」备注。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/musician-website（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签与图片说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 舞台黑 `#0C0A09` — 全站页面主底色——熄灯后的演出空间。
- 幕布黑 `#171412` — 交替区块底色（专辑、媒体资料）、卡片凹槽与悬停填充。
- 烟雾深褐 `#221E1B` — 卡片、播放器条、输入框与购物袋抽屉表面。
- 暖奶油 `#F2E9DC` — 主文字色：深色底上的标题、正文与按钮文字。
- 烟灰褐 `#9A8F85` — 次要文字色、图注、眉标与售罄/关闭状态。
- 琥珀光 `#E8A13C` — 唯一主强调色：播放三角、频谱柱、进度填充、价格、焦点环与跑马灯灯泡。
- 深琥珀 `#C4831F` — 琥珀色悬停与按压态。
- 酒红 `#7C2D3E` — 低调第二辅色：售罄删除线、代码绘黑胶盘心标签与深色悬停着色。
- 暗细线 `#2E2925` — 1px 分隔细线、卡片边框、输入框边框与巡演行分割线。

### 排版
- 展示字体：H1、H2、文字标志、曲目与巡演标题、周边名称——修长且宽字距的 Oswald：Oswald (OFL)，字重 400/600
- 正文与界面字体：正文、眉标、按钮、播放器控件、图注；时长与价格使用等宽数字：Work Sans (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基准单位。主容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 104px、1024px 以下 76px、640px 以下 60px——暗调房间需要留白呼吸。字号阶梯：H1 `clamp(56px, 10vw, 132px)` Oswald 600 大写、字距 `0.04em`、行高 `0.95`；H2 `clamp(30px, 4vw, 48px)` Oswald 600 大写；曲目/巡演标题 Oswald 400 22px；导语 Work Sans 400 17px / 1.7、85% 暖奶油；正文 15.5px / 1.7（最大宽度 `62ch`）；眉标 Work Sans 600 11px 大写字距 `0.24em` 烟灰褐；图注 12.5px 烟灰褐。按钮高 48px，Work Sans 600 13px 大写字距 `0.08em`。主播放按钮为琥珀光底配舞台黑图标；次按钮为 1px 35% 暖奶油描边配暖奶油字。输入框高 48px，烟雾深褐底、1px 暗细线边框、聚焦态琥珀边框。全局焦点环：2px 琥珀光外描边配 3px 偏移。
- 圆角：卡片、按钮、输入框、周边格子与播放器条一律 4px——像舞台边缘般利落。999px 仅用于播放圆形按钮、音量旋钮与状态胶囊。
- 动效：缓动曲线——入场显现使用 `--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)`；播放器状态与抽屉使用 `--ease-io` `cubic-bezier(0.65, 0, 0.35, 1)`。缓沉淡入，如俱乐部节拍。
- 动效：入场显现——包裹在 `<Reveal>` 中的区块起始为 `opacity: 0`、`translateY(14px)`，进入视口 12% 时在 750ms `--ease-out` 内落定（Motion `whileInView`，仅触发一次）。同级元素交错 80ms。
- 动效：首屏——舞台照片在 2800ms 内压暗 5% 并从 `1.05→1.0` 缓缩；音乐人名称逐词以 120ms 交错上浮；一道琥珀色扫光掠过名字一次（渐变遮罩，1200ms，减弱动态下关闭）。
- 动效：播放器——播放时圆形播放钮轻柔呼吸脉动（scale `1→1.05`，1600ms 循环，暂停或减弱动态下关闭）；`Visualizer` 的 24 根柱体根据 `analyser` 真实电平驱动（`requestAnimationFrame` 60fps，暂停时停止）；进度条即时跟手；拖拽音量旋钮随之旋转。
- 动效：巡演列表行——悬停填充幕布黑并提亮状态胶囊；售罄行悬停时绘制一次酒红色删除线。
- 动效：周边——悬停上浮 3px 且价格闪烁为琥珀色；加入购物袋时一枚迷你黑胶图形从卡片飞向顶栏购物袋按钮（600ms，一次），计数弹跳 `1→1.3→1`。
- 动效：购物袋抽屉——60% 舞台黑遮罩 250ms 淡入；抽屉从右侧 400ms `--ease-out` 滑入；移除商品时行高 240ms 收起。
- 动效：邮件列表——校验失败轻晃 4px 并显示内联提示；订阅成功切换为「你已在名单中」（一枚代码绘制的琥珀色信封印章缩放落定），且刷新页面后保持。
- 动效：跑马灯——巡演字幕以恒定 `40px/s` 滚动，悬停暂停，减弱动态下静止。
- 动效：`prefers-reduced-motion: reduce` 下关闭所有脉动、扫光、飞入与跑马灯滚动；频谱可视化呈现等高静态柱排；保留颜色与边框悬停态。在 `index.css` 中结合 CSS `@media` 与组件内 Motion `useReducedMotion` 实现。
- 视觉与图像：舞台灯光摄影，六张均按同一风格为本模板专门制作：深沉暗黑、单一暖琥珀光源、薄雾与散景——舞台、乐器与演出空间；绝不出现人物（无人脸、无手部、无音乐人剪影），无可读文字或招牌。每张照片采用 `object-fit: cover` 并按「素材」指定的 `object-position` 对齐，4px 圆角、无阴影；舞台黑底上的照片加 1px 暗细线描边。图注采用 Work Sans 12.5px 烟灰褐。代码绘制元素包括：黑胶唱片图标、跑马灯灯泡、信封印章、播放三角与 favicon。图标仅用 `lucide-react`，线宽 `1.75`。

## 页面与区块
### 首页（`index.html`）
1. **内容文件与文案规则** — 下方文案均按默认值编写（[ARTIST] = 海潮玛丽索，[GENRE] = 氛围灵魂乐，[HOMETOWN] = 路易斯安那州新奥尔良，[RELEASE] = 慢噪波）。将每句文案、时长与价格放入 `src/content.ts` 并由此渲染。若变量值变更，须重写首屏、曲目单、巡演行、周边、媒体资料包与乐评，使其对新音乐人具体可信，同时保持相同结构与数量（6 首曲目、5 场巡演、4 件周边、3 条乐评、5 项媒体资料）。所有场地、媒体与乐评均为虚构；音频示例在构建时生成，播放器界面须标明「构建生成示例循环音频」。专辑「[RELEASE]」曲目单：「静默绽放」`4:12`；「琥珀之屋」`3:48`；「慢噪波（同名曲）」`5:02`；「留住底噪」`2:57`；「第九区低鸣」`6:14`；「尾声（微尘）」`3:33`。巡演日程（城市 · 场地 · 备注 · 状态）：「新奥尔良 · 琥珀之屋 · 专辑首发夜，上下半场」有票；「亚特兰大 · 长廊剧场 · 弦乐四重奏同行」有票；「纳什维尔 · 铃鹿酒馆 · 全坐席，早场」售罄；「奥斯汀 · 霓虹礼拜堂 · 午夜加场」有票；「马尔法 · 静噪原野音乐节 · 星空特别场」受邀制。周边商品：「《慢噪波》黑胶唱片（180g 黑胶）」`$28`；「磁带 + 数字版」`$14`；「琥珀之屋 T 恤」`$32`；「帆布袋 — 留住底噪」`$18`。
   布局：无
   动效：无
2. **顶栏** — 左侧：文字标志「[ARTIST]」（Oswald 600 19px 大写、字距 `0.12em`），链接至 `./index.html`。导航（Work Sans 600 13px 大写、字距 `0.08em`）：「音乐」→ `#music`、「巡演」→ `#tour`、「周边」→ `#merch`、「媒体」→ `#press`；右侧为 `BagButton`（Lucide `ShoppingBag` + 琥珀色计数胶囊），点击打开 `BagDrawer`。760px 以下：文字标志 + 购物袋 + `Menu` 图标，点击展开幕布黑全屏菜单。
   布局：顶部粘性定位，高 68px，85% 舞台黑背景模糊，底部暗细线边框——滚动期间舞台始终保持深沉。
3. **首屏** — 满幅 `hero-stage.webp`（`92svh`）覆盖舞台黑渐变遮罩。居中排布：眉标「[GENRE] · [HOMETOWN]」；H1 为高耸堆叠的音乐人名称；副标题「『[RELEASE]』——全新专辑，六首关于失真信号与绝佳房间的歌。」（Work Sans 16px，80% 暖奶油）；`PlayButton`——72px 琥珀色圆形按钮，点击启动示例循环音频并平滑滚动至 `#music`——下方配说明「按下播放 —— 12 秒构建期生成示例循环」。
   布局：照片 `object-position: 50% 45%`；渐变 `rgba(12,10,9,0.55)→rgba(12,10,9,0.2)→rgba(12,10,9,0.9)`。名称居中最大宽度 900px；播放按钮位于副标题下方 32px。
4. **专辑与播放器** — 区块 `id='music'`。双栏布局。左栏：专辑区块——代码绘制的唱盘黑胶 SVG（播放时唱片缓慢旋转，酒红色盘心标着「[RELEASE]」），曲目单 `TrackRows`（编号、曲名、等宽数字时长；同名曲带一枚小巧琥珀色「试听」标签），以及一行冷幽默文案「已在各大用算法把好音乐藏起来的流媒体平台同步上线。」右栏：烟雾深褐底 `Player` 卡片——曲目标题「慢噪波（同名曲）— 试听循环」、`Visualizer`（24 根琥珀色频谱柱）、`SeekBar`（`0:00/0:12` 循环进度与实时时间）、`VolumeControl` 及说明「本页全部音频均于构建时代码合成——未惊动或授权任何现成录音。」
   布局：幕布黑底色。左 5 列（黑胶 280px，曲目以细线分隔），右 6 列偏移 1 列且 `sticky top: 96px`。1024px 以下改为纵向堆叠，播放器置顶。
5. **巡演日程** — 区块 `id='tour'`。眉标「在路上」与 H2「五座房间。」`DateRows`：城市（Oswald 400 24px）、场地与备注（14px 烟灰褐）、右侧状态胶囊——「购票」（琥珀描边，`href='#'` 占位）、「售罄」（酒红删除线，不可点击）、「受邀制」（烟灰褐）。行间以细线分隔；列表上方 `Marquee` 跑马灯以 Oswald 字体配琥珀灯泡分隔滚动显示「新奥尔良 · 亚特兰大 · 纳什维尔 · 奥斯汀 · 马尔法 ·」。
   布局：舞台黑底色。跑马灯为细线夹持的 36px 高横条；巡演行高 64px，悬停填充幕布黑；容器最大宽度 860px。
6. **周边商店** — 区块 `id='merch'`。眉标「带一点声音回家」与 H2「周边，四种方式。」`MerchCards`：照片（或黑胶/磁带配图）、名称（Oswald 20px）、价格（Work Sans 600 等宽数字，琥珀色）、「加入购物袋」暗底次按钮；点击后顶栏购物袋计数更新。`BagDrawer`：列出商品与数量步进器、总计金额，并附说明「本演示购物袋仅存在你的浏览器里——结账只是我们绝不外传的江湖传闻。」
   布局：幕布黑底色。4 列网格间距 20px（900px 以下 2 列，640px 以下 1 列）；烟雾深褐卡片配暗细线边框、4px 圆角；抽屉宽 360px 自右侧滑出。
7. **媒体资料包** — 区块 `id='press'`。眉标「供乐评与专访取用」与 H2「媒体资料包。」五项带图标与 `#` 占位链接的资料清单行：「剧照 — 6 张舞台实拍，3000px，署名 [ARTIST]」；「简介 — 短版（60 字）与长版（240 字）」；「单页通稿 — [RELEASE]、乐评摘录与发行信息」；「舞台点位图 — 单页 PDF」；「演出需求单 — 诚实版（热茶与一盏台灯）」。旁侧排布三条媒体引语：「『像一段你居然舍不得挂断的拨号音。』」—「夜邮报（虚构）」；「『终于懂得尊重留白的 [GENRE]。』」—「聆听者（虚构）」；「『写这篇乐评时我们把试听循环放了十一遍。』」—「磁带厨房（虚构）」。
   布局：舞台黑底色。资料清单占 6 列以细线分隔；乐评占 5 列偏移 1 列，Oswald 22px / 1.45 配烟灰褐出处。
8. **邮件订阅与页脚** — `JoinStrip`（`id='join'`）：幕布黑通栏——「每月一封信：巡演、小样，绝不催促。」配邮箱输入框与琥珀色「订阅」按钮，内联确认提示（「你已在名单中——第一封信将随下次月圆寄出。」），仅本地保存。页脚：舞台黑底配顶部暗细线边框；三列结构：1）文字标志 +「[ARTIST]」，下方为「[GENRE] · [HOMETOWN] · [RELEASE] 现已发行」；2）「联络」：`list@` + `emailDomain`；3）「站内」：音乐、巡演、周边、媒体、订阅锚点。底行：「© [ARTIST]。示例音频于构建期生成；灯光灯泡由代码手绘。」（以及可选的 [CREDIT] 链接）。
   布局：`JoinStrip` 垂直内边距 72px，居中最大宽度 560px；页脚内边距 56px，3 列排布，底行位于 10% 暖奶油细线下方 28px。768px 以下纵向堆叠。

## 素材
- 图片：为本设计专门制作的模板摄影（可随本模板免费再分发）。使用 `curl -L -o` 分别下载至 `public/images/`：https://media.vibefather.ai/assets/0828a284-0cfb-4376-a947-c7db26adbdd2/hero-stage.webp → `public/images/hero-stage.webp`（首屏；`object-position: 50% 45%`；Alt「薄雾中一束琥珀色聚光灯洒落的空舞台」）；https://media.vibefather.ai/assets/0828a284-0cfb-4376-a947-c7db26adbdd2/keys-amber.webp → `public/images/keys-amber.webp`（专辑配图；Alt「暗室中被琥珀灯光照亮的复古电钢琴」）；https://media.vibefather.ai/assets/0828a284-0cfb-4376-a947-c7db26adbdd2/vinyl-turntable.webp → `public/images/vinyl-turntable.webp`（周边黑胶；Alt「微光下唱机上缓缓旋转的黑胶唱片」）；https://media.vibefather.ai/assets/0828a284-0cfb-4376-a947-c7db26adbdd2/cassette-dark.webp → `public/images/cassette-dark.webp`（周边磁带；Alt「琥珀灯光下深色台面上的黑色磁带」）；https://media.vibefather.ai/assets/0828a284-0cfb-4376-a947-c7db26adbdd2/tee-merch.webp → `public/images/tee-merch.webp`（周边 T 恤；Alt「一盏暖灯下叠放整齐的素色 T 恤」）；https://media.vibefather.ai/assets/0828a284-0cfb-4376-a947-c7db26adbdd2/room-bokeh.webp → `public/images/room-bokeh.webp`（媒体/订阅配图；Alt「点缀着琥珀散景灯光的暗调演出房间」）。共六个文件。注意：原清单曾有一处路径重复笔误（`keys-amber.webp` 出现两次），严格保持以上六个文件即可。
- 图片：在项目根目录编写 `ASSETS.md` 表格，列出路径、来源 URL、作者与许可协议——六张照片各占一行（来源「media.vibefather.ai，为本模板制作」，作者「VibeFather」，许可「随本模板分发」），`public/audio/sample-loop.wav` 占一行（「构建前由 scripts/make-sample.mjs 生成，无第三方音频」），另列 `@fontsource/oswald`、`@fontsource-variable/work-sans` (OFL-1.1) 与 `lucide-react` (ISC)。严禁替换为图库照片或含人物、人脸、手部与可读品牌标识的图片；严禁打包第三方音频。
- 图标：仅使用 `lucide-react`：`Play`、`Pause`、`Volume2`、`ShoppingBag`、`Plus`、`Minus`、`X`、`Ticket`、`Download`、`Mail`。线宽 `1.75`，尺寸 16–24px，继承文字色。黑胶唱盘图形、跑马灯灯泡、信封印章、播放三角与 favicon 均由手写 SVG 绘制。`public/favicon.svg`：`viewBox='0 0 32 32'`，32×32 圆形填充 `#0C0A09` 配 1px 琥珀色（`#E8A13C`）外环，居中一枚琥珀色播放三角。无其他 Logo：音乐人名始终以纯文字排印呈现；不得出现真实音乐平台或票务标识。
- 字体：安装 `@fontsource/oswald` 与 `@fontsource-variable/work-sans` 并按配置章节要求在 `src/fonts.ts` 中引入。Vite 会将 woff2 文件打包进 `dist/`。
- 音频素材：`scripts/make-sample.mjs` 生成 `public/audio/sample-loop.wav`——12 秒 Am 五声音阶拨弦琶音（正弦波指数衰减）、拍点柔和底鼓与低增益滤波黑胶底噪，44.1kHz 单声道 16-bit 无缝循环。首次构建前运行一次并提交 wav 文件。整站仅通过 `src/lib/player.ts` 的 Web Audio 链路播放此文件；无网络拉取、无外部音频、无受版权保护素材。

## 禁忌事项
- 无后端、无表单提交、无任何 API 请求：邮件列表与购物袋仅保存在浏览器 `localStorage`；音频为本地打包生成的 wav 经 Web Audio 播放；购票与媒体资料下载链接均为 `#` 占位。
- 本单页所有内部链接均为锚点（`./index.html#music`、`#tour`、`#merch`、`#press`、`#join`）与占位符。
- 全站完全自托管：字体经 Fontsource、图标来自 npm 包或行内 SVG、图片下载至 `public/images/`、音频构建前本地生成。严禁 CDN `<script>` 或 `<link>`、Google Fonts、统计埋点或外部音频。
- 生产构建：开启压缩、无 source map、禁止将 `src/` 复制到 `dist/`、单条命令 `npm run build`、输出 `dist/` 小于 12 MB（wav 约 1.5 MB）。
- 严禁出现真实音乐人、厂牌、演出场地、媒体或流媒体平台；照片中不得出现人物、人脸、手部或音乐人剪影，不得出现可读招牌文字；严禁使用任何第三方音频。
- 整站严禁出现日期或年份；巡演行仅含城市与备注，绝不写具体日历日期；页面不显示当日日期。
- 除可选页脚署名链接外，站点内严禁提及 VibeFather 或其他真实品牌；所有文案须为原创虚构内容。
- 严格遵循 `prefers-reduced-motion`：关闭脉动、扫光、跑马灯滚动与频谱柱动画（呈现静态等高柱排）；由用户主动触发的音频播放不受影响；保留色彩与边框悬停效果。
- 页面须在 1440×900 桌面端与 390×844 移动端零控制台报错正常运行；播放器控件、购物袋与表单须支持纯键盘操作（播放器聚焦时空格键切换播放，方向键调节进度）并带清晰焦点环；严禁自动播放音频。
- 保持黑胶内页般的凝练语调：严禁占位假文，严禁「声景之旅」类浮夸辞藻；每首曲目、价格与场地均统一存放在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/musician-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 撤除申请：https://vibefather.ai/takedown
