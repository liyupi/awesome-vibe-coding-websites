> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 转行者技能优先简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份面向 [BRAND] 的双模式、技能优先的在线简历，展示“[PIVOT_HEADLINE]”这一转型。为招聘经理同时提供一份引人入胜的交互式网页档案（包含可交互的“可迁移能力桥梁映射器”、可筛选的“顶点项目实证”卡片，以及“过往职业转译”时间线），以及一键式 ATS 安全打印模式，可干净地打印为 1–2 页清晰的 A4/US Letter PDF。

- 受众：评估非传统候选人与职业转型者的招聘经理、产品/设计总监以及技术招聘人员。
- 目标：在 15 秒内将过往领域专长重新塑造为罕见的“不公平优势”，同时确保无缝的 ATS 解析与清晰的 PDF 导出。
- 语气：自信、有条理、以证据为支撑，并令人耳目一新地坦诚——绝不为转行而致歉。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500），不使用任何外部 CDN 链接
  - 将 100% 的候选人身份信息、桥梁能力对、顶点案例证明、资质证书和翻译后的过往职位存储在单个可编辑的 src/content.ts 文件中
  - 在 src/index.css 中实现专用的 @media print 样式表，隐藏顶部控制栏、模式切换、交互式胶囊标签和页脚署名装饰，强制在纯白纸张上呈现清晰的纯黑文字，并在经验区块上使用 break-inside: avoid

## 变量
- [BRAND] — 候选人全名（默认："Elena Vance"）。虚构的候选人姓名
- [PIVOT_HEADLINE] — 职业转型过渡语（默认："Spatial Architect -> Technical Product Manager"）。原职位箭头目标职位
- [LOCATION] — 城市与工作偏好（默认："Seattle, WA · Hybrid or Remote"）。显示在页眉中的地点
- [EMAIL] — 联系邮箱地址（默认："elena.vance@pivotcraft.example"）。用于复制邮箱和打印页眉
- [CORE_THESIS] — 2 句转型摘要（默认："Translating 6 years of multi-million-dollar commercial architecture delivery and stakeholder alignment into crisp product roadmaps, zero-to-one specs, and shipped software."）。高管论述陈述
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/career-switcher-skills-first-resume（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色（Colors）
- 制图纸（Drafting Paper）`#F6F8FC` — 主要交互式网页画布背景
- 清爽纸张（Crisp Sheet）`#FFFFFF` — 抬升的档案卡片和 ATS 打印纸张
- 蓝图钴蓝（Blueprint Cobalt）`#1D4ED8` — 主要品牌强调色、激活的能力桥接链接和目标角色徽章
- 陶土本源（Terracotta Origin）`#D95D39` — 次要强调色，代表先前领域传承和技能桥接起始节点
- 深墨（Deep Ink）`#0F172A` — 主标题和高对比度正文文本
- 石墨灰（Graphite Muted）`#475569` — 次要元数据、时长和说明性标签
- 细线（Hairline Rule）`#DCE3F0` — 建筑风格分隔线和表格边框

### 排版
- 候选人显示姓名和章节标题：Fraunces（OFL），字重 500/600/700
- 正文、项目符号和 UI 控件：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 技能标签、时长胶囊和指标增量：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：交互模式下采用简洁编辑风格的 1040px 最大宽度档案网格，卡片内边距 28px–40px；ATS 打印预览模式下采用清晰的 816px US-Letter 纸张几何。
- 圆角：清晰的 8px 编辑风格容器、4px 等宽技能标签和 999px 分段模式切换胶囊。
- 动效：选择可迁移技能桥接对时，颜色和 SVG 连接线描边高亮平滑过渡 180ms
- 动效：可展开的 Capstone Proof 抽屉，以清晰的高度/不透明度显现（在 prefers-reduced-motion 下即时显示）
- 动效：交互式档案和 ATS 安全纸张预览之间即时零卡顿切换
- 图像：自定义几何 SVG 蓝图字母组合头像 + 定制 SVG 可迁移技能桥接连接图 + Capstone Proof 卡片内清晰的迷你线框/指标 SVG 预览（无外部照片 URL）。

## 页面与区块
### [BRAND] — 技能优先型简历（`index.html`）
1. **粘性实用操作栏（打印时隐藏）** — 紧凑的顶部工具栏，包含一个醒目的分段式模式切换器（“交互式档案” vs “ATS 打印预览”），以及一键“复制邮箱”（带复制成功提示）、“复制 Markdown 简历”（将干净的纯文本 Markdown 简历复制到剪贴板），和主色调 Blueprint Cobalt 的“打印 / 保存 PDF”按钮，触发 window.print()。
   布局：全宽半透明白色页头栏，底部有细线边框；在 390px 移动端上为紧凑的两行 flex 换行布局。
2. **主身份与转型论点带** — 以 Fraunces 展示字体呈现候选人姓名 [BRAND]，一个高对比度双色过渡胶囊展示“[PIVOT_HEADLINE]”（Terracotta Origin 徽章 -> Blueprint Cobalt 目标徽章）、[LOCATION]、[EMAIL]、GitHub/作品集链接，以及 [CORE_THESIS]。右侧视觉锚点：一个定制的几何 Blueprint 能力雷达 SVG，总结 5 个已验证的转型支柱（Discovery、Roadmapping、Systems Thinking、Stakeholder Leadership、Technical Fluency），并带有评分环。
   布局：在 Crisp Sheet 上为 7/5 编辑式分栏卡片，顶部有 4px Blueprint Cobalt 与 Terracotta 双色强调条；移动端为干净的单列堆叠。
3. **交互式可迁移技能桥接映射器** — 标志性交互模块，左侧配对 4 个原领域精通支柱（Terracotta Origin 卡片：例如“Spatial Systems & Code Compliance”、“Client Charettes & Discovery”、“CapEx Budget Tradeoffs”、“Cross-Trade Field Delivery”），通过清晰的 SVG 贝塞尔连接线连接到右侧 4 个目标岗位胜任力（Blueprint Cobalt 卡片：“Product Architecture & Specs”、“User Research & Synthesis”、“Prioritization & ROI Modeling”、“Agile Engineering Execution”）。点击任意配对会高亮当前桥接连接线，并更新底部丰富的证据抽屉，展示具体成果物、前后转化说明和量化结果。
   布局：双栏交互式桥接图，中央为 SVG 曲线连接路径，底部为实时证据面板。
4. **作品集证明与已交付项目** — 可按角色筛选的展示区（“All Proofs”、“Product Specs”、“Shipped Prototypes”、“Analytics”），包含 3 个实质性动手转型项目（例如“PermitFlow — Civic Plan-Review Portal PRD & Prototype”、“ShiftPulse — Field Crew Scheduling Discovery Study”、“SpecDiff — Automated Design-Change Telemetry Tool”）。每张卡片展示问题、角色行动、量化结果徽章、技术/方法栈标签，以及可展开的“Inspect PRD / Key Decisions”手风琴，揭示结构化要点权衡。
   布局：分类筛选胶囊位于 3 列桌面 / 1 列移动端卡片网格上方，带有清晰的嵌入式迷你图表 SVG 缩略图。
5. **转化后的过往职业经历** — 3 个简洁的时间顺序角色，严格以目标岗位影响语言重新表述（零日历年 — 使用相对时长，如“Recent Transition · 1 yr”、“Prior Leadership · 4 yrs”、“Foundation · 2 yrs”）。包含“Show Original Domain Terms vs Translated Product Impact”切换，让招聘人员立即看到过往成就是如何映射到其组织的。
   布局：干净的左侧轨道时间线，带有清晰的水平分隔线和量化的等宽字体指标标注。
6. **核心工具包、认证与教育** — 结构化 3 列胜任力矩阵，区分目标岗位工具（SQL、Figma、Linear、Amplitude、PRD Authoring）、原领域超能力（Systems Modeling、Executive Briefings、Regulatory Specs）和持续资质（Product Strategy Intensive、SQL Analytics Capstone、Master of Architecture — 均为虚构机构，零真实学校或训练营）。
   布局：3 列平衡便当式页脚区块，位于安静的可选署名行上方。
7. **ATS 安全单列打印视图** — 当切换到“ATS Print Preview”（或通过 @media print 打印时自动）时，渲染一份完美、高对比度的黑白 US Letter / A4 简历，零装饰性 SVG 杂乱，标准 ATS 章节标题（SUMMARY、CORE COMPETENCIES、PRODUCT CAPSTONE PROJECTS、PROFESSIONAL EXPERIENCE、EDUCATION & CREDENTIALS），清晰的 10.5pt 排版，并保证干净的分页。
   布局：居中的 816px 纸张，屏幕上带有微妙的高度阴影，纸张上为全出血零边距打印几何。

## 资产
- 字体：通过 @fontsource/fraunces、@fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono 自托管
- 图标：lucide-react（ISC 许可证），用于模式切换器、复制、打印、筛选和桥接指示器
- 图像：自定义内联 SVG Blueprint Competency Radar、交互式 Transferable Skill Bridge 贝塞尔连接线，以及清晰的示意图式毕业设计缩略图

## 不要做
- 始终在 vite.config.ts 中设置 base: './'，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
- 不要后端、表单提交、外部 CDN 脚本或 Google Fonts 链接——所有字体和图标都在本地打包。
- 生产构建中不要 source map（build.sourcemap: false），并保持 dist/ 在 20 MB 以下。
- 绝不要提及真实公司、训练营或大学（不要 Google、Meta、Amazon、General Assembly、Springboard、Coursera、Harvard、MIT、Stanford）。
- 绝不要在工作日期、毕业日期或页脚中显示具体日历年（使用相对时间跨度，如 'Recent · 1 yr'、'4 yrs'、'2 yrs'）。
- 绝不要让 @media print 渲染交互按钮、粘性工具栏、深色背景或跨页面边界被裁剪的文本。
- 绝不要用 clip-path 或零高度隐藏元素来等待滚动触发；在 1440x900 桌面端和 390x844 移动端上，一切都必须可见且清晰，控制台零错误。

---
— Prompt by VibeFather · https://vibefather.ai/t/career-switcher-skills-first-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
