> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# LLM Prompt Eval Model Arena Workbench

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个高密度瑞士风格浅色模式 LLM 评估与模型竞技工作台，供 [BRAND] 查看运行 '[EXPERIMENT_ID]'（[SUITE_COUNT]，'[PASS_DELTA]'）。将可交互的逐用例评分细则评分矩阵与可点击的 JSON/Token Diff 检查抽屉、SVG 成本-延迟帕累托散点图、模拟重跑扫描以及真实 CSV/JSON 导出配对使用。

- 受众：AI 工程师、ML 平台团队、提示词工程师和 B2B SaaS 工程负责人。
- 目标：提供一个权威、无干扰的日光工程控制台，用于捕获提示词回归、比较模型成本-质量权衡，并导出可审计的评估表格。
- 基调：瑞士技术专著与精密可观测性相结合——清晰的规则、表格数字、零暗色霓虹浮夸。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真正的客户端 CSV 和 JSON 报告下载（`[BRAND_SLUG]-[EXPERIMENT_ID].csv` / `.json`），以及带有实时进度条的平滑模拟实时评估扫描动画。

## 变量
- [BRAND] — Eval workbench 产品名称（默认："BenchGrid"）。虚构的 AI 评估平台名称
- [BRAND_SLUG] — 导出文件名前缀（默认："benchgrid"）。用于 CSV/JSON 导出的小写前缀
- [EXPERIMENT_ID] — 当前评估运行 ID（默认："exp_router_v32"）。等宽字体运行标识符
- [SUITE_COUNT] — 套件规模摘要胶囊（默认："96 Graded Cases · 4 Models"）。页眉覆盖范围徽章
- [PASS_DELTA] — 头条增量标注（默认："+5.8% Rubric Pass vs v3.1"）。主要 KPI 提升徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/llm-prompt-eval-model-arena-workbench（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/llm-prompt-eval-model-arena-workbench?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
