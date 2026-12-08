> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# OAuth 2.1 PKCE 与 JWT 检查器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个清爽的日光风格瑞士式 OAuth 2.1 PKCE 与 JWT 安全工作台（[BRAND]、'[PRIVACY_BADGE]'、示例签发方 '[ISSUER_SAMPLE]'、客户端 '[CLIENT_SAMPLE]'）。使用真实的浏览器 `crypto.subtle` Web Crypto API 对 HS256 JWT 令牌进行签名与验证，实时审计声明漏洞，在交互式 SVG 时序图上模拟实时 SHA-256 PKCE 授权握手，并导出整洁的验证代码。

- 受众：全栈工程师、API 安全架构师、后端负责人，以及检查令牌与 OAuth 2.1 流程的 DevSecOps 团队。
- 目标：为开发者提供一个可信、零上传的日光风格工作台，它真正运行真实的 Web Crypto HMAC-SHA256 与 SHA-256 PKCE 运算，同时揭示常见的令牌安全陷阱。
- 基调：瑞士机构式密码学清晰感——清爽的白色面板、按颜色编码的令牌分段、毫不含糊的翡翠绿/绯红验证结论，以及零暗色霓虹套路。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真正的 Web Crypto 辅助函数（`src/lib/webCryptoAuth.ts`）：Base64URL 编码/解码、使用 `HMAC` + `SHA-256` 的真实 `crypto.subtle.sign`/`verify`，使得修改 JWT payload 或 secret 的单个字符会立即将 Verified Emerald 翻转为 Invalid Signature Crimson，以及使用真实的 `crypto.getRandomValues` + `crypto.subtle.digest('SHA-256')` 生成 OAuth 2.1 PKCE `code_verifier` -> `code_challenge`。
  - 生成动态的会话相对 `iat` / `exp` 时间戳（例如 `Math.floor(Date.now()/1000) + 900`）并显示相对标签（`Valid · expires in 15m`、`Expired 12m ago`），不打印硬编码的日历年份。

## 变量
- [BRAND] — JWT 与 OAuth 调试器品牌（默认："TokenLens"）。虚构的瑞士安全工坊
- [BRAND_SLUG] — 小写域名标识（默认："tokenlens"）。用于示例代码片段注释
- [PRIVACY_BADGE] — 本地执行保证胶囊标签（默认："Browser-Local crypto.subtle · Zero Server Upload"）。顶部安全信任徽章
- [ISSUER_SAMPLE] — 示例 OAuth 颁发者 URL（默认："https://id.northstar-api.dev"）。用于预加载的 JWT iss 声明
- [CLIENT_SAMPLE] — 示例 OAuth client_id（默认："web_dashboard_pkce_01"）。用于 PKCE 流程模拟器
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/oauth-2-1-pkce-jwt-inspector（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/oauth-2-1-pkce-jwt-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
