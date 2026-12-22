> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SaaS 同期群留存与 NDR 分析实验室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一款面向 [BRAND] 的日光瑞士风 SaaS CFO 同期群留存与净金额留存率（NDR）分析工作台（工作区标识「[COMPANY_BADGE]」，分析窗口「[PERIOD_LABEL]」）。可视化呈现 12 个月倒三角留存热力图、ARR 增购/缩减桥接瀑布图与实时 LTV:CAC 敏感性推演模型，并支持 CSV 数据下载及董事会 Markdown 简报一键导出。

- 目标受众：SaaS CEO、财务副总裁/CFO、营收运营（RevOps）总监，以及评估 B2B 订阅韧性的风险投资人。
- 目标：在数秒内将原始同期群表格转化为董事会级战略洞察，精准定位净留存突破 120% 的增购引擎与早期上手流失漏口。
- 语调：日光瑞士金融精密感——极高可读性的等宽表格式数字、克制的语义色彩热力矩阵，以及权威严谨的 SaaS 指标体系。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 确保全部 4 个客户分层数据集（全部分层、大型企业、中端市场、自助 PLG）、ARR 瀑布桥接计算、LTV:CAC 敏感性数学推导及 CSV/Markdown 导出器均为 100% 确定性客户端 TypeScript 实现。

## 变量
- [BRAND] — SaaS 同期群分析品牌名称（默认：「留存账本」）。虚构的 SaaS 财务分析品牌
- [COMPANY_BADGE] — 示例工作区 ARR 摘要胶囊（默认：「B2B 云端 SAAS · $14.2M ARR」）。顶栏工作区摘要徽章
- [PERIOD_LABEL] — 同期群时间窗口标签（不含日历年份）（默认：「同期群 C01–C12 · 12 个月窗口」）。不含年份的时间范围标签
- [DEFAULT_SEGMENT] — 初始激活的客户分层（默认：「全部分层」）。默认筛选分层
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/saas-cohort-retention-ndr-analytics-lab 的小型「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调和结构改写每一处标题、段落、标签和配图；布局、配色、字体与动效保持如下描述不变。
将所有文案、图片路径和链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/saas-cohort-retention-ndr-analytics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
