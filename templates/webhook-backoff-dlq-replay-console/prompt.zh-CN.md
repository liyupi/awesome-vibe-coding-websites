> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Webhook 退避与 DLQ 重放控制台

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款采用清爽瑞士日间风格的 Webhook 投递、指数退避抖动与死信队列（DLQ）重放控制台（[BRAND]，示例端点「[ENDPOINT_SAMPLE]」，退避策略「[RETRY_POLICY]」，签名头「[SIGNING_HEADER]」）。通过交互式 SVG 模拟退避时间表与惊群效应抖动分散，基于 `crypto.subtle` 执行真实的 HMAC-SHA256 Webhook 签名与验签，并支持在线勾选批量重放 DLQ 事件。

- 受众：后端 API 工程师、平台基础设施团队、SRE 以及构建 Webhook 分发器与消费端的金融科技/SaaS 开发者。
- 目标：为工程师提供一个即开即用的可视化实验台，安全调优重试策略、本地验证真实 HMAC Webhook 签名，并演练死信队列故障恢复。
- 调性：瑞士日间系统可靠性美学——手术室级雪花石白清澈度、利落的翡翠绿/琥珀黄/绯红投递语义色、等宽 HTTP 链路日志，零暗黑霓虹冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在浏览器本地实现真实的 `window.crypto.subtle` HMAC-SHA256 十六进制摘要计算（`src/lib/webhookCrypto.ts`），对 `${timestamp}.${rawPayload}` 进行签名，使得修改 JSON 载荷、签名密钥或时间戳中的任意一个字节都会立刻令状态从「签名有效」翻转为「签名不匹配」；同时内置确定性抖动数学模型，对比「无抖动」、「完全抖动（Full Jitter）」、「等比抖动（Equal Jitter）」与「去相关抖动（Decorrelated Jitter）」。
  - 所有事件时间戳均采用相对格式（`18s 前`、`4m 前`、`T+00:02:15`、`第 4/7 次尝试`），严禁出现硬编码公历年份，并使用 `localStorage` 持久化 DLQ 重放状态。

## 变量
- [BRAND] — Webhook 控制台应用名称（默认：「钩驿 HookRelay」）。虚构的瑞士风 DevOps 平台
- [BRAND_SLUG] — 小写域名标识（默认：「hookrelay」）。用于导出的策略 JSON 文件名
- [ENDPOINT_SAMPLE] — 示例订阅端 Webhook URL（默认：「https://hooks.meridian-billing.dev/v2/events」）。显示在投递检查器中
- [RETRY_POLICY] — 当前生效的退避策略徽章（默认：「基础 5s · 2x 指数 · 完全抖动 · 6 次重试」）。顶栏策略标签
- [SIGNING_HEADER] — Webhook HMAC 签名头格式（默认：「X-HookRelay-Signature: t=<unix>,v1=<hex>」）。显示在 Web Crypto 验签工具中
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/webhook-backoff-dlq-replay-console 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签和图像说明——保持相同篇幅、调性与结构。布局、配色、字体与动效保持原样。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/webhook-backoff-dlq-replay-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
