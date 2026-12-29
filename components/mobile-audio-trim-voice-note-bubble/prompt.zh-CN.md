> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端语音波形与音频裁剪气泡

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立零装饰（zero-chrome）移动端聊天语音条波形播放器与音频裁剪气泡组件，居中陈列于清亮磨砂日光画布（#F5F7FA）。在无虚假手机边框与无外层页面装饰的利落半透明磨砂玻璃消息气泡内，集成可点击拖拽擦洗的 44 根语音节奏波形柱、可选可拖拽起止裁剪手柄、弹簧形变播放/暂停按钮、1x / 1.5x / 2x 播放倍速循环胶囊、随波形高度动态调制的手势解锁 Web Audio 柔声节奏预览、同步逐句转写预览以及实时已播/总时长计时器。

- 目标受众：打造触感语音消息播放器、波形进度擦洗器与音频片段裁剪气泡的移动端产品设计师、即时通讯与协作工作区前端工程师及设计系统架构师。
- 核心目标：在纯净 #F5F7FA 舞台居中呈现单一博物馆级磨砂日光玻璃移动端语音波形与裁剪气泡组件，页面加载即处于标志性已播进度态，兼具高亮波形条、实时时长计时、顺滑擦洗、倍速切换、可选裁剪手柄、Web Audio 音频合成与一键 TSX/CSS 代码导出。
- 语气风格：磨砂日光玻璃质感、沉静工作空间澄明秩序、精密音频器物触感，温和而克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（[BRAND]、[SENDER_NAME]、[CHANNEL_LABEL]、[NOTE_CAPTION]、[ACCENT_HEX]）、三段真实语音留言预设（每段含 44 根 0.14 至 1.0 间确定性说话节奏柱高、`totalDurationSec`、`defaultStartProgress` 与 4–5 条时间同步转写短句）、气泡视觉样式（磨砂接收态、钴蓝发送态、静谧极简态）、日光强调色板、播放倍速选项（`[1, 1.5, 2]`）以及可直接复制的 TSX/CSS 代码片段集中维护在 `src/content.ts`。
  - 在 `src/lib/sound.ts` 中构建严格在用户手势后解锁的程序化 Web Audio API 音频合成器：处于播放且未静音状态时，输出柔和温暖的语音节奏和声包络（随当前波形柱振幅与播放倍速实时调制的低通滤波三角波/正弦波共振脉冲），并在拖拽擦洗波形、调整裁剪手柄或切换倍速时发出细腻轻触刻度声。
  - 按清晰模块拆分组件：`src/components/VoiceNoteBubble.tsx`（磨砂玻璃气泡外壳、几何字母头像、发言人/频道微标头、裁剪开关胶囊、形变播放/暂停按钮、1x/1.5x/2x 倍速循环胶囊、实时等宽已播/总时长计时器、音调预览静音开关以及可折叠同步转写预览）、`src/components/WaveformScrubber.tsx`（支持指针捕获点击/拖拽擦洗的 44 根波形条、悬浮擦洗时间戳气泡、当前播放柱弹簧脉动以及限定播放区间的可拖拽起止裁剪手柄），以及 `src/components/StageControls.tsx`（严格固定于 `fixed bottom-4 right-4` 且带强制 `data-vf-stage-chrome` 属性的悬浮 Controls & Code 胶囊）。

## 变量
- [BRAND] — 虚构工作区即时通讯品牌名（默认：「桤木轻语」）。克制融入气泡元信息的虚构沉静工作区通讯应用名称。
- [SENDER_NAME] — 虚构语音留言发言人姓名（默认：「陈诺然」）。展示在几何字母徽标头像旁的虚构团队成员姓名。
- [CHANNEL_LABEL] — 工作区频道或留言类型标签（默认：「产品设计 · 语音备忘」）。简洁的工作区语境副标（严禁包含公历日期或具体钟点）。
- [NOTE_CAPTION] — 语音留言简短主题摘要（默认：「已调整卡片间距与磨砂边框规格」）。展示于气泡摘要区的凝练 5–8 词主题句。
- [ACCENT_HEX] — 已播波形主强调色 HEX（默认：「#2563EB」）。用于圆形播放/暂停按钮、已播放高亮波形条与激活裁剪手柄的日光钴蓝色。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-audio-trim-voice-note-bubble（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-audio-trim-voice-note-bubble?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
