> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 工程副总裁高管简历

严格按照以下说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为常驻 [LOCATION] 的 [ROLE] [NAME]（[EMAIL]、[HANDLE]）打造一份高管编辑风双模式在线档案与单页 ATS 可打印 PDF 简历。将交互式战略视角筛选器、可点击展开的高管案例抽屉，与无瑕的单页 `@media print` ATS PDF 打印版式融为一体。

- 目标受众：B–D 轮科技公司 CEO、高管猎头合伙人、风投董事，以及正准备竞聘 VP/CTO 职位的工程高管。
- 核心目标：无论在线阅览还是打印为利落的单页董事会级 PDF，都能在 10 秒内清晰传递从容的高管格局、组织扩张战绩、损益（P&L）掌控力与企业级高可用工程造诣。
- 语气风格：高管档案专著质感——沉稳的编辑级衬线权威感、量化的组织规模与 ARR 业绩、零空洞流行词。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中编写专用的 `@media print` 样式表，隐藏顶部交互控件、视角筛选胶囊与抽屉，输出利落的单页 Letter/A4 ATS 高管简历。

## 变量
- [NAME] — 高管全名（默认：「林致远」）。虚构的高管候选人姓名
- [ROLE] — 高管头衔与专注领域（默认：「工程副总裁 · 大规模 B2B 基础设施」）。主领导力标题
- [LOCATION] — 所在城市与差旅/分布式协作说明（默认：「旧金山 / 上海 · 全球分布式研发组织」）。候选人地点行
- [EMAIL] — 高管联系邮箱（默认：「zhiyuan@lindholm.exec」）。用于一键复制邮箱操作与打印版页眉
- [HANDLE] — 专栏或顾问站点地址（默认：「lindholm.exec/principles」）。显示在联系栏中
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/vp-of-engineering-executive-resume（默认：开启；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与视觉内容。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/vp-of-engineering-executive-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
