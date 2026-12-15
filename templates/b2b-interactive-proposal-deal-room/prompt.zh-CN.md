> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# B2B 交互式提案交易室（B2B Interactive Proposal Deal Room）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [SENDER_BRAND] 打造一个博物馆级、超高转化率的 B2B 互动销售提案与客户交易室工作室，专为 '[CLIENT_NAME]'（'[PROPOSAL_TITLE]'，[CURRENCY]）准备。风格如同静谧奢华（quiet luxury）的咨询档案，采用暖象牙纸色（`#FAF8F4`）、深森林石板色（`#142421`）、古铜色（`#A67C52`）与利落细线分隔，可在 **Client Deal Room View**（默认打开视图，让访客立即体验令人惊叹的互动买家档案！）与 **Author Studio Mode**（代理机构可在此实时自定义客户名称、范围条目、定价层级、附加项、ROI 假设、行动计划里程碑与品牌强调色！）之间无缝切换。交易室内包含：(1) 高管封面与实时投资粘性栏（显示所选套餐、生效附加项、实时合同总额、预计交付周数、回本月数与主 CTA 'Review & Sign Proposal'），(2) 互动范围与定价构建器（3 个可选合作层级 + 6 个可切换可选交付项，带数量/冲刺乘数，可立即更新付款里程碑拆分，例如 40% Kickoff / 35% Milestone / 25% Launch），(3) 实时高管 ROI 与回本模拟器（Team Size、Hours Saved/Week、Hourly Cost 与 Adoption Rate 的互动滑块，即时渲染 SVG 累计净价值与盈亏平衡月曲线），(4) 协作式共同行动计划（互动阶段时间线，带 Seller/Buyer 负责人徽章、可点击任务状态勾选与实时准备进度），(5) 利益相关者问答讨论串（添加实时客户/卖方备注并固定到提案章节），以及 (6) 互动电子签名接受弹窗（HTML5 Canvas 平滑手写签名板或键入书法签名、签署人姓名/职务、法律接受复选框，生成确定性的类 SHA 批准证书 ID，并将提案锁定为清晰的 'Accepted & Countersigned' 状态！）。预载 4 个完整 B2B 合作模板、50 步撤销/重做，以及真正的离线导出（`@media print` 干净的高管提案 PDF、JSON 交易室保存/加载，以及 CSV 范围与付款计划）。

- 受众：设计与工程代理机构、B2B SaaS 客户主管、兼职高管、管理咨询师与高客单价自由职业者。
- 目标：交付终极高转化互动客户提案体验，让访客立即想采用它来成交企业级交易。
- 语气：静谧奢华编辑式档案：高管级清晰度、可信赖的数字精确性、温暖可触的纸艺质感、零喧闹销售陈词滥调。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/（proposalMath.ts 计算实时合同价值、附加项、多阶段付款计划、持续周数，以及 18 个月累计 ROI 与盈亏平衡回本月；auditHash.ts 生成确定性的验收证书指纹）、src/presets/（deals.ts 包含 4 个丰富的商业合作项目，使用相对计划标签 Week 1–Week 12 且不含任何日历年！）、src/store/（dealStore.ts 支持 50 步撤销/重做与 localStorage）、src/components/（TopBar.tsx、ClientDealRoom.tsx、ScopeConfigurator.tsx、RoiSimulator.tsx、MutualActionPlan.tsx、AuthorSidebar.tsx、SignatureModal.tsx、CommentsDrawer.tsx）和 src/exporters/（exportProposal.ts）中架构 14+ 个模块化 TypeScript 文件。
  - 直接打开到令人惊艳的 Executive Client Deal Room（顶栏中有一个简洁的 'Author Edit' 切换胶囊按钮，可平滑滑开左侧的实时 Proposal Builder 面板，让用户编辑每个区块、添加/删除交付物，或在 4 个 B2B 模板之间切换！）。
  - 在 SignatureModal.tsx 中，构建一个真正流畅的指针事件 HTML5 Canvas 签名绘图板（带 Clear 和 Undo 笔画）以及 Typed Calligraphic Signature 模式，将实际渲染的签名图像输出到 Accepted Proposal Summary 和可打印 PDF 上。
  - 在 RoiSimulator.tsx 中，渲染一个交互式清晰的 SVG 18 个月累计价值 vs 投资盈亏平衡图，当买家调整 Team Size、Hours Saved 或切换 Scope Tiers 时平滑动画。
  - 实现真正的离线导出：干净的多区块 `@media print` Executive Proposal PDF（隐藏交互式 UI 外壳，并打印封面、所选范围、付款计划、ROI 摘要、行动计划与签名证书！）、CSV Scope Schedule，以及 JSON deal-room 保存/加载。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证 Client View、Author Mode 编辑、范围切换、ROI 滑块、行动计划勾选、E-Signature 验收流程和导出，且控制台零错误。

## 变量
- [SENDER_BRAND] — 你的代理机构或 SaaS 品牌（默认：“Kestrel Advisory”）。销售组织名称
- [CLIENT_NAME] — 客户组织名称（默认：“Meridian Logistics Group”）。接收方企业客户名称
- [PROPOSAL_TITLE] — 合作标题（默认：“Enterprise AI Workflow Rollout”）。主提案标题
- [CURRENCY] — 合同货币（默认：“USD”）。用于范围与 ROI 建模的货币代码
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/b2b-interactive-proposal-deal-room 的小链接“Template by VibeFather”（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/b2b-interactive-proposal-deal-room?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
