> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 限流算法沙盒（Rate Limit Algorithm Sandbox）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个日光瑞士风格的后端工程模拟器（[BRAND]，示例受保护路由 '[ENDPOINT]'，基线配额 '[DEFAULT_RPS]'），在交互式流量配置下同时比较令牌桶（Token Bucket）、漏桶（Leaky Bucket）、固定窗口（Fixed Window）和滑动窗口日志（Sliding Window Log），配有动画 SVG 桶、实时 HTTP 200/429 遥测，以及可复制的 Redis Lua / TypeScript / Nginx 代码导出。

- 受众：后端工程师、分布式系统架构师、API 平台负责人，以及设计网关限流策略的站点可靠性工程师。
- 目标：通过实时交互式模拟和可直接粘贴的生产代码片段，让微妙的 API 限流行为——尤其是突发允许量和固定窗口（Fixed Window）边界双峰——变得一目了然。
- 基调：日光瑞士建筑遥测风格——温暖的技术石材纸张质感、极细的 1px 石墨色边框、清晰的翠绿色 200 与朱红色 429 指示，以及高密度表格化等宽字体指标。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现一个真正的确定性客户端模拟引擎（`src/lib/rateLimitEngine.ts`），针对相同的毫秒时间戳请求流执行全部 4 种算法（Token Bucket、Leaky Bucket Queue、Fixed Window Counter、Sliding Window Log），并支持可调整的 Quota Limit、Burst Capacity、Window Size 和 Traffic Pattern 预设。
  - 生成动态的生产代码导出（Redis Lua script、TypeScript middleware、Nginx limit_req config），反映用户的确切滑块参数，并提供一键 Copy 确认。

## 变量
- [BRAND] — 限流工程控制台名称（默认："ThrottleLab"）。虚构的开发者基础设施工作台
- [ENDPOINT] — 模拟的受保护 API 端点（默认："POST /v1/payments/authorize"）。显示在实时网关页眉中
- [DEFAULT_RPS] — 初始基线配额标签（默认："8 req/s"）。初始速率限制预算徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/rate-limit-algorithm-sandbox（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/rate-limit-algorithm-sandbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
