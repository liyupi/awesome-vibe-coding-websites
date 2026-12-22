> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AB 实验统计控制台

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一款高清晰度的日间瑞士风 A/B 实验与贝叶斯统计控制台 [BRAND]，聚焦当前核心实验「[ACTIVE_EXP]」（[TRAFFIC_PILL]，「[WIN_PROB]」）。将交互式 SVG 贝叶斯提升率后验密度曲线与实时样本量及检验效能计算器、护栏安全指标矩阵、放量/回滚决策模拟器以及 CSV/JSON 报告导出融为一体。

- 受众：增长产品经理、实验平台工程师、数据科学家及 B2B/B2C SaaS 团队。
- 目标：将复杂的统计实验评估转化为澄澈易懂、告别晦涩术语的日间决策台，严防假阳性误判并守住核心产品护栏指标。
- 调性：瑞士统计学期刊与现代产品可观测性交融——极致洁净的雪花石膏纸面、深靛蓝专业权威感与精准等宽表格排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在客户端用 TypeScript 真实计算正态近似的贝叶斯/频率学派提升曲线、95% 可信区间以及精确的双比例 z 检验样本量公式，并支持纯离线 CSV 与 JSON 报告下载。

## 变量
- [BRAND] — 实验控制台名称（默认：「显验台」）。虚构的 A/B 实验分析平台品牌
- [BRAND_SLUG] — 导出文件名前缀（默认：「siglab」）。CSV/JSON 导出文件的小写前缀
- [ACTIVE_EXP] — 默认选中实验键名（默认：「exp_oneclick_checkout_v4」）。等宽字体的实验标识符
- [TRAFFIC_PILL] — 样本曝光摘要徽章（默认：「184,600 样本 · SRM 校验通过」）。顶栏实验完整性徽章
- [WIN_PROB] — 核心统计结论徽章（默认：「99.1% 胜出概率 · 提升 +5.4%」）。主标题统计结果
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/ab-experimentation-stats-console（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键名索引，方便日后直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
