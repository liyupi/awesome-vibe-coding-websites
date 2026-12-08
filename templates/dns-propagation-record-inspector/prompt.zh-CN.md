> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# DNS 传播记录检查器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个日间瑞士风格的 DNS 解析追踪器与区域文件检查器（[BRAND]，示例域名 '[DEFAULT_DOMAIN]'，权威名称服务器 '[DEFAULT_NS]'）。模拟从根到权威的递归查询瀑布，支持带实时 SPF/DKIM/DMARC/apex 检查的 BIND 记录编辑，以及一个 12 区域全球 TTL 传播矩阵。

- 受众：站点可靠性工程师、DevOps 团队、云架构师，以及调试域名迁移和电子邮件认证的全栈开发者。
- 目标：为基础设施团队提供一个即时、清晰的可视化工作台，用于追踪 DNS 跳转、在生产切换前捕获细微的区域文件或 SPF/DMARC 错误，并复制干净的 BIND 记录。
- 基调：日间瑞士网络工程账本风格——清晰的纸石画布、极细的 1px 边框、祖母绿传播徽章、琥珀色过期 TTL 警报，以及朱红色 lint 诊断。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个确定性的客户端 DNS 解析器、验证器和传播模拟器（`src/lib/dnsEngine.ts`），实现真实的 SPF 查找次数检查（RFC 7208 的 10 次查找上限）、DMARC 标签语法验证、顶点 CNAME 冲突检测、跨 12 个合成全球边缘区域的 TTL 切换进度模拟，以及干净的 BIND 区域文件 + `dig` CLI 导出。
  - 在第 1 帧预加载 `[DEFAULT_DOMAIN]` 的丰富示例区域记录，使递归追踪瀑布图、lint 面板和 12-PoP 矩阵看起来立即填充且生动。

## 变量
- [BRAND] — DNS 诊断控制台名称（默认：“ZoneTrace”）。虚构的开发者基础设施工具品牌
- [DEFAULT_DOMAIN] — 默认检查的域名（默认：“edge.northstarops.io”）。首次渲染时预加载的虚构域名
- [DEFAULT_NS] — 默认权威名称服务器（默认：“ns1.northstar-dns.net”）。显示在递归跳转追踪中
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/dns-propagation-record-inspector 的小链接“Template by VibeFather”（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
