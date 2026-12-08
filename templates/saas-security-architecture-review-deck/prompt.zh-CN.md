> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# SaaS 安全架构评审演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
深色技术蓝图风格 12 页 16:9 企业安全审查演示文稿，面向 [BRAND]——一个虚构的云数据平台，向企业 CISO 和安全采购团队介绍 [PLATFORM_FOCUS]。配色采用黑曜石石板色（obsidian slate， #0D1117）、提升蓝图碳色（elevated blueprint carbon， #151B23）、零信任青绿色（zero-trust teal， #14B8A6）与合规琥珀色（compliance amber， #D97706），搭配 Space Grotesk + DM Sans + JetBrains Mono 的技术清晰感。在 12 页可快速浏览的 16:9 幻灯片中流畅呈现：(01) 技术蓝图标题页，带微妙的等距示意图 SVG；(02) 信任态势一览（99.99% Uptime SLA、Zero-Knowledge KMS、< 15m P1 Response、Continuous Pen-Test）；(03) 纵深防御安全层（5 个同心架构环 SVG）；(04) 标志性交互页——可点击的零信任数据流与多区域驻留探索器（切换 US-East / EU-Frankfurt / APAC-Tokyo 驻留胶囊标签，并点击 5 个互连的 SVG 拓扑节点——Edge WAF & mTLS、Identity Broker & SAML、Isolated Tenant Compute、Customer-Managed KMS Vault、Immutable Audit Ledger——以查看实时密码套件规格 TLS 1.3 / AES-256-GCM、爆炸半径边界和控制 ID）；(05) 单租户 vs 硬隔离多租户架构；(06) 信封加密与 BYOK 密钥轮换流程 SVG；(07) 企业身份——SSO、SCIM 预配与细粒度 RBAC 矩阵；(08) 安全 SDLC、SAST/DAST 与供应链证明流水线；(09) 事件响应 SLA 与泄露通知时间线（T+0m Detection → T+15m Triage → T+60m Advisory → Postmortem）；(10) 独立保证与合规控制映射（SOC 2 Type II、ISO 27001、HIPAA BAA、GDPR DPA 状态徽章——零日历年）；(11) 企业部署选项（Dedicated VPC、PrivateLink、Air-Gapped Agent）；(12) 安全审查资料包与 CISO 服务台（[SECURITY_EMAIL]），带 Print-to-PDF 按钮。完整的演讲者人体工学：Arrow/Space/Home/End 键、滑动、底部进度条、G 概览网格、N 演讲者备注 + 实时计时器、F 全屏，以及高对比度 @media print 16:9 横向 PDF 导出。

- 受众：企业 SaaS CTO、解决方案架构师、销售工程师，以及向 CISO 审查委员会做演示的安全负责人。
- 目标：通过一份权威、视觉上引人注目的交互式架构演示文稿缩短企业安全采购周期，让 CISO 可以直接点击进入零信任控制项。
- 语气：严谨、技术化、透明、架构化——精密工程示意图与 CISO 级信任的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 12 张幻灯片、交互式拓扑节点规格、区域驻留规则和演讲者备注集中到 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将所有 12 张 16:9 幻灯片清晰地渲染为每张横向页面一张，具有清晰的打印可读性并隐藏浏览器界面。

## 变量
- [BRAND] — SaaS 平台名称（默认："Bastion Grid"）。虚构的企业级 B2B SaaS 平台名称
- [PLATFORM_FOCUS] — 平台安全领域（默认："Zero-Trust Cloud Data Fabric"）。简洁的 4-6 词架构描述
- [UPTIME_SLA] — 公布的可用性 SLA（默认："99.99% Multi-AZ SLA"）。头条企业级 SLA 目标
- [ENCRYPTION_STD] — 加密头条（默认："AES-256-GCM · TLS 1.3 · BYOK"）。简洁的加密摘要行
- [SECURITY_EMAIL] — 安全信任台邮箱（默认："trust@bastiongrid.example"）。虚构的安全团队联系邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/saas-security-architecture-review-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/saas-security-architecture-review-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
