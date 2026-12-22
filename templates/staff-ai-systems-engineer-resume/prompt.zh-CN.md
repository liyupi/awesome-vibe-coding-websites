> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 资深 AI 系统工程师简历

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一份瑞士编辑风双模式在线简历与单页 ATS 打印版 PDF，专为常驻 [LOCATION] 的 [ROLE] [NAME]（[EMAIL]、[HANDLE]）打造。将交互式「岗位侧重筛选器」与可点击展开的「系统架构深度剖析抽屉」与一尘不染的单页 `@media print` ATS 打印排版完美融合。

- 目标受众：AI 实验室工程总监、资深技术猎头、招聘首席分布式系统负责人的 CTO，以及寻求顶级个人简历模板的工程师。
- 核心目标：在招聘官 6 秒初筛内即刻传达 Staff/Principal 级系统架构掌控力——以量化延迟、吞吐与成本证明说话，零多余装饰，点击即见架构深度，并可完美导出单页 PDF。
- 整体调性：瑞士档案专著风——笃定克制的排版秩序、扎实的系统性能指标、零空洞流行词。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（严禁使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/instrument-serif (400)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 src/index.css 中编写专用 `@media print` 样式表，打印时自动隐藏顶部交互控制栏、抽屉和筛选条，将纸张页边距精准重置为 0.45in，确保输出锐利且可被 ATS 无障碍解析的单页 Letter/A4 简历排版。

## 变量
- [NAME] — 工程师全名（默认值：「陈知远」）。虚构候选人全名
- [ROLE] — 核心工程头衔（默认值：「资深 AI 系统与分布式推理工程师」）。主职位副标题
- [LOCATION] — 所在城市与办公方式（默认值：「旧金山 · 支持远程」）。候选人所在地信息行
- [EMAIL] — 联系邮箱地址（默认值：「zhiyuan@chensystems.dev」）。用于一键复制邮箱操作及打印版页眉
- [HANDLE] — 代码主页或个人域名（默认值：「github.com/zchen-kernels」）。展示于联系信息栏
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/staff-ai-systems-engineer-resume（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/staff-ai-systems-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
