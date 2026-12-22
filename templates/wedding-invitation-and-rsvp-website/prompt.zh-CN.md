> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 婚礼邀请与 RSVP 网站

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容；其余所有规范均保持不变。

## 简介
这是为 [BRAND] 打造的沉浸式单页婚礼电子请柬，婚礼将于 [DATE] 在 [CITY] 的 [VENUE] 举行。整体气质如同一套活起来的纸质婚柬套装：象牙白首屏以典雅衬线体镌刻新人姓名并配以指向 [DATE] 的实时倒计时、四幕相识故事、纵向时间轴日程、含虚构酒店信息的出行与住宿指南、可在客户端本地生成致谢卡的 RSVP 回执表单（出席意向、同行人数、主菜选择、忌口备注及点歌一首）、宾客常见问题，以及手绘风格的礼单占位卡片。全站单页结构：`index.html` 内含锚点区块（`#story`、`#day`、`#travel`、`#rsvp`、`#faq`、`#registry`）。全部交互均在浏览器端完成，不向任何服务器提交数据。

- 受众：受邀宾客——大学同学、大家庭亲友、同事及携伴，年龄横跨 9 岁到 90 岁，大多是在手机群聊里点开链接。他们希望在三分钟内弄清地点、时间、着装、住宿以及如何回复出席。
- 目标：促使每位宾客顺利完成 RSVP 回执并预订酒店。访客进入页面十秒内便能看清新人是谁、在何处何时举行并看到倒计时；两分钟内即可提交 RSVP 回执。
- 语气：温润、亲切、带点轻巧幽默，仿佛是新人挑了个灵感不错的一天亲笔写就。短段落、具体细节（精确时刻、步行分钟数、菜单名称），不落正式请柬的俗套，不用感叹号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev, import from 'motion/react') (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/gilda-display (OFL-1.1)、@fontsource/jost (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅设一个 HTML 页面：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不得将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 集成 Tailwind 3.4（`tailwindcss` + `postcss` + `autoprefixer`），`content` 为 `['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线命名加入「设计规范」中的全部颜色（`ivory`、`paper`、`linen`、`sage`、`olive`、`blush`、`blush-deep`、`ink`、`stone`、`rule`），并设置 `fontFamily`：`display: ['Gilda Display', 'Georgia', 'serif']`、`sans: ['Jost', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `14px`，并新增 `maxWidth: { container: '1080px' }`——请柬版面应比商店更收敛雅致。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/gilda-display/400.css'` 及 `'@fontsource/jost/300.css'`、`'@fontsource/jost/400.css'`、`'@fontsource/jost/500.css'`；在入口文件导入 `src/fonts.ts` 与 `src/index.css`。
  - 目录结构：`src/content.ts`（带完整类型的全部文案、数字、故事章节、日程条目、酒店、餐食、FAQ 问答与礼单卡片）、`src/lib/brand.ts`（生成 `brandSlug`、`coupleInitials` 如新人姓氏或首字以 `&` 拼接、以及由品牌派生的话题标签 `hashtag`）、`src/lib/storage.ts`（包裹在 `try/catch` 中的安全 `localStorage` 读写，键名以 `brandSlug + ':'` 为前缀）、`src/lib/countdown.ts`（解析 [DATE] 计算 `timeLeft(target) → { days, hours, minutes, seconds, done }`）。
  - 状态管理：`src/store/rsvp.ts` 为轻量外部 store（基于 `useSyncExternalStore`），保存表单草稿 `{ name, attending, party, meal, dietary, song }` 与已提交回执，持久化至 `localStorage` 键 `brandSlug + ':rsvp'`。已保存回执时渲染致谢卡；点击「修改回执」则回到预填好原信息的表单。
  - `src/components/` 中的组件：`Header.tsx`（锚点导航）、`Reveal.tsx`（Motion `whileInView` 封装）、`Botanical.tsx`（可通过 transform 镜像的四角枝叶 SVG）、`Countdown.tsx`（四格倒计时）、`Heart.tsx`（手绘风格 SVG 小爱心）、`Footer.tsx`；`Hero.tsx`、`Story.tsx`（`ChapterCard.tsx`）、`DaySchedule.tsx`（`TimelineRow.tsx`）、`TravelStay.tsx`（`HotelCard.tsx`、内联 SVG `VenueSketch.tsx`）、`Rsvp.tsx`（`AttendingToggle.tsx`、`PartyStepper.tsx`、`MealPicker.tsx`、`ThankYouCard.tsx`）、`Faq.tsx`、`Registry.tsx`（手绘占位 `RegistryCard.tsx`）。由 `src/pages/Home.tsx` 组合拼装。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」中所列全部图片下载至 `public/images/`。构建过程本身不发起任何网络请求。
  - 按「素材」要求编写 `public/favicon.svg`。`index.html` 包含 `<meta name='theme-color' content='#F8F5EE'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>` 以及 `<title>[BRAND] — [VENUE]，[CITY]</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、`woff2` 字体、`favicon.svg` 与六张图片，总体积控制在 10 MB 以内。

## 变量
- [BRAND] — 新人姓名（默认值："林知夏 & 周明朗"）。请柬上呈现的新人姓名，格式为「姓名 & 姓名」，用于首屏字标、页面标题、话题标签、页脚新人简称及 RSVP 本地存储键名。须始终使用虚构人名。
- [VENUE] — 婚礼场地（默认值："浅溪谷仓"）。虚构的场地名称，用于首屏副标、场地手绘草图标注、出行说明与酒店距离。简洁雅致的虚构名，切勿使用真实商业场馆。
- [CITY] — 举办城市（默认值："湖州德清"）。场地所在城镇，用于首屏、交通指引（车站、车程）与页脚。可使用真实城镇，但街道与酒店均须虚构。
- [DATE] — 婚礼日期（默认值："2027年6月12日"）。倒计时指向的未来完整日期，驱动倒计时、首屏副标与故事终章。须始终为未来日期以保证倒计时实时跳动。
- [CREDIT] — 在页脚保留一个轻量的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/wedding-invitation-and-rsvp-website（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值有所不同，请据此改写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范不变。
请将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 象牙白 Ivory `#F8F5EE` — 全站主背景色。
- 暖纸白 Paper `#FDFBF7` — 卡片底色（故事章节、酒店、RSVP 面板、礼单卡片）。
- 亚麻米 Linen `#F0EBDF` — 交替区块背景（当日日程、礼单）、输入框填充、胶囊悬停底色。
- 鼠尾草绿 Sage `#8A9B84` — 植物线稿、章节圆点、时间轴节点、选中胶囊与眉题装饰。
- 橄榄青 Olive `#4E5A48` — 浅底次级文字、时间轴时刻、图注与图标色。
- 腮红粉 Blush `#C98D84` — 唯一暖调强调色：爱心、倒计时数字、出席态「欣然赴约」与聚焦外环。
- 深腮红 Blush Deep `#B26F66` — 腮红粉悬停态、主按钮按压态、主菜选中边框。
- 墨灰绿 Ink `#32362F` — 新人姓名、标题与正文、主描边按钮。
- 石灰褐 Stone `#6B6F63` — 柔和辅助文案、次按钮、禁用输入框。
- 细线米 Rule `#E2DCCF` — 1px 分隔细线、卡片边框、输入框边框、时间轴底线。

### 字体排印
- 展示体（新人姓名、H1、H2、H3、章节标题、日程标题、倒计时数字、字标）：Gilda Display (OFL)，字重 400
- 正文与界面（正文、眉题、按钮、导航、表单项、带 `font-variant-numeric: tabular-nums` 的日程时刻、图注）：Jost (OFL)，字重 300/400/500

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1080px 居中，两侧内边距桌面端 48px、平板 32px、640px 以下 20px。区块垂直内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字号层级：H1（新人姓名）`clamp(56px, 9vw, 120px)` Gilda Display 400，行高 1.04，字距 0.01em；H2 `clamp(32px, 4vw, 52px)` Gilda 400；H3 24px Gilda 400；姓名间的 `&` 号设为鼠尾草绿斜体（因 Gilda 无斜体，使用 Jost 300 斜体替代，不依赖 Cormorant）；导语 Jost 300 18px / 1.75、85% 不透明度 Ink；正文 Jost 400 16px / 1.8（最大宽 64ch）；眉题 Jost 500 12px 大写字距 0.2em Olive，前配 16px 手绘小枝叶图标；图注 Jost 400 13px Olive。按钮：高 50px、左右内边距 28px、Jost 500 14px 字距 0.12em 大写；主按钮 Ink 填充配 Paper 文字，次按钮 1px Olive 描边配 Olive 文字。输入框：高 50px、1px Rule 边框、Paper 填充、16px Jost，聚焦边框转 Sage。全局聚焦环：2px Blush 外框、偏移 3px。
- 圆角：卡片、输入框、胶囊、照片与 RSVP 面板统一 14px；仅胶囊芯片、同行人数步进按钮、时间轴圆点与爱心使用 999px。
- 动效：缓动曲线——显现与倒计时采用 `--ease-out: cubic-bezier(0.22, 0.61, 0.36, 1)`，折叠面板与 RSVP 切换采用 `--ease-io: cubic-bezier(0.65, 0, 0.35, 1)`。柔和舒缓，呈现纸张而非软件的质感。
- 动效：显现——包裹在 `<Reveal>` 中的块级元素初始透明度 0、`translateY(16px)`，进入视口 15% 时以 900ms `--ease-out` 归位（Motion `whileInView`，`viewport once`），同级元素以 `index` 错开 100ms。
- 动效：首屏——加载 400ms 后两位新人姓名以 200ms 间隔自 `translateY(20px)` 淡入上浮，随后 `&` 枝叶在 1200ms 内描边绘出（`stroke-dashoffset` 归零），最后倒计时淡入。上半区首屏照 `hero-barn.webp` 在 2600ms 内从 1.05 缓缩至 1.0，随滚动产生 0 至 8% 的纵向视差（Motion `useScroll`，`offset: ['start start', 'end start']`）。
- 动效：倒计时——四格同列一条细线之上，每秒跳动仅对变化的数字位做 240ms 轻柔纵向交叉滑换，绝不使用翻页钟样式；`prefers-reduced-motion` 下瞬间切换数字。
- 动效：故事章节——每张章节卡显现时其圆点填满鼠尾草绿；连接竖线随区块滚动向下延展（`scaleY` 从 0 到 1，`transform-origin: top`，对列表使用 `useScroll`）。
- 动效：日程时间轴——各行以 100ms 错落显现，时刻数字随行淡换，节点圆点由 0.6 缩放弹出一次。
- 动效：RSVP——出席切换按钮在「欣然赴约」（Blush）与「遗憾缺席」（Stone）之间滑动一颗手绘小爱心；主菜胶囊选中时填满鼠尾草绿；人数步进器变化时带 200ms 轻微缩放脉冲；提交后表单滑出、致谢卡 `ThankYouCard` 滑入（上移 16px，320ms `--ease-io`，`AnimatePresence mode='wait'`），卡片上的爱心在 700ms 内描边绘出轮廓。
- 动效：FAQ 折叠面板——高度 0 至 auto 且透明度 0 至 1，耗时 340ms `--ease-io`；Plus 图标旋转 45° 变为 X。
- 动效：礼单卡片——悬停上浮 4px，手绘丝带由微倾 6px 归正为 0。
- 动效：页头——初始透明置于象牙白底上配 Ink 文字；滚动超过 40px 后转为 92% 透明 Ivory、配合 `backdrop-filter: blur(8px)` 与 1px Rule 底边，过渡 250ms。锚点导航常驻可见并带 `.link-draw` 下划线动画。
- 动效：`prefers-reduced-motion: reduce`——关闭照片缩放与视差、姓名上浮、枝叶与爱心描边、数字滚动及布局动画（直接静止呈现，倒计时数字瞬切），保留色彩与边框悬停反馈。通过 `index.css` 中的 `@media` 与组件内的 Motion `useReducedMotion` 共同实现。
- 视觉与图像：仅使用温润浪漫的真实感摄影，全部六张均为本模板同风格定制：柔和花园自然光、象牙白与鼠尾草绿点缀腮红粉、浅景深与细腻胶片颗粒。画面绝不出现人物——仅拍摄场地、花艺、请柬文具、餐桌布置与烛光，无人脸、无人手、无手指戴戒。画面中不出现任何可读文字，请柬纸品保持空白。每张照片均采用 `object-fit: cover` 并按「素材」所列设置 `object-position`，14px 圆角无阴影，象牙白底上的照片配 1px Rule 细框。照片下方附 Jost 13px Olive 图注。代码绘制元素包括：四角植物枝叶、章节节点、时间轴圆点、小爱心、场地手绘草图与礼单占位卡片。图标仅用 `lucide-react`，描边宽度 1.5。

## 页面与区块
### 婚礼请柬 (`index.html`)
1. **内容文件与文案规则** — 下方全部文案均基于默认值编写（`[BRAND]` = 林知夏 & 周明朗，`[VENUE]` = 浅溪谷仓，`[CITY]` = 湖州德清，`[DATE]` = 2027年6月12日）。请将每句文案、数值与列表放入 `src/content.ts` 并从中渲染。若任意变量值变动，须同步重写所有标题、故事章节、日程条目、酒店、交通指引、菜单、FAQ 回答与礼单卡片，使其真实贴合新设定，同时保持原有结构与数量（4 段故事、6–7 条日程、2 家酒店、3 道主菜、5 条 FAQ、3 张礼单卡片）。所有人物、地点、酒店与商店均为虚构。贯穿全页的设定细节：话题标签 `#知夏与明朗`；下午 15:00 于 [VENUE] 举行仪式；场地是一座建于上世纪的翻新木结构谷仓及庭院花园；14:30 起签到入场；高铁至德清站后打车约 10 分钟；自驾距市区约两小时车程，草坪停车区免费停放；两家合作酒店于 14:00 与 14:20 发接驳巴士，晚间 23:30 起循环送回；酒店两家——「浅溪小筑」步行五分钟即达（链接 `'#'` 占位）、「溪畔旅舍」车程十分钟（链接 `'#'`）；三道主菜——「慢炖红酒牛肋配根茎时蔬」「香草烤三文鱼配茴香」「田园青豆烩饭」；忌口备注自由填写；着装建议「花园正装，草地仪式建议粗跟鞋或平底鞋」；无手机仪式；次日早午餐欢迎小朋友，晚宴仅限成人；礼单三家虚构小店（「炉边杂货铺」「漫游旅社」「厨房小花园」），链接均为 `'#'`。
   布局：无
   动效：无
2. **页头（锚点导航）** — 居中字标：新人简称「夏 & 朗」（或对应首字母）以 Gilda Display 20px 排版并链接至 `./index.html`。下方锚点导航（Jost 500 14px，字距 0.08em）：「我们的故事」→ `#story`、「当日日程」→ `#day`、「出行与住宿」→ `#travel`、「出席回执」→ `#rsvp`、「常见问题」→ `#faq`、「婚礼礼单」→ `#registry`。移动端导航在字标下方支持横向滚动。「出席回执」链接后方紧跟一颗腮红粉手绘小爱心。
   布局：固定顶部，滚动超 40px 后呈 92% Ivory 加模糊，总高 104px（字标行 56px + 导航行 48px），容器居中；`body` 预留对应顶部内边距。
3. **首屏** — 上半区：照片 `hero-barn.webp`（容器通栏，桌面端 21:9、移动端 16:10），底部边缘融有一层柔和象牙白渐变。下方于象牙白底居中排布：带小枝叶的眉题「谨携双方父母诚挚邀请」；以 H1 字号分列两侧的「林知夏」与「周明朗」，中间以 Jost 300 斜体鼠尾草绿 `&` 连接；其下 Jost 300 20px「[VENUE] · [CITY]」；随后 Jost 400 16px Olive「请为我们预留 [DATE] 的午后」；再下 Blush 500 话题标签「#知夏与明朗」。接着是倒计时：四格并排（Gilda Display 400 40px Ink 数字配 Jost 500 11px 大写字距 0.18em Olive 标签）「天 · 时 · 分 · 秒」，倒数至 [DATE] 15:00 当地时间。倒计时下方一枚主按钮「4 月 1 日前回复出席」→ `#rsvp` 与次按钮「查看当日日程」→ `#day`。底部小字：「纸质请柬随后寄出，最新动态以本页为准。」
   布局：首屏照片配 1px Rule 边框、14px 圆角，距页头 32px。640px 以下姓名折行，`&` 独立居中成行。倒计时四格间以 1px Rule 竖线分隔，总高 48px，上下配内缩 20% 的 1px Rule 横线。双按钮居中、间距 16px，说明小字位于下方 24px。
4. **我们的故事** — 区块 `id='story'`。眉题「一路走来」，H2「四个章节，一座谷仓。」沿纵向细线排布四章：1）节点「2019」—「一把借出的伞」—「知夏在书店门口借了明朗一把伞，三周后伞还回来了，夹着一张她从没喝过的两杯咖啡小票。他算清了账，她选了原谅。」2）「2021」—「一间公寓，两架书」—「一次跨城搬家变成了一份合租合同。两个书架磨合得磕磕绊绊，其余一切顺理成章。」3）「2024」—「那句提问」—「在那把伞最终报废的石桥上，明朗开口求婚。话还没说完知夏就应了一声好，这件事他至今没忘拿来打趣。」4）「2027」—「此刻有你」—「[CITY]的一座谷仓，所有我们在乎的人，还有一份开头还算斯文的歌单。谢谢你成为第四章。」
   布局：象牙白底，标题居中。章节桌面端以中偏左竖线排布（年份以 Gilda 28px Sage 置线左，卡片置线右），768px 以下纵向堆叠。卡片 Paper 底、1px Rule 边框、内边距 28px，标题 Gilda 24px，正文 Jost 16px / 1.8。
5. **当日日程** — 区块 `id='day'`。眉题「6 月 12 日」，H2「这一天的模样。」纵向时间轴：「14:30 — 签到与冰柠茶」—「大门敞开，找个位子、找位老友、找片树荫。」；「15:00 — 花园仪式」—「就在庭院里。请放下手机专心在场——我们的摄影师手很快，放心。」；「16:00 — 草坪鸡尾酒」—「好胜的去玩草坪游戏，通透的坐下来聊聊天。」；「18:00 — 谷仓晚宴」—「长桌相聚，简短致辞，三道主菜任选其一。」；「20:00 — 祝酒与切蛋糕」—「想说的话现在就说，或者先举杯气泡酒。」；「21:00 — 舞池开场」—「乐队开头很斯文，半小时后就不一定了。」；「23:30 — 尾曲与接驳车」—「接驳巴士往返两家酒店，直到送完最后一位宾客。」
   布局：亚麻米背景，标题居中。时间轴左侧 32px 细线列配鼠尾草绿节点，时刻采用一致样式（数字以 Jost 500 16px `tabular-nums` 配 Gilda 时段标签），标题 Gilda 24px，说明 Jost 15px Olive。各行错落显现，以 1px Rule 分隔。时间轴下方三图并排展示条（`flowers-table.webp`「当日花色」、`stationery.webp`「纸品请柬」、`candles-evening.webp`「入夜烛光」），4:3 比例，下方配图注。
6. **出行与住宿** — 区块 `id='travel'`。眉题「怎么来、住哪里」，H2「谷仓、软床与归途。」左栏为 `VenueSketch`（内联 SVG 谷仓与花园手绘线稿，以 Sage 标注「[VENUE]」）及场地说明：「一座距镇中心十分钟车程的翻新老谷仓——草坪举行仪式，串灯点亮舞池，大草坡方便停车。地面为草地：建议穿粗跟鞋或平底鞋，细高跟容易陷进去。」三行交通指引配 Lucide 图标：`TrainFront`「乘高铁」—「高铁抵达德清站后打车约 10 分钟即达。临近婚期我们会整理一份拼车清单。」；`Car`「自驾前往」—「距市区约两小时车程，看到摆满大南瓜的农家摊位右转就是。草坪区可免费停车，顺着串灯指引开。」；`Bus`「接驳巴士」—「两家合作酒店于 14:00 与 14:20 发车接送，晚间尾曲后循环送回，直到大家安全到店。」右栏两张 Paper 酒店卡片：「浅溪小筑」—「距谷仓步行五分钟。3 月 1 日前以 [hashtag] 预留了十二间客房，预订时提及婚礼享协议价。」— 链接 `'#'` 备注「留待新人填入实际预订链接」；「溪畔旅舍」—「车程十分钟，早餐丰盛得值得专程驱车。宠物友好，欢迎带毛孩子同行。」— 链接 `'#'` 同款备注。
   布局：象牙白底，双栏结构：左 7 列排布草图与交通指引，右 4 列（偏移 1 列）纵向排布酒店卡、间距 24px。交通图标置于 44px 亚麻米圆角方块内。手绘草图 SVG `viewBox="0 0 480 360"`、宽 100%，Rule 描边配 Sage 点缀。
7. **RSVP 出席回执** — 区块 `id='rsvp'`。眉题「RSVP」，H2「说一声来（或者轻声告假）。」一张 Paper 面板内含：姓名输入框（占位提示「请填写信封上的姓名」）；出席开关——两枚带滑动爱心的胶囊按钮，「欣然赴约」（激活呈 Blush）/「遗憾缺席」（激活呈 Stone）；同行人数步进器「同行席位」1–4（Minus/Plus 按钮，数字 Gilda 28px）；主菜选择（三枚带一行辅注的胶囊）：「慢炖红酒牛肋配根茎时蔬」—「带骨牛肋、胡萝卜、土豆泥」、「香草烤三文鱼配茴香」—「香草黄油、小土豆」、「田园青豆烩饭」—「青豆、薄荷、帕玛森芝士——素食主菜」；忌口备注输入框（占位提示「过敏食材、饮食禁忌或特别偏好」）；点歌输入框（占位提示「一首能点燃舞池的歌」）；主按钮「保存我们的回执」，附注「仅保存在当前浏览器本地，不会上传至任何服务器；新人会点着蜡烛慢慢核对名单。」提交校验通过（姓名、出席意向及主菜必填）后，在亚麻米底卡片上展示 `ThankYouCard`——描边动画爱心、Gilda 32px「谢谢你，[NAME]。」、回执摘要（「2 个席位 · 香草烤三文鱼配茴香」，缺席时显示「我们会想念你——现场替你举杯。」，并回显忌口与点歌）、以及「修改回执」（返回预填表单）与「回到当日日程」→ `#day` 两个按钮。状态持久化于 `localStorage`。
   布局：亚麻米背景。面板居中最大宽 680px，内边距 32px，1px Rule 边框，14px 圆角。输入框通栏，间距 16px；胶囊自动换行；步进器居中。480px 以下面板内边距收为 20px。
8. **常见问题** — 区块 `id='faq'`。眉题「贴心问答」，H2「找双方妈妈打听前，先看这里。」五组折叠问答：1）「着装有什么建议？」—「花园正装即可：亚麻、碎花或一顶礼帽都很合适。仪式在草坪举行，粗跟鞋更友好，细高跟会陷进泥土。」2）「可以带小朋友来吗？」—「周日早午餐热烈欢迎小朋友来热闹；周六晚宴仅限成人参加，除了两位签了约的小花童。」3）「现场可以拍照吗？」—「仪式全程请收起手机，好好留在回忆里。交换誓言与吻礼之后，欢迎尽情拍并带上 [hashtag]。」4）「需要准备礼物吗？」—「你们能来就是最好的礼物；下方礼单仅供实在拗不过的亲友参考——三家小店，没有成套瓷器，也没有水晶杯。」5）「万一下雨怎么办？」—「谷仓装得下所有人，花园仪式会无缝移入室内并点亮串灯。婚礼落雨是好彩头，沾不沾泥全看鞋子选得对不对。」
   布局：象牙白底，折叠行以 1px Rule 分隔，问题 Gilda 22px，答案 Jost 16px / 1.8 最大宽 64ch，右侧配 Plus 图标。容器最大宽 720px。
9. **婚礼礼单** — 区块 `id='registry'`。眉题「给拗不过的亲友」，H2「三家小店，不收成套瓷器。」三张手绘风格 `RegistryCard`（SVG：Rule 线条与 Sage 点缀绘出小店门面立面图，店名用 Gilda 排版）：「炉边杂货铺」—「为我们还没买到、但迟早会拥有的壁炉提前攒物件。」— 按钮「前往查看」（链接 `'#'`，小注「占位链接」）；「漫游旅社」—「藏在小店里的蜜月基金：支持一场真正会出发的旅行。」—「前往查看」（`'#'`）；「厨房小花园」—「种子、园艺工具，还有一把好用到离谱的厨刀。」—「前往查看」（`'#'`）。下方一句补充：「或者干脆带一瓶红酒来——干型、不拘酒标。我们在攒酒窖，不是办展览。」
   布局：亚麻米背景。桌面端三等分、间距 24px；卡片 Paper 底、1px Rule 边框、内边距 28px，顶部店面 SVG 宽 100%、4:3 比例。860px 以下纵向堆叠。
10. **页脚** — 象牙白底配 1px Rule 顶边。居中依次排布：鼠尾草绿小枝叶、Gilda 24px 新人简称「夏 & 朗」、Jost 400 14px Olive「[VENUE] · [CITY] · [DATE]」、Blush 500 14px 话题标签、以及 Jost 300 14px Stone「用爱与一张共享表格搭建而成。」及可选 [CREDIT] 链接。不放社交图标与邮箱——找新人请直接打电话，就像 2019 年那样。
   布局：上下内边距 64px，居中纵排，间距 16px。

## 素材
- image：本设计定制模板照片（可随模板免费再分发）。请用 `curl -L -o` 分别下载至 `public/images/`：https://media.vibefather.ai/assets/2364ee3f-9bc9-48a8-bff1-bcd52aa512d9/hero-barn.webp → `public/images/hero-barn.webp`（首屏；`object-position: 50% 55%`；alt「挂满串灯、排好花园座椅、静候仪式的翻新谷仓」）；https://media.vibefather.ai/assets/2364ee3f-9bc9-48a8-bff1-bcd52aa512d9/flowers-table.webp → `public/images/flowers-table.webp`（日程照片条；alt「亚麻餐桌上的鼠尾草绿桉树叶与腮红粉花艺」）；https://media.vibefather.ai/assets/2364ee3f-9bc9-48a8-bff1-bcd52aa512d9/stationery.webp → `public/images/stationery.webp`（日程照片条；alt「配火漆印章与鼠尾草绿丝带的空白象牙白婚礼纸品」）；https://media.vibefather.ai/assets/2364ee3f-9bc9-48a8-bff1-bcd52aa512d9/candles-evening.webp → `public/images/candles-evening.webp`（日程照片条；alt「暮色中谷仓长宴桌上玻璃烛台里的细长蜡烛」）；https://media.vibefather.ai/assets/2364ee3f-9bc9-48a8-bff1-bcd52aa512d9/garden-path.webp → `public/images/garden-path.webp`（桌面端故事区块第 3 与第 4 章之间的侧边配图；alt「通往简约白桦拱门的花园小径」）；https://media.vibefather.ai/assets/2364ee3f-9bc9-48a8-bff1-bcd52aa512d9/table-setting.webp → `public/images/table-setting.webp`（RSVP 区块面板上方的侧边小图；alt「象牙白亚麻桌布配鼠尾草绿餐巾的单人餐位布置」）。共计六个文件。
- image：在项目根目录编写 `ASSETS.md` 表格，含路径、来源 URL、作者、许可证——每张照片各占一行（来源 `'media.vibefather.ai, made for this template'`，作者 `'VibeFather'`，许可证 `'Distributed with the template'`），另列 `@fontsource/gilda-display`、`@fontsource/jost`（OFL-1.1）与 `lucide-react`（ISC）。切勿用图库网站（Unsplash、Pexels、Pixabay）或含有人物、人脸、人手、戴戒手指或请柬可读文字的图片替换。
- icon：仅使用 `lucide-react`：`Heart`、`Minus`、`Plus`、`TrainFront`、`Car`、`Bus`、`Check`、`Clock`、`MapPin`、`GlassWater`、`Music`。描边宽 1.5、尺寸 16–24px、继承文字颜色。手写 `public/favicon.svg`：`viewBox="0 0 32 32"`，32×32 圆角矩形（`rx 9`）填充 `#F8F5EE` 配 1px Sage（`#8A9B84`）边框，居中一枚 Blush（`#C98D84`）爱心图形。不再额外制作 Logo，新人简称始终以字体排版呈现。
- font：安装 `@fontsource/gilda-display` 与 `@fontsource/jost`，按「项目配置」要求在 `src/fonts.ts` 中导入，由 Vite 将 `woff2` 打包进 `dist/`。
- image：代码绘制元素：四角植物枝叶与眉题小枝、章节圆点、时间轴节点、RSVP 爱心、场地草图（谷仓线稿）与三张礼单小店门面占位图。不引入其他位图、插画或地图瓦片。

## 禁忌事项
- 严禁搭建后端、对外提交表单或请求任何 API：RSVP 回执与致谢卡仅运行于浏览器本地（`localStorage`），不向外部发送任何数据，并在表单说明中如实告知。
- 本单页所有导航链接均为页内锚点（`./index.html#story`、`#day`、`#travel`、`#rsvp`、`#faq`、`#registry`）；酒店与礼单链接均为 `'#'` 占位，留待新人自行填写，不得链向真实商店。
- 所有资源均本地自托管：字体经由 Fontsource、图标来自 npm 包或内联 SVG、图片下载至 `public/images/`。严禁 CDN `<script>` 或 `<link>`、Google Fonts 或统计分析。
- 生产构建须压缩、不输出 source map、不将 `src/` 复制到 `dist/`，仅需单条 `npm run build` 命令，且 `dist/` 总大小控制在 10 MB 以内。
- 严禁出现真实场地、真实酒店、真实礼单商店或真实新人信息；照片不得出现人脸、手部或人物；请柬文具照保持空白无字。
- 严禁出现任何真实新人的日期；倒计时仅针对 [DATE] 变量；页面不额外显示其他日历日期（RSVP 截止时间仅在文案中提及）。
- 除页脚可选署名链接外，站内不得提及 VibeFather 或其他真实品牌；全部文案均为原创自然简体中文。
- 全局遵循 `prefers-reduced-motion`：关闭视差、枝叶与爱心描边、数字滑换与错落显现；保留颜色与边框悬停变化。
- 须在 1440×900 桌面端与 390×844 移动端下保持零控制台报错；RSVP 支持纯键盘操作，且每个交互控件均具备清晰可见的聚焦环。
- 保持文案具体真挚：不用占位乱文，不用婚柬套话（「欢迎见证我们的幸福旅程」等）；每条时刻、店铺与酒店均从 `src/content.ts` 读取。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/wedding-invitation-and-rsvp-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 申请移除：https://vibefather.ai/takedown
