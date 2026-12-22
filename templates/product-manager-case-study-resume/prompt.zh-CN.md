> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 产品经理案例研究简历

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
为立足于 [LOCATION] 的 [ROLE_TITLE] [PERSON_NAME]（现任于 [CURRENT_COMPANY]，核心战绩「[PRIMARY_KPI]」）打造的一款双模式交互式简历与产品案例研究展示站。网页视图将定制编辑风 SVG 肖像插画、非对称高管影响力 KPI 栏与职业履历时间线相结合，内置 3 张可点击的深度产品案例卡片（每张卡片自带代码绘制的微缩 UX 线框预览图，点击展开完整案例弹窗，涵盖问题陈述、核心假设、交互式改版前后线框对比滑块以及经验证的指标提升），并配有产品方法论原则、跨职能伙伴推荐语及招聘方快速联络抽屉。内置可用的「ATS 打印预览」一键切换与洁净黑白 A4 `@media print` 排版输出。

- 目标受众：评估资深、专家级与总监级产品经理的用人主管、产品副总裁/CPO 以及高端猎头顾问。
- 目标：借助可交互的真实产出证明帮助产品经理瞬间脱颖而出，同时确保同一套代码即可一键生成清晰易扫读的黑白 A4 ATS 简历 PDF。
- 语气与氛围：果决笃定、结果导向、沉稳的高管级清晰度，零空洞黑话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 Vite 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (600, 700, 800)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将候选人资料、核心 KPI、4 段职业履历、3 篇深度产品案例（含结构化问题定义、核心假设、改版前后线框规格、工程权衡与指标增益）、4 条产品理念以及 3 条跨部门高管推荐语集中存储在 src/content.ts 中。
  - 实现专用的黑白 A4 ATS 简历组件，在屏幕点击「ATS 打印预览」时即时切换展示，并通过 @media print 洁净输出。

## 变量
- [PERSON_NAME] — 候选人姓名（默认值："林知禾"）。虚构资深产品专家姓名
- [ROLE_TITLE] — 目标产品经理头衔（默认值："资深产品专家 · 激活增长与商业化"）。职位层级与专注领域
- [LOCATION] — 所在城市与办公偏好（默认值："上海 · 混合办公或远程"）。地点与工作方式说明
- [PRIMARY_KPI] — 首屏核心业绩成果（默认值："+¥2.8 亿 增量 ARR"）。最具代表性的可量化产品战绩
- [CURRENT_COMPANY] — 当前任职虚构企业（默认值："清账云"）。虚构 B2B SaaS 雇主名称
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/product-manager-case-study-resume（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/product-manager-case-study-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
