> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# API Webhook Inspector Replay Console

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [BRAND] 的深色模式开发者 webhook 调试器与重放工作台，监控 `[ENDPOINT_URL]`（[ENV_LABEL]）。功能包括：可实时筛选的投递流、基于 `[HEADER_SIG]` 和 `[SECRET_DEFAULT]` 的真实客户端 Web Crypto API HMAC SHA-256 验证、带语法着色的 JSON 载荷与 HTTP 头检查、合成“Fire Test Event”发射器，以及持久化在 localStorage 中的确定性重放模拟器。

- 受众：后端工程师、API 集成方，以及调试异步 webhook 投递和签名不匹配问题的开发者体验团队。
- 目标：无需搭建隧道或后端，即可即时、动手地理解 webhook 载荷、HMAC 验证运算和重试韧性。
- 基调：锐利如刃的 DevTools 工具感——深色哑光黑曜石表面、清晰等宽日志、毫不含糊的 HTTP 状态颜色语义。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 在 src/hmac.ts 中使用 window.crypto.subtle 实现真正的浏览器 HMAC SHA-256 签名和验证（如果在非安全 HTTP 上下文中 subtle 不可用，则使用干净的纯 JS SHA-256 回退方案，以便无头 QA 始终零错误运行！）
  - 在 src/content.ts 中预填充 10 个跨 billing/auth/order 事件的真实 webhook 投递，以 [BRAND]、[ENDPOINT_URL]、[HEADER_SIG]、[SECRET_DEFAULT] 和 [ENV_LABEL] 为键，并将已触发事件和重放尝试持久化到 localStorage 中

## 变量
- [BRAND] — Webhook 工作室名称（默认："HookTrace"）。虚构的 webhook 调试器品牌
- [ENDPOINT_URL] — 默认目标 webhook URL（默认："https://app.acme-cloud.local/api/hooks"）。模拟的本地监听器 URL
- [HEADER_SIG] — HMAC 签名头名称（默认："X-HookTrace-Signature"）。自定义签名头键名
- [SECRET_DEFAULT] — 初始签名密钥（默认："whsec_ht_8a2d4f9c1b6e3075"）。HMAC 验证器中可编辑的密钥
- [ENV_LABEL] — 环境胶囊标签（默认："Sandbox Listener · eu-west-1"）。显示在工作室顶部栏
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/api-webhook-inspector-replay-console（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/api-webhook-inspector-replay-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
