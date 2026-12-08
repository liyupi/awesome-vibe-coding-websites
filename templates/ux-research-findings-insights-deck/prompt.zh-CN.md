> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# UX 研究结果洞察演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
温暖触感研究实验室风格的 11 页 16:9 UX 研究发现与可用性研究解读演示文稿，由 [RESEARCH_LEAD] 主讲，面向 [PRODUCT_NAME] 的结账流程改版研究（[PARTICIPANT_COUNT] 场主持式访谈）。风格采用工作室米白（#FAF8F4）、清爽白色综合卡片（#FFFFFF）、石墨墨色（#191B1F）、摩擦陶土色（#D45B3E）、任务成功青绿色（#1D7A72）和洞察赭黄色（#D99B26），搭配 Space Grotesk + DM Sans + JetBrains Mono 的清晰字体。流畅贯穿 11 页可快速浏览的 16:9 幻灯片：(01) 研究封面（[PRODUCT_NAME]、[STUDY_TITLE]、[RESEARCH_LEAD]、[PARTICIPANT_COUNT]）；(02) 研究问题与核心假设；(03) 方法论与参与者群体构成（主持式任务分解 + 设备/经验条形图）；(04) 核心任务完成率、任务耗时与 SUS 评分卡（68% → 91% 原型提升）；(05) 标志性交互幻灯片——结账可用性漏斗与摩擦严重度探索器（切换参与者细分：All Users / First-Time Mobile / Returning Desktop / Express Wallet，并点击 5 个结账步骤中的任意一个——Cart Review → Shipping Address → Delivery Speed → Payment Entry → Confirmation——以实时查看 SVG 完成率流失百分比、平均花费秒数、P0/P1 严重度标签、参与者原话引用和推荐的 UI 修复）；(06) 前 3 个关键摩擦点及便利贴原话证据卡；(07) 移动端 vs 桌面端可用性差距矩阵；(08) 机会规模评估与预计结账转化提升 SVG；(09) 优先级行动路线图（Immediate Quick Wins / Sprint Next / Structural Rethink，不含日历年）；(10) 原型复测验证差值；(11) 研究资料库与研究台（[RESEARCH_EMAIL]）及 Print-to-PDF 按钮。完整演示者人体工学：Arrow/Space/Home/End 键、触摸滑动、底部进度条、G 概览网格、N 演讲者备注 + 实时计时器、F 全屏，以及 @media print 16:9 横向 PDF 导出。

- 受众：向产品领导层展示可用性研究的 UX 研究员、产品设计师、产品经理和 CRO 负责人。
- 目标：将杂乱用户访谈笔记转化为令人难忘、证据丰富的交互式解读演示文稿，让利益相关者能按用户细分实时查看摩擦点。
- 语气：富有同理心、清晰、观察入微、证据优先——触感 UX 研究实验室遇上高管决策清晰度。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置（Setup）：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 11 张幻灯片、细分漏斗数据、参与者原话和演讲者备注集中放在 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将全部 11 张 16:9 幻灯片以每页横向一页的方式清晰渲染，并隐藏 UI 界面元素。

## 变量
- [PRODUCT_NAME] — 所研究的产品或应用（默认："Cartwright Market"）。虚构的电子商务或 SaaS 产品名称
- [STUDY_TITLE] — UX 研究课题标题（默认："Mobile Checkout Friction & Redesign Study"）。5-7 个词的研究报告标题
- [RESEARCH_LEAD] — 首席研究员署名（默认："Nadia Patel · Staff UX Researcher"）。虚构的研究员姓名和头衔
- [PARTICIPANT_COUNT] — 样本量徽章（默认："n = 36 Moderated Sessions"）。参与者数量和研究方法
- [RESEARCH_EMAIL] — 研究部门邮箱（默认："uxr@cartwright.example"）。虚构的研究团队邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/ux-research-findings-insights-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色（Colors）
- 温暖研究工作室奶油色（Warm Research Studio Cream）`#FAF8F4` — 主色调，亲和易近的 16:9 幻灯片背景
- 清爽综合卡片白（Crisp Synthesis Card White）`#FFFFFF` — 凸起的洞察卡片、漏斗阶段和逐字引用
- 观察石墨墨色（Observational Graphite Ink）`#191B1F` — 高对比度标题和主要正文排版
- 摩擦陶土色（Friction Terracotta）`#D45B3E` — 关键 P0 可用性流失点和错误标注
- 任务成功青绿色（Task-Success Teal）`#1D7A72` — 已完成的漏斗步骤、SUS 改进和进度轨道
- 洞察赭石色（Insight Ochre）`#D99B26` — 参与者逐字引用徽章和 P1 警告标签

### 排版
- 清晰的现代幻灯片标题和关键研究数据：Space Grotesk（OFL），字重 500/600/700
- 参与者引述、研究发现和演讲者备注：DM Sans（OFL），字重 400/500/600
- 样本量（n=36）、任务秒数、SUS 分数和幻灯片索引：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：居中的 16:9 综合舞台，尺寸 1440x900，卡片间距宽裕，层级清晰易扫读；在 390x844 下垂直方向整洁适配。
- 圆角：触感研究卡片圆角 6px-8px，配以清晰的 1px 边框。
- 动效：在幻灯片 05 上切换用户细分时，SVG 漏斗条形图平滑过渡；并遵循 prefers-reduced-motion 的细微淡入淡出过渡。
- 图像：纯代码绘制的 SVG 交互式结账可用性漏斗、队列分布条形图、转化提升图表和触感引述综合卡片——零外部照片。

## 页面与区块
### [PRODUCT_NAME] — [STUDY_TITLE] (`index.html`)
1. **极简演示者控件与快捷键** — 右上角工具栏（网格 'G'、备注 'N'、全屏 'F'、打印 PDF）+ 底部青色进度条，含上一页/下一页和 '01 / 11' 计数器。支持完整键盘操作（方向键/空格/Home/End/G/N/F）和移动端滑动。
   布局：不显眼的周边工具栏，框住 16:9 画布。
   动效：清晰的细线指示器。
2. **11 张 UX 研究综合 16:9 幻灯片** — 十一张清晰幻灯片：01 封面（[PRODUCT_NAME]、[STUDY_TITLE]、[RESEARCH_LEAD]、[PARTICIPANT_COUNT]），02 研究目标与假设，03 方法与参与者群体构成，04 任务完成率与 SUS 评分卡，05 标志性交互式结账可用性漏斗与摩擦探索器（分段切换器 + 可点击的 5 步 SVG 漏斗，实时更新流失百分比、平均秒数、严重程度、参与者原话和 UI 修复），06 前 3 条关键摩擦原话，07 移动端 vs 桌面端差距矩阵，08 机会规模与转化提升 SVG，09 优先级行动路线图（不含日历年），10 原型验证增量，11 研究资料库与工作台（[RESEARCH_EMAIL]）+ 打印 PDF 操作。
   布局：严格的 16:9 舞台，在 1440x900 下整洁适配；在 390x844 下干净的响应式布局。
   动效：交互式分段与步骤选择。
3. **概览网格（G）、演讲者备注（N）与打印 CSS** — 紧凑的缩略幻灯片选择器网格、带实时读数计时器的演示者备注控制台，以及 @media print 16:9 横向样式表，将全部 11 张幻灯片每页一张干净打印。
   布局：干净的覆盖层，按 Esc 关闭。
   动效：微妙的淡入淡出。

## 资产
- 图像：用代码绘制（SVG）：交互式 5 步可用性漏斗图、队列构成条形图，以及原型验证对比条形图。
- 图标：lucide-react（ISC），用于 search、users、alert-triangle、check-circle、message-square、chevron-left、chevron-right、layout-grid、sticky-note、maximize、printer 和 x 图标。
- 字体：通过 @fontsource/space-grotesk、@fontsource/dm-sans 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 禁止事项
- 不要提及真实的 UX 工具或公司（例如 Figma、Miro、Maze、Dovetail、UserTesting、Shopify、Stripe、Amazon）。
- 不要在幻灯片或页脚的任何位置显示具体年份。
- 不要在任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用裸目录链接如 href='./' —— 每个内部链接必须是 '#section' 或 './index.html'。

---
— Prompt by VibeFather · https://vibefather.ai/t/ux-research-findings-insights-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
