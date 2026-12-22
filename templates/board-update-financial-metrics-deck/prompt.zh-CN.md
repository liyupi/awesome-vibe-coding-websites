> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 董事会财务指标更新演示文稿

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
面向 [BRAND]（由 CEO [CEO_NAME] 领衔、向董事会汇报 [HEADLINE_ARR] 年度经常性收入的虚构 B2B SaaS 公司）的权威财务专论风格 12 页 16:9 季度董事会演示文稿。整体视觉扎根于温润的财务账本羊皮纸底色（#F9F4EC）、利落的象牙白卡片（#FFFDF9）、深炭墨黑（#18181B）、祖母绿增长正向色（#146C43）、勃艮第红负向差异色（#9B2226）与哑光黄铜细线（#B08D57），并搭配 Fraunces + DM Sans + 等宽数字 JetBrains Mono 排版。完整串联 12 页利落的 16:9 幻灯片：（01）董事会材料封面（[BRAND]、季度董事会复盘、[CEO_NAME]、机密标识，不出现具体年份）；（02）CEO 高管备忘录（3 项关键胜利、2 项未达预期、1 项待决战略议题）；（03）核心 KPI 记分卡（[HEADLINE_ARR] 期末 ARR、[NDR_PCT] 净金额留存率、79.4% 毛利率、0.88x 烧钱倍数、34 个月现金跑道）；（04）标志性交互页——实时 ARR 瀑布桥接与现金跑道情景推演器（一键切换悲观 / 基准 / 乐观董事会情景，或拖动净金额留存率 105%–135%、新客 ARR $1.5M–$6.0M 与月均净消耗 $350K–$1.1M 滑块，实时更新 SVG ARR 瀑布桥接图——期初 ARR + 新增 + 增购 - 缩减 - 流失 = 期末 ARR——同步联动 Rule of 40 得分与现金跑道月数）；（05）企业客户群组留存热力图（纯 SVG/表格呈现相对群组 C1–C6 跨季度的增购扩展轨迹）；（06）商业化管线与销售效率（魔数 Magic Number 1.14、13 个月 CAC 回收期、大客户与中端市场占比）；（07）毛利率与云基础设施单位经济模型；（08）产品与工程交付亮点（3 项已上线里程碑 + 采用率 %）；（09）按职能划分的组织架构与招聘计划（研发、商业化、综合管理人数条形图）；（10）核心战略风险与主动缓解措施（严重程度 / 负责人 / 状态台账）；（11）资本配置与未来四季度经营规划；（12）董事会讨论议题与财务联络台（[FINANCE_EMAIL]），附「打印 PDF」按钮。完备的演示者人体工学交互：方向键/空格/Home/End 翻页、触控滑动、底部进度条、G 键总览网格、N 键演讲备注 + 实时计时器、F 键全屏，以及 @media print 16:9 横向 PDF 导出。

- 受众：筹备董事会汇报材料的 B2B SaaS CEO、CFO、COO、创业公司创始人及财务负责人。
- 目标：以出版物级财务刊物风格的董事会演示文稿取代枯燥的表格截图，通过交互式 ARR 桥接与情景推演器在会议现场实时解答董事的假设性追问。
- 调性：利落、坦诚、权威、克制——兼具金融报刊的编排清晰度与机构级 SaaS 财务严谨度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 12 页幻灯片的财务表格、群组矩阵、ARR 情景公式与演讲者备注集中存放在 src/content.ts 中。
  - 内置专用 @media print 样式表，隐藏所有演示控制外框，将全部 12 页 16:9 幻灯片以每页一帧横向清晰打印输出。

## 变量
- [BRAND] — 公司名称（默认：「账线系统」）。向董事会汇报的虚构 B2B SaaS 公司
- [CEO_NAME] — 汇报人姓名与头衔（默认：「林清澜 · CEO」）。虚构的 CEO 或 CFO 汇报人署名
- [HEADLINE_ARR] — 期末 ARR 核心指标（默认：「$28.4M ARR」）。核心年度经常性收入数字
- [NDR_PCT] — 净金额留存率（默认：「124% NDR」）。关键 SaaS 净金额留存指标
- [FINANCE_EMAIL] — 董事会材料联络邮箱（默认：「board@ledgerline.example」）。虚构的董事会沟通邮箱
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/board-update-financial-metrics-deck 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/board-update-financial-metrics-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
