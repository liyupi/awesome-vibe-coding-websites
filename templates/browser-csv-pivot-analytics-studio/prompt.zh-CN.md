> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 浏览器 CSV 数据透视分析工作室（Browser CSV Pivot Analytics Studio）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个清爽的日光风格瑞士式零上传浏览器内 CSV 透视表与分析工作台（[BRAND]，默认数据集 '[DATASET_DEFAULT]'，'[PRIVACY_BADGE]'，'[EXPORT_SPEC]'）。在客户端解析预加载、粘贴或上传的本地 CSV 文件，构建带条件热力图着色和行/列总计的多维 SUM/AVG/COUNT/P95 透视表，渲染同步的细分 SVG 图表，并一键导出透视后的 CSV 与 Markdown 表格。

- 受众：创始人、产品分析师、RevOps 负责人、财务运营人员，以及在不希望上传私有数据的情况下进行快速临时 CSV 切片的工程师。
- 目标：在浏览器内 5 秒内将杂乱的原始 CSV 行转化为可直接呈报高管的带热力图透视表和整洁的 Markdown 摘要。
- 基调：瑞士表格会计式的清晰——锐利的细线边框、右对齐的等宽表格数字、柔和的钴蓝色热力图，以及零臃肿的 BI 界面装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现一个真正的客户端 CSV 解析器与透视引擎（`src/lib/pivotEngine.ts`），处理带引号的逗号、自动分类列与数值列检测、真正的 `SUM / AVG / COUNT / MIN / MAX / P95` 聚合、行与列总计、按行标签或总计排序，以及即时 `.csv` Blob 下载 + 对齐的 Markdown 管道表格复制。
  - 使用不含日历年度的周期（`Q1`–`Q4`、`North America / EMEA / APAC`、`Starter / Pro / Enterprise`、`Compute / Storage / Egress`）预加载 3 个真实的 60–120 行数据集，并将自定义保存的透视视图持久化到 localStorage。

## 变量
- [BRAND] — CSV 数据透视工作台品牌（默认："PivotLedger"）。虚构的瑞士分析控制台
- [BRAND_SLUG] — 小写域名标识（默认："pivotledger"）。用于导出的 CSV 文件名
- [DATASET_DEFAULT] — 初始示例数据集名称（默认："SaaS Revenue & Cohort Ledger (96 rows)"）。预加载的交互式数据集
- [PRIVACY_BADGE] — 本地处理信任标签（默认："Browser-Local Engine · Zero Cloud Upload"）。顶部隐私徽章
- [EXPORT_SPEC] — 导出能力标签（默认："CSV Download · Copy Markdown Table"）。工具栏操作摘要
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/browser-csv-pivot-analytics-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/browser-csv-pivot-analytics-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
