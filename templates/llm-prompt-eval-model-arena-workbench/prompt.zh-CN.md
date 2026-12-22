> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# LLM 提示词评估模型竞技场工作台

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分请保持不变。

## 简介
为 [BRAND] 打造的高信息密度瑞士浅色模式 LLM 提示词评估与模型竞技场工作台，用于检视评测批次「[EXPERIMENT_ID]」（[SUITE_COUNT]，「[PASS_DELTA]」）。将交互式逐用例评分标准矩阵、可点击的 JSON/Token 差异检视抽屉、SVG 成本-时延帕累托散点图、模拟重跑扫描以及真实的 CSV/JSON 报告导出融为一体。

- 目标受众：AI 工程师、机器学习平台团队、提示词工程师以及 B2B SaaS 研发负责人。
- 核心目标：提供权威、零干扰的日间工程控制台，精准捕捉提示词回归问题、权衡模型成本与质量，并导出可直接用于审计的评估数据表。
- 视觉与语气：瑞士技术专著风与精密可观测性交汇——利落网格线、等宽表格数字，摒弃任何暗黑霓虹花哨装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 实现纯客户端真实 CSV 与 JSON 报告下载（`[BRAND_SLUG]-[EXPERIMENT_ID].csv` / `.json`），并内置带实时进度条的平滑模拟评测重跑扫描动画。

## 变量
- [BRAND] — 评估工作台产品名称（默认：「评衡矩阵」）。虚构 AI 评估平台名称
- [BRAND_SLUG] — 导出文件名前缀（默认：「benchgrid」）。用于 CSV/JSON 导出的小写前缀
- [EXPERIMENT_ID] — 当前评估运行编号（默认：「exp_router_v32」）。等宽字体运行标识符
- [SUITE_COUNT] — 用例集规模摘要胶囊（默认：「96 项评分用例 · 4 款模型」）。顶部覆盖率徽标
- [PASS_DELTA] — 核心变化幅度提示（默认：「+5.8% 评分通过率 对比 v3.1」）。核心 KPI 提升徽标
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/llm-prompt-eval-model-arena-workbench（默认：yes；删除本行即可移除）

「页面与区块」中的文案均围绕默认值撰写。如果你的变量值不同，请按相同的篇幅、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/llm-prompt-eval-model-arena-workbench?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
