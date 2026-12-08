> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 资深 AI 系统工程师简历

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [NAME]（[ROLE]，常驻 [LOCATION]，联系邮箱 [EMAIL]，账号 [HANDLE]）打造一份瑞士编辑风格的双模式网页简历，以及一份单页 ATS 打印 PDF。它把可交互的角色侧重筛选器（Role-Emphasis Filter）与可点击的系统架构深度剖析抽屉（System Architecture Deep-Dive Drawers）结合起来，并配以无瑕的单页 `@media print` ATS 布局。

- 目标受众：AI 实验室的工程总监、资深技术招聘官、正在招聘首席分布式系统负责人的 CTO，以及寻找顶级简历模板的工程师。
- 目标：在招聘官扫读的 6 秒内，立刻传递出 Staff/Principal 级别的系统掌控力——清晰可量化的延迟/吞吐/成本证据、零装饰性杂讯、点击即得的架构深度，以及完美无瑕的单页 PDF 导出。
- 语调：瑞士档案专著风格——自信的排版克制、具体的系统指标、零流行词空话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 `@media print` 样式表，隐藏交互式顶部控件、抽屉和筛选栏，将纸张边距干净地重置为 0.45in，并保证锐利清晰的 1 页 ATS 可解析 Letter/A4 打印布局。

## 变量
- [NAME] — 工程师全名（默认："Daniel Chen"）。虚构的候选人全名
- [ROLE] — 头条工程职位（默认："Staff AI Systems & Distributed Inference Engineer"）。主要角色副标题
- [LOCATION] — 城市和工作地点（默认："San Francisco · Open to Remote"）。候选人位置行
- [EMAIL] — 联系邮箱地址（默认："daniel@chensystems.dev"）。用于复制邮件操作和打印页眉
- [HANDLE] — 代码资料 / 个人域名（默认："github.com/dchen-kernels"）。显示在联系栏中
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/staff-ai-systems-engineer-resume（默认：是；删除此行以移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块键控，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/staff-ai-systems-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
