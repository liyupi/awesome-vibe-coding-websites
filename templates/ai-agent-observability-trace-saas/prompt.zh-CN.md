> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 智能体可观测性与链路追踪 SaaS

严格按照下方规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容值，其余布局、色彩、字体与交互细节保持不变。

## 简介
为 [BRAND] 构建一款高转化率的深色开发者商业 SaaS 官网，聚焦 AI 智能体可观测性、执行链路瀑布流追踪与 Token 成本优化。首屏核心是一个真实可交互的智能体执行瀑布流调试器，访客可点击各个 Span（Planner -> Tool Call -> Retrieval -> Synthesizer）深入查看提示词输入输出、延迟瓶颈告警与 Token 成本差值，并配以月度 Token 用量定价滑块、可复制多语言 SDK 接入选项卡、企业级安全拓扑矩阵与免费工作区注册弹窗。

- 目标受众：负责生产级多步 AI 智能体上线、亟需确定性延迟排障与 Token 成本治理的 AI 平台工程师、CTO、大模型基础设施负责人与创始工程师。
- 核心目标：通过首屏直接可点击的实时瀑布流调试器直观展示链路级可观测性价值，用交互方式量化 Token 成本节省，并引导研发访客免费开通工作区。
- 语气风格：技术严谨、利落克制、以实测指标说话：由系统工程师写给系统工程师，杜绝空洞的 AI 营销辞藻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保静态资源在相对路径下正常加载且不输出 Source Map。
  - 在 src/main.tsx 中直接引入自托管字体 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 tailwind.config.js 中配置 fontFamily 字体令牌：display ('Space Grotesk')、sans ('Inter') 与 mono ('JetBrains Mono')，并定义深黑曜石与荧光青/翡翠绿定制色板。
  - 将全部文案、多步合成 Trace 链路数据、Span 提示词样本、基于 [BRAND_SLUG] 的 SDK 代码片段、计费公式与企业安全矩阵项统一存放在 src/content.ts 中，确保替换变量后所有视图一致更新。
  - 在 body 上严格设置 overflow-x: clip，为所有弹性/网格子项提供 min-w-0 约束，并对代码块和瀑布流面板提供清晰换行或内部滚动，确保 1440px 桌面端与 390px 移动端均零整页横向溢出。

## 变量
- [BRAND] — 可观测性 SaaS 品牌名称（默认值：「织迹遥测」）。展示在顶栏、调试器外壳、SDK 文档与页脚的虚构 AI 可观测性平台名。
- [BRAND_SLUG] — 小写 CLI 与包名标识（默认值：「traceloom」）。用于 SDK 安装命令、环境变量名与代码导入路径。
- [HERO_HEADLINE] — 首屏主标题（默认值：「追踪每一步智能体调用，将 Token 浪费削减一半。」）。位于实时链路调试器上方的精炼工程化主标题。
- [HQ_CITY] — 总部所在城市（默认值：「华盛顿州 · 西雅图」）。展示在页脚中的虚构研发总部驻地。
- [PRIMARY_CTA] — 主注册按钮文案（默认值：「免费开通工作区」）。点击后弹出免费工作区开通弹窗的主按钮文案。
- [CREDIT] — 在页脚保留一行克制的「Template by VibeFather」链接，指向 https://vibefather.ai/t/ai-agent-observability-trace-saas（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数篇幅、克制语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-agent-observability-trace-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
