> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 模型路由选择弹出层

严格按照以下规范构建此网站。将 [VARIABLES] 替换为你自己的值；其余设计、布局与交互规范保持不变。

## 简介
一个呈现于纯粹统一黑曜石工作室画布上的独立博物馆级多模型 AI 路由选择弹出层组件。初始加载即直接打开其标志性激活态：顶部锚定的模型触发胶囊与下方展开的悬浮选择器连贯衔接，完整呈现即时搜索、能力筛选标签、置顶收藏分组、附带速度/上下文/成本微徽章的分层模型行，以及内联推理深度切换开关。

- 受众：AI 应用工程师、设计工程师，以及正在打造对话工作台、代码编辑器与多模型编排工具的产品团队。
- 目标：交付一个真实可靠、一眼可读的精密深色（Precision Dark）SaaS 弹出层原语，兼具细腻键盘导航与实时路由遥测，同时将可选画布控制与可复制 TSX 源码收纳入角落迷你悬浮胶囊。
- 语气：克制精密的光学深色工程美学——深邃分层的石板灰表层叠加 1px 顶部内高光斜角、电极靛蓝聚焦状态与锐利等宽数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物以相对路径正常解析且不输出 Source Map。
  - 在 `src/main.tsx` 中本地自托管引入 `@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`，`@fontsource/inter/400.css`、`500.css`、`600.css`，以及 `@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`——严禁任何外部 CDN 链接。
  - 将全部变量、横跨 4 个原创虚构家族的 7 款虚构模型目录、推理深度倍率参数及排版整洁的可复制 TSX/shadcn 源码片段集中保存在 `src/content.ts` 中。
  - 实现完整键盘交互：`ArrowUp` 与 `ArrowDown` 在可见的置顶与目录模型行间平滑移动焦点，`Enter` 确认选中，`P` 键切换当前聚焦行的星标置顶状态，`Cmd/Ctrl+K` 或 `/` 聚焦实时搜索框。
  - 仅在用户首次交互后通过 Web Audio API 纯代码合成柔和细腻的机械微动刻度音（选项悬停/选中）与清脆确认音（切换推理深度），由角落胶囊中的静音开关控制。
  - 在根画布容器上通过 CSS 变量定义默认精密深色工作室模式与可选清爽浅色工作室模式，并完整覆盖 `prefers-reduced-motion` 降级规则。

## 变量
- [BRAND] — 平台名称（默认："矢径路由"）。克制展示于弹出层元数据与 TSX 导出代码中的虚构 AI 平台或路由引擎名称。
- [BRAND_SLUG] — 组件标识（默认："vektor"）。用于导出组件符号名与 CSS 变量前缀的全小写标识符。
- [WORKSPACE_NAME] — 工作区上下文（默认："合成核心"）。显示于底部路由状态条中的简短虚构工作区标签。
- [DEFAULT_MODEL] — 默认激活模型（默认："Kestrel-4.2 Reason"）。首次加载时默认选中的虚构旗舰模型；切换行业场景时请同步构思对应的同系列模型。
- [ROUTING_POLICY] — 路由策略徽章（默认："自动回退 · 低延迟"）。开启自动路由回退时显示的简短策略摘要。
- [CREDIT] — 在抽屉页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ai-model-router-selector-popover（默认：yes；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气与结构重写全部标题、段落、标签与示例数据；布局、配色、字体与动效保持不变。
将所有文案、路径与链接集中保存在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/ai-model-router-selector-popover?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
