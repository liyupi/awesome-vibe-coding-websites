> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 功能开关灰度发布控制台

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个高密度的 B2B 功能开关与渐进式发布控制台，名为 [BRAND]，为 [ORG_NAME] / `[PROJECT_NAME]` 管理发布开关。为工程师提供即时环境切换（Production、Staging、Development）、受保护的终止开关切换、百分比发布滑块、条件定向规则、一个返回精确 JSON 变体追踪的实时 SDK 评估沙盒，以及持久化的审计追踪。

- 受众：后端工程师、SRE、发布经理，以及管理渐进式发布和运维终止开关的产品负责人。
- 目标：围绕 Production 安全性提供明确无误的清晰度——让检查定向规则、在切换前模拟用户上下文、审计每一次开关变更都变得轻而易举。
- 语气：任务关键型开发者精度——清晰的表格化呈现、明确无歧义的安全提示、零视觉杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/content.ts 中预置 8 个真实的功能开关，覆盖 Production、Staging 和 Development 环境，并附带初始定向规则和审计事件，以 [BRAND]、[BRAND_SLUG]、[PROJECT_NAME]、[ORG_NAME] 和 [SDK_KEY_PREFIX] 为键，通过 src/storage.ts 将所有变更持久化到 localStorage

## 变量
- [BRAND] — 控制平面产品名称（默认："ToggleGrid"）。虚构的功能标志 SaaS 品牌
- [BRAND_SLUG] — 小写 CLI/SDK 包名（默认："togglegrid"）。用于 SDK 代码片段
- [PROJECT_NAME] — 当前仓库/项目 slug（默认："core-billing-web"）。显示在页眉面包屑中
- [ORG_NAME] — 客户工作区组织名称（默认："Vektor Cloud"）。显示在侧边栏工作区徽章中
- [SDK_KEY_PREFIX] — 虚构的 SDK 密钥前缀（默认："tg_prod_"）。用于模拟 SDK 代码片段
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/feature-flag-rollout-control-console（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/feature-flag-rollout-control-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
