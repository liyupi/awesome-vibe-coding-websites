> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# API Webhook 检查与重放控制台

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分请保持不变。

## 简介
一款名为 [BRAND] 的暗色开发者 Webhook 调试与重放工作台，实时监听 `[ENDPOINT_URL]`（[ENV_LABEL]）。内置可筛选的实时投递事件流、基于客户端 Web Crypto API 针对 `[HEADER_SIG]` 与 `[SECRET_DEFAULT]` 的真实 HMAC SHA-256 验签、语法着色的 JSON 载荷与 HTTP 请求头检视、合成「触发测试事件」发射器，以及持久化至 localStorage 的确定性重放模拟器。

- 目标受众：负责排查异步 Webhook 投递故障与签名不匹配问题的后端工程师、API 集成工程师及开发者体验团队。
- 核心目标：无需搭建内网穿透隧道或后端服务，即可对 Webhook 载荷结构、HMAC 验签算法与重试韧性获得立即可上手的清晰洞察。
- 视觉与语气：锋利精准的 DevTools 开发工具风——哑光黑曜石表面、利落等宽日志排版、毫不含糊的 HTTP 状态语义色彩。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 src/hmac.ts 中基于 window.crypto.subtle 实现真正的浏览器端 HMAC SHA-256 签名与验证（同时内置纯 JS SHA-256 回退实现，避免在非安全 HTTP 上下文中 subtle 不可用，确保无头浏览器 QA 全程零报错！）。
  - 在 src/content.ts 中围绕 [BRAND]、[ENDPOINT_URL]、[HEADER_SIG]、[SECRET_DEFAULT] 与 [ENV_LABEL] 预置 10 条逼真的计费/鉴权/订单类 Webhook 投递记录，并将触发的事件与重放记录持久化至 localStorage。

## 变量
- [BRAND] — Webhook 调试台名称（默认：「钩迹台」）。虚构 Webhook 调试品牌
- [ENDPOINT_URL] — 默认目标 Webhook URL（默认：「https://app.acme-cloud.local/api/hooks」）。模拟本地监听地址
- [HEADER_SIG] — HMAC 签名请求头名称（默认：「X-HookTrace-Signature」）。自定义签名头键名
- [SECRET_DEFAULT] — 初始签名密钥（默认：「whsec_ht_8a2d4f9c1b6e3075」）。可在 HMAC 验签器中编辑的密钥
- [ENV_LABEL] — 环境胶囊标签（默认：「沙箱监听器 · eu-west-1」）。显示于顶部工作台栏
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/api-webhook-inspector-replay-console（默认：yes；删除本行即可移除）

「页面与区块」中的文案均围绕默认值撰写。如果你的变量值不同，请按相同的篇幅、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/api-webhook-inspector-replay-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
