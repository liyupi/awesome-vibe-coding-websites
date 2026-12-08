> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 年度绩效推广演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [CANDIDATE_NAME] 打造一套简洁现代、产品工艺风格的 11 页 16:9 年度绩效回顾与 Staff Engineer 晋升材料包。[CANDIDATE_NAME] 是一位虚构的 [CURRENT_ROLE]，目标是在 [COMPANY_NAME] 晋升至 [TARGET_LEVEL]。整体风格采用明亮建筑纸张色（#FBFBF9）、纯卡片白（#FFFFFF）、深石墨墨色（#141518）、精准钴蓝（#2563EB）与翡翠增量徽章（#059669），并以 Space Grotesk + DM Sans + JetBrains Mono 呈现清晰感。内容流畅贯穿 11 页可快速浏览的 16:9 晋升委员会幻灯片：（01）晋升材料封面（[CANDIDATE_NAME]，[CURRENT_ROLE] → [TARGET_LEVEL]，[COMPANY_NAME]，周期范围胶囊标签，零日历年）；（02）周期一览 Bento 影响力记分卡（4 个超大已验证 KPI：-64% p99 Checkout Latency、$420K Annual Cloud Savings、99.99% Payment Availability、5 Engineers Mentored）；（03）旗舰项目 #1 — 分布式账本缓存架构（清晰的问题 → 决策 → SVG 架构示意图 → 量化结果）；（04）旗舰项目 #2 — 零停机多区域故障转移与成本调优；（05）签名交互幻灯片 — 工程影响力与能力探索器（按晋升支柱筛选已交付举措：All / Architecture / Reliability / Mentorship / Business Impact，并切换 Before vs After SVG 基准条形图，查看精确的 p99 ms、月度支出和事件率增量）；（06）跨团队技术领导力与 RFC 记录（6 份撰写并被 4 个小组采用的 RFC）；（07）导师指导、招聘循环与入职倍增器；（08）同行与跨职能利益相关者背书（来自 Staff PM、Principal Eng、Engineering Manager 的 3 条犀利署名引语）；（09）诚实的成长反思与工程经验教训；（10）下一周期 Staff 范围与多季度路线图（Next Half / Horizon +1，零日历年）；（11）委员会附录、工件索引与联系方式（[CANDIDATE_EMAIL]），带 Print-to-PDF 按钮。完整的演讲者人体工学：Arrow/Space/Home/End 键、触摸滑动、底部进度条、G 概览网格、N 演讲者备注 + 实时计时器、F 全屏，以及干净的 @media print 16:9 横向 PDF 导出。

- 受众：资深软件工程师、staff 候选人、工程经理、产品经理和设计师，正在准备年度回顾或晋升材料。
- 目标：为忙碌的技术专业人士提供一个可立即定制、可直接提交委员会的晋升演示文稿，以清晰的业务与架构杠杆来呈现技术工作。
- 语气：清晰、客观、以证据为支撑、克制——具备资深技术严谨性，不炒作、不空谈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有候选人资料详情、11 张幻灯片、可筛选的影响力举措、RFC 台账、同行评价和演讲者备注集中放在 src/content.ts 中，以便用户在两分钟内完成编辑。
  - 包含一个专用的 @media print 样式表，将全部 11 张 16:9 幻灯片清晰地渲染为每张横向页面一张，并隐藏 UI 界面元素。

## 变量
- [CANDIDATE_NAME] — 候选人姓名（默认："Hannah Lindqvist"）。虚构的工程师或产品负责人姓名
- [CURRENT_ROLE] — 当前职位与组织（默认："Senior Backend Engineer · Core Platform"）。当前职位与团队
- [TARGET_LEVEL] — 目标晋升级别（默认："Staff Software Engineer (L6)"）。目标晋升级别或评审里程碑
- [COMPANY_NAME] — 雇主名称（默认："Kestrel Pay"）。虚构的科技公司名称
- [CANDIDATE_EMAIL] — 候选人联系邮箱（默认："hannah.l@kestrelpay.example"）。虚构的内部工作邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/annual-performance-promotion-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 建筑纸白（Architectural Paper）`#FBFBF9` — 主亮色 16:9 幻灯片背景
- 纯净便当表面（Pure Bento Surface）`#FFFFFF` — 清晰凸起的 KPI 卡片、矩阵和引用块
- 深石墨墨色（Deep Graphite Ink）`#141518` — 主展示标题、正文墨色和深色对比强调
- 精密钴蓝（Precision Cobalt）`#2563EB` — 主支柱筛选激活状态、架构链接和进度轨
- 翡翠影响增量（Emerald Impact Delta）`#059669` — 量化改进（-64% 延迟、节省 $420K、+99.99% SLA）
- 清晰细线灰（Crisp Hairline Gray）`#E5E7EB` — 1px 便当卡片边框和细微指标网格线

### 字体排印
- 清晰新怪诞体幻灯片标题和超大 KPI 指标：Space Grotesk（OFL），字重 500/600/700
- 简洁要点、同行引用和演讲者备注：DM Sans（OFL），字重 400/500/600
- 延迟 ms、节省 $、RFC ID、等级徽章和幻灯片计数器：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：居中的 16:9 便当演示舞台，尺寸 1440x900，卡片间距干净 16px-20px，留白充裕；在 390x844 下干净垂直适配。
- 圆角：干净的 8px 现代产品工艺便当圆角。
- 动效：幻灯片 05 能力筛选上的平滑 SVG 前后条形过渡，以及遵循 prefers-reduced-motion 的细微幻灯片过渡。
- 图像：纯代码绘制的 SVG 系统架构图、交互式前后遥测基准图表和清晰便当指标卡片——零外部照片。

## 页面与区块
### [CANDIDATE_NAME] — 年度评审与晋升材料包（`index.html`）
1. **极简演示栏与快捷键** — 紧凑的右上角控件（网格 'G'、备注 'N'、全屏 'F'、打印 PDF）+ 钴蓝色底部进度条，含上一页/下一页和 '01 / 11' 计数器。完整键盘支持（方向键/空格/Home/End/G/N/F）及移动端滑动支持。
   布局：极简浅色工具栏，为 16:9 便当式舞台留出最大空间。
   动效：清晰的细线指示器。
2. **11 张高信号 16:9 晋升材料幻灯片** — 十一张精编幻灯片：01 封面（[CANDIDATE_NAME]、[CURRENT_ROLE] → [TARGET_LEVEL]、[COMPANY_NAME]），02 便当式影响力记分卡，03 旗舰项目 #1 架构 SVG，04 旗舰项目 #2 可靠性与成本，05 交互式工程影响力与能力探索器（按架构/可靠性/导师指导/业务影响筛选 + 前后对比 SVG 基准条），06 跨团队 RFC 领导力台账，07 导师指导与招聘乘数，08 同行与利益相关者背书，09 成长反思与经验教训，10 下一周期 Staff 范围（零日历年），11 附录索引与联系方式（[CANDIDATE_EMAIL]）+ 打印 PDF 操作。
   布局：严格 16:9 舞台，在 1440x900 下整洁适配，在 390x844 下干净响应式适配。
   动效：即时筛选与动画 SVG 前后对比。
3. **概览网格（G）、演讲者备注（N）与打印 CSS** — 紧凑的缩略幻灯片选择器网格、带实时评审计时器的演讲者备注控制台，以及 @media print 16:9 横向样式表，将全部 11 张幻灯片每页一张干净打印。
   布局：简洁覆盖层，Esc 关闭。
   动效：细微淡入。

## 资产
- 图片：用代码绘制（SVG）：分布式架构框图、交互式 Before/After 基准柱状图，以及 bento 评分卡视觉图。
- 图标：lucide-react（ISC），用于 arrow-up-right、check-circle、cpu、users、layers、chevron-left、chevron-right、layout-grid、sticky-note、maximize、printer 和 x 图标。
- 字体：通过 @fontsource/space-grotesk、@fontsource/dm-sans 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做
- 不要引用真实人物、雇主或科技公司（例如 Google、Meta、Stripe、Linear、Vercel、Amazon、Netflix）。
- 不要显示具体日历年（例如 2024、2025、2026）——请使用相对周期标签，如 Current Cycle、Half 1、Half 2、Next Cycle。
- 不要在任何地方渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接都必须是 '#section' 或 './index.html'。
- 不要把幻灯片变成密集的文字版简历——让每张幻灯片保持可快速浏览，配有简洁的标题和量化的 KPI 徽章。

---
— Prompt by VibeFather · https://vibefather.ai/t/annual-performance-promotion-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
