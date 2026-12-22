> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 应用密码学研究员学术简历

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一款双模式交互式应用密码学研究员学术档案与可打印单栏 ATS/学术简历（[CANDIDATE_NAME]，头衔「[ROLE_TITLE]」，所在地「[LOCATION]」，专长「[SPECIALTY]」）。集成交互式证明系统性能基准矩阵、支持一键复制 BibTeX 的可筛选论文台账、经审计的开源 Rust 代码库，以及无瑕的 `@media print` PDF 打印导出。

- 目标受众：密码学研究实验室、协议安全团队、高校教职遴选委员会以及硬科技研发创始人。
- 目标：通过交互式研究档案与稳健的 ATS 打印简历双重形态，同步展现严谨的密码学理论发表成果与经安全审计的常量时间系统工程能力。
- 语调：数学研究专著美学——静谧象牙纸面、沉稳学术深靛蓝权威感、利落衬线标题、简洁渐近复杂度标签，零视觉噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/source-serif-4 (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/source-serif-4`（500、600、700）、`@fontsource/inter`（400、500、600）和 `@fontsource/jetbrains-mono`（400、500）。
  - 实现利落的顶部模式切换，在`交互式研究档案`（含交互式证明系统基准对比器 + 可筛选论文台账及一键复制 BibTeX 抽屉）与`ATS 打印视图`（单栏线性学术/ATS 简历）间瞬间切换，并搭配洁净的 `@media print` 样式隐藏所有交互工具条。
  - 提供真实可用的`复制纯文本 ATS`与`复制 PGP 指纹`按钮，并带视觉确认轻提示。

## 变量
- [CANDIDATE_NAME] — 虚构密码学家全名（默认：「沈砚舟 博士」）。虚构的密码学研究员人设
- [ROLE_TITLE] — 核心学术/研究头衔（默认：「首席应用密码学家与协议架构师」）。显示在候选人姓名下方
- [LOCATION] — 城市与远程协作说明（默认：「北京 · 远程 / 全球协作」）。页眉地理信息
- [EMAIL] — 虚构学术/职业邮箱（默认：「shen.yanzhou@cryptocv.example」）。用于一键复制邮箱
- [SPECIALTY] — 核心密码学研究方向（默认：「简洁零知识证明、门限多方计算（MPC）与后量子格密码」）。在研究陈述中重点突出
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/applied-cryptographer-research-cv 的小型「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调和结构改写每一处标题、段落、标签和配图；布局、配色、字体与动效保持如下描述不变。
将所有文案、图片路径和链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/applied-cryptographer-research-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
