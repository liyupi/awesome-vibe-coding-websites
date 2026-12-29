> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 智能体工具调用追踪时间轴卡片组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于通体一致的深邃曜石黑纯色画布（#070A10）之上，不带任何常驻顶栏、导航栏、营销宣传文案、侧边栏或页脚。组件呈现一张极致利落的开发者 AI 智能体执行追踪卡片，包含：（1）紧凑的 Bento 遥测顶栏，展示追踪编号（[TRACE_ID]）、智能体执行器标识（[AGENT_HANDLE]）、单行任务提示词摘要（[TASK_PROMPT]）、实时累计延迟胶囊（784ms）、实时 Token 计数胶囊（2,480 tok）、通过状态徽章（5 / 5 passed）以及醒目的「重放追踪（Replay Trace）」按钮；（2）5 步可折叠工具调用时间轴（parse_intent 48ms、inspect_schema 114ms、query_metrics 186ms、synthesize_patch 312ms、verify_types 124ms），沿垂直状态主轴整齐排布，配精确等比耗时瀑布条（48ms–312ms 跨越 784ms 总时轴）与单步耗时/Token 胶囊；（3）可展开的语法高亮 JSON 输入/输出载荷检视器并配一键复制 JSON 按钮（首屏默认展开 synthesize_patch 以即刻展现丰富语法高亮细节）；（4）基于 requestAnimationFrame 的 60fps 逐步「重放追踪」播放引擎，逐条平滑扫动瀑布条、状态节点与实时计数器；（5）仅由用户手势触发的克制 Web Audio 遥测轻响，并将静音开关、Controls 控制浮层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳在右下角带有 data-vf-stage-chrome 属性的悬浮胶囊条中。

- 目标受众：构建透明智能体执行日志、工具调用检视器与大模型可观测性界面的 AI 工程师、前端开发者与开发者工具产品设计师。
- 核心目标：在均一深邃曜石黑摄影棚舞台上，以真实可复用的开发者 UI 尺寸聚焦展示一张博物馆级暗色 Bento 终端风 AI 智能体工具追踪时间轴卡片，让访客检视 JSON 载荷、折叠步骤、观看 60fps 执行瀑布重放并一键复制干净 TSX 代码。
- 视觉调性：锋利克制的暗色 Bento 终端工程美学——秩序严谨、极易扫读、微光通透且零冗余装饰。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/types/trace.ts、src/lib/jsonHighlight.ts、src/lib/traceAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/AgentTraceCard.tsx、src/components/TraceStepRow.tsx、src/components/JsonPayloadPane.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含声音静音切换、Controls 按钮与浮层、Code 代码抽屉触发器与滑出抽屉）严格固定于 fixed bottom-4 right-4（距边 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 严格保持全部 5 步工具调用时间轴的精确数学一致性：parse_intent（起点 0ms、耗时 48ms、180 tok）、inspect_schema（起点 48ms、耗时 114ms、420 tok）、query_metrics（起点 162ms、耗时 186ms、540 tok）、synthesize_patch（起点 348ms、耗时 312ms、960 tok）、verify_types（起点 660ms、耗时 124ms、380 tok）——总耗时精确等于 784ms、总 Token 精确等于 2,480 tok（1,840 输入 / 640 输出），且严禁在 JSON 载荷中出现任何公历日期或年份（一律使用相对偏移如 '+348ms'）。
  - 按精确比例公式 left = (startMs / 784) * 100% 与 width = (durationMs / 784) * 100% 渲染水平耗时瀑布条，并搭配细腻的垂直毫秒刻度参考线（0ms、250ms、500ms、784ms）。首屏加载默认展开 synthesize_patch，直接呈现其语法高亮 JSON 输出载荷（支持即时切换 Input / Output 标签页并一键复制 JSON），使静止首屏饱满且易于扫读。
  - 使用 requestAnimationFrame 配合 performance.now() 实现 60fps「重放追踪」播放引擎：点击「重放追踪」将 5 个步骤重置为排队态，并沿 784ms 虚拟时间轴平滑推进播放游标（1x 速度下约 2.6 秒真实时长，可在 Controls 中切换 0.5x / 1x / 2x），从左至右丝滑生长每条活跃瀑布条并配微亮扫描前沿、实时连续递增累计延迟（0ms -> 784ms）与 Token 计数（0 -> 2,480 tok）、推动步骤节点从排队 -> 运行中 -> 完成顺畅演进，最终以翠绿完成脉冲落定；在 prefers-reduced-motion 下优雅支持即时完成。
  - 在 src/lib/jsonHighlight.ts 中实现轻量级零依赖自定义 JSON 语法高亮器，为属性键（#7DD3FC）、字符串值（#6EE7B7）、数值字面量（#FBBF24）、布尔/空值（#C4B5FD）与括号标点（#64748B）输出锐利分色标记。
  - 在 src/lib/traceAudio.ts 中以纯 Web Audio API 合成克制的过程式遥测音效（零外部音频文件，严格仅在用户直接指针/键盘手势内初始化）：重放过程中每完成一步工具调用发出清脆柔和的终端微滴答、展开/收起步骤行或切换 Input/Output JSON 标签时触发轻盈点击声、全部 5 步通过时奏响温暖克制的双音完成提示和弦，全面服从 data-vf-stage-chrome 内的静音开关。
  - 保持 src/components/AgentTraceCard.tsx、TraceStepRow.tsx、JsonPayloadPane.tsx、jsonHighlight.ts 与 traceAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可输出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（AgentTraceCard.tsx）并支持一键复制 TSX。

## 变量
- [BRAND] — 页面标题与导出 TSX 注释中的虚构 AI 平台名（默认值：「矢核引擎」）。简短虚构开发者 AI 运行时名称（不渲染为顶部导航栏）。
- [TRACE_ID] — 卡片顶部显示的紧凑等宽追踪编号（默认值：「trc_9f4a2c」）。不含日期与年份的简短十六进制风格运行编号。
- [AGENT_HANDLE] — 追踪顶栏显示的虚构 AI 智能体执行器标识（默认值：「agent-core-v4」）。简短虚构运行时模型/代理标识，绝不使用真实厂商商标。
- [TASK_PROMPT] — 智能体执行的单行精炼开发者任务描述（默认值：「修复 billing_events 索引导致的 p95 延迟回退」）。60 字以内的简短技术工程任务描述。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/ai-agent-tool-trace-timeline-card 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题、段落与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、步骤载荷与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/ai-agent-tool-trace-timeline-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
