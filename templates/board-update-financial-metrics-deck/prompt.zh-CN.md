> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 董事会更新财务指标演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
为 [BRAND] 打造的权威财务专著式 12 页 16:9 季度董事会演示文稿。[BRAND] 是一家虚构的 B2B SaaS 公司，由 CEO [CEO_NAME] 领导，向董事会汇报 [HEADLINE_ARR] ARR。整体基调植根于温暖的财务账簿羊皮纸色（#F9F4EC）、清爽的象牙色卡片（#FFFDF9）、深碳墨色（#18181B）、祖母绿增长增益色（#146C43）、酒红色差异色（#9B2226），以及柔和黄铜色分隔线（#B08D57），字体采用 Fraunces + DM Sans + 等宽表格 JetBrains Mono。内容贯穿 12 张清爽的 16:9 幻灯片：（01）董事会材料封面（[BRAND]、季度董事会审议、[CEO_NAME]、机密标记、零日历年）；（02）CEO 执行备忘录（3 项明确成果、2 项未达目标、1 项待定战略决策）；（03）核心 KPI 记分卡（[HEADLINE_ARR] 期末 ARR、[NDR_PCT] 净美元留存率、79.4% 毛利率、0.88x 燃烧倍数、34 个月现金跑道）；（04）标志性交互幻灯片——实时 ARR 瀑布桥与现金跑道情景建模器（切换 Bear / Base / Bull 董事会情景，或拖动净美元留存率 105%–135%、新客户 ARR $1.5M–$6.0M、月度净燃烧 $350K–$1.1M 滑块，实时更新 SVG ARR 瀑布桥图表——起始 ARR + 新增 + 扩张 - 收缩 - 流失 = 期末 ARR——同时动态显示 Rule of 40 得分和现金跑道月数）；（05）企业客户群留存热力图（纯 SVG/表格相对队列 C1–C6，展示各季度扩张情况）；（06）上市管道与销售效率（Magic Number 1.14、13 个月 CAC 回收期、企业 vs 中端市场组合）；（07）毛利率与云基础设施单位经济性；（08）产品与工程交付亮点（3 个已交付里程碑 + 采用率 %）；（09）按职能划分的组织与招聘计划（R&D、GTM、G&A 人数柱状图）；（10）主要战略风险与主动缓解措施（严重性 / 负责人 / 状态台账）；（11）资本分配与未来四个季度运营计划；（12）董事会讨论提示与财务服务台（[FINANCE_EMAIL]），附打印为 PDF 按钮。完整的演示者人体工学：Arrow/Space/Home/End 键、触摸滑动、底部进度条、G 概览网格、N 演讲者备注 + 实时计时器、F 全屏，以及 @media print 16:9 横向 PDF 导出。

- 受众：准备董事会材料的 B2B SaaS CEO、CFO、COO、初创公司创始人和财务负责人。
- 目标：用出版级财务编辑风格的董事会演示文稿取代枯燥的电子表格截图，其交互式 ARR 桥和情景建模器可在会议现场实时回答董事会的“假设”问题。
- 基调：清爽、坦诚、权威、低调——兼具《金融时报》的编辑清晰度与机构级 SaaS 的严谨性。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建（Build）：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置（Setup）：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 12 张幻灯片的财务表格、队列矩阵（cohort matrices）、ARR 情景公式和演讲者备注（presenter speaker notes）集中放在 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将全部 12 张 16:9 幻灯片以每页横向一页的方式干净渲染，并隐藏演讲者界面元素（presenter chrome）。

## 变量
- [BRAND] — 公司名称（默认："Ledgerline Systems"）。虚构的 B2B SaaS 公司，正在向其董事会做汇报
- [CEO_NAME] — 汇报人姓名与头衔（默认："Claire Okafor · CEO"）。虚构的 CEO 或 CFO 汇报人署名
- [HEADLINE_ARR] — 结尾 ARR 标题数字（默认："$28.4M ARR"）。标题性经常性收入数字
- [NDR_PCT] — 净美元留存率（默认："124% NDR"）。关键 SaaS 净美元留存指标
- [FINANCE_EMAIL] — 董事会材料服务台邮箱（默认："board@ledgerline.example"）。虚构的董事会沟通邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/board-update-financial-metrics-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/board-update-financial-metrics-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
