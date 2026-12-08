> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 参数化音频均衡器与 FFT 频谱

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个触感十足的 Web Audio 5 段参数均衡器与实时 60fps FFT 频谱分析器（[BRAND]，默认音轨 '[DEFAULT_STEM]'，预设 '[CURVE_PRESET]'，'[AUDIO_BADGE]'）。让访客点击 Play 即可听到真实合成的音乐音轨，在对数 20Hz–20kHz Canvas 分析器上拖动 5 个发光的滤波器节点，切换 A/B Bypass 或 Solo Band，并在 localStorage 中保存自定义母带处理预设。

- 受众：音频工程师、播客制作人、独立音乐人、声音设计师和 Web Audio 开发者。
- 目标：带来拖动录音室母带均衡器节点时的即时触感满足，并实时观看 + 聆听复合传递曲线与实时 FFT 频谱同步重塑。
- 基调：精密录音室硬件控制台——拉丝深色阳极氧化石墨、磷光般清晰的频率读数、微妙发光的传递曲线，以及零视觉杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 连接真实的 Web Audio 图（`src/lib/audioEqEngine.ts`）：原生合成的试听音轨（Warm Analog Saw/Tri Chord Pad、Punchy Synthesized Drum+Bass Loop、Acoustic Pluck Arpeggio、Calibrated Pink Noise）-> Pre-EQ AnalyserNode -> 5 个级联 BiquadFilterNode（lowshelf、peaking、peaking、peaking、highshelf）+ 真正的 wet/dry A/B Bypass GainNode -> Master Output Trim -> Post-EQ AnalyserNode -> destination。使用 `BiquadFilterNode.getFrequencyResponse()` 计算精确的复合 dB 响应（或在 AudioContext 解锁前使用精确的 RBJ biquad 数学计算！）。
  - 以完整 devicePixelRatio 渲染对数 20Hz–20kHz Canvas，包含 Pre-EQ 微弱幽灵频谱、Post-EQ 磷光青色填充、单独选中频段的钟形阴影、复合金色传递曲线，以及平滑的指针拖拽节点手柄（外加鼠标滚轮 Q 调整！）。

## 变量
- [BRAND] — 音频 EQ 工作室名称（默认："SpectraEQ"）。虚构的母带处理控制台品牌
- [BRAND_SLUG] — 小写域名标识（默认："spectraeq"）。用于导出的预设 JSON 文件名
- [DEFAULT_STEM] — 初始合成音轨标签（默认："Deep Groove Beat + Sub · 48 kHz"）。默认试听音频源
- [CURVE_PRESET] — 初始母带曲线名称（默认："Warm Vocal Presence"）。加载的 EQ 预设
- [AUDIO_BADGE] — 顶部栏中的 DSP 规格徽标（默认："5-Band Biquad DSP · 2048-Pt Live FFT"）。控制台遥测标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/parametric-audio-eq-fft-spectrum（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/parametric-audio-eq-fft-spectrum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
