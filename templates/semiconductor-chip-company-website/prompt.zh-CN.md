> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 半导体芯片公司网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一个深色洁净室级精度的 AI 半导体与无晶圆厂硅工程网站，包含交互式多层 SVG 硅晶粒微架构平面图浏览器、实时推理工作负载与效率基准比较器、硅规格与 SDK 数据表矩阵，以及一个基于 localStorage 的评估套件分配抽屉。

- 受众：数据中心基础设施架构师、ML 系统副总裁、主权 AI 集群采购方，以及评估定制加速器硅片的深科技投资者。
- 目标：通过交互式晶粒检查、透明的 tokens/watt 效率指标，以及无摩擦的评估板请求流程，传达无可置疑的硬件工程严谨性。
- 基调：光刻般的精确、克制、深度技术化且权威——写起来像一份硅架构白皮书，而非消费级炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 半导体公司名称（默认：“Aethel Silicon”）。虚构的无晶圆厂 AI 半导体公司
- [FLAGSHIP_CHIP] — 旗舰处理器名称（默认：“AX-900 Tensor Reticle”）。主打加速器芯片 SKU
- [PROCESS_NODE] — 光刻工艺节点（默认：“3nm GAA · Co-Packaged Optics”）。制造节点与封装规格
- [PEAK_THROUGHPUT] — 头条算力数字（默认：“3.6 PFLOPS FP4”）。峰值稠密/稀疏矩阵吞吐量
- [HQ_CITY] — 工程中心（默认：“Santa Clara & Eindhoven”）。芯片设计与光子学工程所在地
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/semiconductor-chip-company-website（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/semiconductor-chip-company-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
