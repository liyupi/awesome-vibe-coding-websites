> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# TLS 握手证书检查器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个日光瑞士风格的交互式 TLS 1.3 握手逐步演示与 X.509 证书链检查器（[BRAND]，默认主机 '[DEFAULT_HOST]'，密码套件 '[DEFAULT_CIPHER]'）。模拟 1-RTT 与 2-RTT 握手飞行、可点击的 3 层 X.509 信任链验证、SAN/OCSP/mTLS 诊断，以及可复制的 OpenSSL CLI 命令。

- 受众：站点可靠性工程师、后端开发者、安全架构师，以及调试 HTTPS 证书与双向 TLS 的 DevOps 负责人。
- 目标：通过一个清晰无误的交互式可视化调试器，揭开 TLS 1.3 握手与 X.509 证书链失败的神秘面纱。
- 基调：日光瑞士安全审计专著——温暖的纸石色、清晰的 1px 石墨色线条、祖母绿验证信任徽章、琥珀色遗留警告，以及朱红色链断裂警报。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个确定性的 TLS 1.3 / 1.2 握手与 X.509 验证引擎（`src/lib/tlsEngine.ts`），对 5 个真实场景（TLS 1.3 A+、Legacy TLS 1.2、SAN Hostname Mismatch、Broken Intermediate Chain、Mutual TLS mTLS）进行建模，具备交互式逐步回放（`Step Back / Play / Next`）、可点击的飞行数据包十六进制/字段分解、交互式三层 X.509 节点检查，以及动态 `openssl s_client` 命令生成。
  - 所有证书有效期标签严格保持相对形式（`Valid · 84 days remaining` 或 `Expired · 14 days ago`）——绝不要渲染日历年。

## 变量
- [BRAND] — TLS 诊断控制台名称（默认：“CipherTrace”）。虚构的安全工程工作台
- [DEFAULT_HOST] — 默认检查的主机名（默认：“api.veridianmesh.dev”）。虚构的 TLS 服务器主机名
- [DEFAULT_CIPHER] — 默认协商的密码套件（默认：“TLS_AES_256_GCM_SHA384”）。显示在协商会话徽章中
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/tls-handshake-certificate-inspector 的小型“Template by VibeFather”链接（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tls-handshake-certificate-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
