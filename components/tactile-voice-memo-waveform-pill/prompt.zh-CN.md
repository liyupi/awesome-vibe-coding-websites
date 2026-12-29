> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹极白摄影棚画布（#FFFFFF），在声波胶囊下方映出通透柔和的光学玻璃折射光晕。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。
- **组件即拿即用**：将单品组件完整封装为独立可导出模块，确保开发者和 AI 编程工具可直接粘贴复用，无需拆解任何外围展示脚手架。

---

# 拟物触感语音备忘录波形胶囊

请严格按照以下规范构建该网站。将所有 `[VARIABLES]` 替换为你自己的值；其余设计、布局、交互与技术细节保持原样。

## 简介
为 [BRAND] 打造的博物馆级独立原子 UI 组件工作室，聚焦于一个尺寸舒展、居中呈现且首屏立即可播放、可拖拽搓动的 48 柱「拟物触感语音备忘录波形胶囊」（Tactile Voice Memo Waveform Pill），预置来自 [SPEAKER_NAME] 的语音条（[MEMO_TITLE]，时长 [MEMO_DURATION]）。核心特性包括：48 根动态声学柱体的点击跳转与指针拖拽搓动、弹簧形变的播放/暂停图标按钮、支持 `1x`/`1.5x`/`2x` 循环切换的倍速胶囊、手势触发的纯 Web Audio API 温暖旋律人声和弦垫预览与拟物微机械点击音、覆盖静谧精致工作室舞台的唯一统一 Glass（微光玻璃）/ Obsidian（黑曜石）/ Paper（纸感）主题切换器、实时波形属性控制栏，以及底部滑出的可复制 React + Tailwind v4 TSX 代码抽屉。

- 目标受众：需要在 React 应用中集成高质感触感语音条胶囊的前端工程师、设计工程师、即时通讯产品团队与语音 AI 交互团队。
- 核心目标：将 48 柱语音备忘录波形胶囊置于首屏视觉中央，让访客立即点击播放聆听温暖的程序化 Web Audio 人声和弦预览、丝滑拖拽搓动全部 48 根波形柱、循环切换 `1x`/`1.5x`/`2x` 倍速、切换 Glass / Obsidian / Paper 三大质感主题，并一键复制自包含的 React TSX 代码。
- 视觉调性：精密拟物声学硬件工艺——温润珊瑚朱砂能量点亮丝绒玻璃、阳极氧化黑曜石与档案级暖纸表面，静谧、锐利、零杂讯。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, minify: 'esbuild' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），确保所有字体均本地自托管打包、零外部请求。
  - 在 `src/index.css` 中配置 Tailwind CSS v4 `@import "tailwindcss";`、字体变量令牌、静谧的 Glass/Obsidian/Paper 光学表面变量、`tabular-nums` 等宽数字规则、在触控设备上隐藏快捷键提示的 `.kbd-chip` 规则（`@media (hover: none), (pointer: coarse) { .kbd-chip { display: none !important; } }`），以及 `prefers-reduced-motion` 降级覆盖。
  - 将项目清晰组织为 20 个模块化 TypeScript 与 React 文件：`src/main.tsx`、`src/App.tsx`、`src/index.css`、`src/content.ts`、`src/types/memo.ts`、`src/data/memos.ts`、`src/data/themes.ts`、`src/lib/waveform.ts`、`src/lib/audioSynth.ts`、`src/lib/codeGenerator.ts`、`src/lib/syntaxHighlight.ts`、`src/hooks/useVoiceMemoPlayer.ts`、`src/hooks/useReducedMotion.ts`、`src/components/StudioHeader.tsx`、`src/components/StudioBackdrop.tsx`、`src/components/VoiceMemoPill.tsx`、`src/components/WaveformScrubber.tsx`、`src/components/SpeedPill.tsx`、`src/components/ControlDock.tsx` 与 `src/components/CodeExportDrawer.tsx`。
  - 在 `src/lib/audioSynth.ts` 中实现纯 Web Audio API 旋律人声和弦垫合成器：通过温暖低通滤波的三角波/正弦波和弦声部随播放进度与倍速（`1x`/`1.5x`/`2x`）轻柔推进和声，并搭配播放、切速与波形搓动步进时的细腻机械微咔嗒音——严格仅在用户手势事件回调中初始化，零外部音频文件。
  - 将 [BRAND]、[SPEAKER_NAME]、[MEMO_TITLE]、[MEMO_DURATION]、[ACCENT_HEX]、确定性 48 柱声学包络数组与同步字幕提示词句集中维护在 `src/content.ts` 与 `src/data/memos.ts` 中，确保修改变量时整套工作室与生成的 TSX 代码一致更新。

## 变量
- [BRAND] — 虚构声学工作室品牌名（默认：「声屿」）。显示在极简顶部栏与 TSX 使用示例中的简短虚构产品名。
- [SPEAKER_NAME] — 虚构语音备忘录发言人姓名（默认：「林知夏」）。清晰展示在语音备忘录胶囊上的虚构说话人姓名。
- [MEMO_TITLE] — 默认语音备忘录主题标签（默认：「结账动效节奏备忘」）。描述当前语音条内容的简短 3–5 词标题。
- [MEMO_DURATION] — 默认语音备忘录时长字符串（默认：「0:28」）。决定当前默认播放长度的格式化时长（M:SS）。
- [ACCENT_HEX] — 已播波形与播放按钮强调色值（默认：「#E85D3F」）。点亮已播放波形柱与主播放控制键的标志性拟物强调色。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接指向 https://vibefather.ai/t/tactile-voice-memo-waveform-pill（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面说明；布局、色彩、排版与动效严格保持不变。
将全部文案、资源路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/tactile-voice-memo-waveform-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
