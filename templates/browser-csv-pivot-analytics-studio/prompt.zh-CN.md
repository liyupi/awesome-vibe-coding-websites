> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器 CSV 透视分析工作台

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余所有内容均保持不变。

## 简介
一款清透日间瑞士风、零云端上传的浏览器本地 CSV 透视表与分析工作台（[BRAND]，默认数据集「[DATASET_DEFAULT]」、「[PRIVACY_BADGE]」、「[EXPORT_SPEC]」）。完全在客户端解析预载、粘贴或上传的本地 CSV 文件，构建支持条件热力图着色与行列总计的多维 SUM/AVG/COUNT/P95 透视表，同步渲染细分对比 SVG 图表，并一键导出透视后的 CSV 与 Markdown 表格。

- 目标受众：需要在不上传敏感隐私数据的前提下快速完成临时 CSV 多维切片分析的创始人、产品分析师、营收运营负责人、财务人员与工程师。
- 核心目标：在浏览器中 5 秒内将杂乱的原始 CSV 数据行转化为高管可直接审阅的热力图透视表与整洁 Markdown 摘要。
- 视觉调性：瑞士会计报表式清晰明快——锋利利落的细线边框、右对齐等宽表格式数字、柔和钴蓝热力着色，彻底摒弃臃肿的传统 BI 外壳。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，以确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 实现真正的客户端 CSV 解析与透视计算引擎（`src/lib/pivotEngine.ts`），正确处理带引号的逗号字段，自动识别分类维度列与数值指标列，完整支持 `SUM / AVG / COUNT / MIN / MAX / P95` 聚合、行与列总计、按行标签或合计排序，以及即时 `.csv` Blob 下载与对齐的 Markdown 管道表格复制。
  - 预置 3 份贴近真实业务的 60–120 行数据集，使用不含公历年份的周期标签（`Q1`–`Q4`、`北美 / 欧洲中东非洲 / 亚太`、`入门版 / 专业版 / 企业版`、`计算 / 存储 / 流出带宽`），并将用户保存的自定义透视视图持久化至 localStorage。

## 变量
- [BRAND] — CSV 透视工作台品牌（默认值：「透视账簿」）。虚构的瑞士风数据分析控制台
- [BRAND_SLUG] — 小写域名标识（默认值：「pivotledger」）。用于导出的 CSV 文件名
- [DATASET_DEFAULT] — 初始示例数据集名称（默认值：「SaaS 营收与留存分群台账（96 行）」）。预加载的交互式数据集
- [PRIVACY_BADGE] — 本地处理隐私信任徽章（默认值：「浏览器本地引擎 · 零云端上传」）。顶栏隐私安全标识
- [EXPORT_SPEC] — 导出能力胶囊（默认值：「导出 CSV · 复制 Markdown 表格」）。工具栏操作摘要
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/browser-csv-pivot-analytics-studio（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签和图像描述。布局、色彩、字体与动效保持不变。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-csv-pivot-analytics-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
