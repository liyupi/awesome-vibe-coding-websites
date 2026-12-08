> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 数据科学家机器学习工程师简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份锐利精准的瑞士网格双模式数据科学家与机器学习工程师简历，支持在交互式作品集模式（技能/领域筛选、内联 SVG 模型评估与延迟基准、可展开的系统说明、可复制的 BibTeX）与 ATS 安全打印模式（严格的 @media print PDF 布局）之间即时切换，并提供复制 Markdown 简历和复制电子邮件操作。

- 受众：招聘经理、工程副总裁、AI 研究负责人，以及需要一份出色技术简历、同时还能打印成无瑕的 1 至 2 页 ATS PDF 的 ML/数据科学候选人。
- 目标：立即传达真实的生产 ML 影响、统计严谨性和系统深度，同时为招聘人员提供毫不费力的可用性。
- 语气：分析性、简洁、证据驱动且沉稳——瑞士编辑排版风格，搭配等宽字体基准和零流行词废话。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist` 中的静态文件。无后端、无服务端代码、无外部 API。
- 安装（Setup）：
  - npm install

## 变量
- [CANDIDATE_NAME] — 候选人全名（默认："Dr. Priya Nair"）。虚构的 ML 工程师或数据科学家姓名
- [HEADLINE] — 角色与专注方向标题（默认："Staff Machine Learning Engineer · Inference Systems & Ranking"）。一句话专长陈述
- [LOCATION] — 地点与工作模式（默认："Seattle, WA · Open to Remote"）。城市与可用性
- [EMAIL] — 联系邮箱（默认："priya@nair-systems.dev"）。虚构的直接邮箱
- [PRIMARY_SPECIALTY] — 核心 ML 方向（默认："LLM Inference & Neural Ranking"）。主要突出的工程方向
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/data-scientist-ml-engineer-resume（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色（Colors）
- sheet-canvas `#F7F8FA` — 清爽简历纸张周围的柔和中性页面背景
- paper-white `#FFFFFF` — 凸起的清爽 A4/Letter 编辑式简历纸张
- obsidian-text `#0F172A` — 主标题、指标和 ATS 打印墨色
- slate-body `#475569` — 正文描述和方法说明
- research-cobalt `#1D4ED8` — 激活的领域筛选胶囊、链接和主基准条
- metric-emerald `#047857` — 正向评估提升和延迟降低差值徽章

### 排版（Typography）
- 候选人姓名和章节标题：Space Grotesk（OFL），字重 600/700
- 经历要点和研究正文：Inter（OFL），字重 400/500/600
- 延迟 ms、NDCG 差值、技术栈标签和 BibTeX：JetBrains Mono（OFL），字重 400/500/600

### 布局与动效（Layout & motion）
- 间距：桌面端在 max-w-4xl 居中纸张内采用清爽的瑞士编辑式节奏，宽松的 1px 细线章节分隔线（#E2E8F0），通过 @media print 隐藏所有交互式工具栏，实现打印安全边距。
- 圆角：胶囊、卡片和基准条采用 4px-6px 精致技术感圆角。
- 动效：交互模式（Interactive Mode）下平滑的筛选高亮和可展开的系统架构详情抽屉
- 动效：ATS 安全打印模式（ATS-Safe Print Mode）下零动画干扰
- 图像：清爽的内联 SVG 可视化基准：Before/After p99 Inference Latency 条形对比、Precision-Recall / Eval Lift 迷你走势线，以及交互式页眉中干净的几何字母组合头像。零外部照片。

## 页面与区块
### Dr. Priya Nair — 数据科学家与机器学习工程师简历（`index.html`）
1. **粘性双模式控制栏（打印时隐藏）** — 分段切换器，可在 'Interactive Portfolio Mode' 与 'ATS-Safe Print Mode' 之间干净切换；快捷操作（'Copy Email'、'Copy Markdown CV'、'Print / Save PDF'）；以及一条领域筛选胶囊条（All、LLM Inference、Ranking & RecSys、Computer Vision、MLOps），仅在交互模式下生效。
   布局：紧凑的 56px 粘性顶栏，在 @media print 下自动隐藏。
2. **候选人档案头部与量化影响条** — [CANDIDATE_NAME]、[HEADLINE]、[LOCATION]、可点击的 [EMAIL]、作品集/代码账号（`nair-systems.dev`、`code.forge/pnair`），以及一条清晰的 4 项指标头条条，突出 [PRIMARY_SPECIALTY] 成果（'-64% p99 Inference Latency'、'+8.4% Offline NDCG@10'、'420M Daily Ranked Queries'、'6 Peer-Reviewed Papers'）。
   布局：干净的瑞士式不对称报头，下方为 4 个细线边框 KPI 区块。
3. **经历时间线与可展开的系统架构说明** — 在虚构科技公司的三段详细任职（Meridian Compute 的 Staff ML Engineer、Verve Commerce 的 Senior Applied Scientist、Northstar Imaging 的 Machine Learning Engineer），使用相对任期标记（'Present · 2.5 yrs'、'Prior · 3 yrs'、'Prior · 2 yrs' — 不含任何日历年）。每段任职都带有响应当前技能筛选的领域标签、量化的要点指标，以及交互模式下的可交互 'Inspect Architecture & Eval Metrics' 手风琴，展开后显示内联 SVG 延迟/吞吐图表与消融摘要。
   布局：交互模式下为结构化的两栏——左侧日期/公司、右侧影响叙述；ATS 打印模式下为极简的单栏层级。
4. **精选研究出版物、开源与技术矩阵** — 同行评审出版物与开源机器学习工具（例如 'Adaptive KV-Cache Quantization for Long-Context Serving'、'sparse-rank-rs' Rust/CUDA 检索库），带一键 'Copy BibTeX' 模态框/浮层；随后是简洁的分类技能矩阵（Modeling & Systems、Inference & Kernels、Data & Evaluation、Production Infra）与教育背景（Pacific Institute of Technology 的计算机科学博士 — 虚构大学，不含任何日历年）。
   布局：交互模式下为干净的 2 栏网格，打印模式下折叠为符合 ATS 的线性区块。

## 资源
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/space-grotesk、@fontsource/inter 和 @fontsource/jetbrains-mono
- 图标：使用 lucide-react 图标，包括 Printer、Copy、Check、FileText、Sliders、ChevronDown、BookOpen、Cpu 和 Mail

## 禁止事项
- 不要引用真实的科技/AI 公司、大学或真实人物（不得出现 OpenAI、DeepMind、Meta、NVIDIA、Google、Stanford、MIT、CMU）。
- 不要在工作日期、毕业日期、发表年份或页脚中显示具体日历年（使用 'Present · 2.5 yrs'、'Prior · 3 yrs'、'Published Monograph'）。
- 不要让 ATS-Safe Print Mode 在打印时保留深色背景、交互式切换控件或多列重叠——要编写真正的 @media print 样式表。
- 不要加载外部字体或 CDN 脚本。
- 不要让任何复制/筛选/打印按钮只绑定到占位弹窗——Copy Email、Copy Markdown CV、Copy BibTeX、Skill Filter 和 window.print() 都必须能正常工作。

---
— Prompt by VibeFather · https://vibefather.ai/t/data-scientist-ml-engineer-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
