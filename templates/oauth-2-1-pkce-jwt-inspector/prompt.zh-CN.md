> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# OAuth 2.1 PKCE 与 JWT 检查器

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款采用清爽瑞士日间风格的 OAuth 2.1 PKCE 与 JWT 安全调试工作台（[BRAND]，本地隐私声明「[PRIVACY_BADGE]」，示例签发方「[ISSUER_SAMPLE]」，示例客户端「[CLIENT_SAMPLE]」）。直接调用浏览器原生 `crypto.subtle` Web Crypto API 完成 HS256 JWT 令牌签发与验签、实时审计声明漏洞、在交互式 SVG 时序图上模拟 SHA-256 PKCE 授权握手，并导出干净的验签代码。

- 受众：全栈工程师、API 安全架构师、后端技术负责人以及检查令牌与 OAuth 2.1 流程的 DevSecOps 团队。
- 目标：为开发者提供一个值得信赖、零数据上传的日间安全工作台，真正运行浏览器本地 Web Crypto HMAC-SHA256 与 SHA-256 PKCE 密码学计算，同时直观揭示常见令牌安全隐患。
- 调性：瑞士机构级密码学明晰感——纯净白色面板、分色编码令牌分段、毫不含糊的翡翠绿/绯红验签裁决，摒弃暗黑霓虹套路。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现真实的 Web Crypto 工具函数（`src/lib/webCryptoAuth.ts`）：支持 Base64URL 编解码，使用 `HMAC` + `SHA-256` 执行真实的 `crypto.subtle.sign`/`verify`，确保编辑 JWT 载荷或密钥中的任意单个字符都会立即令状态从翡翠绿「验签通过」翻转为绯红「签名无效」；同时调用 `crypto.getRandomValues` 与 `crypto.subtle.digest('SHA-256')` 真实生成 OAuth 2.1 PKCE 的 `code_verifier` -> `code_challenge`。
  - 动态生成基于当前会话的 `iat` / `exp` 时间戳（例如 `Math.floor(Date.now()/1000) + 900`），并展示相对时间标签（`有效 · 15m 后过期`、`已过期 12m`），严禁打印硬编码公历年份。

## 变量
- [BRAND] — JWT 与 OAuth 调试器品牌（默认：「令牌镜 TokenLens」）。虚构的瑞士安全工作台
- [BRAND_SLUG] — 小写域名标识（默认：「tokenlens」）。用于示例代码片段注释
- [PRIVACY_BADGE] — 本地执行保障胶囊（默认：「浏览器本地 crypto.subtle · 零服务端上传」）。顶部安全信任徽章
- [ISSUER_SAMPLE] — 示例 OAuth 签发方 URL（默认：「https://id.northstar-api.dev」）。用于预加载 JWT 的 iss 声明
- [CLIENT_SAMPLE] — 示例 OAuth client_id（默认：「web_dashboard_pkce_01」）。用于 PKCE 流程模拟器
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/oauth-2-1-pkce-jwt-inspector 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签和图像说明——保持相同篇幅、调性与结构。布局、配色、字体与动效保持原样。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/oauth-2-1-pkce-jwt-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
