> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器 AI 代码 IDE 工作室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一款令人惊叹、真正可用的 **零后端浏览器 AI 编程 IDE 与实时沙盒工作台**（产品名 `[IDE_NAME]`，工作区 `[WORKSPACE_NAME]`，AI 助手 `[AGENT_NAME]`），充分展现前沿前端软件架构实力。采用精密黑曜石开发者配色：深石墨外框（`#0D1017`）、浮层编辑器画布（`#111621`）、锐利细线面板边框（`#232A3A`）、柔白代码文字（`#E6EDF7`）、语法翡翠绿（`#38D39F`）、暖琥珀字符串色（`#F2B866`）、电光天蓝关键字色（`#64B5FF`）、绯红删减差异色（`#F06478`）以及新增差异翡翠淡底（`rgba(56,211,159,0.14)`）。采用 28+ 个模块化 TypeScript 文件架构：(1) **原汁原味的多窗格桌面级 IDE 外壳** —— 紧凑 38px 顶部标题栏（`[IDE_NAME]`、可切换 3 个真实启动项目 `nebula-canvas` / `pricing-kit` / `arcade-pong` 的工作区下拉菜单、居中可点击的「搜索 / 命令 ⌘K」指令栏、实时预览开关、4 套主题切换器「黑曜石板岩 / 暖白纸感 / 午夜北欧 / 森林墨韵」、「分享 #gift=」、「导出 PNG」）、44px 左侧活动栏（文件、搜索、Git Diff、设置）、可折叠 220px **文件资源管理器**（新建文件、切换文件、未保存圆点标记、文件类型图标）、**多标签代码编辑器**（内置真实自定义 JS/CSS/HTML/JSON 语法词法高亮层、同步滚动 textarea 编辑、行号、当前行高亮、实时 Canvas2D **代码小地图**、面包屑路径栏）以及底部 24px 状态栏（`main`、`UTF-8`、`TypeScript / JS`、`Ln/Col`、实时构建 `0 errors`）；(2) **真实沙盒实时预览 + 控制台日志管道** —— 右侧分屏通过实时 `iframe srcDoc` 合并运行当前工作区的 HTML + CSS + JS（150ms 防抖自动刷新 + 手动「运行」按钮 + 桌面/移动视图切换！），并拦截 iframe 内的 `console.log`/`error` 干净输出至底部终端；(3) **交互式 `[AGENT_NAME]` 面板 + 真实内联红绿块级 Diff 引擎** —— 右侧面板搭载流畅的 AI 编程智能体，为每个启动项目内置 4 项丰富的一键升级任务，并支持自定义提示词输入（智能匹配意图或生成真实 CSS/JS 补丁！）。点击任务后以流式方式展示逐步文件检视与推理过程，针对当前文件执行**真实逐行 Myers/LCS 差异比对**，在编辑器内部直接渲染**真实绿色（`+`）/ 红色（`-`）内联 Diff 区块，每块均附内联「接受 / 拒绝」按钮及顶部「全部接受」栏**，接受任意变更即刻更新代码并同步重塑右侧运行中的实时预览；(4) **交互式底部终端** —— 真实命令解析器（`help`、`ls`、`cat <file>`、`build`、`test`、`git status`、`git diff`、`theme <name>`、`clear`）+ 「控制台」与「问题」标签页、轻柔机械按键/完成提示音 Web Audio 开关、`#gift=` 压缩工作区快照 URL，以及 **2x IDE 展示图 PNG 导出**。

- 目标受众：软件工程师、AI 编程工具爱好者、开发者工具创始人，以及检验极致界面工程能力的前端架构师。
- 核心目标：交付一款 100% 真实、可编辑、可运行且具备原生级内联 Diff 修补能力的浏览器 AI IDE，体验媲美原生桌面工程工具。
- 视觉调性：锋利精密的开发者工艺：零冗余信息、利落的 JetBrains Mono 等宽排印、地道键盘优先快捷键与丝滑 60fps 响应。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 OFL 字体 @fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将 28+ 个模块化 TypeScript 文件系统拆分于 src/ide/（starterProjects.ts 3 个真正丰富可运行的 HTML/CSS/JS 启动应用——默认「交互式粒子星云」带绚丽发光 Canvas 粒子，让实时预览在首屏即刻惊艳；tokenizer.ts 真实 HTML/CSS/JS 语法高亮器；diffEngine.ts 真实 LCS 逐行差异比对与区块修补引擎；agentRecipes.ts 多文件 AI 智能体真实代码升级配方 + 智能自定义提示词补丁器；sandboxCompiler.ts 带安全控制台桥接的 srcDoc 打包器；terminalRunner.ts 虚拟 Shell 命令执行器；themes.ts 4 套高对比度 IDE 配色主题）、src/audio/（ideAudio.ts 轻柔按键/完成提示音）、src/store/（ideStore.ts 含 #gift= URL 编解码）、src/exporters/（exportIdeShot.ts 2x 展示图 PNG 导出），以及 src/components/（TitleBar.tsx、ActivityBar.tsx、FileExplorer.tsx、SearchPanel.tsx、GitDiffPanel.tsx、CodeEditor.tsx、InlineDiffView.tsx、MinimapCanvas.tsx、LivePreviewPane.tsx、AgentPanel.tsx、TerminalPanel.tsx、CommandPalette.tsx、StatusBar.tsx）。
  - 默认以「黑曜石板岩」主题载入 `nebula-canvas` 项目，编辑器打开带语法高亮的 `src/nebula.js` 并直接呈现一处**待接受/拒绝的 AI 智能体内联红绿 Diff 区块**，**实时预览窗格中正流畅运行着璀璨发光的粒子星云动画**，右侧展开智能体面板，底部紧凑终端显示清晰的绿色 `build: 0 errors` 状态——确保桌面端首屏第一帧即刻释放巅峰级 AI IDE 工程震撼力！在 390x844 移动端整洁折叠为底部切换的「文件 / 代码 / 预览 / 智能体」标签页。
  - 确保零真实 IDE 商标（严禁出现 VS Code、Cursor、Codex、GitHub）、零日历年份、零控制台报错、零 `<a href='./'>` 链接。

## 变量
- [IDE_NAME] — IDE 产品名称（默认值：「迅码 IDE」）。虚构的旗舰浏览器 AI IDE 品牌
- [WORKSPACE_NAME] — 当前工作区名称（默认值：「nebula-canvas」）。显示在标题栏与资源管理器中的工作区目录名
- [AGENT_NAME] — AI 智能体名称（默认值：「迅码智能体」）。内置 AI 差异编排助手的称呼
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/browser-ai-code-ide-studio 的小字「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案按上述默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片；布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-ai-code-ide-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
