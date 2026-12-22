> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 个人简历网站

请完全按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为常驻 [BASE]、深耕 [FIELD] 领域的 [ROLE] [NAME] 打造单页个人简历网站。在屏幕上自上而下阅读时呈现出色的单页简历节奏，打印导出时同样严整如出版物：个人简介、工作经历时间轴（起止年份，每段两条成果要点）、分级技能清单、三个精选项目、教育背景与资质认证、联系方式链接，以及点击即可调起专属 A4 打印样式表的「下载 PDF」按钮。全站为单页 `index.html`，含 `#experience`、`#skills`、`#projects`、`#education` 等区块。全部功能运行在浏览器端，不向任何外部提交数据。

- 目标受众：会议间隙用手机快速浏览的招聘方，以及稍后仔细研读的用人经理。六秒看清核心资历，六十秒看完经历时间轴；PDF 是最常被转发的载体，因此必须呈现出精心排版的设计感，绝非粗糙截屏。
- 核心目标：促使对方保存 PDF 并点击预约日历链接。十秒内让读者清楚职位、专业领域与从业年限；在任意屏幕尺寸下无需滚动即可看到打印/导出按钮。
- 语调风格：第一人称、平实具体。用数据胜过形容词，用真实成果胜过岗位职责，杜绝「满怀热忱」类套话，不使用 emoji，只在页脚留一句克制的冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/source-serif-4 (OFL-1.1)、@fontsource-variable/sora (OFL-1.1)、@fontsource/spline-sans-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。项目根目录仅一个 HTML 文件：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS（`tailwindcss` + `postcss` + `autoprefixer`）使用 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部颜色以 kebab-case 键名添加到 `theme.extend.colors`（`paper`、`mist`、`ink`、`slate-ink`、`rule`、`cobalt`、`cobalt-deep`、`cobalt-mist`），并配置 `fontFamily`：`serif: ['Source Serif 4 Variable', 'Georgia', 'serif']`、`sans: ['Sora Variable', 'system-ui', 'sans-serif']`、`mono: ['Spline Sans Mono', 'ui-monospace', 'monospace']`。将 `borderRadius.DEFAULT` 设为 `8px`，新增 `maxWidth: { sheet: '880px' }`——保持简历版面宽度，而非营销页宽。
  - 在 `src/fonts.ts` 中引入 `'@fontsource-variable/source-serif-4'`、`'@fontsource-variable/sora'` 与 `'@fontsource/spline-sans-mono/400.css'`、`'@fontsource/spline-sans-mono/500.css'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带类型定义的全部文案、起止年份、工作要点、带熟练度文字的技能、项目、学校、认证及链接）、`src/lib/brand.ts`（`personSlug` 为 `[NAME]` 转小写并将连续非字母数字替换为 `'-'`，`emailDomain` 为去连字符的 `personSlug + '.com'`）。
  - 「下载 PDF」按钮直接调用 `window.print()`——不引入 PDF 生成库，不玩 data URL 花样。打印样式表通过手写 `@media print` 规则放在 `src/index.css` 中（辅以少量屏幕/打印切换类），具体见下方「布局与动效」。
  - `src/components/` 组件：`Masthead.tsx`（`NameBlock.tsx`、`ContactRow.tsx`、`PrintButton.tsx`）、`Summary.tsx`、`Experience.tsx`（`Rail.tsx`、`RoleCard.tsx`）、`Skills.tsx`（`SkillGroup.tsx`、`LevelDots.tsx`）、`Projects.tsx`（`ProjectCard.tsx`）、`Education.tsx`、`Availability.tsx`（仅屏幕显示）、`Reveal.tsx`（Motion `whileInView` 封装）。由 `src/pages/Home.tsx` 组合。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html` 设置 `lang="zh-CN"`、`<meta name="theme-color" content="#FFFFFF">`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、`<title>[NAME] — [ROLE]</title>`。
  - 按「素材」说明在项目根目录撰写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与肖像照片，总体积控制在 5 MB 以内。

## 变量
- [NAME] — 姓名（默认值：「罗文·阿德莫拉」）。候选人姓名，用于报头、网页标题、页脚、邮箱（`hello@` + `name-slug` + `.com`）与字标缩写。必须为虚构人物，绝不使用真实人物。
- [ROLE] — 职位头衔（默认值：「主任后端工程师」）。核心头衔，用于 H1 副行、`<title>`、个人简介首句及打印页眉。请填写真实可信的职级与方向。
- [FIELD] — 专业领域（默认值：「支付基础设施」）。简明具体的核心领域短语，驱动个人简介、项目主题与核心技能组（例如「支付基础设施」「设计系统」）。
- [BASE] — 常驻城市（默认值：「德国柏林」）。候选人工作与生活所在城市（文案中注明支持远程）。用于报头、求职状态页脚及某条经历要点背景。可使用真实城市。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/personal-resume-website 的小号「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中按区块组织，方便后续替换内容而无需改动组件代码。

## 设计规范
### 色彩
- 纸白 `#FFFFFF` — 页面主背景色；打印模式下的唯一背景色。
- 浅雾灰 `#F4F6F8` — 仅限屏幕显示的区块浅底（技能、教育）与标签底色；打印时自动隐藏。
- 深墨黑 `#1A1D21` — 主标题、正文、时间轴竖线与图标色。
- 石板墨灰 `#565D66` — 次级文字、经历要点正文、图注与熟练度说明词。
- 细线灰 `#E5E7EB` — 1px 细线、卡片边框、时间轴刻度与分隔线。
- 钴蓝 `#2B4BD8` — 唯一强调色：链接、PDF 按钮点缀、时间轴圆点、技能熟练度圆点、焦点环与区块眉标。
- 深钴蓝 `#2139AE` — 链接悬停与按钮按压态。
- 浅钴雾 `#EDF1FE` — 屏幕端的技能分组面板底色（仅限屏幕）；熟练度圆点轨道底色。

### 字体排版
- 展示字体：姓名、H2 区块标题、职位名称、学校名称：Source Serif 4 (OFL)，字重 600/700
- 正文与界面：简介、经历要点、技能、按钮、联系方式行：Sora (OFL)，字重 400/600
- 等宽辅助：起止年份、区块眉标（大写风格）、地点行与页脚提示：Spline Sans Mono (OFL)，字重 400/500

### 布局与动效
- 间距：8px 基准单位。版面最大宽 880px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。整体单栏布局，工作经历区块带左侧时间轴（轴线位于 32px）。区块上下内边距桌面端 72px、1024px 以下 56px——保持简历的紧致密度，而非落地页的松散留白。字号阶梯：姓名 `clamp(44px, 7vw, 72px)` Source Serif 4 700、行高 1.0；职位行 Sora 600 20px 石板墨灰；H2 区块标题 Source Serif 4 700 22px，上方配等宽眉标；正文 Sora 400 15.5px / 1.7（最大行宽 68ch）；要点 15px / 1.65；起止年份 Spline Sans Mono 500 12.5px 钴蓝；等宽说明 12px 石板墨灰。按钮：高 44px，Sora 600 13.5px；PDF 按钮深墨黑底配纸白字。联系链接：Sora 400 14px 石板墨灰，悬停转钴蓝。全局焦点环：2px 钴蓝轮廓、偏移 3px。
- 圆角：卡片、按钮与标签统一 8px。时间轴圆点与熟练度圆点为圆形（999px）。其余元素不设圆角。
- 动效：仅限屏幕端生效。打印媒体查询天然关闭全部动效（动效规则限定在屏幕作用域 CSS 内，打印时组件保持静止落定态）。
- 动效：缓动曲线：`--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)`。克制沉稳——一份简历应当令人感到从容。
- 动效：显现：包裹在 `<Reveal>` 中的模块初始 opacity 0、`translateY(10px)`，进入视口 15% 时以 500ms `--ease-out` 落定（Motion `whileInView`，仅触发一次）。同级元素错峰 50ms。
- 动效：顶部报头：姓名自下方 16px 上浮入位；联系方式行与 PDF 按钮延迟 150ms 淡入；职位行后的细横线自文字端向外延展绘制。
- 动效：工作经历时间轴：一条 2px 深墨黑轴线随区块滚动向下生长（`scaleY`，对列表使用 `useScroll`）；当每张经历卡片进入视口 60% 处时其标记圆点填充为钴蓝；卡片按标准显现落定。
- 动效：技能熟练度圆点：当技能组首次进入视口时，五枚圆点逐一点亮（80ms 错峰）——轻柔且仅播放一次。
- 动效：链接：联系链接与项目链接带有 `.link-draw` 下划线（220ms）；外链箭头在悬停时向右轻移 2px。
- 动效：打印按钮：点击触发 `window.print()` 期间短暂显示「正在打开打印对话框…」，在打印样式表中完全隐藏。
- 动效：`prefers-reduced-motion: reduce`——所有显现直接处于静止态，时间轴默认完整展开，取消圆点错峰。在 `index.css` 中使用 CSS `@media` 并在组件中配合 Motion 的 `useReducedMotion`。
- 动效：`@media print`（在 `src/index.css` 中手写，不由 Tailwind 生成）：`@page { size: A4; margin: 14mm 16mm }`——整页转化为流畅的纸质简历：隐藏打印按钮、求职状态页脚、区块底色（浅雾灰面板打印为纯白）、标签填充以及所有交互提示；正文字号缩至 `10.5pt`，姓名 `26pt`，H2 `13pt` 并配 `0.5pt` 下划线；经历时间轴打印为左侧细线配小方点；年份跨度以钴蓝打印（即便关闭「打印背景图形」版式也必须完整：标记与圆点均带 `0.5pt` 深墨黑描边）；链接通过 `::after` 读取 `data-print-url` 属性，在文字后以括号展开 URL（包含 `mailto` 与账号名，跳过社交图标）；分页规则：绝不在 `RoleCard` 或 `ProjectCard` 内部断页（`break-inside: avoid`），版面以一页为目标、内容增长时优雅延展至两页；通过 `position: fixed` 在页面底部打印仅限打印可见的邮箱页脚行。顶部肖像在打印页眉右栏以 `22mm` 正方形呈现。
- 图像与视觉：一张匹配默认候选人的 AI 生成虚构职业肖像（3:4）——柔和自然光、中性暖色调背景、得体商务休闲着装的棚拍半身照——用于屏幕报头与打印页眉。它作为模板占位图提供，用户可替换为本人照片。不使用其他照片；分隔线、时间轴、熟练度圆点与标签均由代码绘制。图标仅使用 `lucide-react`，描边宽度 1.75，克制使用。

## 页面与区块
### 个人简历 (`index.html`)
1. **内容文件与文案规范** — 以下文案均按默认值编写（`[NAME]` = 罗文·阿德莫拉，`[ROLE]` = 主任后端工程师，`[FIELD]` = 支付基础设施，`[BASE]` = 德国柏林）。将所有文案、起止年份、要点、技能、项目、学校与认证统一放入 `src/content.ts` 渲染。若变量值变化，请相应重写个人简介、全部要点、技能组、项目、学校与认证，使其贴合新候选人且真实可信，同时保持结构与数量（4 段经历各 2 条要点、3 个技能组每组 4–6 项、3 个项目、2 行教育经历、2 项认证）。所有雇主、项目与学校均为虚构；年份跨度统一采用截止至 2025 年的闭合区间（不使用绑定实时时钟的「至今」）。联系方式：`hello@` + `emailDomain`；账号 `'@'` + 去连字符的 `personSlug`；作品集与日历链接以 `'#'` 占位并注明。肖像：`portrait-rowan.webp` 为对应默认 `[NAME]` 的 AI 生成虚构工程师人物（不影射任何真实个人），仅作占位——用户可替换为个人头像，alt 文本保持通用（「职业肖像占位图」）。
   布局：无
   动效：无
2. **顶部报头** — 双栏布局。左侧：姓名（H1）、职位行「[ROLE] · [FIELD]」（后接一条细横线）以及 `ContactRow`（沿用 `Mail`、`AtSign`、`MapPin`、`Link2` 图标）。右侧：肖像照 `portrait-rowan.webp`（120px 正方形、`rounded-[8px]` 的虚构软件工程师职业照）紧邻 `PrintButton`（主按钮「下载 PDF」配 `Download` 图标，下方小字「A4 · 单页 · 无水印」）；打印时该照片以 `22mm` 正方形显示在页眉。照片位于按钮块左侧 16px 处，与姓名垂直对齐。
   布局：纸白背景，顶部内边距 96px。双栏：姓名+联系方式块（8 栏）与肖像+按钮块（4 栏，右对齐，水平排列间距 16px）。640px 以下：纵向堆叠，96px 肖像与姓名同行，按钮通栏置底。
3. **个人简介** — 区块眉标「个人简介 SUMMARY」（等宽体）。一段精炼文字（最大行宽 62ch）：「拥有十一年 [FIELD] 研发经验的后端工程师，近六年带领小型平台团队。我偏爱报错直白的系统和乐于落笔沉淀的团队：幂等支付链路、坦诚的轮值值守，以及真正能落到代码里的故障复盘。目前正在寻找技术深度与组织挑战并重的主任级岗位。」
   布局：纸白背景，区块纵向内边距 72px；仅放此一段文字——恪守简历克制感。
4. **工作经历** — 区块 `id='experience'`。眉标「工作经历 EXPERIENCE」。左侧时间轴配经历卡片：1）「账线支付 Ledgerline Payments」—「主任后端工程师」—「2022–2025」—「[BASE] · 支付核心」— 要点：「主导三条支付通道的幂等架构重构，重复扣款事故从每月频发降至零，设计文档成为团队新人入职必读章节。」/「将对账流程迁移至流式消费者，P99 打款延迟降低 41%，并彻底下线了无人怀念的旧批处理任务。」2）「车轮电商 Cartwheel Commerce」—「高级后端工程师」—「2019–2022」—「远程」—「负责结账链路的服务网格迁移；全程特性开关灰度上线、主动演练两次回滚，最终以零停机分钟数平稳收官。」/「推行 RFC 驱动的技术评审机制；半年后，团队周五收到的告警只剩容量预警，再无突发惊吓。」3）「北门健康 Northgate Health」—「后端工程师」—「2016–2019」—「鹿特丹」—「搭建了五家诊所至今仍在稳定运行的排班 API；接口里的版本号字段，是我在这里学会敬畏变更的见证。」/「将每周五的手动发版仪式自动化为一键发布按钮——按钮背后带满护栏，每一道都是实战换来的。」4）「独立开发者」—「后端开发」—「2014–2016」—「自由职业」—「为十一家中小企业交付稳定后端系统，既撑起了业务运转，也让每张账单经得起推敲。」/「明白了一个道理：大多数所谓的『架构扩展难题』，其实都是换了马甲的索引问题。」
   布局：左侧时间轴（2px 深墨黑，随滚动生长），10px 钴蓝圆点标记；卡片向右缩进排版：公司名 Source Serif 4 700 19px、职位 Sora 600 15px、年份等宽 12.5px 钴蓝、地点与领域等宽 11.5px 石板墨灰、要点配 0.5pt 细线灰标记。打印时卡片禁止内部分页。
5. **专业技能** — 区块 `id='skills'`。眉标「专业技能 SKILLS」，副注「用平实的话说明掌握程度——圆点只是概览，不是证书。」屏幕端置于浅钴雾面板上的三个分组：「编程语言」— Go「精通 ●●●●●」、TypeScript「熟练 ●●●●○」、SQL「熟练 ●●●●○」、Rust「工作可用 ●●●○○」；「基础设施」— Kubernetes「熟练」、PostgreSQL「精通」、Kafka「熟练」、Terraform「工作可用」、Redis「熟练」；「工程协作」—「值守体系设计」「故障复盘主持」「RFC 文档文化」「特性开关渐进迁移」，每项配双点注解「日常实践」。熟练度文字保留，圆点按等级数字渲染。
   布局：屏幕端浅雾灰背景（打印为纯白配细线灰边框）。三列布局；技能按行展示（左名称、右等级词 + 圆点）。860px 以下纵向堆叠。
6. **精选项目** — 区块 `id='projects'`。眉标「精选项目 SELECTED PROJECTS」。三张卡片：1）`swamprat` —「面向支付后端的幂等工具库」—「是什么：为任意写操作包裹幂等键与状态存储的轻量库。为什么：各家支付渠道文档对此往往一笔带过。成果：周下载量 1.2k，文档里的架构图还被三场技术大会引用（均已署名）。」— `'#'` 占位链接。2）`ledger-garden` —「带确定性混沌注入的本地账本沙盒」—「是什么：基于 Postgres 的复式记账沙盒，可按需注入可复现故障。为什么：演练故障应急需要训练场，而不是线上事故。成果：已被两支团队用于故障演习日，欢迎 PR。」— `'#'`。3）`papyr-trail` —「RFC 到变更日志自动化流水线」—「是什么：将已合并的 RFC 文档自动提炼为变更日志与迁移指南。为什么：写作者专心写作，归档交给自动化。成果：三个开源团队正在文档仓库中日常运行。」— `'#'`。
   布局：纸白背景。三列卡片带细线灰边框，项目名等宽 700 14px 钴蓝，「是什么/为什么/成果」排为三行紧凑 Sora 14px / 1.6 并加粗引导词。860px 以下纵向堆叠。
7. **教育背景与资质认证** — 眉标「教育背景 EDUCATION」。教育行：「代尔夫特理工大学」—「计算机科学硕士 — 分布式系统方向」—「2012–2014」；「拉各斯大学」—「计算机科学学士」—「2008–2012」。资质认证（紧凑两列一行）：「Kubernetes 认证管理员」—「CKA」；「PostgreSQL 专业认证」—「PGCE」。
   布局：浅雾灰区块（屏幕端）。教育行：学校名 Source Serif 4 600 16px、学位 Sora 14px、年份等宽右对齐。认证渲染为两枚各带 `BadgeCheck` 图标的标签卡片。
8. **求职状态页脚（仅屏幕显示）** — 居中通栏：「春季起可接受主任及以上岗位机会——远程或 [BASE]。」配日历预约按钮「预约初聊」（`'#'` 占位），以及等宽附注「可按需提供推荐人 · 上方的 PDF 按钮可不是摆设。」底行：「© [NAME]。以 Source Serif 4 与 Sora 排印；自 2025 年起始终一页可印。」
   布局：纸白背景配顶部细线灰边框，纵向内边距 64px，打印时整体隐藏（仅保留打印专用页底邮箱行）。

## 素材
- 图片：本设计专属定制肖像（可随模板免费再分发）：https://media.vibefather.ai/assets/98e01289-ef2c-4727-a829-34a3c0872fb8/portrait-rowan.webp → `public/images/portrait-rowan.webp`（屏幕报头 120px，打印页眉 22mm；alt「职业肖像占位图」）。
- 图标：仅使用 `lucide-react`：`Mail`、`AtSign`、`MapPin`、`Link2`、`Download`、`ArrowUpRight`、`BadgeCheck`、`Briefcase`、`GraduationCap`。描边宽度 1.75，尺寸 16–24px，颜色继承。手写 `public/favicon.svg`：`viewBox="0 0 32 32"`，填充 `#FFFFFF` 并带 1px `#1A1D21` 边框的 32×32 圆角矩形（`rx="6"`），内绘 Spline Sans 风格几何笔画的缩写 `'[RA]'` 配钴蓝括号图形。不设其他徽标：姓名始终以文字排版呈现。
- 图片：除占位肖像外全部以代码绘制——无装饰照片、无公司徽标、无认证徽章图。时间轴标记、熟练度圆点、标签、favicon 与打印标记均为 SVG/CSS。在 `ASSETS.md` 中列出 `lucide-react` (ISC)、`@fontsource-variable/source-serif-4`、`@fontsource-variable/sora`、`@fontsource/spline-sans-mono` (OFL-1.1) 及占位肖像，并注明其余视觉元素均为代码绘制。
- 字体：安装 `@fontsource-variable/source-serif-4`、`@fontsource-variable/sora` 与 `@fontsource/spline-sans-mono`，按「项目配置」说明在 `src/fonts.ts` 中引入。Vite 会将 woff2 文件打包至 `dist/`。

## 禁忌事项
- 严禁后端、表单外发或任何 API 请求：PDF 按钮通过手写打印样式表调用 `window.print()`；联系与项目链接仅为 `mailto` 或 `'#'` 占位。
- 单页内所有跳转均为锚点链接（`./index.html#experience`、`#skills`、`#projects`、`#education`）或联系占位链接。
- 全部资源自托管：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG。严禁 CDN `<script>` 或 `<link>`、Google Fonts 或统计埋点。
- 生产构建：压缩产物、无 source map、不将 `src/` 复制到 `dist/`、单条 `npm run build` 命令完成，`dist/` 体积控制在 5 MB 以内。
- 严禁将真实人物、真实雇主、真实机构或真实证书作为候选人履历；报头肖像是 AI 生成的虚构人物，不对应任何真实个体；严禁厂商徽标墙或认证徽章位图。
- 严禁出现绝对实时日期：仅使用闭合年份区间（截至 2025），不使用「至今」；站点绝不显示当天日期。
- 除页脚可选的署名链接外，站内绝不提及 VibeFather 或任何其他品牌；所有文案均为自然原创简体中文。
- 屏幕端遵循 `prefers-reduced-motion`，打印端天然零动效：打印样式表剔除全部仅屏幕交互元素，坚持文字优先。
- 页面必须在 1440×900 桌面端与 390×844 移动端零控制台报错正常运行；所有链接与打印按钮均支持纯键盘操作并带清晰焦点环；打印输出须为清晰可读的单页（内容增多时优雅流向两页）A4 纸张，并自动展开链接 URL。
- 文案具体实在：严禁 lorem 占位符与「结果导向型资深人才」类空洞套话；每条要点、技能等级与年份均存放在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/personal-resume-website · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 授权）· 移除请求：https://vibefather.ai/takedown
