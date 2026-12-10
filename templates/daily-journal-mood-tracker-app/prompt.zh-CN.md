> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 每日日志心情追踪应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款宁静、暖亚麻色调的无边框移动优先每日反思日志与心情追踪 PWA，包含 5 种心情与精力签到编辑器、引导式写作提示随机切换、可搜索的时间线信息流、交互式 12 周 SVG 心情马赛克热力图、习惯关联洞察、JSON 导出，以及完整的 localStorage 持久化。

- 受众：正念每日记录者、独立健康领域创始人，以及打造温暖、私密、离线优先的个人实用型 PWA 的移动网页设计师。
- 目标：让记录 60 秒的每日反思感觉平静、有触感，并随着数周内视觉化心情模式的出现而带来深度满足感。
- 基调：温暖的档案文具风——不慌不忙、有人情味、宁静的植物色调，毫无临床仪表盘式的冷感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 日记应用名称（默认：“FolioDay”）。虚构的温暖日常反思与心情 PWA
- [GREETING_NAME] — 用户名字（默认：“Maya”）。显示在安静的每日问候中的名字
- [DAILY_GOAL_WORDS] — 温和的写作提示（默认：“80 words”）。柔和的反思目标徽章
- [DEFAULT_PROMPT] — 初始反思提示（默认：“What gave you quiet energy today, and what drained it?”）。入门引导反思问题
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/daily-journal-mood-tracker-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- linen-paper `#F7F4EE` — 温暖的档案文具风移动端画布
- card-cream `#FFFFFF` — 悬浮的反思卡片、输入框与底部导航
- espresso-ink `#1E1B18` — 主要日记标题与正文
- taupe-muted `#6B645B` — 时间戳、字数统计与次要提示
- mood-sage `#4A7C59` — Radiant 与 Grounded 的积极植物系色标
- mood-ochre `#C88A3B` — Reflective 与温暖日落高亮
- mood-slate `#64748B` — Stretched 与 Weary 的柔和冷色色标

### 字体排印
- 问候语、提示语与反思条目标题：Fraunces（OFL），字重 400/500/600
- 日记正文、心情标签与导航：Plus Jakarta Sans（OFL），字重 400/500/600
- 连续记录天数、字数计数器与相对日期戳：IBM Plex Mono（OFL），字重 400/500

### 布局与动效
- 间距：真正的零边框移动优先 PWA，在 390x844 上边到边铺满，并在 1440x900 桌面端以 max-w-[440px] 平静居中（不要伪造 iPhone 边框/刘海），配 64px 底部标签栏和 >= 44px 触控目标。
- 圆角：16px 柔和纸质卡片，心情与习惯标签为完整胶囊形。
- 动效：点击植物系心情色标时，呈现轻柔的弹簧高亮
- 动效：点击 12 周 SVG Mood Heatmap 上任意日期单元格时，呈现平滑的格子选中预览
- 图像：纯粹精致的植物系编辑式 UI：5 个自定义清晰 SVG 植物心情字形、可交互的 12 周 SVG Mood Mosaic Grid（84 个预置 + 实时单元格），以及简洁的水平习惯相关性条形图。零外部照片。

## 页面与区块
### FolioDay — 每日反思日记与心情追踪器（`index.html`）
1. **零边框应用外壳与 4 标签底部 Dock** — 温暖的顶部页头显示 [BRAND]、连续记录火焰胶囊（'11-day streak'）和 JSON 导出按钮。固定底部 4 标签栏：`Today`、`Timeline`、`Insights` 和 `Prompts`。
   布局：在 390x844 上为边到边移动端布局，在桌面端为居中的 max-w-[440px] 温暖文具风格栏（零虚假手机边框）。
2. **Today 标签 — 5 种心情签到、习惯标签与引导式反思** — 安静的 Fraunces 问候语（'Evening, [GREETING_NAME]'）、触感式 5 种心情水平选择器（Radiant / Grounded / Reflective / Stretched / Weary，配有自定义极简 SVG 图标）、能量滑块（1-5）、多选情境标签（Deep Work、Morning Walk、Reading、Good Sleep、Friends、Coffee、Outdoors、Creative）、以 [DEFAULT_PROMPT] 开头的随机提示卡、带实时字数计数器（对照 [DAILY_GOAL_WORDS]）的自由形式反思文本区，以及“Save Today's Entry”按钮，直接追加到 localStorage。
   布局：平静的单列移动端卡片堆叠，自然适配，输入框不拥挤。
3. **Timeline 标签 — 可搜索的日记归档** — 实时搜索输入框 + 心情筛选标签，覆盖 10 条精心编写的预置日记条目以及所有用户创建的条目（相对时间戳如 'Today · Evening'、'Yesterday'、'3 days ago' — 零日历年），显示心情胶囊、能量点、标签、完整反思正文，以及简洁的 Delete / Favorite 星标切换。
   布局：通透的编辑式垂直信息流，配有清晰细线分隔。
4. **Insights 标签与 Prompt Library 标签** — Insights 标签包含：(1) 交互式 12 周 SVG 心情马赛克热力图（84 个颜色编码方块——点击任意方块即可在下方显示其确切心情、能量、标签和笔记片段！）；(2) 心情分布条形图；(3) 顶级积极因素相关性卡片，显示哪些习惯与 Radiant/Grounded 日子的相关性最强（根据已存储条目动态计算！）。Prompts 标签列出 12 条精选反思提示，按 Clarity、Gratitude 和 Unwinding 分类，并带有一键“Write With This Prompt”直接跳转到 Today。
   布局：干净的移动端分析卡片，零水平溢出。

## 资产
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/fraunces、@fontsource/plus-jakarta-sans 和 @fontsource/ibm-plex-mono
- 图标：使用 lucide-react 图标：PenLine、BookOpen、BarChart2、Sparkles、Search、Shuffle、Download、Star、Trash2 和 Check

## 不要做的事
- 始终在 vite.config.ts 中设置 base: './'，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
- 不要渲染假的 iPhone 边框、刘海或状态栏模型——构建一个真正的零边框、边到边的移动端 PWA。
- 不要提及真实的日记或情绪追踪应用（不要出现 Day One、Daylio、Stoic、Bearable、Reflectly、Apple Journal）。
- 不要在条目日期、热力图或页脚中显示具体的日历年（使用 'Today · Evening'、'Yesterday'、'Day 84'）。
- 不要让 12 周情绪热力图（Mood Heatmap）保持静态——点击色块必须能查看当天的情绪/笔记，保存今日条目必须立即更新最新的热力图色块和洞察（Insights）计数。

---
— Prompt by VibeFather · https://vibefather.ai/t/daily-journal-mood-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
