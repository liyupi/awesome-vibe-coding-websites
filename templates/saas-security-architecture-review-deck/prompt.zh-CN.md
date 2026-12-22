> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SaaS 安全架构评审演示文稿

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
面向 [BRAND]（一家虚构的云数据平台）打造的深色技术蓝图风 12 页 16:9 企业安全架构评审演示文稿，用于向企业 CISO 及安全采购评审团队系统阐述 [PLATFORM_FOCUS]。视觉采用黑曜石蓝图深灰（#0D1117）、抬升碳黑蓝图表面（#151B23）、零信任信号青绿（#14B8A6）与合规琥珀橙（#D97706），结合 Space Grotesk + DM Sans + JetBrains Mono 呈现出极高的工程技术清晰度。内容流畅贯穿 12 页清晰易扫读的 16:9 幻灯片：（01）技术蓝图标题页，配以克制的等轴测原理图 SVG；（02）信任态势一览（99.99% 可用性 SLA、零知识 KMS、< 15 分钟 P1 响应、持续渗透测试）；（03）纵深防御安全分层（5 层同心架构环 SVG）；（04）标志性交互页——可点击的零信任数据流与多区域数据驻留浏览器（切换美东 US-East / 欧洲法兰克福 EU-Frankfurt / 亚太东京 APAC-Tokyo 数据驻留胶囊，并点击 5 个互联 SVG 拓扑节点——边缘 WAF 与 mTLS、身份代理与 SAML、隔离租户计算层、客户自管 KMS 密钥库、不可篡改审计账本——实时检视密码协议规范 TLS 1.3 / AES-256-GCM、爆炸半径边界及控制项编号）；（05）单租户 vs 硬隔离多租户架构对比；（06）信封加密与 BYOK 密钥轮换流程 SVG；（07）企业级身份治理——SSO、SCIM 自动化供给与细粒度 RBAC 权限矩阵；（08）安全 SDLC、SAST/DAST 与供应链可信证明流水线；（09）安全事件响应 SLA 与数据泄露通告时间线（T+0m 检测 → T+15m 分级研判 → T+60m 公告通报 → 事后复盘）；（10）独立鉴证与合规控制映射（SOC 2 Type II、ISO 27001、HIPAA BAA、GDPR DPA 状态徽章——不含任何具体日历年份）；（11）企业级部署形态（专属 VPC、PrivateLink、物理隔离代理）；（12）安全评审资料包与 CISO 联络台（[SECURITY_EMAIL]），附带打印为 PDF 按钮。完整的演讲者人机交互支持：方向键/空格键/Home/End 键翻页、触控滑动、底部进度条、G 键总览网格、N 键演讲者备注 + 实时计时器、F 键全屏，以及高对比度的 @media print 16:9 横向 PDF 导出。

- 受众：面向 CISO 安全评审委员会进行汇报的企业级 SaaS CTO、解决方案架构师、售前工程师与安全负责人。
- 目标：凭借权威且极具视觉说服力的交互式安全架构演示文稿，让 CISO 直接点选审阅零信任控制细节，显著缩短企业级安全采购评审周期。
- 调性：严谨、硬核技术、公开透明、架构化——精密工程原理图质感与 CISO 级可信度兼备。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 将全部 12 页幻灯片、交互式拓扑节点规格、区域驻留规则与演讲者备注集中维护在 src/content.ts 中。
  - 包含专用的 @media print 样式表，将全部 12 页 16:9 幻灯片清晰排版为每页一张横向页面，保证打印清晰可读并隐藏界面控件栏。

## 变量
- [BRAND] — SaaS 平台名称（默认：「堡垒网格」）。虚构的企业级 B2B SaaS 平台名称
- [PLATFORM_FOCUS] — 平台安全定位（默认：「零信任云数据架构网」）。简练的 4-6 词架构定位描述
- [UPTIME_SLA] — 公开可用性 SLA（默认：「99.99% 多可用区 SLA」）。核心企业级可用性目标
- [ENCRYPTION_STD] — 加密标准摘要（默认：「AES-256-GCM · TLS 1.3 · BYOK」）。简明加密能力摘要行
- [SECURITY_EMAIL] — 安全信任联络邮箱（默认：「trust@baoleigrid.example」）。虚构的安全团队联系邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/saas-security-architecture-review-deck 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/saas-security-architecture-review-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
