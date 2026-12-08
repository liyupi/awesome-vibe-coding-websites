> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 模块化跳线合成器实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个具有触感的 Web Audio Eurorack 模块化合成器机架（[BRAND]，初始预设 '[DEFAULT_PATCH]'，速度 '[DEFAULT_BPM]'），配备可拖拽的发光 SVG 悬链线跳线，连接 6 个硬件模块，实时 AnalyserNode CRT 示波器，8 步 CV 音序器，旋转拖拽旋钮，以及 1 个八度的可演奏琴键。

- 受众：电子音乐人、声音设计师、创意编程者、合成器爱好者，以及热爱触感数字乐器的产品设计师。
- 目标：带来一个可立即演奏、逼真到令人惊叹的模块化合成器体验，拉动并插入一根跳线即可实时可听地改变声音和示波器。
- 基调：阳极氧化拉丝铝录音室硬件——温暖的胡桃木木质侧板、凹陷的六角螺母跳线插孔、发光的琥珀色/祖母绿色 LED、下垂的编织跳线，以及清晰的丝网印刷面板铭文。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个真正的点击解锁 Web Audio API 模块化路由引擎（`src/lib/modularAudio.ts`），其中实际的 AudioNode 连接（VCO1/VCO2 振荡器 -> BiquadFilterNode VCF -> GainNode VCA -> Stereo DelayNode -> Master Limiter -> AnalyserNode）和 LFO/ADSR CV 调制深度动态反映用户的活动跳线列表。
  - 在绑定到实时插孔 DOM 坐标（`getBoundingClientRect` + ResizeObserver）的覆盖层中渲染下垂的悬链线 SVG 跳线，同时支持点击源再点击目标以及从插孔拖拽到插孔的跳线方式、点击线缆拔下、线缆不透明度切换、旋钮垂直指针拖拽，以及真正的 60fps HTML5 Canvas CRT 示波器波形渲染。

## 变量
- [BRAND] — 模块化合成器 skiff 品牌（默认：“PatchSkiff”）。虚构的精品 Eurorack 合成器名称
- [DEFAULT_PATCH] — 初始加载的预设名称（默认：“Berlin Arpeggio”）。第 1 帧预接线的起始音色
- [DEFAULT_BPM] — 初始音序器时钟显示（默认：“118 BPM”）。初始音序器速度标签
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/modular-patch-cable-synth-lab 的小链接“Template by VibeFather”（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
