> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Spring Physics Time Blocker Calendar

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款为 [BRAND]（[WORKSPACE_NAME]）打造的、具有触感与精密仪器质感的时间块日历应用。在 1440x900 分辨率下打开即位于首屏之上，直接呈现一个实时、预填充的触感工作区（加载时绝不为空）：(1) 精密 56px 顶部仪器栏，包含几何网格标记 + [BRAND]、Day / 5-Day Week 视图分段切换器、Energy Mode 筛选胶囊（All / Deep Work / Collab / Admin / Recovery）、实时 Daily Focus Meter 胶囊（例如 '4.5h / 6h Deep Work · 75%'，带动态进度条）、Web Audio Detent Sound 开关（在首次用户手势后通过 Web Audio API 在 15 分钟吸附时合成细微的机械棘轮咔哒声、在任务完成时发出柔和提示音，零外部音频文件），以及 '+ Quick Block' 与 'Reset Demo' 操作；(2) 左侧 Task Inbox & Energy Balance Rail（桌面端 310px，390px 移动端为抽屉/标签页），带快速添加输入框和 7 个逼真的虚构未排程任务，显示预估时长（30m-90m）和能量标签——每个任务都可直接拖拽到任意时间段，或一键排程；另有一个紧凑的 Energy Allocation SVG 环形分解图；(3) 主交互式 Spring Time-Blocking Grid（07:00-20:00，以清晰的 15 分钟吸附增量呈现）：预填充逼真的每日/每周时间块（绝不引用真实日历年份——使用清晰的星期标签 Mon-Fri 和 'Today' 等相对标签），支持在空白时段上指针拖拽创建、指针拖拽重新定位时间块、拖动底边调整时长并实时显示吸附时间徽标、点击查看/编辑内联弹出框（标题、能量颜色、复选框完成、删除/退回收件箱），以及重叠时间块调整时的平滑弹簧回流过渡；(4) 所有时间块、收件箱条目、视图偏好和声音偏好均干净地持久化到 localStorage。

- 受众：知识工作者、独立创始人、设计师、工程师和深度工作实践者，他们正在寻找一款具有触感、令人愉悦的每日时间块日历。
- 目标：交付一款真正可用、触感令人满足的时间块日历，让每一次拖拽、15 分钟吸附、调整大小和任务放置都感觉清晰、响应迅速并立即持久化。
- 基调：触感、平静、精密工程——瑞士制表棘轮与专注深度工作的平静相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/instrument-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 使用原生 Web Audio API 实现 src/lib/detentAudio.ts，用于清脆的 15 分钟卡位滴答声、落下闷响和勾选提示音——零音频文件，仅在用户手势时激活，并带有清晰的顶栏静音开关。
  - 在 src/content.ts 中集中管理预置的工作日日程块、收件箱任务和 4 个颜色编码的能量类别；将所有变更干净地持久化到 localStorage。

## 变量
- [BRAND] — 时间块应用名称（默认："Cadence"）。虚构的触感日历品牌名
- [WORKSPACE_NAME] — 默认用户工作区标签（默认："Product Design Sprint"）。简短的工作区上下文标签
- [USER_NAME] — 默认个人资料名称（默认："Hannah Lin"）。虚构的创作者名
- [FOCUS_TARGET_HOURS] — 每日深度工作目标（默认："6.0"）。专注度计（Focus Meter）的数字目标小时数
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/spring-physics-time-blocker-calendar（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/spring-physics-time-blocker-calendar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
