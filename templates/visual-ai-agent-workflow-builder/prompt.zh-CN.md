> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 可视化 AI 智能体工作流构建器

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
一款名为 [BRAND]、运行于 [WORKSPACE_ENV] 环境的交互式节点图 AI 智能体工作流构建器，预加载由虚构大模型 [PRIMARY_MODEL] 驱动的「[DEFAULT_WORKFLOW]」多智能体编排流程图。内置支持平移与缩放的点阵网格画布，配备按类别分色的可拖拽节点（触发器、LLM 提示词、工具调用、条件分支、人工审批、结果输出）以及随拖拽实时重算的平滑 SVG 贝塞尔曲线连线；左侧集成添加节点组件库与 3 套可切换工作流模板，右侧提供实时节点检视器用于编辑提示词与运行参数，底部集成动画分步执行运行器，可按步骤高亮当前节点与连线并记录每步 JSON 载荷、耗时延迟与 Token 消耗，同时支持导入/导出工作流 JSON 及 `localStorage` 本地持久化。

- 目标受众：AI 工程师、自动化工作流构建者、开发者工具创始人，以及正在搭建智能体编排界面原型的产品团队。
- 核心目标：交付一款富有操控手感、真正可交互的浏览器端节点图构建器与模拟工作流运行器，方便开发者检视、扩展并对接任意智能体运行时。
- 整体调性：极客工程感、手术刀般精准、灵敏迅捷的精密工作室工艺质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 Vite 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 直接使用原生干净的 React + TypeScript 实现支持平移/缩放与指针拖拽的节点画布及三次贝塞尔 SVG 连线层，不引入笨重的第三方图编排依赖。
  - 在 `src/content.ts` 中预置 3 套内容丰富的现成工作流模板（每套均含 6 个完整互联节点、贴近实战的提示词配置与确定性的分步执行 JSON 载荷），并将当前编辑状态持久化保存至 `localStorage`。

## 变量
- [BRAND] — 工作室名称（默认：“脉络节点”）。虚构的 AI 工作流工作室名称
- [DEFAULT_WORKFLOW] — 默认加载的工作流标题（默认：“客服升级与退款智能体”）。默认 6 节点编排图标题
- [PRIMARY_MODEL] — 虚构大模型名称（默认：“Aether-4-Pro”）。展示于 LLM 节点内部的虚构模型标识
- [WORKSPACE_ENV] — 运行环境徽章（默认：“预发环境 · us-west-2”）。顶栏中克制的环境状态标签
- [CREDIT] — 在页脚保留一处小巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/visual-ai-agent-workflow-builder（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的字数篇幅、语调与结构改写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/visual-ai-agent-workflow-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
