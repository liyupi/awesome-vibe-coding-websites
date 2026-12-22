> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 教会社区网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余一切保持不变。

## 简介
为位于 [CITY]、由 [PASTOR] 带领、气质呈「[VIBE]」的社区教会 [CHURCH] 打造的单页网站。页面须传递毫无压迫感的欢迎之意：包含聚会时间与到访须知、四项固定社区活动、支持按系列与讲员筛选的八篇讲道归档、六个成长小组、不涉及在线支付的奉献说明、到访三步指引，以及在浏览器本地确认的「打个招呼」表单。全站仅设单页 `index.html`，通过区块锚点（`#services`、`#events`、`#sermons`、`#groups`、`#giving`、`#visit`）组织。一切运行于浏览器端，不向任何服务器提交数据。

- 受众：周六晚上九点忐忑搜索「附近的教会」的新朋友，以及查询今晚小组安排的老成员。他们关心聚会时间、真实停车情况、着装要求，以及一张看起来和善的面孔。
- 目标：引导新朋友计划首次到访，并帮助老成员找到合适的小组。访客在十秒内即可看到聚会时间与到访 CTA；两分钟内即可读完到访须知并感受到牧者的温和语调。
- 语调：温暖、平实、好客。句式简短，不带未经解释的圈内术语，对停车位带一点温和的幽默。以真诚的款待而非堆砌词藻来传达信仰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/sortsmillgoudy (OFL-1.1)、@fontsource-variable/source-sans-3 (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。项目根目录仅设一个 HTML 页面：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名注册设计规范中的所有颜色（`warmwhite`、`stonepaper`、`card`、`teal`、`teal-deep`、`teal-mist`、`ink`、`slate`、`wheat`、`rule`），并设置 `fontFamily`: `display: ['Sorts Mill Goudy', 'Georgia', 'serif']`、`sans: ['Source Sans 3 Variable', 'system-ui', 'sans-serif']`。将默认 `borderRadius` 设为 `12px`，添加 `maxWidth: { container: '1120px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/sortsmillgoudy/400.css'` 与 `'@fontsource-variable/source-sans-3'`；在入口文件中导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（所有文案、讲道、活动、小组、时间与图片路径，均带类型定义）、`src/lib/brand.ts`（`churchSlug` 为 [CHURCH] 规范化后的安全标识，或将连续非字母数字字符替换为 `'-'`、`emailDomain` 为去除连字符的 slug 拼上 `'.org'`）、`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写，键名以 `churchSlug + ':'` 为前缀）、`src/lib/useOpenNow.ts`（依据聚会时间表与客户端时钟判断当前是否开放）、`src/lib/sermonFilters.ts`（`applyFilters(sermons, { series, speaker })`）。
  - 状态管理：`src/store/hello.ts` 是一个轻量的外部 Store（`useSyncExternalStore`），保存 `{ name, email, note, sent }` 并持久化到 `localStorage` 键 `churchSlug + ':hello'`。
  - `src/components/` 中的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`；`Hero.tsx`、`Services.tsx`（`WhatToExpect.tsx`）、`Events.tsx`（`EventCard.tsx`）、`Sermons.tsx`（`FilterChips.tsx`、`SermonRow.tsx`）、`Groups.tsx`（`GroupCard.tsx`）、`Giving.tsx`、`Visit.tsx`（`StepCard.tsx`、`HelloForm.tsx`、`SaidHello.tsx`）、`PastorNote.tsx`。由 `src/pages/Home.tsx` 组合呈现。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」下列出的全部图片下载至 `public/images/`。构建过程本身不发起任何网络拉取。
  - 按「素材」要求编写 `public/favicon.svg`。`index.html`：`<meta name='theme-color' content='#FAF7F0'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[CHURCH] — 位于[CITY]的社区教会</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与四张图片。总体积控制在 8 MB 以内。

## 变量
- [CHURCH] — 教会名称（默认：「磐石邻舍」）。虚构教会名称。用于文字标识、标题、页脚、邮箱（`hello@` + 去除连字符的 `churchSlug` + `'.org'`）以及 `localStorage` 键名。严禁使用真实会众名称。
- [CITY] — 所在城市（默认：「田纳西州纳什维尔」）。教会聚会所在城市。用于标题、首屏、路线指引与页脚。城市可真实，街道名须虚构。
- [PASTOR] — 牧师姓名（默认：「埃琳娜·马什牧师」）。虚构主任牧师姓名。用于欢迎寄语、讲道讲员列表及打招呼表单回复文案。严禁使用真实教牧人员姓名。
- [VIBE] — 社区氛围（默认：「邻里相伴、质朴不插电、真诚敞开」）。描述社区气质的一句短语，驱动首屏文案与到访须知。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/church-community-website（默认：yes；删除本行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同篇幅、语调与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需修改组件即可替换内容。

## 设计规范
### 配色
- 暖白 `#FAF7F0` — 全局页面背景色。
- 石纸 `#F0EBE0` — 交替区块背景（活动、小组）、芯片底色、悬停填充。
- 卡片白 `#FFFFFF` — 讲道列表行、活动卡片、打招呼面板。
- 松石青 `#2F6B5E` — 主色调：标题点缀、按钮、已选芯片、焦点轮廓环、系列圆点。
- 深松青 `#224F45` — 悬停态、页脚背景色。
- 青雾 `#E2EEEA` — 已选芯片浅底、图标底托。
- 墨褐 `#2C2A24` — 标题与正文文字、图标颜色。
- 岩灰 `#6B675D` — 次要文字、说明文字、眉标、非开放状态。
- 麦穗金 `#C9A54E` — 沉静的辅助色：活动星期方块、小组圆点、小型大写装饰。
- 细线 `#E4DDCE` — 1px 细线、卡片边框、输入框边框、分隔线。

### 排版
- 展示体：H1、H2、H3、讲道标题、小组名、文字标识 — Sorts Mill Goudy，温润书卷气：Sorts Mill Goudy (OFL)，字重 400
- 正文与界面：正文、眉标、按钮、表单、说明文字；时间使用等宽数字：Source Sans 3 (OFL)，字重 400/600/700

### 布局与动效
- 间距：8px 基础单位。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 100px、1024px 以下 76px、640px 以下 60px。字阶：H1 `clamp(42px, 6vw, 72px)` Sorts Mill Goudy 400、行高 1.08；H2 `clamp(28px, 3.8vw, 44px)` Goudy 400；H3 21px Goudy 400；讲道标题 Goudy 19px；导语 Source Sans 400 17.5px / 1.65 90% Ink；正文 15.5px / 1.7（`max-width 62ch`）；眉标 Source Sans 700 12px 大写 `letter-spacing 0.15em` Slate；图注 13px Slate。按钮：高 50px，Source Sans 700 14px。主按钮：Teal 填充、Card 文字。次按钮：1px Teal 描边。输入框：高 50px、1px Rule 边框、Card 填充、聚焦 Teal 边框。全局焦点环：2px Teal 轮廓外扩 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片均为 12px。仅胶囊按钮、开放状态圆点与筛选芯片使用 999px。
- 动效：缓动曲线：`--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)` 用于显现与筛选；`--ease-io cubic-bezier(0.65, 0, 0.35, 1)` 用于表单切换。从容不迫——宛如提早几分钟踏入大厅。
- 动效：显现：由 `<Reveal>` 包裹的模块起始为 `opacity 0`、`translateY(12px)`，进入视口 15% 时以 800ms `--ease-out` 平缓落定（Motion `whileInView`，`viewport once`）。同级元素错峰 80ms。
- 动效：首屏：礼堂照片在 2600ms 内提亮 4% 同时由 `1.03→1.0` 缩放；H1 缓步上浮；欢迎词下方绘出一条细麦穗金下划线，仅绘制一次。
- 动效：聚会时段：开放状态下「开放中」圆点轻柔脉动（1800ms，减弱动态效果下关闭）；当日聚会行的松石青标线滑入一次。
- 动效：讲道筛选：选中芯片时由青雾转松石青填充（150ms）；列表行以 `popLayout` 淡入重排（200ms 退出 / 380ms 滑移）；实时计数交叉淡变；筛选结果为空时显示「该组合暂无讲道记录——每周都会更新。」
- 动效：活动卡片：悬停时麦穗金星期方块提亮，卡片上浮 3px。
- 动效：小组：区块进入视口时圆点依序轻弹出现；悬停卡片上浮 2px。
- 动效：打招呼表单：校验未通过时轻晃 4px 并显示温和的内联提示；提交后以 320ms `--ease-io` 切换为 `SaidHello` 视图，代码绘制的麦穗金「你好，朋友」印章轻柔放大显现，展示「谢谢你，[NAME]。」「[PASTOR] 会亲自回复——通常在一天之内。」，并附预填原内容的「再多说几句」按钮。状态持久化至 `localStorage`。
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时于 280ms 内绘出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` — 关闭脉动、绘线、重排与错峰；所有元素静态就位；保留颜色与边框悬停反馈。在 `index.css` 中使用 CSS `@media`，并在组件中结合 Motion 的 `useReducedMotion`。
- 图像：柔和明亮的纪实风实景摄影，四张均为本模板同风格定制：晨光洒满的礼堂、砖墙与温润木饰、社区聚会空间与备好共餐的长桌——聚焦建筑与生活气息，绝不出现人群正面人脸或特定宗派礼仪符号。牧师肖像为 AI 生成的虚构人物（一位身穿芥末黄开衫、神情和蔼的四十几岁女性）——作为真实教会日后替换自家牧师照片的占位图。照片中无可读文字或标牌。每张照片均使用 `object-fit: cover` 搭配「素材」指定的 `object-position`，12px 圆角，无阴影。图注为 Source Sans 13px Slate。代码绘制元素：favicon、系列圆点、星期方块、欢迎印章与芯片。图标仅使用 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 社区教会主页（`index.html`）
1. **内容文件与文案规范** — 下方所有文案均基于默认值编写（[CHURCH] = 磐石邻舍，[CITY] = 田纳西州纳什维尔，[PASTOR] = 埃琳娜·马什牧师，[VIBE] = 邻里相伴、质朴不插电、真诚敞开）。将所有文案与列表存入 `src/content.ts` 并从中渲染。若任意变量值有变，请重写首屏、到访须知、四项活动、八篇讲道、六个小组、奉献说明与到访步骤，使其契合新教会且真实可信，同时保持相同结构与数量。所有人物、讲道与小组均为虚构；语调始终保持非宗派且热情好客。基础信息：虚构地址「[CITY]三叶草街 2209 号」；聚会时间周日 9:00 与 10:45（9:00 场次更安静）、周三 18:30（简朴三十分钟）；办公时间周一至周四 9:00–15:00；停车位于建筑后方停车场及三叶草街沿线；着装「真的随你日常怎么舒服怎么穿」；两场主日聚会均欢迎孩子。八篇讲道（标题 · 系列 · 讲员 · 时长）：「长桌之前」「先有归属」[PASTOR] 28 分钟；「不慌不忙的清晨」「安息片段」[PASTOR] 25 分钟；「一砖一瓦」「先有归属」「琼·奥卡福牧师（虚构）」31 分钟；「轻声说好」「安息片段」[PASTOR] 26 分钟；「叠衣神学」「日常时分」「琼·奥卡福牧师」24 分钟；「客房常开」「先有归属」[PASTOR] 29 分钟；「够用至周二」「日常时分」[PASTOR] 27 分钟；「敞手与敞门」「先有归属」「琼·奥卡福牧师」30 分钟。四项固定活动：「周三 · 社区共餐」「六点摆好长桌，人人入座吃饭，没人查名单」；「周四 · 青少年之夜」「六至十二年级，有讲规则的游戏，也有随性撒欢的玩法」；「周二（每月首个） · 诗班与爱哼歌的人」「免试音，绝不强迫独唱」；「周六（每月一次） · 街区修缮日」「打理花园、修补栅栏，还有甜甜圈」。六个小组：「周日早餐俱乐部」「九点场散会后，卡座里的日常聊信仰」每周日；「年轻家庭小组」「欢迎带娃，也欢迎热闹的小混乱」每周二；「弟兄晨会」「咖啡、经文与坦诚对话」每周三；「姐妹茶话圈」「热茶、共读，以及回荡满屋的笑声」每周四；「散步祈祷团」「慢慢走一英里，视天气而定」每周六；「餐桌教会」「一起做饭、一起吃饭、慢慢聊到不想走」每月一次周五。
   布局：无
   动效：无
2. **页眉** — 左侧：文字标识「[CHURCH]」（Goudy 21px），下方小字「社区教会 · [CITY]」（10px 大写 Slate），链接至 `./index.html`。右侧导航（Source Sans 600 14px）：「聚会」→ `#services`、「活动」→ `#events`、「讲道」→ `#sermons`、「小组」→ `#groups`；以及一枚松石青小按钮「计划到访」→ `#visit`。800px 以下：仅保留文字标识与到访按钮。
   布局：顶部吸顶，高 72px，Warm White/95% 背景模糊，底部 Rule 细线。
3. **首屏** — 全出血 `sanctuary-light.webp`（88svh，最小 600px）叠柔光遮罩。眉标（80% 骨白）：「社区教会 · [CITY]」。两行 H1：「按你本来的样子前来。」/「*真的。*」导语（85% 骨白，`max-width 500px`）：「[CHURCH] 是[VIBE]的社区——周日两场聚会、周三一顿共餐，还有一扇从不设着装门槛的前门。」主按钮「计划到访」→ `#visit`，照片上次按钮「到访须知」→ `#services`。底部信息带（深松青 70% 透明底）：「周日 9:00 与 10:45」·「建筑后方免费停车」·「两场均欢迎孩童」。
   布局：照片 `object-position 50% 50%`；渐变遮罩 Warm White `0.1→0.05→0.65`；内容锚定左下角距底 112px。
4. **聚会时间与到访须知** — 区块 `id='services'`。眉标「相聚时刻」，H2「周日两场，周三一场。」聚会时间行（时间、名称、一句话说明、当日高亮）：「9:00 · 静谧场」「较早一场：孩子少些，静默多些」；「10:45 · 满堂场」「稍晚一场：老少同堂，声响满屋」；「周三 18:30 · 周中歇息」「简朴三十分钟，七点准时结束」。`WhatToExpect` 三张卡片：「着装」「怎么自在怎么穿——讲台边早见过无数双跑鞋」；「孩童」「两场都欢迎；10:45 场有儿童专属片刻，之后可自由选择儿童活动室」；「停车」「建筑后方停车场或三叶草街路边；步行不过一个街口」。
   布局：Warm White 背景。聚会时间行以细线分隔，`max-width 720px`；须知卡片为 Stonepaper 底色三列布局，间距 20px。
5. **社区活动** — 区块 `id='events'`。眉标「每月常设」，H2「四项固定相聚。」`EventCard` 卡片（麦穗金星期方块、活动名、简介）：呈现四项活动清单。注脚：「详尽安排刊于简报——照老规矩，门口备有纸质印刷版。」
   布局：Stonepaper 背景；2x2 票根风卡片，间距 20px；星期方块为麦穗金底配松石青星期简称。
6. **讲道归档** — 区块 `id='sermons'`。眉标「讲道归档」，H2「八篇近期分享。」`FilterChips` 筛选芯片：系列（全部、先有归属、安息片段、日常时分）与讲员（全部、[PASTOR]、琼·奥卡福牧师）；实时计数「共 8 篇讲道」。`SermonRow` 列表行：标题（Goudy）、系列圆点 + 标签、讲员、时长；筛选时列表行平滑重排；每行播放入口指向 `#placeholder`，并附小字说明「真实站点将在此挂载录音」。
   布局：Warm White 背景；细线分隔，`max-width 780px`；筛选芯片滚动时吸顶于页眉下方。
7. **成长小组** — 区块 `id='groups'`。眉标「成长小组」，H2「六条走进门的路。」`GroupCard` 卡片（圆点、组名、简介、聚会频次）：呈现六个小组清单。注脚：「各小组随季节开合；周四姐妹圈的存续时间，平均比每位成员换过的三辆车还要久（示例）。」
   布局：Stonepaper 背景；3x2 网格，间距 20px；卡片采用 Card 白底与 Rule 边框。
8. **奉献说明与牧师寄语** — 区块 `id='giving'`。眉标「奉献参与」，H2「如你乐意。」三行安静说明：「现场投入」「门口木箱，不必使用信封」；「银行转账」「账号印于纸卡——向任意招待员索取即可」；「时间与专长」「共餐备菜、花园打理、修补栅栏：亲手帮忙分外珍贵」。说明文字：「本演示页面不处理任何款项；真实站点会逐项写明每笔资金的去向。」身旁放置 `PastorNote`：`pastor-elena.webp` 肖像（3:4），图注「[PASTOR] — 虚构牧师」，寄语：「打招呼表单由我亲自查阅回复。无论你在寻找什么，或者心里正顾虑什么，都欢迎直说。」
   布局：Warm White 背景；奉献说明占 6 列以细线分隔；牧师寄语占 4 列偏移 1 列，肖像居上。
9. **计划到访与页脚** — 区块 `id='visit'`。眉标「计划到访」，H2「轻松三步。」`StepCard` 卡片：1）「挑一个时段」「9:00 偏安静，10:45 最热闹」；2）「停车步行」「停在楼后停车场；周日侧门就是正门」；3）「打个招呼——或不打也行」「没人会当众点名介绍你；下方的表单只留给希望提前被惦记的朋友。」位于 Card 面板的 `HelloForm`：姓名、邮箱、留言（占位提示「任何想让我们知道的事——或什么都不写也行」）；主按钮「打个招呼」，下方说明「仅保存于本浏览器——真实站点将发信给 [PASTOR]，此处不会发送任何数据。」`SaidHello` 状态：麦穗金印章、「谢谢你，[NAME]。」「[PASTOR] 会亲自回复——通常在一天之内。」及预填原信息的「再多说几句」按钮。页脚（深松青底、骨白字）：文字标识、「[CITY]三叶草街 2209 号」、`hello@` + `emailDomain`、`(615) 555-0172` `tel:` 链接、区块锚点；底行「© [CHURCH]。欢迎每一个人；停车一律免费。」
   布局：步骤为三列带编号圆点；表单 `max-width 560px`；页脚为三段式横排，底行上方配 10% 骨白细线。

## 素材
- 图片：专为本设计定制的模板摄影（可随模板自由再分发）。使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/6de4164a-09df-48f4-bff8-f9883994b202/sanctuary-light.webp → `public/images/sanctuary-light.webp`（首屏；`object-position 50% 50%`；alt「晨光透过高窗洒入的礼堂」）；https://media.vibefather.ai/assets/6de4164a-09df-48f4-bff8-f9883994b202/community-table.webp → `public/images/community-table.webp`（活动区配图；alt「为社区共餐摆好餐具的长桌」）；https://media.vibefather.ai/assets/6de4164a-09df-48f4-bff8-f9883994b202/brick-entry.webp → `public/images/brick-entry.webp`（到访区配图；alt「带木门与暖灯笼的红砖入口」）；https://media.vibefather.ai/assets/6de4164a-09df-48f4-bff8-f9883994b202/pastor-elena.webp → `public/images/pastor-elena.webp`（牧师寄语；alt「埃琳娜·马什牧师，虚构人物」）。共计四个文件。
- 图片：在项目根目录编写 `ASSETS.md`，以表格列出：路径、来源 URL、作者、许可协议——每张照片占一行（来源「media.vibefather.ai, made for this template」，作者「VibeFather」，许可「Distributed with the template」），另列 `@fontsource/sortsmillgoudy` 与 `@fontsource-variable/source-sans-3` (OFL-1.1) 及 `lucide-react` (ISC)。牧师肖像遵循人像规范，为 AI 生成的虚构人物；所有照片中均不得出现会众人脸、可读标牌或特定宗派礼仪符号。
- 图标：仅使用 `lucide-react`：`Clock`、`Users`、`MapPin`、`Car`、`Baby`、`Coffee`、`Music`、`Hammer`、`Check`、`Plus`。描边宽度 1.75，尺寸 16–24px，继承文字颜色。系列圆点、星期方块、欢迎印章与 favicon 均由 SVG 绘制。`public/favicon.svg`：`viewBox 0 0 32 32`，一个 `32x32` 圆角 `rx 9` 填充 `#2F6B5E` 的矩形，内含 Card (`#FFFFFF`) 色敞开拱门图形。不设其他 Logo：教会名称始终以纯文字排版；favicon 中不使用十字架或宗派徽记——保持纯粹建筑意象。
- 字体：按配置说明安装 `@fontsource/sortsmillgoudy` 与 `@fontsource-variable/source-sans-3`，并在 `src/fonts.ts` 中导入。Vite 会将 woff2 字体打包至 `dist/`。
- 图片：代码绘制元素：系列圆点、星期方块、印章、芯片与 favicon。除上述四张照片外不添加任何位图；无插画；无地图瓦片。

## 禁忌事项
- 无后端、无表单提交、无任何 API `fetch` 请求——且绝不接入任何形式的在线支付：奉献仅作文字说明；打招呼表单仅在浏览器本地保存并明确告知访客。
- 本单页中的所有站内链接均为锚点（`./index.html#services`、`#events`、`#sermons`、`#groups`、`#giving`、`#visit`）及页脚 `mailto`。
- 严禁出现真实教会、神职人员、宗派或其徽记；图片与 favicon 中不得出现特定宗派礼仪符号；无会众人脸；无可读标牌。
- 全部资源自托管：字体通过 Fontsource 引入，图标通过 npm 包或内联 SVG 实现，图片下载至 `public/images/`。严禁任何 CDN `<script>` 或 `<link>` 标签、无 Google Fonts、无统计代码。
- 生产构建：代码压缩、无 source map、不将 `src/` 复制到 `dist/`、单条命令 `npm run build`、`dist/` 产物控制在 8 MB 以内。
- 牧师肖像为 AI 生成的虚构人物，并非任何现实个人；全站语调始终保持友善好客且无宗派排他性。
- 全站不出现具体日期或年份；活动与小组以星期循环命名；讲道列表仅标注时长而不写日期；页面从不展示「今天」的具体日期。
- 除页脚可选的署名链接外，站内绝不提及 VibeFather 或任何其他品牌；全部文案均为地道虚构简体中文。
- 遵循 `prefers-reduced-motion`：关闭脉动、绘线、重排与错峰；元素保持静态；保留色彩与边框悬停状态。
- 页面必须在 1440×900 桌面端与 390×844 移动端零控制台报错正常运行；芯片、列表行与表单均支持纯键盘操作并具备清晰的焦点环。
- 文案保持平实好客：无 lorem 占位文、无不加解释的圈内术语；每项聚会时间、小组与讲道均集中存放在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/church-community-website · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 申请下架：https://vibefather.ai/takedown
