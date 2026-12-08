> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# AI 生物科技药物发现融资路演幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份 10 页 16:9 的交互式投资者演示文稿，面向 [BRAND]，展示其生成式治疗平台 [ENGINE_NAME]（[HERO_METRIC]）。为科学严谨性与清晰视觉可读性而构建，采用浅色临床模式，具备实时分子对接交互、临床阶段门探索，以及实时 IND 资本效率模拟器，并配有完整的演示人体工学。

- 受众：生命科学风险投资合伙人、制药 BD 高管，以及计算生物学机构投资者。
- 目标：以交互式科学证据而非静态要点，传达突破性的湿实验室验证、管线广度与资本效率。
- 基调：临床精准——宁静、以证据为驱动、经同行评审的清晰感，并带有不容置疑的生物青绿（bio-teal）与靛蓝（indigo）权威感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）
  - 将所有幻灯片叙述、候选分子对接指标、5 项目管线记录、IND 模型默认值和演讲者备注保留在 src/content.ts 中，并以 [BRAND]、[BRAND_SLUG]、[ENGINE_NAME]、[ROUND_LABEL] 和 [HERO_METRIC] 为键
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏 UI 工具栏、模态框和演讲者备注，并以精确的 16:9 横向页面比例渲染全部 10 张幻灯片，使用 break-after: page

## 变量
- [BRAND] — 生物科技公司名称（默认：“HelixFold Bio”）。虚构的 AI 药物发现品牌
- [BRAND_SLUG] — 小写域名标识（默认：“helixfold”）。用于联系邮箱
- [ENGINE_NAME] — 专有 AI 引擎名称（默认：“FoldCraft-3 Co-Design Engine”）。计算发现平台名称
- [ROUND_LABEL] — 融资阶段眉标（默认：“Series A · Computational Therapeutics”）。机密演示文稿徽章
- [HERO_METRIC] — 先导速度证明声明（默认：“3.9x Faster Hit-to-IND”）。标题证明指标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/ai-biotech-drug-discovery-pitch-deck（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/ai-biotech-drug-discovery-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
