> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 半导体芯片公司网站

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一座深色洁净室精密质感的 AI 半导体与无晶圆厂芯片工程官网，核心内置交互式多层 SVG 硅片微架构布局浏览器、实时推理负载与能效基准对比器、芯片规格与 SDK 数据手册矩阵以及基于 localStorage 的评估套件配额申请抽屉。

- 受众：正在评估定制 AI 加速芯片的数据中心基础设施架构师、机器学习系统副总裁、主权 AI 集群采购方与硬科技投资人。
- 目标：通过可交互的裸片架构检视、透明公开的 Tokens/瓦特能效指标与顺畅的评估板申领流程，传递不容置疑的硬件工程硬核实力。
- 调性：光刻级精密、克制严谨、深度技术且极具权威感——行文宛如芯片架构白皮书，彻底摒弃消费级营销噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - npm install

## 变量
- [BRAND] — 半导体公司名称（默认：「星矩硅科」）。虚构的无晶圆厂 AI 半导体企业
- [FLAGSHIP_CHIP] — 旗舰处理器型号（默认：「AX-900 张量光罩芯片」）。主力加速芯片 SKU
- [PROCESS_NODE] — 光刻制程节点（默认：「3nm GAA · 共封装光学互连」）。制造制程节点与封装规格
- [PEAK_THROUGHPUT] — 核心峰值算力（默认：「3.6 PFLOPS FP4」）。峰值稠密/稀疏矩阵吞吐算力
- [HQ_CITY] — 研发中心城市（默认：「苏州工业园 & 埃因霍温」）。芯片设计与硅光工程研发所在地
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/semiconductor-chip-company-website 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/semiconductor-chip-company-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
