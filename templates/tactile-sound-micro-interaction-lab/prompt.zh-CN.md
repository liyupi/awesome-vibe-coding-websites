> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感声音微交互实验室

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范保持不变。

## 简介
为坐标 [LAB_CITY] 的虚构交互工艺实验室 [BRAND] 打造一座工业仪器级的触感微交互与 Web Audio UI 拟音工作台。整体风格宛如精密机加工铝制工作室仪器，采用哑光阳极象牙白（#EFECE6）、内凹仪器托盘石色（#E4E0D7）、机加工黑曜石板（#1A1C1F）、信号工业橙（#E65127）与状态指示祖母绿（#1E8E5A），搭配 Space Grotesk + DM Sans + JetBrains Mono 精密排版。在 1440x900 桌面端首屏即刻展开一座实时可把玩的硬件交互工作台：(1) **吸顶 64px 仪器控制顶栏**：呈现 [BRAND] 几何开关徽标、分类筛选胶囊（全部 16 项 / 开关与段落感 / 旋钮与推子 / 动效与卡片 / 反馈与光环）、声学材质配置切换器（机械黄铜 / 温润陶瓷 / 录音棚玻璃）、实时迷你 Web Audio Canvas 示波器波形条、主音量控制、醒目的声音开/关总开关（严格在首次用户手势后解锁，零外部音频文件）以及持久化于 `localStorage` 的收藏夹计数器；(2) **16 件真正可交互的物理感 UI 标本**，排布于利落的蚀刻风桌面 4 列网格（平板 2 列、移动端 1 列）——每张标本卡均展示序号编码（01–16）、组件名称、现场可把玩的物理交互微件（01 重型机械拨动开关、02 阻尼配重频率旋钮支持拖拽与滚轮刻度、03 弹簧物理分段胶囊、04 深键程机械键帽按钮、05 吸附刻度推子、06 长按确认进度环、07 磁吸排斥/吸引靶点、08 触感步进计数器、09 变形状态灵动岛、10 惯性可拖拽卡片叠、11 双态机械锁扣、12 声学复制剪贴板徽章、13 触感星级风铃评分、14 分段式 LED 电平表触发器、15 拉绳台灯开关、16 多档位径向模式选择器）、收藏星标及「检视代码」按钮；(3) **侧滑声学与弹簧代码检查器抽屉**：让工程师实时调校弹簧刚度（Stiffness）/阻尼（Damping）以及 Web Audio 合成频率（Hz）与衰减（ms），一键试听测试脉冲，并一键复制整洁独立的 React + Web Audio TypeScript 代码片段（附带复制确认反馈）；(4) **紧凑型声学工程笔记与工作台页脚**（展示 [LAB_EMAIL]，零具体日期/年份）。

- 目标受众：设计工程师、前端开发者、UI/UX 设计师以及致力于构建富有物理触感与即时反馈界面的创意编程者。
- 目标：提供一座令人欲罢不能却又极具实用价值的 UI 工艺实验室，让工程师亲手感受弹簧物理手感、试听纯代码 Web Audio 拟音，并将生产级代码片段直接复制进自己的项目。
- 语气与格调：富于触感、精密严谨、物理真实、含蓄有趣——工业工作室仪器美学与现代前端工程匠心的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/audio/synth.ts` 中纯粹使用 Web Audio API（`OscillatorNode`、`BiquadFilterNode`、`GainNode` 与驱动实时示波器 Canvas 的 `AnalyserNode`）构建合成引擎，在用户首次点击或按键时惰性初始化，零 `.mp3`/`.wav` 资源文件。
  - 将全部 16 件标本定义、默认声学参数与可复制 React/Web Audio 代码片段集中收拢于 `src/content.ts`，并将收藏记录与音频设置持久化至 `localStorage`。

## 变量
- [BRAND] — 交互实验室名称（默认：「阻尼实验室」）。虚构的触感 UI 与微交互实验室名称
- [LAB_CITY] — 工作室所在坐标（默认：「哥本哈根 · 硬件交互 UI」）。虚构实验室地点描述
- [HERO_TAGLINE] — 紧凑工作台副标题（默认：「16 款纯代码打造的弹簧物理与 Web Audio 触感交互仪器。」）。顶栏下方 8-12 词精炼副标题
- [DEFAULT_PROFILE] — 默认声学材质方案（默认：「机械黄铜」）。初始 Web Audio 拟音材质配置
- [LAB_EMAIL] — 实验室联络邮箱（默认：「craft@detentlab.example」）。紧凑页脚中的虚构联络邮箱
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/tactile-sound-micro-interaction-lab（默认：是；删除此行即可移除）

「页面与区块」下的文案按上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
将所有文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tactile-sound-micro-interaction-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
