> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# SaaS 同期群留存 NDR 分析实验室

完全按照下文所述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个日光瑞士风格的 SaaS CFO 群组留存与净美元留存（Net Dollar Retention，NDR）分析工作台，面向 [BRAND]（'[COMPANY_BADGE]'、'[PERIOD_LABEL]'）。可视化 12 个月三角留存热力图、ARR 扩张/收缩桥接，以及实时 LTV:CAC 敏感性建模，并支持 CSV 与 Markdown 董事会材料包导出。

- 受众：SaaS CEO、财务副总裁/CFO、RevOps 总监，以及对 B2B 订阅耐久性进行基准评估的风险投资人。
- 目标：精确揭示净留存究竟在何处扩张至 120% 以上，或经由早期引导流失而泄漏——在数秒内将原始群组表格转化为可直接提交董事会的战略清晰度。
- 基调：日光瑞士式财务精确——极清晰易读的表格数字、克制的语义色热力图，以及权威的 SaaS 指标严谨性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将所有 4 个细分群体数据集（All Segments、Enterprise、Mid-Market、Self-Serve PLG）、ARR 瀑布计算、LTV:CAC 敏感性数学以及 CSV/Markdown 生成器保持为 100% 确定性的客户端 TypeScript。

## 变量
- [BRAND] — SaaS 队列分析品牌名称（默认：“CohortLedger”）。虚构的 SaaS 财务分析品牌
- [COMPANY_BADGE] — 示例工作区 ARR 摘要胶囊标签（默认：“B2B CLOUD SAAS · $14.2M ARR”）。页眉中的工作区摘要徽章
- [PERIOD_LABEL] — 队列窗口标签（不含日历年）（默认：“COHORTS C01–C12 · 12-MONTH WINDOW”）。不含年份的时间范围胶囊标签
- [DEFAULT_SEGMENT] — 初始激活的客户细分（默认：“All Segments”）。默认筛选细分
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/saas-cohort-retention-ndr-analytics-lab（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/saas-cohort-retention-ndr-analytics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
