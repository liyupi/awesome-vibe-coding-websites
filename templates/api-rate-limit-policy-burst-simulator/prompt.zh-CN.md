> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# API 速率限制策略与突发模拟器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND]（'[API_TAG]'，起始策略 '[DEFAULT_TIER]'，起始负载 '[SCENARIO_NAME]'）的日光瑞士风格后端 API 限流策略模拟器。并排对比令牌桶（Token Bucket）、滑动窗口（Sliding Window）、固定窗口（Fixed Window）和漏桶（Leaky Bucket）在实时突发流量下的表现，并导出可用于生产的 Nginx/Envoy/Lua 配置。

- 受众：后端架构师、API 平台负责人、SRE，以及正在设计弹性多层级 API 限流的 SaaS 创始人。
- 目标：直观揭示固定窗口（Fixed Window）边界突刺的细微缺陷，验证各层级下精确的 HTTP 429 突发行为，并在数秒内生成无缺陷的生产网关配置。
- 基调：日光瑞士式的系统级精准——清晰锐利的细线、一目了然的 200 与 429 遥测对比，以及诚实的分布式系统数学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真正的确定性令牌桶（Token Bucket）、滑动窗口计数器/日志（Sliding Window Counter/Log）、固定窗口计数器（Fixed Window Counter）和漏桶（Leaky Bucket）模拟引擎，运行在 30 秒滑动时间线上，外加手动 +50 请求突发注入（+50 Request Burst injection）和实时生产环境 Nginx/Envoy/Lua 配置代码生成器。

## 变量
- [BRAND] — 速率限制模拟器名称（默认：“QuotaLab”）。虚构的 API 开发者工具名称
- [API_TAG] — 页眉网关策略标签（默认：“EDGE GATEWAY · MULTI-TIER QUOTAS”）。页眉中的技术徽章
- [DEFAULT_TIER] — 默认选中的定价层级徽章（默认：“Pro Tier · 50 RPS / 100 Burst”）。初始激活层级摘要
- [SCENARIO_NAME] — 默认流量突发场景（默认：“Window Boundary Spike Attack”）。初始模拟流量负载
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接至 https://vibefather.ai/t/api-rate-limit-policy-burst-simulator（默认：是；删除此行即可移除）

“页面与区块”下的文案是针对默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/api-rate-limit-policy-burst-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
