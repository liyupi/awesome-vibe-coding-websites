> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 功能开关发布控制台

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一个高密度 B2B 功能开关与渐进式发布控制台，名为 [BRAND]，用于管理 [ORG_NAME] / `[PROJECT_NAME]` 的发布开关。为工程师提供即时环境切换（生产环境、预发环境、开发环境）、带防护机制的紧急熔断开关、百分比灰度发布滑块、条件定向规则、返回精确 JSON 变体追踪结果的实时 SDK 评估沙盒，以及持久化审计日志。

- 受众：负责管理渐进式发布与运维紧急熔断开关的后端工程师、SRE、发布经理和产品负责人。
- 目标：围绕生产环境安全提供清晰无误的掌控感——让团队轻松审查定向规则、在切换开关前模拟用户上下文，并对每一次开关变更留痕审计。
- 调性：关键任务级开发者精准感——利落的表格清晰度、明确无误的安全提示、零视觉干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500, 600)
  - 在 src/content.ts 中基于 [BRAND]、[BRAND_SLUG]、[PROJECT_NAME]、[ORG_NAME] 和 [SDK_KEY_PREFIX] 预置覆盖生产环境、预发环境与开发环境的 8 个逼真功能开关，以及初始定向规则与审计事件，并通过 src/storage.ts 将所有变更持久化至 localStorage

## 变量
- [BRAND] — 控制平面产品名称（默认：「启停矩阵」）。虚构的功能开关 SaaS 品牌
- [BRAND_SLUG] — 小写 CLI/SDK 包名（默认：「togglegrid」）。用于 SDK 代码片段
- [PROJECT_NAME] — 当前代码库/项目标识（默认：「core-billing-web」）。显示在顶部面包屑导航中
- [ORG_NAME] — 客户工作区组织名称（默认：「维克托云科技」）。显示在侧边栏工作区徽章中
- [SDK_KEY_PREFIX] — 虚构的 SDK 密钥前缀（默认：「tg_prod_」）。用于模拟 SDK 代码片段
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/feature-flag-rollout-control-console 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/feature-flag-rollout-control-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
