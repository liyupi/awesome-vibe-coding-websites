> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 首席游戏引擎工程师简历

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一份双模式交互式游戏引擎工程师技术档案兼可直接打印的单栏 ATS 简历（[CANDIDATE_NAME]，职位「[ROLE_TITLE]」，地点「[LOCATION]」，核心专长「[SPECIALTY]」）。将交互式 16.6ms GPU 帧预算优化可视化器、可筛选子系统履历台账，与规范整洁的 `@media print` ATS 文档及一键纯文本复制功能融为一体。

- 受众：3A 及独立游戏工作室 CTO、技术总监、实时仿真团队与图形工程招聘负责人。
- 目标：通过极具吸引力的交互式档案展现稀缺的底层 C++/Vulkan 性能工程实战成果，同时确保 100% 干净的 ATS 机器解析与省墨 PDF 打印体验。
- 调性：瑞士技术规格说明书——日间蓝图象牙白底色、锋利炭黑墨迹、等宽毫秒级性能指标，零深色模式耗墨冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在顶部提供清爽的双模式切换：`交互式技术档案`（含交互式 16.6ms 优化前后 GPU 帧预算时间线 + 可筛选已上线子系统台账）与 `ATS 打印视图`（简洁线性单栏语义化简历），并配合严谨的 `@media print` CSS 隐藏交互工具栏，保证 A4/Letter PDF 干净输出。
  - 实现真实的 `复制 ATS 纯文本` 工具，拼接结构清晰的招聘方就绪纯文本并直接写入剪贴板，附带视觉确认提示。

## 变量
- [CANDIDATE_NAME] — 虚构引擎架构师姓名（默认：「林深」）。虚构的首席图形工程师人设
- [ROLE_TITLE] — 主工程头衔（默认：「首席游戏引擎与渲染架构师」）。展示在候选人姓名正下方
- [LOCATION] — 城市与办公方式（默认：「上海 · 混合 / 远程」）。顶部地理信息说明
- [EMAIL] — 虚构联系邮箱（默认：「lin.shen@enginecv.example」）。用于一键复制邮箱
- [SPECIALTY] — 核心系统专长（默认：「Vulkan 帧图架构、网格着色器与纤程任务系统」）。在个人摘要中重点突出
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/principal-game-engine-engineer-resume 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签和图像说明——保持相同篇幅、调性与结构。布局、配色、字体与动效保持原样。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/principal-game-engine-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
