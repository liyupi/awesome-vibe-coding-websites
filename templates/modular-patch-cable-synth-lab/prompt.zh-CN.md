> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 模块化跳线合成器实验室

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款具实感触控体验的 Web Audio Eurorack 模块化合成器机架（[BRAND]，初始预设「[DEFAULT_PATCH]」，速度「[DEFAULT_BPM]」），配备可拖拽的发光悬链线 SVG 跳线连接 6 个硬件模块、实时 `AnalyserNode` CRT 示波器、8 步 CV 音序器、垂直拖拽旋钮以及 1 个八度可弹奏琴键。

- 目标受众：电子音乐人、声音设计师、创意编程者、合成器爱好者以及钟爱实体触感数字乐器的产品设计师。
- 核心目标：呈现即开即弹、高度拟真的模块化合成器体验——只需拔插一根跳线，就能在声音与示波器波形上实时产生震撼变化。
- 整体调性：阳极氧化拉丝铝工作室硬件——温润胡桃木侧板、内凹六角螺母插孔、发光琥珀/翡翠 LED、自然垂坠编织跳线，以及锐利丝印面板刻度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 始终在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建真实的点击解锁 Web Audio API 模块化路由引擎（`src/lib/modularAudio.ts`），使实际的 `AudioNode` 连接链路（VCO1/VCO2 振荡器 -> `BiquadFilterNode` VCF -> `GainNode` VCA -> 立体声 `DelayNode` -> 主限幅器 -> `AnalyserNode`）以及 LFO/ADSR CV 调制深度完全动态映射用户当前的跳线列表。
  - 在叠加层中渲染与实时插孔 DOM 坐标（`getBoundingClientRect` + `ResizeObserver`）绑定的自然下垂悬链线 SVG 跳线，同时支持「先点源插孔再点目标插孔」和「直接从源插孔拖拽到目标插孔」两种插线方式、点击跳线拔出、跳线透明度切换、旋钮纵向指针拖拽，以及真实 60fps HTML5 Canvas CRT 示波器波形渲染。

## 变量
- [BRAND] — 模块化合成器机箱品牌（默认：「跳线方舟」）。虚构精品 Eurorack 合成器品牌名
- [DEFAULT_PATCH] — 初始加载预设名称（默认：「柏林琶音」）。首帧预插线的起始音色
- [DEFAULT_BPM] — 初始音序器时钟显示（默认：「118 BPM」）。初始音序器速度标签
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/modular-patch-cable-synth-lab（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与配图说明——保持相近长度、语气与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/modular-patch-cable-synth-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
