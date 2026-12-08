> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 项目发布后案例研究演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余所有内容保持不变。

## 简介
一份 11 页、16:9 的交互式项目上线后影响复盘与推广案例研究演示文稿，记录由 [PRESENTER_NAME] 在 [ORG_NAME] 主导的 [PROJECT_NAME]。严格遵循 VibeFather 高管幻灯片制作标准：键盘导航（`←`/`→`/`Space`/`Home`/`End`）、触摸滑动、点击箭头、微妙的底部进度条 + 等宽幻灯片计数器（`01 / 11`）、`G` 缩略图概览网格、`N` 演讲者备注抽屉（含实时演示计时器：Start/Pause/Reset）、`F` 全屏切换，以及专用的 `@media print` 样式表，每页精确打印一张干净的 16:9 幻灯片并隐藏 UI 外壳。视觉设计采用清晰的瑞士排版、克制且可扫读的信息密度，以及三张真正的交互式幻灯片：(1) 交互式里程碑与权衡时间线（点击 5 个交付阶段中的任意一个——Discovery、Architecture RFC、Beta Rollout、Migration Cutover、General Availability——查看所做出的确切工程/产品权衡），(2) 用 SVG 绘制的可点击系统与 UX 架构图（点击 client/edge/queue/storage 节点以显示延迟收益），以及 (3) 交互式队列影响探索器，可在 Pre-Launch Baseline 与 Post-Launch Cohort 指标之间切换，并带有实时 SVG 条形图与漏斗图过渡。

- 受众：准备季度影响复盘或晋升材料的高级工程师、资深产品经理、设计负责人和工程经理。
- 目标：以清晰的瑞士式简洁风格呈现项目主导权、艰难的权衡和经过验证的上线后指标，在领导层评审中脱颖而出。
- 语气：分析性、坦诚、结果导向——零虚荣浮夸，对权衡和经验教训保持诚实。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 11 个幻灯片载荷、演讲者备注、KPI 目标与实际值、5 个里程碑权衡、架构图节点详情、队列比较数据集、用户引述和路线图阶段清晰地保存在 src/content.ts 中。

## 变量
- [PROJECT_NAME] — 已发布项目标题（默认："Checkout Engine v3"）。虚构的产品计划名称
- [ORG_NAME] — 产品团队 / 公司（默认："Cinder Commerce · Core Payments"）。虚构的团队和公司名称
- [PRESENTER_NAME] — 演讲者与角色（默认："Jordan Patel · Staff Product Engineer"）。虚构的演讲者姓名和角色
- [HEADLINE_WIN] — 标题影响力摘要（默认："+18.4% checkout conversion & -64% p99 latency in 14 weeks."）。一句话标题指标成果
- [CONTACT_HANDLE] — 内部文档 / 联系方式（默认："j.patel@cinder.example"）。虚构的演讲者邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/project-post-launch-case-study-deck（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 瑞士雪花石膏画布（Swiss Alabaster Canvas）`#F7F6F2` — 主清晰 16:9 幻灯片表面
- 石墨墨色（Graphite Ink）`#14171C` — 主标题、封面深色章节与结构分隔线
- 电光靛蓝（Electric Indigo）`#2B4EFF` — 主交互选中态、进度条与架构高亮
- 成果翡翠绿（Outcome Emerald）`#15805B` — 节拍目标 KPI 变化量与上线后改进条
- 取舍琥珀色（Trade-Off Amber）`#D17A22` — 范围削减、风险提示与坦诚教训标记
- 石板面板（Stone Panel）`#ECEAE3` — 内凹 KPI 卡片、代码/规格框与演讲者备注栏

### 字体排印
- 幻灯片标题、巨型 KPI 数字与章节编号：Space Grotesk（OFL），字重 500/600/700
- 清晰幻灯片要点、取舍说明与客户引述：Inter（OFL），字重 400/500/600
- 幻灯片计数器（01/11）、延迟毫秒数、KPI 变化量与 RFC 标签：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：居中的 16:9 演示视口舞台，采用宽裕的瑞士式边距（48px-60px）、严格的 1px 结构分隔线，并在 1440x900 桌面端或 390px 移动端上零文本溢出。
- 圆角：清晰 8px 卡片与 6px 等宽徽章。
- 动效：快速、沉稳的幻灯片交叉淡入淡出过渡、交互式时间线选中指示器，以及动画 SVG 指标条；遵循 prefers-reduced-motion。
- 图像：零库存照片——视觉权威来自定制的矢量 SVG 工程图、转化漏斗与 p99 延迟图表、交互式里程碑节点，以及大胆的瑞士式 KPI 字体排印。

## 页面与区块
### [PROJECT_NAME] — 上线后影响案例研究（`index.html`）
1. **幻灯片演示 HUD、网格概览（G）、演讲者备注 + 计时器（N）、全屏（F）与打印 PDF** — 极简半透明顶部/底部演示 HUD（在 @media print 中隐藏）：[PROJECT_NAME] 标签、实时计数器（`01 / 11`）、网格概览（`G`）、演讲者备注 + 实时计时器（`N`）、全屏（`F`）和 `Print / Save PDF` 的快捷按钮，外加微妙的电光靛蓝（Electric Indigo）底部进度条和左/右键盘/触摸/点击导航。
   布局：固定的低调演示框架，干净地框住 16:9 演示画布。
   动效：网格与备注抽屉的平滑叠加淡入。
2. **幻灯片 01–04：封面、执行摘要 TL;DR、基线问题与目标 vs 实际 KPI 记分板** — 幻灯片 01（封面）：石墨墨（Graphite Ink）高对比度封面，展示 [PROJECT_NAME]、[HEADLINE_WIN]、[ORG_NAME] 和 [PRESENTER_NAME]。幻灯片 02（执行摘要 TL;DR）：3 张简洁的支柱卡片（我们交付了什么、业务影响、工程杠杆），配以超大号 Space Grotesk 标注。幻灯片 03（基线问题与目标）：分屏 SVG 漏斗图，诊断 31% 移动端流失瓶颈和 920ms p99 API 停滞，并列出 4 项明确成功标准。幻灯片 04（目标 vs 实际 KPI 记分板）：清晰的 5 行目标 vs 实际账本，展示超越目标翡翠（Beat-Target Emerald）胶囊标签（转化率 +18.4% vs 目标 +10%，p99 330ms vs 450ms，0 起 P0 事故，99.98% 可靠性，支持工单 -42%）。
   布局：干净的 16:9 瑞士网格框架，文字密度克制。
   动效：清晰的幻灯片过渡。
3. **幻灯片 05–07：交互式里程碑与权衡时间线、可点击架构图与实时群组探索器** — 幻灯片 05（交互式里程碑与权衡时间线）：点击 5 个横向交付里程碑（第 1 周探索 → 第 3 周 RFC → 第 7 周 5% 金丝雀 → 第 11 周双写切换 → 第 14 周 GA），查看确切的产品/工程权衡、负责人决策和已缓解风险。幻灯片 06（可点击技术与 UX 架构深入剖析）：自定义 SVG 系统拓扑（乐观客户端 UI → 边缘验证 Worker → 幂等支付队列 → 分片账本 DB），点击任意节点会高亮其数据路径并显示节省的延迟。幻灯片 07（交互式群组影响探索器）：在上线前基线、移动 Web 群组和回头买家之间实时切换，更新转化率、结账时间（秒）和错误率（%）的动画 SVG 条形图。
   布局：16:9 双栏交互式工作台，在 1440x900 和 390px 移动端均可读。
   动效：动画 SVG 图表过渡和节点高亮环。
4. **幻灯片 08–11：用户反馈亮点、诚实的经验教训、下一阶段路线图与 Q&A 收尾** — 幻灯片 08（用户与商户反馈矩阵）：4 张简洁的已验证客户与支持团队信号卡片，配以情绪提升徽章（+29 NPS 分）。幻灯片 09（诚实的经验教训）：平衡的双栏“哪些做得好”（翡翠 Emerald）vs“我们会如何做得不同”（权衡琥珀 Trade-Off Amber），展示员工级别的自我认知。幻灯片 10（下一阶段路线图）：3 个视野的横向执行地图（即时加固 → 多币种即时提现 → 自助商户 SDK）。幻灯片 11（Q&A 与附录链接）：干净的 Graphite Ink 收尾幻灯片，回顾 [HEADLINE_WIN]、[PRESENTER_NAME]，以及点击复制 [CONTACT_HANDLE]。
   布局：16:9 瑞士编辑式收尾序列；@media print 以横向每页一张干净渲染全部 11 张幻灯片。
   动效：复制联系方式的反馈。

## 资源
- 图标：使用 lucide-react（ISC 许可证），用于箭头、layout-grid、sticky-note、timer、maximize、printer、git-branch、layers 和 check-circle 图标。
- 字体：通过 @fontsource/space-grotesk、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1 许可证）。

## 禁止事项
- 不要引用真实科技公司、真实内部发布指标或真实员工。
- 不要在任何 16:9 幻灯片内创建文字墙——保持要点简洁、可扫读，并用数字或图表作为锚点。
- 不要在演示文稿或 PDF 的任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接必须是 '#slide-N' 或 './index.html'。
- 不要加载外部 CDN 字体或外部图片 URL；dist/ 中不要有 source maps。
- 不要在幻灯片或页脚上显示版权年份或具体日历年（使用相对周数，如 'Weeks 1–14'）。

---
— Prompt by VibeFather · https://vibefather.ai/t/project-post-launch-case-study-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
