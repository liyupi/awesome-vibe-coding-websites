> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 物理手势任务工作台

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
打造一款名为 [BRAND]、面向 [WORKSPACE_OWNER] 的物理手势驱动个人任务与专注工作台（当前冲刺「[FOCUS_SPRINT]」，每日目标「[DAILY_GOAL]」）。核心特性包括：弹簧动画驱动的指针拖拽任务排序、向右滑动/弹弓拉动完成手势并配有清脆的程序化 Web Audio 微音效（点击后按需激活，顶栏常驻静音开关）、富有刻度阻尼触感的优先级旋钮滑块（P1/P2/P3）、今日 / 即将到来 / 某日 / 已归档四大视图、完整的 ⌘K 快速记录命令面板、带实时 SVG 每日动能环的 25 分钟深度专注计时器，以及日光/暗夜主题切换——内置 8 条逼真虚构示例任务并持久化存储于 localStorage。

- 目标受众：打造高触感效率工具与丰富手势 Web 应用的产品设计师、工程师、创始人与创意技术开发者。
- 核心目标：展现克制的弹簧物理、直觉化物理手势与精妙 Web Audio 声音反馈如何将日常任务工具升华为令人难忘的产品体验。
- 整体调性：沉静工作室工艺、精密触感、愉悦而无干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化：
  - 在 Vite 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 创建零外部依赖的 Web Audio 微音效模块（src/soundEngine.ts），合成优先级刻度旋钮与排序落位时的柔和木质棘轮轻响、弹弓拉动时的细腻张力咔嗒声，以及完成任务时清澈温暖的双音和声叮咚——仅在首次用户点击时懒初始化，静音时严格无声。
  - 在 src/content.ts 中存储分布于「今日」、「即将到来」和「某日」的 8 条逼真预置任务及冲刺元数据，并将全部新增、重排、完成状态、主题与静音开关持久化至 localStorage。

## 变量
- [BRAND] — 工作台应用名称（默认：「触觉清单」）。虚构的高触感任务工作台名称
- [WORKSPACE_OWNER] — 工作台所有者姓名（默认：「林澈」）。虚构的设计师/工程师用户姓名
- [FOCUS_SPRINT] — 当前冲刺项目标签（默认：「设计系统 Q3」）。简短的活跃项目标签
- [DAILY_GOAL] — 每日完成目标（默认：「5 项任务」）。每日动能环的目标完成数
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/physics-gesture-task-workspace 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持原规范。
将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/physics-gesture-task-workspace?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
