> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感声音微交互实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [BRAND] 的工业仪器触感微交互与 Web Audio UI 声音设计工作台，[BRAND] 是位于 [LAB_CITY] 的一家虚构交互工艺实验室。风格如同机加工铝制录音室仪器，采用哑光阳极氧化象牙白（#EFECE6）、凹陷托盘石色（#E4E0D7）、机加工黑曜石色（#1A1C1F）、信号工业橙（#E65127）与指示翡翠绿（#1E8E5A），并搭配 Space Grotesk + DM Sans + JetBrains Mono 的精密字体。在 1440x900 下首屏即刻呈现为一座实时交互硬件工作台：(1) 粘性 64px 仪器页头（Instrument Header），包含 [BRAND] 几何开关徽标、分类筛选胶囊（All 16 / Switches & Detents / Knobs & Faders / Motion & Cards / Feedback & Rings）、声学材料配置切换器（Mechanical Brass / Soft Ceramic / Studio Glass）、实时迷你 Web Audio Canvas 示波器波形条、主音量控制、醒目的 Sound On/Off 开关（严格在首次用户手势时解锁，零外部音频文件），以及已保存收藏计数器（持久化于 localStorage）；(2) 16 个真正的交互式物理 UI 样本，排列在清晰镌刻的 4 列桌面网格中（平板 2 列，移动端 1 列）——每张样本卡片显示其序列码（01–16）、组件名称、实时交互物理控件（01 Heavy Mechanical Toggle、02 Weighted Rotary Frequency Dial 带拖拽/滚轮棘轮、03 Spring-Physics Segmented Pill、04 Deep-Travel Keycap Push Button、05 Snap-Detent Range Fader、06 Press-and-Hold Confirm Ring、07 Magnetic Repel/Attract Target、08 Tactile Stepper Counter、09 Morphing Status Island、10 Inertia Draggable Card Stack、11 Dual-State Lock Latch、12 Acoustic Copy-to-Clipboard Badge、13 Tactile Star Rating Chime、14 Segmented LED VU Meter Trigger、15 Pull-Cord Lamp Switch、16 Multi-Tick Radial Mode Selector）、书签星标，以及“Inspect Code”触发器；(3) 滑入式声学与弹簧代码检查器抽屉（Slide-Over Acoustic & Spring Code Inspector Drawer），让工程师实时调节弹簧刚度/阻尼（Stiffness/Damping）以及 Web Audio 合成频率（Hz）与衰减（ms），触发测试脉冲，并复制干净、自包含的 React + Web Audio TypeScript 代码片段，带一键确认；(4) 紧凑的声学工程笔记与桌面页脚（[LAB_EMAIL]，零日期/年份）。

- 受众：设计工程师、前端开发者、UI/UX 设计师，以及构建触感响应式界面的创意编码者。
- 目标：提供一个令人难以抗拒地好玩又立即可用的 UI 工艺实验室，让工程师能感受弹簧物理、试听纯代码 Web Audio 拟音，并将生产级代码片段直接复制到自己的应用中。
- 语气：触感、精确、物理、安静俏皮——工业录音室仪器遇上现代前端工艺。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 配置（Setup）：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）以及 @fontsource/jetbrains-mono（400、500）。
  - 严格使用 Web Audio API（OscillatorNode、BiquadFilterNode、GainNode、AnalyserNode 为实时示波器 Canvas 提供数据）构建 src/audio/synth.ts，在首次用户点击/按键时惰性初始化，零 .mp3/.wav 资源。
  - 将所有 16 个样本定义、默认声学参数和可复制的 React/Web Audio 代码片段集中到 src/content.ts；将收藏和音频设置持久化到 localStorage。

## 变量
- [BRAND] — 交互实验室名称（默认：“Detent Lab”）。虚构的触感 UI 与微交互实验室名称
- [LAB_CITY] — 工作室位置（默认：“Copenhagen · Hardware UI”）。虚构的实验室位置描述
- [HERO_TAGLINE] — 紧凑工作台副标题（默认：“16 spring-physics & Web Audio UI instruments built purely in code.”）。页眉下方 8-12 词的简洁副标题
- [DEFAULT_PROFILE] — 默认声学配置（默认：“Mechanical Brass”）。初始 Web Audio 拟音材质配置
- [LAB_EMAIL] — 实验室联系邮箱（默认：“craft@detentlab.example”）。紧凑页脚中的虚构联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/tactile-sound-micro-interaction-lab（默认：是；删除此行即可移除）

Pages & Sections 下的文案按默认值撰写。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tactile-sound-micro-interaction-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
