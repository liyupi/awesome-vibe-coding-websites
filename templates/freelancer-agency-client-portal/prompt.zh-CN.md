> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自由职业者与创意机构客户门户

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
为立足于 [CITY] 的 [STUDIO_ROLE] [BRAND] 打造的完整客户交付门户 Web 应用，预置面向 [CLIENT_A] 与 [CLIENT_B] 的两个进行中项目。应用涵盖项目切换器、里程碑进度总览、带可点击编号批注图钉及「批准交付 / 请求修改」状态的视觉交付物审阅屏、共享文件库、带可打印账单弹窗的账单明细表、主题化项目消息流，以及基于 localStorage 持久化的深浅色主题切换。

- 目标受众：自由职业者、精品设计/研发机构及其付费客户，用于协同跟进项目里程碑、设计审阅、文件交付与账单结算。
- 目标：为客户提供一座沉静有序、值得信赖的一站式工作台，轻松审阅交付物、定点标注反馈、下载文件并核对账单。
- 语气与氛围：清晰明了、可靠稳健、条理分明、从容冷静且具备专业客户交付质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 配置 Tailwind darkMode: 'class' 并结合 localStorage 持久化（默认浅色模式，确保客户阅读清晰通透）。
  - 将两个预置客户项目（[CLIENT_A] 与 [CLIENT_B]）的里程碑、交付物、图钉审阅批注、文件、账单与消息集中维护在 src/content.ts 中，所有交互变更均持久化至带版本号的 localStorage 键，并提供「重置演示数据」操作。
  - 编写干净的 @media print 样式规则，确保在任意账单弹窗中点击「打印 / 保存 PDF」时，仅在白纸上输出排版利落的正式账单页面。

## 变量
- [BRAND] — 工作室或机构名称（默认值："素笺工坊"）。虚构工作室或自由职业者品牌
- [STUDIO_ROLE] — 工作室主营方向（默认值："产品设计与前端工程工作室"）。简短服务定位描述
- [CLIENT_A] — 首个客户项目名称（默认值："港湾航运物流"）。第一家预置客户企业
- [CLIENT_B] — 第二个客户项目名称（默认值："夏至植物实验室"）。第二家预置客户企业
- [CITY] — 工作室所在城市（默认值："杭州，浙江"）。印于账单上的工作室地址城市
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/freelancer-agency-client-portal（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/freelancer-agency-client-portal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
