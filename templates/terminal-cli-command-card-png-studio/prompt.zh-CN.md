> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 终端 CLI 命令卡片 PNG 工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个离线的 2x PNG/SVG 美学终端窗口与 CLI 命令输出图形设计器，面向 [BRAND]（'[BADGE_NOTE]'，起始窗口 '[WINDOW_TITLE]'，起始命令 '[DEFAULT_CMD]'）。可在 6 个主题下渲染锐利的等宽 CLI 演示，并在本地导出 2x Retina PNG、1x PNG 和干净的 SVG。

- 受众：CLI 工具开发者、开源维护者、开发者关系倡导者、技术博主，以及基础设施初创公司创始人。
- 目标：在 20 秒内离线将枯燥的原始终端截图转化为清晰、排版均衡的发布视觉素材——包含语义化 ANSI 语法配色、边框留白，以及精确的 2x Retina PNG/SVG 导出。
- 基调：日光下的瑞士开发者工艺——清晰的制图工作区框架，承载丰富、易读的高对比度终端窗口。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 通过确定性的纯 Canvas + 纯 SVG 双渲染器渲染导出的终端图形，使 2x Retina PNG、1x PNG 和独立 SVG 在离线状态下与实时绘图舞台（drafting stage）逐像素一致。

## 变量
- [BRAND] — 终端演示工作室名称（默认：“ShellFrame”）。虚构的开发工具图形工作室名称
- [DEFAULT_CMD] — 起始 CLI 命令行（默认：“npx forge-cli ship --prod --verify-edge”）。终端内渲染的初始命令行
- [WINDOW_TITLE] — 起始终端标题栏标签（默认：“zsh — core-runtime”）。窗口栏标题文本
- [BADGE_NOTE] — 页眉中的工作室规格胶囊标签（默认：“OFFLINE 2X PNG · VECTOR SVG”）。工作室工具栏中显示的技术徽章
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/terminal-cli-command-card-png-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/terminal-cli-command-card-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
