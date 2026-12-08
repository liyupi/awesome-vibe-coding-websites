> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 工作坊培训课程幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份面向 [BRAND] 的 12 页 16:9 实操型交互式工程工作坊演示文稿，用于教授“[COURSE_TITLE]”，由 [INSTRUCTOR_NAME] 主讲。采用清晰的蓝图教学配色：明亮的制图纸白（#F8F9FC）、清爽的白色图表卡片（#FFFFFF）、蓝图靛蓝（#2A45D4）、石板碳墨（#131722）、诊断翡翠绿（#059669）以及突破琥珀色（#D97706）。全部 12 页保持干净、易扫读（零密集段落）：（01）工作坊标题与学习目标封面（[COURSE_TITLE]、[BRAND]、[INSTRUCTOR_NAME]、3 小时议程徽章）；（02）会议议程与现场实验规则（4 个定时模块：基础 / 故障模式 / 动手突破 / 生产检查清单）；（03）弹性 API 请求剖析（清晰的 SVG 请求生命周期图：Edge -> Rate Limiter -> Idempotency Key -> Worker -> Store）；（04）交互式知识检查 #1（真正可交互：关于重试风暴与指数退避的可点击 4 选项多项选择投票，显示模拟现场投票条 + 即时“Reveal Rationale”提示框）；（05）幂等性与精确一次语义（干净的并排 SVG 时序图，比较朴素重试与幂等账本）；（06）交互式架构权衡模拟器（真正可交互：在同步直连、异步队列缓冲和自适应断路器之间切换，同时调整流量峰值倍数 1x-10x，实时观看 SVG P99 延迟、错误率 % 和队列深度仪表实时变化）；（07）定时突破练习倒计时页（真正可交互：幻灯片内真实工作坊倒计时时钟，带 5m / 10m / 15m 预设、开始/暂停/重置控件，以及清晰的 3 步伙伴设计提示）；（08）小组复盘：常见陷阱与反模式（4 组高信号卡片对：无界重试、缺失超时、共享池、盲目缓存）；（09）交互式知识检查 #2（关于断路器半开探测的可点击投票，带即时技术解释）；（10）可观测性黄金信号矩阵（延迟、流量、错误、饱和度，配干净的 SLO 错误预算 SVG 条）；（11）生产就绪速查表（紧凑的 8 点可打印检查清单网格）；（12）闭幕问答、实验仓库与讲义资料（[CONTACT_EMAIL] + 醒目的“Print Takeaway Handout PDF”按钮）。完整键盘支持（Left/Right/Space/Home/End）、触摸滑动、微妙的靛蓝底部进度轨 + 01/12 计数器、G 幻灯片概览网格、N 讲师引导备注 + 实时会话时钟、F 全屏，以及清晰的 @media print 每页 1 张幻灯片的讲义导出。

- 受众：资深工程师、企业工程培训师、开发者关系倡导者、大学讲师，以及举办实时交互式工作坊的技术训练营。
- 目标：交付一份可立即使用、课堂就绪的 16:9 工作坊演示文稿，包含真实交互式知识检查、实时突破计时器、架构模拟器和干净的 PDF 讲义打印。
- 语气：清晰、结构化、协作、深度实用——顶级工程工作坊手册。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中编写 @media print CSS，使用 @page { size: 16in 9in; margin: 0; }，每页打印 1 张干净的 16:9 讲义幻灯片，并隐藏控件。
  - 将所有 12 张幻灯片、测验选项与解析、可靠性模拟器物理、分组讨论提示和讲师引导笔记集中放在 src/content.ts 中。

## 变量
- [BRAND] — 培训学院或公会名称（默认："SystemsGuild"）。虚构的工程工作坊集体
- [COURSE_TITLE] — 工作坊标题（默认："Resilient APIs & Distributed Reliability"）。技术工作坊课程标题
- [INSTRUCTOR_NAME] — 首席讲师姓名（默认："Priya Nair · Principal Engineer"）。虚构的讲师姓名和职位
- [CONTACT_EMAIL] — 工作坊组织者邮箱（默认："workshops@systemsguild.example"）。虚构的培训联系邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/workshop-training-course-slide-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 蓝图纸（Blueprint Paper）`#F8F9FC` — 主清晰浅色 16:9 工作坊幻灯片画布
- 图表卡片白（Diagram Card White）`#FFFFFF` — 架构图、测验卡片和分组讨论提示框
- 蓝图靛蓝（Blueprint Indigo）`#2A45D4` — 标志性教学强调色、活动进度条和选中的权衡胶囊标签
- 石板碳墨（Slate Carbon Ink）`#131722` — 主标题、正文和清晰的图表线条
- 诊断翡翠（Diagnostic Emerald）`#059669` — 正确测验揭示高亮和健康 SLO 仪表
- 分组讨论琥珀（Breakout Amber）`#D97706` — 现场练习倒计时徽章和流量峰值警告

### 排版
- 清晰的几何幻灯片标题和模块数字：Space Grotesk (OFL)，字重 500/600/700
- 工作坊要点、测验解释和讲师备注：Inter (OFL)，字重 400/500/600
- 分组讨论倒计时计时器、P99 ms 读数、SLO % 和幻灯片计数器（01/12）：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：在 1440x900 下清晰居中的 16:9 教室投影舞台；在 390x844 移动端上干净的可滑动幻灯片卡片。
- 圆角：清晰的 6px-8px 教学卡片，带有锐利的 1px 蓝图线条。
- 动效：快速的 200ms 幻灯片过渡、平滑的测验条揭示、实时倒计时滴答，遵循 prefers-reduced-motion。
- 图像：纯代码绘制的 SVG 请求生命周期架构图、幂等性序列图、实时可靠性仪表和可打印清单网格。

## 页面与区块
### [BRAND] — [COURSE_TITLE] 工作坊演示文稿 (`index.html`)
1. **16:9 课堂演示舞台与讲师栏** — 通过键盘（Left/Right/Space/Home/End）、触摸滑动、靛蓝色底部进度条、01/12 计数器、概览网格（G）、讲师备注与计时器（N）、全屏（F）以及打印 PDF 讲义按钮，流畅导航全部 12 张幻灯片。
   布局：在 1440x900 下居中显示 16:9 舞台；在 390x844 下为可滑动的单张幻灯片演示。
   动效：清脆的 200ms 过渡。
2. **互动测验（04、09）、权衡实验室（06）与分组计时器（07）** — 可实时点击的测验答案并即时显示解析，带流量峰值滑块的实时同步/队列/断路器模拟器，以及幻灯片内真实的 5m/10m/15m 分组倒计时计时器。
   布局：16:9 画框内整洁结构化的双栏课堂模块。
   动效：即时响应反馈。
3. **幻灯片网格（G）与讲师引导抽屉（N）** — 4x3 可视化幻灯片导航器（G）以及讲师引导提示 + 实时会话计时器（N），在 @media print 中隐藏。
   布局：简洁的浅色/石板色浮层。
   动效：快速淡入。

## 资源
- 图片：用代码绘制（SVG/CSS）：API 生命周期流程图、幂等性时序图、实时延迟/错误可靠性仪表盘，以及 SLO 错误预算图表。
- 图标：lucide-react（ISC），用于 chevron-left、chevron-right、grid、file-text、maximize-2、printer、check-circle、timer、play、pause、rotate-ccw 和 sliders。
- 字体：通过 @fontsource/space-grotesk、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要提及真实的云厂商或科技公司（例如 AWS、Google Cloud、Cloudflare、Netflix、Stripe、Datadog、Kubernetes、Kafka）。
- 不要在幻灯片、讲义或页脚的任何位置显示具体的日历年份。
- 不要在任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接都必须是 '#section' 或 './index.html'。

---
— Prompt by VibeFather · https://vibefather.ai/t/workshop-training-course-slide-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
