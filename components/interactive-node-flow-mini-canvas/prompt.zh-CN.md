> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式节点流迷你画布

严格按照以下规范构建此页面。将 [VARIABLES] 替换为你的自有值，其余所有设计、布局、动效与工程约束保持原样。

## 简介
为 [BRAND] 构建一个独立、零多余外框（zero-chrome）的交互式节点流迷你画布 UI 组件，居中呈现在纯深色点阵工作室画布（#0A0B0F）之上。在精密金属质感暗色画框内部，四个相连的自动化节点——事件触发器、意图路由器、向量检索与动作 Webhook——支持自由拖拽，同时纯 SVG 三次贝塞尔连线以 60fps 动态重算路径，并沿连线持续流动带有荧光拖尾的翡翠绿/青色数据包脉冲。用户可点击「运行流水线」实时观看按步骤依次点亮的执行状态环与毫秒延迟徽章，点击任意节点即可在底部面板检视结构化 JSON 载荷，也可通过右下角紧凑的悬浮「控制」与「代码」胶囊微调模拟参数或一键复制独立 TSX 组件源码。

- 目标受众：需要轻量、零重型图谱依赖交互式节点流组件的前端工程师、设计工程师、AI 工具创始人及产品设计师。
- 核心目标：在纯净的工作室舞台上以最具辨识度的激活态呈现展馆级交互工作流组件，让访客即刻体验节点拖拽、流水线回放、载荷检视与 TSX 源码复制。
- 视觉气质：精密技术仪器——锐利、具触觉反馈、在黑曜石底色上泛光、克制且高度可读。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保 `dist/` 可从任意子路径作为静态文件正常运行。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部工作流文案、节点定义、初始坐标、延迟耗时与逼真的 JSON 载荷集中存放在 `src/content.ts` 中，替换 [BRAND]、[PIPELINE_NAME]、[TRIGGER_ENDPOINT] 与 [ROUTER_MODEL] 时可同步更新所有标签。
  - 在 `src/components/NodeFlowCanvas.tsx` 中使用原生 Pointer Events、ResizeObserver 与内联 SVG 三次贝塞尔曲线计算实现完整可复用节点图谱组件，不引入任何重型外部图谱库。
  - 在 `src/audio.ts` 中纯用 Web Audio API 合成轻柔的机械点击、节点拾起卡扣声与完成提示音（仅在首次用户交互后启动，并附带静音切换开关）。
  - 在 `src/codeSnippet.ts` 中内置整洁可复制的独立 TSX 组件源码字符串，供右下角代码抽屉展示与复制。

## 变量
- [BRAND] — 虚构工作区名称（默认值：「隼流工坊」）。显示在组件窗口标题标签与 HTML `<title>` 中。
- [PIPELINE_NAME] — 工作流流水线名称（默认值：「工单智能分流流水线」）。显示在迷你画布工具栏左侧的紧凑标题。
- [TRIGGER_ENDPOINT] — 触发节点接口路径标签（默认值：「POST /hooks/triage」）。显示在首个触发节点内的等宽副标题。
- [ROUTER_MODEL] — 虚构路由引擎标签（默认值：「星舵-8B 意图分类器」）。显示在第二个路由节点内的虚构模型/引擎标签（严禁使用真实 AI 厂商名）。
- [ACCENT_THEME] — 遥测信号配色主题标签（默认值：「翡翠与青光遥测」）。用于控制面板中展示当前脉冲渐变主题。
- [CREDIT] — 在页脚/角标保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/interactive-node-flow-mini-canvas（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写每一条标题、文案、标签与载荷数据；布局、配色、字体与动效保持与规范一致。
请将全部文案、路径与链接集中保存在单一内容文件（如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/interactive-node-flow-mini-canvas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
