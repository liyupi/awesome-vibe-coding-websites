> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 深度推理链路手风琴卡片

请严格按照以下规范构建此页面。将其中的 [VARIABLES] 替换为你的自定义内容，其余视觉、布局与交互规范保持不变。

## 简介
一款独立、纯舞台呈现的 AI 深度推理链路手风琴 UI 组件，居中展示在统一的深黑曜石纯色画布之上。页面加载即默认处于高辨识度活跃状态：完整展开按时间顺序排列的可折叠思考与工具调用步骤胶囊、实时流式计时的思考计时器、定向金属微光扫过动效，以及下方清晰凝练的最终结论汇总卡片。

- 目标受众：构建 Agent 交互界面、推理型对话流或智能诊断助手的前端工程师、AI 产品设计师与独立开发者。
- 核心目标：提供一个生产级、开箱即用的推理轨迹 UI 组件，保持真实可复用的组件比例、细腻的弹簧物理手感、可选的纯代码 Web Audio 反馈，以及清晰可复制的 React / Tailwind TSX 代码抽屉。
- 设计基调：精密暗黑工程美学——克制、专业、锐利且高对比度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下稳定运行且不输出 Source Map。
  - 在 `src/main.tsx` 中直接本地引入 `@fontsource/inter` (400, 500, 600)、`@fontsource/space-grotesk` (500, 600, 700) 与 `@fontsource/jetbrains-mono` (400, 500)，严禁任何外部字体 CDN 链接。
  - 在 Tailwind 主题中配置 fontFamily 令牌：display（`Space Grotesk`）、sans（`Inter`）、mono（`JetBrains Mono`），并在 `src/index.css` 中定义微光扫描与弹簧动画 keyframes。
  - 将全部文案、推理步骤、工具载荷、结论回答及可复制的 TSX 源码统一集中存放在 `src/content.ts`，以便修改变量后整套组件同步更新。
  - 通过独立的 `src/audio.ts` 工具利用浏览器 Web Audio API 合成克制柔和的机械微点击音效（零音频文件，仅在用户首次交互后激活并严格遵循静音开关状态）。

## 变量
- [BRAND] — 产品名称（默认：「隼翼引擎」）。显示在精巧模型徽章与 TSX 导出代码头部的虚构 AI 助手或工作台名称。
- [MODEL_LABEL] — 推理引擎徽章（默认：「隼翼-R4 深度版」）。显示在推理链路顶部的简短模型标识。
- [PROMPT_QUERY] — 用户提问内容（默认：「订单流水表完成分片后，为什么 p99 结算延迟突然飙升？」）。显示在推理链路顶部提问栏中的核心问题。
- [ACCENT_HEX] — 主强调色（默认：`#6366F1`）。用于活跃步骤光晕、微光高亮与聚焦边框的主高亮 HEX 色值。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ai-reasoning-chain-accordion-card（默认：保留；删除此行即可移除）。

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、正文、标签与示例数据；布局、配色、字体与动效保持完全一致。
请将全部文案、路径与链接集中维护在单个内容文件中（例如 `src/content.ts`），按区块组织键值，方便后续直接替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/ai-reasoning-chain-accordion-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
