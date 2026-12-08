> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 极简瑞士排版风格简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份博物馆级的国际主义排版风格双模式在线简历与可打印 ATS 简历，面向 [BRAND]（[ROLE_TITLE]），集中整洁地放在 src/content.ts 中，任何求职者都能在两分钟内编辑自己的职业经历。布局遵循严谨的 12 栏瑞士模块化网格，带有可见的细线边框（1px #141414 / #D6D3CB）、大气的瑞士排版层级，以及单一饱和的信号红（Signal Red，#E11D2E）结构性强调色（可实时切换为国际群青（International Ultramarine）#1D4ED8、森林翠绿（Forest Viridian）#047857 或纯单色（Pure Monochrome）#111111）：(1) 精准粘性工具栏（在 @media print 中隐藏）：瑞士字母组合索引标记 + [BRAND]、密度切换器（'Compact 1-Page' 与 'Detailed 2-Page'——动态展开或压缩项目要点及演讲/出版物条目，干净利落）、4 个瑞士强调色色板、深色/纸张对比模式切换，以及醒目的 'Print / Save PDF' CTA（`window.print()`）；(2) 瑞士报头与摘要网格（12 栏）：左侧 8 栏设置纪念碑式的怪诞体姓名（[BRAND]）+ 清晰的 [ROLE_TITLE] + 2 句高管摘要；右侧 4 栏显示结构化表格坐标（[LOCATION]、[CONTACT_EMAIL] 带一键复制确认、作品集/github 链接、可用状态圆点，以及 3 个以大型表格数字呈现的头条职业数据）；(3) 经历时间线（12 栏分割：左侧 3 栏为任期与城市，右侧 9 栏为职位、虚构公司、简明范围及可展开的影响指标——使用 '4 yrs · Current' / '3 yrs' 这类时长字符串，而非硬编码的日历年份）；(4) 精选作品与系统索引：可按学科胶囊筛选（All / Systems / Editorial / Engineering），配有清晰的建筑式 SVG 指标图与成果；(5) 能力矩阵、教育与荣誉网格：清晰的 3 栏排版账目；(6) 严格的 ATS 友好 @media print CSS：隐藏顶部工具栏和筛选胶囊，自动切换为纯白 A4/US Letter 页边距上的纯黑墨水（`@page { size: A4; margin: 12mm; }`），防止角色中途尴尬分页（`break-inside: avoid`），并在 Compact 模式下打印 1 页干净页面，或在 Detailed 模式下打印 2 页均衡页面。

- 受众：设计总监、资深工程师、产品架构师、品牌策略师，以及寻求一份可直出清晰 ATS PDF 的永恒瑞士排版风格网页简历的创意人士。
- 目标：交付一份无可置疑地权威的瑞士国际主义风格在线简历，在浏览器审阅中立即脱颖而出，并可一键打印为博物馆级 A4/Letter ATS PDF。
- 语调：严谨、建筑感、极致易读、永恒——苏黎世/巴塞尔现代主义网格的严苛。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700、800）和 @fontsource/ibm-plex-mono（400、500）。
  - 将所有个人数据（姓名、角色、坐标、经历、精选作品、能力、教育、出版物）集中到 src/content.ts 中，便于用户 2 分钟编辑。
  - 在 src/index.css 中编写专用的 @media print CSS，格式化纯墨白 A4/US Letter 纸张（Compact 模式 1 页，Detailed 模式 2 页），使用 break-inside: avoid 并隐藏 UI 外壳。

## 变量
- [BRAND] — 候选人全名（默认："Lukas Weber"）。虚构的候选人全名
- [ROLE_TITLE] — 候选人职业头衔（默认："Principal Systems & Editorial Designer"）。资深专业人士头衔
- [LOCATION] — 城市和时区（默认："Zurich · CET (Remote Worldwide)"）。候选人所在位置
- [CONTACT_EMAIL] — 直接电子邮件地址（默认："lukas@weber-grid.example"）。虚构的联系邮箱
- [CREDIT] — 在页脚保留一个小型"Template by VibeFather"链接，指向 https://vibefather.ai/t/minimalist-swiss-typography-cv（默认：是；删除此行即可移除）

"页面与区块"（Pages & Sections）下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/minimalist-swiss-typography-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
