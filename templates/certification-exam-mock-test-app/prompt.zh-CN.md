> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 认证考试模拟测试应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款锐利、无干扰的无边框移动优先认证考试模拟测试 PWA，包含 20 道原创的 4 域系统架构题目，可切换学习模式与计时考试模式，实时倒计时器，标记待复习题目导航网格，带内联 SVG 域掌握度条形图诊断分数报告，仅错题 Drill 模式，以及 localStorage 尝试历史记录。

- 受众：软件工程师、云架构师、训练营学习者，以及构建专注备考移动应用的 edtech 创始人。
- 目标：提供真实、平静的考试日应试流程，并搭配可操作的域弱点诊断。
- 基调：清晰的瑞士学术精确性——高可读性、答题过程中零杂乱，以及清晰有据的解析。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 备考应用名称（默认：“CertPulse”）。虚构的认证模拟考试 PWA 名称
- [EXAM_TRACK] — 认证考试方向（默认：“Cloud Systems Architect · Track v4”）。虚构的技术认证方向名称
- [PASS_THRESHOLD] — 目标及格分数（默认：“72%”）。成绩卡上显示的最低及格分数阈值
- [TIMED_DURATION] — 限时模拟考试时长（默认：“20 min”）。限时考试模拟的倒计时时长
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/certification-exam-mock-test-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- exam-canvas `#F6F7F9` — 低疲劳、清爽的日光学习画布
- sheet-white `#FFFFFF` — 题目卡片、答案选项与底部导航
- slate-ink `#0F172A` — 高对比度题干与技术解析
- muted-slate `#64748B` — 领域标签、题目计数与计时器元数据
- focus-cobalt `#2563EB` — 选中选项边框、主 CTA 与活动标签页
- pass-emerald `#059669` — 正确答案揭示与通过准备度徽章
- flag-amber `#D97706` — 标记待复习指示器与警示领域
- miss-crimson `#DC2626` — 错误选择指示器与薄弱领域提示

### 排版
- 应用页头、分数标题与章节标题：Space Grotesk (OFL)，字重 600/700
- 题目场景、答案选项与解析：Inter (OFL)，字重 400/500/600
- 倒计时时钟（19:42）、Q 04/20、分数百分比与领域权重：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：零边框移动优先 PWA，在 390x844 上边到边铺满，并在 1440x900 桌面端以 max-w-[440px] 干净居中（不要伪造 iPhone 边框/刘海），选项行舒适且 >= 48px，固定 64px 底部导航。
- 圆角：10px 利落答案卡片与导航器网格单元，14px 考试启动与诊断卡片。
- 动效：利落的进度条步进与题目之间细微的滑动过渡
- 动效：提交时平滑上滑的题目导航器面板与动画 SVG 分数准备度圆环
- 图像：纯粹利落的学术 UI：动画 SVG 考试准备度圆环、内联 SVG 4-Domain Mastery 水平条形分解，以及利落的 4x5 题目导航器网格。零外部照片。

## 页面与区块
### CertPulse — 云系统架构师模拟考试 PWA（`index.html`）
1. **零边框应用外壳与 4 标签底部导航** — 简洁的顶部页头显示 [BRAND]、当前模式徽章，以及在限时考试进行中的实时倒计时时钟。固定底部 4 标签栏：`Home`、`Exam`、`Review` 和 `Readiness`。
   布局：在 390x844 上采用边到边的移动端布局，在桌面端采用居中的 max-w-[440px] 外壳（零虚假手机边框）。
2. **首页标签 — 赛道概览与启动模式选择器** — 赛道主卡片展示 [EXAM_TRACK]、根据已保存作答计算的就绪度评分环、通过阈值（[PASS_THRESHOLD]），以及 3 种即时启动模式：(1) `Timed Exam Simulation`（20 道题，[TIMED_DURATION]，提交后揭晓分数），(2) `Interactive Study Mode`（每题即时解析 + 领域筛选：All / Security & IAM / Networking / Storage / Observability），以及 (3) `Retry Missed Questions`（只要 localStorage 中存在错题项就动态解锁）。
   布局：简洁的移动端操作堆栈，带有清晰的题数和时长徽章。
3. **进行中的考试与学习运行器 + 上滑式题目导航网格** — 专注的单题舞台，显示领域胶囊标签、进度条（`Q 04 / 20`）、标记待复习按钮、逼真的多句架构场景题干、4 张可点击的 A/B/C/D 答案选项卡片（桌面端支持键盘快捷键 1-4！），以及上一题 / 导航网格 / 下一题（或提交考试）页脚。在学习模式中，选择答案会立即显示翠绿/深红状态，并附上一个简洁的技术理由框，解释正确选项为何胜出以及关键干扰项为何失败。上滑式导航网格以已作答 / 已标记 / 未查看的颜色编码显示全部 20 道题，并支持点击跳转。
   布局：零干扰的阅读界面，舒适适配 390x844 移动端。
4. **诊断分数报告、复习库与就绪度历史** — 提交考试后打开一份丰富的诊断报告：相对于 [PASS_THRESHOLD] 的通过/未通过判定、总分百分比、用时、内联 SVG 4 领域掌握度条形图并高亮最弱领域，以及 'Review All Answers' 筛选（`All` / `Incorrect` / `Flagged`），显示完整题干、用户选择与正确选择的对比，以及理由。就绪度标签绘制持久化在 localStorage 中的近期作答历史（`Attempt #3 · 2h ago` — 零日历年），并显示整体准确率趋势。
   布局：清晰的移动端诊断卡片，带有清晰的表格化指标。

## 资产
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/space-grotesk、@fontsource/inter 和 @fontsource/jetbrains-mono
- 图标：使用 lucide-react 图标，包括 GraduationCap、Timer、Flag、Grid、CheckCircle2、XCircle、BookOpen、BarChart3、RotateCcw 和 ChevronRight

## 不要做
- 始终在 vite.config.ts 中设置 base: './'，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
- 不要绘制假的 iPhone 边框、刘海或状态栏模型——构建一个真正的零边框移动优先 PWA。
- 不要引用真实的认证供应商或考试代码（不要 AWS SAA-C03、Google Cloud PCA、Azure AZ-104、CompTIA、Cisco、Quizlet、Anki）。
- 不要在尝试日志或赛道标题中显示具体的日历年（使用 'Track v4'、'Attempt #3 · 2h ago'）。
- 不要在题目质量上偷工减料——编写全部 20 个独特、不重复的技术场景，配有准确的 4 选项选择和真正的工程解释。

---
— Prompt by VibeFather · https://vibefather.ai/t/certification-exam-mock-test-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
