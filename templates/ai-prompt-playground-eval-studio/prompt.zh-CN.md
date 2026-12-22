> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 提示词演练场评估工作室

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款多模型提示词工程与并排评估工作台，名为 [BRAND]，预载「[WORKSPACE_PROJECT]」测试套件，用于对比三款虚构 AI 模型（[MODEL_A]、[MODEL_B] 与 [MODEL_C]）。内置结构化 System/User 提示词编辑器（支持自动解析 {{variable}} 变量胶囊）、带行内差异视图的提示词版本快照、附带 Token/延迟/成本遥测与评分细则开关的并排流式输出模拟、多用例数据集评估表，以及真实可用的 JSON/Markdown 报告导出——全部状态持久化在 localStorage 中，且将模拟层隔离在单个 src/mockAdapter.ts 文件内。

- 受众：对系统提示词、边界测试集与模型权衡进行基准测试的 AI 工程师、提示词开发者与产品团队。
- 目标：提供一款开箱即用的生产级前端 AI 提示词演练场与评估工作室起步模板，开发者既可离线即刻运行，也能轻松接入真实 API。
- 气质：专业严谨、精准克制、低噪音 IDE 工艺感，信息密度高却一览无余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 将全部模拟流式 Token 生成、延迟/成本计算以及确定性模型响应画像隔离在 src/mockAdapter.ts 中，方便日后仅替换这一个文件即可接入真实 LLM 接口。
  - 在 src/content.ts 中存好预置项目提示词、3 个提示词版本（v1、v2、v3）、6 条逼真的数据集测试用例、4 项评分细则标准以及预计算的基线评估结果；将所有用户编辑、新建版本、细则勾选与运行记录持久化至 localStorage，并提供「重置套件」按钮。

## 变量
- [BRAND] — 工作台名称（默认值：「策评工坊」）。原创 AI 开发者工具名称
- [WORKSPACE_PROJECT] — 默认评估套件名称（默认值：「客服工单分流与退款风控」）。预载评估项目的名称
- [MODEL_A] — 虚构旗舰模型（默认值：「星穹-4-Max」）。首个虚构模型代号
- [MODEL_B] — 虚构均衡模型（默认值：「极光-3.5-Pro」）。第二个虚构模型代号
- [MODEL_C] — 虚构极速模型（默认值：「脉冲-Mini-Fast」）。第三个虚构模型代号
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接，指向 https://vibefather.ai/t/ai-prompt-playground-eval-studio（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和图像描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-prompt-playground-eval-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
