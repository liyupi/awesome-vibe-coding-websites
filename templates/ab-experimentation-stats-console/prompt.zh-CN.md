> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# AB 实验统计控制台

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个高清晰度的日光瑞士风格 A/B 实验与贝叶斯统计控制台，面向 [BRAND]，突出展示 '[ACTIVE_EXP]'（[TRAFFIC_PILL]、'[WIN_PROB]'）。将交互式 SVG 贝叶斯提升后验密度曲线与实时样本量与功效计算器、护栏安全矩阵、上线/回滚模拟器以及 CSV/JSON 导出功能配对呈现。

- 受众：增长产品经理、实验工程师、数据科学家，以及 B2B/B2C SaaS 团队。
- 目标：将统计实验评估转变为清晰透彻、零术语的日光决策台，防止假阳性并保护核心产品护栏。
- 基调：瑞士统计期刊遇上现代产品可观测性——极致洁净的雪花石膏表面、深靛蓝的权威感、表格化的精确。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 TypeScript 中客户端计算真实的正态近似贝叶斯/频率学派提升曲线、95% 可信区间和精确双比例 z 检验样本量公式，以及真实的离线 CSV 和 JSON 报告下载。

## 变量
- [BRAND] — 实验控制台名称（默认："SigLab"）。虚构的 A/B 分析平台品牌
- [BRAND_SLUG] — 导出文件名前缀（默认："siglab"）。CSV/JSON 导出的小写前缀
- [ACTIVE_EXP] — 默认选中的实验键（默认："exp_oneclick_checkout_v4"）。等宽字体的实验 slug
- [TRAFFIC_PILL] — 样本曝光摘要徽章（默认："184,600 Subjects · SRM Check Pass"）。页头完整性徽章
- [WIN_PROB] — 主要结论徽章（默认："99.1% P(Beat Control) · +5.4% Lift"）。头条统计结果
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/ab-experimentation-stats-console（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
