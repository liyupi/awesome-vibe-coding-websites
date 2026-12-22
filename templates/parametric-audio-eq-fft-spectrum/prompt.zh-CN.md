> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 参数均衡器与 FFT 频谱

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
一款触感十足的 Web Audio 5 段参数均衡器与实时 60fps FFT 频谱分析仪（[BRAND]，默认分轨「[DEFAULT_STEM]」、预设「[CURVE_PRESET]」、「[AUDIO_BADGE]」）。访问者可点击播放聆听真实合成的音乐分轨，在 20Hz–20kHz 对数坐标 Canvas 分析仪上拖拽 5 个发光滤波器节点，切换 A/B 旁通（Bypass）或单频段独奏（Solo Band），并将自定义母带预设保存至 `localStorage`。

- 目标受众：音频工程师、播客制作人、独立音乐人、声音设计师及 Web Audio 开发者。
- 核心目标：还原拖动录音室母带均衡器节点的即时触感快感，让用户实时看到并听到合成传递曲线与动态 FFT 频谱同步重塑。
- 视觉调性：精密录音室硬件控台——深色拉丝阳极氧化石墨质感、荧光屏般锐利的频率读数、柔和发光的传递曲线，零视觉杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建真实的 Web Audio 音频图（`src/lib/audioEqEngine.ts`）：原生合成试听分轨（温暖模拟锯齿/三角波和弦铺底、有力合成鼓组+低音循环、原声拨弦琶音、校准粉红噪声）-> Pre-EQ AnalyserNode -> 5 级级联 BiquadFilterNodes（lowshelf、peaking、peaking、peaking、highshelf）+ 真实干湿 A/B Bypass GainNodes -> 主输出微调（Master Output Trim）-> Post-EQ AnalyserNode -> destination。使用 `BiquadFilterNode.getFrequencyResponse()`（或在 AudioContext 解锁前使用精确的 RBJ 双二阶公式）计算准确的合成 dB 频响曲线。
  - 按完整 `devicePixelRatio` 渲染 20Hz–20kHz 对数 Canvas，包含 Pre-EQ 淡影幽灵频谱、Post-EQ 荧光青填充、当前选中频段的独立钟形阴影、合成琥珀色传递曲线，以及丝滑的指针拖拽节点手柄（同时支持鼠标滚轮调节 Q 值）。

## 变量
- [BRAND] — 音频均衡器工作室名称（默认：「频镜均衡」）。虚构的母带控台品牌
- [BRAND_SLUG] — 小写域名标识（默认：「spectraeq」）。用于导出的预设 JSON 文件名
- [DEFAULT_STEM] — 初始合成分轨标签（默认：「深沉律动鼓组 + 超低音 · 48 kHz」）。默认试听音源
- [CURVE_PRESET] — 初始母带曲线名称（默认：「温暖人声临场感」）。默认加载的 EQ 预设
- [AUDIO_BADGE] — 顶部轨道的 DSP 规格徽标（默认：「5 段双二阶 DSP · 2048 点实时 FFT」）。控台遥测标签
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/parametric-audio-eq-fft-spectrum（默认：是；删除此行可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图描述——保持相同的篇幅、调性与结构；布局、配色、字体与动效严格按说明保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/parametric-audio-eq-fft-spectrum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
