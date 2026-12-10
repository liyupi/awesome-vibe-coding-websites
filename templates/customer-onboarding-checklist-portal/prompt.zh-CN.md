> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 客户入门清单门户

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一个清晰利落的联合品牌 B2B SaaS 客户入驻与共同行动计划门户，包含实时 SVG 上线就绪度圆环、4 个分阶段交互式实施检查清单（支持负责人/状态筛选）、Client Portal 与 CSM Admin 模式切换器、可展开的步骤操作手册、共享资源库预览弹窗，以及持久化在 localStorage 中的实时活动动态。

- 受众：B2B SaaS 客户成功经理、解决方案工程师，以及通过结构化 30 天实施流程协作的企业客户利益相关方。
- 目标：用高信任度、面向高管汇报的共同行动计划取代混乱的入驻电子表格，让每个完成的步骤都实时更新上线就绪度。
- 基调：沉稳、高管风范、令人安心且有条理——干净的白色界面、平静的翡翠绿完成状态，以及清晰明确的责任归属。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist`。无后端、无服务端代码、无外部 API。
- 安装：
  - npm install

## 变量
- [VENDOR_BRAND] — SaaS 供应商名称（默认：“RelayPath”）。虚构的 SaaS 公司，托管入门门户
- [CLIENT_NAME] — 入门客户名称（默认：“Helios Logistics”）。虚构的企业客户组织
- [CSM_NAME] — 实施负责人（默认：“Maya Lin, Solutions Architect”）。指派的供应商入门负责人
- [TARGET_LAUNCH_NOTE] — 上线目标标签（默认：“12 Days to Go-Live”）。相对上线倒计时（不含日历年）
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/customer-onboarding-checklist-portal（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- portal-canvas `#F7F8FA` — 平静的浅色中性背景
- card-pure `#FFFFFF` — 悬浮的阶段卡片、任务行与资源弹窗
- ink-slate `#0F172A` — 主标题、任务标题与完成百分比数字
- muted-slate `#64748B` — 次级描述、负责人徽章与截止日期标签
- trust-cobalt `#2563EB` — 主要激活阶段强调色与交互式 CTA 按钮
- done-emerald `#059669` — 已完成的里程碑与 SVG Go-Live 进度环
- risk-amber `#D97706` — 受阻 / 需关注（Blocked / Needs Attention）升级提示胶囊

### 字体排印
- 标题、清单任务、说明与弹窗：Inter（OFL），字重 400/500/600/700
- 完成百分比、阶段序号（01/04）、相对截止日期与 CSV 规格：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：均衡的 max-w-6xl 双栏高管门户（左侧 8 栏分阶段共同行动计划 + 右侧 4 栏就绪环、主要联系人、资源库与活动栏），在 390x844 移动端上干净地堆叠。
- 圆角：按钮/胶囊为 8px，阶段容器与预览弹窗为 12px。
- 动效：每当任一入门里程碑被勾选完成时，播放平滑的 SVG 圆形进度环动画
- 动效：任务说明与 CSM 内部备注徽章采用利落的折叠面板展开效果
- 图像：纯代码绘制的高管级 UI：动画 SVG Go-Live 就绪度环形仪表、联合品牌几何标识（[VENDOR_BRAND] x [CLIENT_NAME]）、字母组合联系人头像，以及清晰的资源预览页。零外部图片。

## 页面与区块
### RelayPath × Helios Logistics — 客户入驻门户（`index.html`）
1. **联合品牌门户顶栏与客户/CSM 模式切换** — [VENDOR_BRAND] × [CLIENT_NAME] 联合品牌标识组合、在 'Client Portal' 与 'CSM Admin Mode' 之间实时切换的分段式切换开关、筛选胶囊（`All Tasks`、`Client Action`、`Vendor Action`、`Blocked`），以及 'Reset Demo Plan' 按钮。
   布局：64px 清爽白色吸顶页头，带细线边框。
2. **高管上线就绪度主视觉横幅** — 简洁的欢迎摘要，搭配实时动画 SVG 就绪进度环（例如 `62% Complete · 8 of 13 Milestones`）、[TARGET_LAUNCH_NOTE] 胶囊、跨 4 个阶段的阶段进度条，以及 'Next Recommended Action' 跳转按钮，可直接滚动到下一个未勾选任务。
   布局：工作区顶部一张干净、结构化的摘要卡片。
3. **四阶段交互式共同行动计划清单** — 四张可折叠阶段卡片：Phase 01 Workspace & SSO Setup、Phase 02 Historical Data Import、Phase 03 Team Enablement Workshop、Phase 04 Production Cutover。每个任务支持点击复选框切换为完成状态（更新进度环并向活动动态追加一条记录）、负责人胶囊（`[CLIENT_NAME]` 与 `[VENDOR_BRAND]`）、相对到期徽标（`Week 1`、`Due in 3d` — 不含日历年）、可展开的分步说明与验证清单，以及在 CSM Admin Mode 下：'+ Add Task to Phase' 表单、'Flag Blocked' 开关和内部 CSM 备注徽标——全部持久化在 localStorage 中。
   布局：主体为 8 列结构化纵向清单，带清晰的悬停状态。
4. **右侧工具栏：实施负责人、资源库与实时活动** — 三张聚焦卡片：(1) 专属实施团队卡片，展示 [CSM_NAME]、Next Weekly Sync 胶囊（'Thu · 10:00 PT'），以及一键 'Copy Email' / 'Request Sync Note' 对话框；(2) 共享资源库，含 3 个可点击的文档预览弹窗（Security & SOC2 Architecture Summary、带 Copy CSV Header 按钮的 CSV Import Column Schema、Webhook & API Quickstart）；(3) 实时按时间顺序排列的活动动态，记录预置里程碑以及每一次实时勾选或任务添加。
   布局：4 列右侧栏，在 390px 移动端下整齐堆叠于清单下方。

## 资产
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 `@fontsource/inter` 和 `@fontsource/jetbrains-mono`
- 图标：使用 `lucide-react` 图标，包括 CheckCircle2、Circle、AlertTriangle、FileText、ShieldCheck、Calendar、Plus、ChevronDown、Copy、Check 和 Users

## 不要做的事
- 不要引用真实的客户成功或入驻平台（不要使用 Dock、Arrows、GuideCX、Rocketlane、Notion、Linear、Gainsight）。
- 不要在截止日期、同步时间或页脚中显示具体的日历年（使用 'Week 1'、'Due in 4 days'、'Completed · 2h ago'）。
- 不要加载外部字体或 CDN 资源。
- 不要让 Client/CSM 切换只停留在外观层面——CSM Admin Mode 必须解锁真实的任务添加和 Blocked 标记切换，并持久化到 localStorage。
- 不要在 390x844 移动端出现水平溢出。

---
— Prompt by VibeFather · https://vibefather.ai/t/customer-onboarding-checklist-portal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
