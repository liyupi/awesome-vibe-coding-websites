> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 对话与智能体 UI 组件套件

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为「[KIT_NAME]」构建一座锐利精练的 **10 组件 AI 对话与智能体交互工作室**，内置「[AGENT_NAME]」的实时交互流程（示例任务为「[SAMPLE_PROMPT]」）。顶部工作室控制栏提供浅色/暗黑模式切换、「重放全部流式输出」（`Replay All Streams`）按钮、流式速度选择器（`1x / 2x / 即时`）以及分类筛选器（`全部 10 项 / 流式输出 / 智能体工具 / 输入编写器 / 引用溯源`）。以利落的双栏工作台呈现 **10 款精工打造的交互式 AI 原子组件**：(1) **Token 流式 Markdown 与代码块**（点击重放即可观看逼真平滑的 Token 流式输出，带语法高亮代码块与一键复制按钮）；(2) **可折叠工具调用执行链路**（3 个实时动态步骤：`search_docs` → `query_metrics` → `run_tests`，附带毫秒级耗时徽章与可展开 JSON 载荷）；(3) **思维链推理折叠面板**（带呼吸脉冲动效的思考状态标题栏，展开呈现清晰编号的推理链路）；(4) **多模态提示词编写器**（实时输入、`@mention` 与斜杠命令浮层、附件胶囊、推理深度选择器与提交按钮）；(5) **行内引用悬停溯源卡片**（`[1]` `[2]` `[3]` 交互徽章，悬停展示详尽来源摘要）；(6) **代码 Diff 审查与审批卡片**（红绿统一视图代码差异行，支持点击「采纳补丁」`Accept Patch` /「拒绝」`Reject` 触发状态切换）；(7) **生成式 UI 行内图表卡片**（AI 回复内嵌实时可交互 KPI 微型图表）；(8) **多分支对话切换器**（`< 2 / 3 >` 切换对照不同模型回复分支）；(9) **上下文窗口 Token 用量计**（堆叠分段进度条展示系统提示 / 文件 / 对话历史 / 输出占比，支持悬停查看细项拆解）；(10) **语音与实时听写输入胶囊**（动态拾音声纹条 + 实时模拟语音转写）。每张卡片均可打开干净的「复制 TSX」（`Copy TSX`）与「复制 AI 提示词」（`Copy AI Prompt`）弹窗。

- 目标受众：打造 AI 副驾驶与编程智能体的 AI 产品创始人、大模型应用工程师及设计工程师。
- 核心目标：提供 10 款即点即测的 AI 原生界面组件，一站式解决流式渲染、工具调用追踪、推理过程、引用溯源与代码 Diff 审查场景。
- 视觉基调：沉静、超高可读性的 AI 工作台设计：纤细发丝级边框、克制单色画布与翠绿/靛蓝语义状态指示点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入并本地自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 18+ 个模块化文件，合理划分至 `src/components/ai/`（10 个交互式 AI UI 原子组件，具备逼真流式计时器与状态流转）、`src/data/`（`aiSnippets.ts` TSX 代码与提示词导出数据）以及 `src/components/`（`AgentStudioBar.tsx`、`CodeDrawer.tsx`）。
  - 确保首屏初始渲染即展示完整、可读的已填充状态（而非空白流式框），同时点击重放按钮时可干净地重新演绎流式生成动效。
  - 在所有可复制的代码片段展示界面中，始终呈现干净的 npm/ESM 导入语法（例如 `import ... from 'react'`），严禁在源码任何位置出现外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实商业商标名，且不得出现 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式对齐。

## 变量
- [KIT_NAME] — AI 组件库名称（默认值："灵枢界面"）。虚构组件库品牌名
- [AGENT_NAME] — 演示助手名称（默认值："光曜智能体"）。显示于对话气泡中的助手名称
- [SAMPLE_PROMPT] — 示例用户指令（默认值："为边缘节点重构我们的缓存中间件"）。演示对话中展示的用户提问内容
- [CREDIT] — 在页脚保留一枚小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/ai-chat-agent-ui-kit（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。若替换为其他值，请同步改写每一处标题、段落、标签与视觉文案——保持相近长度、语气与结构。布局、配色、字体排版与动效规格保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/ai-chat-agent-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
