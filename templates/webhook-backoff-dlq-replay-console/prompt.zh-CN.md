> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Webhook 退避与 DLQ 重放控制台

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个清爽的日光瑞士风格 webhook 投递、指数退避抖动与死信队列（DLQ）重放控制台（[BRAND]，示例端点 '[ENDPOINT_SAMPLE]'，策略 '[RETRY_POLICY]'，请求头 '[SIGNING_HEADER]'）。通过交互式 SVG 模拟退避调度与惊群抖动分散，通过 `crypto.subtle` 对真实 HMAC-SHA256 webhook 请求头进行签名/验证，并运行实时选择性 DLQ 批量重放。

- 受众：后端 API 工程师、平台基础设施团队、SRE，以及构建 webhook 分发器和消费者的金融科技/SaaS 开发者。
- 目标：为工程师提供一个即时的可视化演练场，以便安全地调优重试策略、在本地验证真实 HMAC webhook 签名，并演练死信队列恢复。
- 基调：日光瑞士系统可靠性——外科手术般的雪花石膏般清晰，清脆的翡翠绿/琥珀色/绯红色投递语义，等宽 HTTP 追踪，零暗色霓虹冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真正的浏览器本地 `window.crypto.subtle` HMAC-SHA256 十六进制摘要计算（`src/lib/webhookCrypto.ts`），计算对象为 `${timestamp}.${rawPayload}`，从而修改 JSON 载荷、签名密钥或时间戳的任意一个字节都会立即将 Signature Valid 翻转为 Signature Mismatch，并实现确定性抖动数学计算，比较 No Jitter 与 Full Jitter 与 Equal Jitter 与 Decorrelated Jitter。
  - 以相对方式显示所有事件时间戳（`18s ago`、`4m ago`、`T+00:02:15`、`Attempt 4/7`），零硬编码日历年，并将 DLQ 重放状态持久化到 localStorage。

## 变量
- [BRAND] — Webhook 控制台应用名称（默认："HookRelay"）。虚构的瑞士 DevOps 平台
- [BRAND_SLUG] — 小写域名标识（默认："hookrelay"）。用于导出的策略 JSON 文件名
- [ENDPOINT_SAMPLE] — 示例子订阅者 webhook URL（默认："https://hooks.meridian-billing.dev/v2/events"）。显示在投递检查器中
- [RETRY_POLICY] — 当前退避策略徽章（默认："Base 5s · 2x Exp · Full Jitter · 6 Retries"）。页眉策略标签
- [SIGNING_HEADER] — Webhook HMAC 头格式（默认："X-HookRelay-Signature: t=<unix>,v1=<hex>"）。显示在 Web Crypto 测试器中
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/webhook-backoff-dlq-replay-console（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/webhook-backoff-dlq-replay-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
