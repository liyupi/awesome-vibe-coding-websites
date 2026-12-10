> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 销售增长负责人简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一份清晰利落的编辑风格双模式销售与增长负责人简历，支持在“高管作品集模式（Executive Portfolio Mode）”（GTM 领域筛选、内联 SVG 的 ARR Scaling 与 8-Quarter Quota Attainment 图表、可展开的旗舰交易打法）与“ATS 安全打印模式（ATS-Safe Print Mode）”（严格的 @media print PDF 布局）之间即时切换，并提供 Copy Email 和 Copy Markdown CV 操作。

- 受众：创始人、CEO、高管招聘人员，以及正在评估或展示已验证收入规模化领导力的 GTM 领导者。
- 目标：以编辑级的庄重感呈现可量化的商业领导力和可复用的企业级 GTM 打法，同时保持 100% ATS 打印清晰度。
- 语气：高管风范、商业化、清晰利落、以证据为支撑——具体的 ARR 数字、留存百分比，以及零空泛的销售套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [CANDIDATE_NAME] — 高管全名（默认：“Rachel Holloway”）。虚构的 VP Sales 或 Growth Leader 姓名
- [HEADLINE] — 高管标题（默认：“VP of Global Sales · Enterprise B2B & PLG Expansion”）。简洁的 GTM 领导力定位
- [LOCATION] — 地点与可用性（默认：“New York, NY · Global Travel”）。所在都市圈与负责区域范围
- [EMAIL] — 直接邮箱（默认：“rachel@holloway-gtm.com”）。虚构的联系邮箱
- [ARR_HEADLINE] — 标志性 ARR 里程碑（默认：“$18M → $64M ARR”）。页眉中展示的旗舰营收增长数据
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/sales-growth-leader-resume（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- editorial-stone `#F6F5F1` — 微妙的暖色纸张环绕底色
- sheet-white `#FFFFFF` — 清爽的高管简历文档纸张
- ink-charcoal `#121417` — 主标题、数字与 ATS 打印墨色
- slate-body `#4B5563` — 岗位业绩与交易摘要
- revenue-emerald `#0F6B4E` — 配额达成条、NDR 高亮与激活筛选胶囊
- navy-accent `#1E3A5F` — 高管分隔线、ARR 增长条与次级标签

### 字体排印
- 高管姓名与主要编辑式章节标题：Fraunces（OFL），字重 500/600
- 业绩要点、交易故事与模式控件：Inter（OFL），字重 400/500/600
- ARR 数字、配额百分比（138%）、ACV 与任期标记：JetBrains Mono（OFL），字重 400/500/600

### 布局与动效
- 间距：桌面端采用精致的 max-w-4xl 居中纸张布局，配以清晰的 1px 分隔线（#E5E2DA），并通过简洁的 @media print 规则隐藏所有交互条。
- 圆角：4px-6px 的精致编辑式按钮与指标卡片。
- 动效：Executive Portfolio Mode 中平滑的 GTM 筛选高亮与可展开的企业交易案例抽屉
- 动效：ATS-Safe Print Mode 中零动画干扰
- 图像：纯字体排印与内联 SVG 商业图表：8-Quarter Quota Attainment vs 100% Target 柱状图、ARR Scaling Trajectory 迷你图，以及简洁的几何字母组合标记。零外部肖像。

## 页面与区块
### Rachel Holloway — 销售与增长副总裁领导者简历（`index.html`）
1. **粘性双模式操作栏（打印时隐藏）** — 分段切换器，在“高管作品集模式（Executive Portfolio Mode）”与“ATS 安全打印模式（ATS-Safe Print Mode）”之间切换；快捷操作（`Copy Email`、`Copy Markdown CV`、`Print / Export PDF`）；以及 GTM 赛道筛选胶囊（`All`、`Enterprise Outbound`、`PLG Expansion`、`Channel & Alliances`、`RevOps`），在作品集模式下启用。
   布局：紧凑的 56px 顶部工具栏，在 @media print 中被干净地省略。
2. **高管刊头与 4 项指标商业记分板** — [CANDIDATE_NAME]、[HEADLINE]、[LOCATION]、可点击的 [EMAIL]、高管摘要，以及一个高对比度的 4 列记分板（[ARR_HEADLINE]、'138% 8-Quarter Quota Avg'、'124% Net Dollar Retention'、'42-Person Global GTM Org'），外加作品集模式下的交互式内联 SVG 8 季度配额达成率对比 100% 目标图表。
   布局：均衡的编辑式刊头，下方为 4 个清晰 KPI 单元格和水平 SVG 达成率图表。
3. **领导经验时间线与可展开的旗舰交易操作手册** — 在虚构的 B2B 软件公司担任的三个高管职位（Veridian Cloud 的全球销售副总裁、Northbeam Data 的企业销售总监、Meridian Ops 的企业客户主管），使用相对任期（'Present · 3 yrs'、'Prior · 3.5 yrs'、'Prior · 2.5 yrs'——零日历年）。每个职位都带有可筛选的 GTM 领域标签、具体的量化要点（ACV 提升、销售周期压缩、多年期企业交易），以及作品集模式下的可展开“Inspect Flagship Deal Playbook”抽屉，详述交易规模、拥护者策略和扩展动作。
   布局：作品集模式下为双栏高管布局，打印模式下折叠为严格的单栏 ATS 层级。
4. **GTM 方法论、顾问角色与教育背景** — 结构化的核心能力（MEDDPICC Enterprise Qualification、Multi-Year Value Contracting、PLG-to-Enterprise Motion、Board Pipeline Forecasting）、初创公司 GTM 顾问角色，以及教育背景（Pacific Coast University 的经济学学士——虚构大学，零日历年）。
   布局：作品集模式下为干净的 2 列网格，打印模式下为线性 ATS 区块。

## 资源
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/fraunces、@fontsource/inter 和 @fontsource/jetbrains-mono
- 图标：使用 lucide-react 图标，包括 Printer、Copy、Check、TrendingUp、Briefcase、ChevronDown、Mail、MapPin 和 Award

## 不要做的事
- 始终在 vite.config.ts 中设置 base: './'，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
- 不要引用真实的 B2B SaaS 雇主、学校或真实人物（不要出现 Salesforce、HubSpot、Snowflake、Stripe、Datadog、Gong、Harvard、Wharton）。
- 不要在经历区间、毕业日期或页脚中显示具体日历年（使用 'Present · 3 yrs'、'Prior · 3.5 yrs'、'Q1..Q8'）。
- 不要让 ATS-Safe Print Mode 在打印时保留交互式筛选栏或多列裁切——要包含一份干净的 @media print 样式表。
- 不要加载外部字体或 CDN 脚本。

---
— Prompt by VibeFather · https://vibefather.ai/t/sales-growth-leader-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
