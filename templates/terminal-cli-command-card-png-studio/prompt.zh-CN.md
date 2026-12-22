> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 终端 CLI 命令卡片 PNG 工作室

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（「[BADGE_NOTE]」，初始窗口「[WINDOW_TITLE]」，初始命令「[DEFAULT_CMD]」）打造的一款离线 2x PNG/SVG 高颜值终端窗口与 CLI 命令输出视觉卡片设计工具。可在 6 套主题下渲染锐利清晰的等宽 CLI 演示图，并在本地导出 2x Retina PNG、1x PNG 与纯净 SVG。

- 目标受众：CLI 工具作者、开源维护者、开发者布道师、技术博主以及基础设施初创公司创始人。
- 核心目标：20 秒内离线将枯燥的原生终端截图转化为排版均衡、画质锐利的发布级视觉卡片——完整支持语义化 ANSI 语法高亮、外框留白以及精确的 2x Retina PNG/SVG 导出。
- 视觉基调：日光瑞士风开发者工艺——清爽利落的制图工作台，衬托丰富、清晰、高对比度的终端窗口。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 通过确定性的纯 Canvas + 纯 SVG 双引擎渲染导出的终端图形，使离线导出的 2x Retina PNG、1x PNG 与独立 SVG 与实时制图画板逐像素完全一致。

## 变量
- [BRAND] — 终端演示工作室名称（默认：「壳帧工坊」）。原创开发者工具图形工作室名称
- [DEFAULT_CMD] — 初始 CLI 命令行（默认：「npx forge-cli ship --prod --verify-edge」）。终端内默认渲染的起始命令行
- [WINDOW_TITLE] — 初始终端标题栏文案（默认：「zsh — core-runtime」）。窗口顶栏标题文本
- [BADGE_NOTE] — 顶栏规格徽章文案（默认：「离线 2X PNG · 矢量 SVG」）。工作室工具栏展示的技术规格徽章
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/terminal-cli-command-card-png-studio（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/terminal-cli-command-card-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
