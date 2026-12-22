> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 求职追踪与简历定制应用

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分请保持不变。

## 简介
一款实用、高频使用的个人求职 CRM 与实时 ATS 简历定制工作台，服务于 [BRAND]（求职者：[CANDIDATE_NAME]）。在 1440x900 视口首屏即刻呈现内容充实、预置完整的求职工作区（加载时绝不空白）：（1）精密的 56px 顶部导航栏（在 @media print 打印模式下自动隐藏）：公文包对勾徽标 + [BRAND]、3 个核心模式标签（「投递看板」/「JD 关键词定制」/「可打印 ATS 简历」）、实时投递 KPI 胶囊（「8 个进行中 · 3 场面试 · 84% 平均匹配度」）、「+ 新增岗位」弹窗按钮以及「打印定制 PDF」主按钮（`window.print()`）；（2）投递看板视图：4 大阶段列（意向清单 / 已投递 / 面试中 / 已获 Offer），预置 8 条逼真的虚构投递记录（例如：高级前端工程师 @ 北极电网、资深产品工程师 @ 脉动支付、设计系统负责人 @ 织艺工坊、平台架构师 @ 隼云科技——严禁出现真实雇主名称与具体日历年份），每张卡片展示薪资区间、实时 ATS 匹配度 % 徽标、下一步行动标签、一键推进阶段按钮，并支持点击打开岗位详情抽屉（完整 JD 文本、面试准备清单、个人备注以及「为此岗位定制简历」快捷入口）；（3）实时 JD 关键词匹配分析与经历要点定制视图：分屏工作区，左侧展示当前岗位已粘贴/可编辑的职位描述（配备即时自定义粘贴文本框！），右侧运行纯客户端关键词提取算法，将 JD 术语与 [CANDIDATE_NAME] 的主简历经历要点逐项比对——展示动态 SVG 匹配得分环（0-100%）、绿色已匹配关键词标签、琥珀色缺失关键词标签，以及用于勾选/置顶与岗位高度相关经历要点的交互式复选框，实时写入定制简历；（4）可打印 ATS 简历预览视图：动态渲染 [CANDIDATE_NAME] 的定制版简历，完整呈现全部已置顶的经历要点与高亮技能，由严格的 @media print A4/US Letter 纯黑字白底 CSS 支撑，点击「打印 / 保存 PDF」即可输出整洁的单页 ATS 简历。全部投递记录、面试清单、自定义 JD 与经历要点勾选状态均可靠持久化至 localStorage。

- 目标受众：正在积极求职的候选人、软件工程师、产品经理，以及管理多条投递线并按岗位精细定制 ATS 简历的职业教练。
- 核心目标：打造一款不可或缺、零后端的求职工作台，将看板进度追踪、实时 JD 关键词缺口分析与可打印的定制 ATS 简历无缝融合。
- 视觉与语气：专注、赋能、结构清晰、一目了然——从容推进求职节奏。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 实现 src/lib/atsMatcher.ts，从任意粘贴的职位描述（JD）中提取领域与技术关键词，对照候选人当前启用的简历经历要点实时计算匹配率 %、已匹配标签与缺失技能缺口。
  - 在 src/index.css 中编写严格的 @media print 样式，隐藏顶部导航栏、看板界面与侧边抽屉，确保打印时仅输出干净纯白的单页 ATS 定制简历。
  - 将初始投递记录、候选人主简历数据与面试准备清单集中存放在 src/content.ts，并将用户所有编辑持久化到 localStorage。

## 变量
- [BRAND] — 求职工作台名称（默认：「职途领航」）。虚构求职追踪与简历定制应用名称
- [CANDIDATE_NAME] — 默认求职者姓名（默认：「林舒瑶」）。虚构候选人全名
- [TARGET_ROLE] — 目标职位名称（默认：「资深产品工程师」）。目标岗位标题
- [CANDIDATE_EMAIL] — 候选人简历邮箱（默认：「shuyao@lin-dev.example」）。展示在定制简历上的虚构邮箱
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/job-search-tracker-resume-tailor-app（默认：yes；删除本行即可移除）

「页面与区块」中的文案均围绕默认值撰写。如果你的变量值不同，请按相同的篇幅、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/job-search-tracker-resume-tailor-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
