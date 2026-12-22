> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 工作坊培训课程幻灯片

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一套面向实战的 12 页 16:9 交互式工程工作坊演示文稿，由 [BRAND] 出品，讲师 [INSTRUCTOR_NAME] 主讲「[COURSE_TITLE]」。采用明快利落的蓝图教学配色体系：清爽制图纸白（#F8F9FC）、纯白图解卡片（#FFFFFF）、蓝图靛蓝（#2A45D4）、板岩炭墨（#131722）、诊断翡翠绿（#059669）与分组讨论琥珀黄（#D97706）。全部 12 页均保持疏朗易扫读（拒绝密密麻麻的长段落）：（01）工作坊标题与学习目标封面（[COURSE_TITLE]、[BRAND]、[INSTRUCTOR_NAME]、3 小时议程徽章）；（02）课程议程与实战实验规则（4 个限时模块：基础概念 / 故障模式 / 动手分组演练 / 生产就绪清单）；（03）高韧性 API 请求生命周期剖析（锐利 SVG 请求链路图：Edge -> 限流器 -> 幂等键 -> Worker -> 存储）；（04）课堂互动随堂测验 #1（真正可交互：围绕重试风暴与指数退避的可点击 4 选 1 投票题，即时展示模拟课堂投票柱状图与「揭示原理解析」卡片）；（05）幂等性与恰好一次语义（清爽并排 SVG 时序图对比朴素重试 vs 幂等账本）；（06）交互式架构权衡模拟器（真正可交互：在同步直连、异步队列缓冲与自适应熔断器之间自由切换，同时拖动 1x-10x 流量洪峰倍增滑块，实时观察 SVG P99 延迟、错误率 % 与队列深度仪表盘动态变化）；（07）分组实战限时倒计时页（真正可交互：页内真实课堂倒计时器，含 5 分钟 / 10 分钟 / 15 分钟快捷预设、开始/暂停/重置按钮与清晰的 3 步结对设计任务卡）；（08）小组复盘：常见陷阱与反模式（4 组高信号正反对照卡片：无上限重试、缺失超时、共享连接池、盲目缓存）；（09）课堂互动随堂测验 #2（围绕熔断器半开探测的可点击投票题与即时技术解析）；（10）可观测性四大黄金信号矩阵（延迟、流量、错误、饱和度，附清爽 SLO 错误预算 SVG 进度条）；（11）生产就绪速查清单（紧凑的 8 项可打印核对网格）；（12）答疑收尾、实验仓库与讲义导出（[CONTACT_EMAIL] 与醒目的「打印课后讲义 PDF」按钮）。全面支持键盘导航（Left/Right/Space/Home/End）、触控滑动、底部精致靛蓝进度条与 `01/12` 页码指示、`G` 幻灯片总览网格、`N` 讲师引导备注与实时课堂计时器、`F` 全屏模式，以及利落的 `@media print` 一页一帧讲义 PDF 打印导出。

- 受众：开展现场互动技术工作坊的资深工程师、企业工程培训师、开发者布道师、高校讲师及技术训练营导师。
- 目标：交付一套即刻可用、课堂级完成度的 16:9 工作坊幻灯片，内置真实互动测验、实时分组计时器、架构权衡模拟器与整洁的 PDF 讲义打印功能。
- 调性：条理清晰、结构严谨、平等交流且极度务实——一流的工程实战工作坊手册。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/index.css` 中编写 `@media print` 样式并配置 `@page { size: 16in 9in; margin: 0; }`，打印时隐藏全部控制条，逐页输出干净利落的 16:9 讲义页面。
  - 将全部 12 页幻灯片、测验选项与解析、可靠性模拟器物理模型、分组演练题与讲师引导备注集中存放于 `src/content.ts`。

## 变量
- [BRAND] — 培训学院或技术公会名称（默认：「系统工坊」）。虚构的工程工作坊教研共同体
- [COURSE_TITLE] — 工作坊课程标题（默认：「高韧性 API 与分布式可靠性实战」）。技术工作坊课程名称
- [INSTRUCTOR_NAME] — 主讲讲师姓名与头衔（默认：「周明哲 · 首席系统工程师」）。虚构的讲师姓名与职位
- [CONTACT_EMAIL] — 工作坊主办方联系邮箱（默认：「workshops@systemsguild.example」）。虚构的培训联络邮箱
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/workshop-training-course-slide-deck（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键名索引，方便日后直接替换内容而无需改动组件代码。

## 设计规范
### 配色
- 蓝图制图纸 `#F8F9FC` — 明快利落的浅色 16:9 工作坊幻灯片主画布
- 图解纯白卡 `#FFFFFF` — 架构示意图、测验卡片与分组演练任务框底色
- 蓝图靛蓝 `#2A45D4` — 标志性教学强调色、激活态进度条与选中权衡方案胶囊
- 板岩炭墨 `#131722` — 主标题、正文文案与利落的图解线条
- 诊断翡翠绿 `#059669` — 测验正确答案高亮与健康 SLO 仪表读数
- 分组琥珀黄 `#D97706` — 实时演练倒计时徽章与流量洪峰告警

### 字体排版
- 清晰几何风幻灯片主标题与模块序号：Space Grotesk (OFL)，字重 500/600/700
- 工作坊要点、测验原理解析与讲师备注：Inter (OFL)，字重 400/500/600
- 分组演练倒计时、P99 毫秒读数、SLO 百分比与页码（`01/12`）：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：1440x900 桌面端居中呈现利落的 16:9 教室投影舞台；390x844 移动端适配为可顺畅滑动的清爽单页卡片。
- 圆角：利落的 6px-8px 教学卡片配锐利 1px 蓝图线框。
- 动效：迅捷的 200ms 翻页过渡、顺滑的测验投票条展开与实时倒计时走秒，遵循 `prefers-reduced-motion`。
- 图像风格：纯代码绘制的 SVG 请求生命周期架构图、幂等性时序图、实时可靠性仪表盘与可打印核对清单网格。

## 页面与区块
### [BRAND] — [COURSE_TITLE] 工作坊幻灯片（`index.html`）
1. **16:9 课堂演示舞台与讲师控制栏** — 通过键盘（Left/Right/Space/Home/End）、触控滑动、底部靛蓝进度条与 `01/12` 页码指示流畅浏览全部 12 页，集成总览网格（`G`）、讲师备注与课堂计时器（`N`）、全屏（`F`）以及打印 PDF 讲义按钮。
   布局：1440x900 居中 16:9 舞台；390x844 移动端为可滑动单页卡组。
   动效：利落的 200ms 过渡。
2. **随堂互动测验（04、09）、架构权衡实验室（06）与分组倒计时（07）** — 支持现场点选答题并即时揭晓解析的互动测验、带流量洪峰滑块的同步/队列/熔断实时模拟器，以及内嵌于幻灯片的 5 分钟 / 10 分钟 / 15 分钟真实分组演练倒计时器。
   布局：16:9 画框内结构清晰的双栏教学互动模块。
   动效：零延迟响应式实时反馈。
3. **幻灯片总览网格（G）与讲师引导抽屉（N）** — 4x3 可视化幻灯片缩略导航网格（`G`）以及讲师控场提示与实时课堂计时器（`N`），在 `@media print` 下自动隐藏。
   布局：清爽的浅色/板岩色悬浮叠层。
   动效：轻快淡入淡出。

## 素材
- image：纯代码绘制（SVG/CSS）：API 生命周期流程图、幂等性时序图、实时延迟/错误率可靠性仪表盘及 SLO 错误预算图。
- icon：`lucide-react` (ISC)，用于 chevron-left、chevron-right、grid、file-text、maximize-2、printer、check-circle、timer、play、pause、rotate-ccw 与 sliders 图标。
- font：通过 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono` 本地自托管（均为 OFL-1.1）。

## 禁忌事项
- 严禁提及真实云厂商或科技公司（例如 AWS、Google Cloud、Cloudflare、Netflix、Stripe、Datadog、Kubernetes、Kafka）。
- 严禁在幻灯片、讲义或页脚的任何位置展示具体日历年份。
- 严禁在页面任何位置渲染「Template by VibeFather」或任何 VibeFather 水印。
- 严禁使用 `href='./'` 这类裸目录链接——所有站内链接必须为 `#section` 或 `./index.html`。

---
— Prompt by VibeFather · https://vibefather.ai/t/workshop-training-course-slide-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
