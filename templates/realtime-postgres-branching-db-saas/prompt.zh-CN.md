> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 实时 Postgres 分支数据库 SaaS 官网

请严格按照下方规范构建本网站。将全部 `[VARIABLES]` 替换为你自己的内容；其余布局、视觉与交互细节保持不变。

## 简介
面向开发者的 `[BRAND]` 无服务器 `[ENGINE_NAME]` 平台旗舰 SaaS 官网，聚焦毫秒级写时复制（Copy-on-Write）数据库分支、按需缩容至零算力、实时交互式分支树可视化、可执行 SQL 查询延迟沙盒、存算分离自动扩缩容拓扑演练以及透明月度用量计费计算器。

- 目标受众：评估带 Git 式预览环境的无服务器 SQL 基础设施的后端工程师、全栈产品团队、平台架构师与技术创始人。
- 核心目标：无需跳转后台，直接在官网落地页通过可交互工程沙盒验证亚秒级写时复制分支、稳定可预测的查询延迟以及透明用量经济学，推动访客启动控制台试用。
- 语气风格：克制、精准、以遥测数据为核心的工程技术文风，全部给出具体的毫秒数、GB 容量与算力单位（CU）指标，杜绝空洞营销口号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态产物至 `dist/`。零后端、零服务端代码、零外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物部署在任意子路径下均可稳定运行且不泄露 source map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中定义自定义色彩 Token 与字体族（display：`Space Grotesk`，sans：`Inter`，mono：`JetBrains Mono`）。
  - 将全部品牌变量、默认分支数据、SQL 基准负载、CLI/SDK 代码模板、计费单价与 FAQ 文案集中维护在 `src/content.ts`，替换变量即可同步更新全站内容。
  - 在 `src/utils/sound.ts` 中实现基于 Web Audio API 的轻量触觉点击音效合成器，默认保持静音，仅在访客点击顶栏音效开关后启用，且不依赖任何外部音频文件。
  - 在 `src/engine/dbSim.ts` 中提供单文件确定性客户端仿真引擎，统一驱动首屏分支树、SQL 延迟沙盒与定价计算器之间的共享分支状态。

## 变量
- [BRAND] — 平台品牌名（默认：「枝库 BranchBase」）。展示在顶栏、架构拓扑图与代码片段中的虚构开发者数据库品牌。
- [CLI_BIN] — 命令行工具名（默认：`bbctl`）。用于快速启动胶囊与 CI 工作流示例的简短小写 CLI 命令。
- [ENGINE_NAME] — 数据库引擎标识（默认：`Postgres 17`）。用于首屏徽章、沙盒控制台与架构标签的 SQL 引擎名称。
- [REGION_PRIMARY] — 默认云地域代码（默认：`us-east-va`）。用于连接串、运行状态胶囊与遥测读数的地域标识。
- [HERO_TAGLINE] — 首屏核心主标题（默认：「像 Git 一样分支数据库。毫秒级自动缩容至零。」）。首屏区精炼的双句式开发者核心主张。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/realtime-postgres-branching-db-saas（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。当你更换变量值时，请按相同字数、语气与结构同步改写全部标题、段落、标签与示意图文字，同时保持布局、色彩、排版与动效不变。
请将全部文案、资源路径与链接集中放在单一内容文件（例如 `src/content.ts`）中并按区块分键管理，方便后续无需修改组件代码即可整体替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/realtime-postgres-branching-db-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
