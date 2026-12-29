> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 神经网络脉冲着色器循环动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深午夜墨蓝（`#050811`）60fps 确定性 AI 发布会神经网络动效模块，呈现程序化多层弯曲贝塞尔突触网络、分层体积径向极光光晕、发光多环神经节点以及沿推理层级律动飞驰的璀璨彗尾信号数据包。在 `t = 0.00s` 首帧，整套 5 层神经网络拓扑、澄澈体积翡翠极光景深场（`#10B981` / `#34D399`）、锐利弯曲突触丝线、飞行途中的高亮信号包以及精致悬浮极简遥测图例（[TELEMETRY_PRIMARY]，默认 `96 LAYERS · 1.4ms`，搭配 [BRAND]，默认 `螺旋内核`）即已全面点亮、构图均衡、极具吸引力——绝不以漆黑空白画布开场。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，错峰前向推理波沿三次贝塞尔突触丝线顺滑传播，在目标节点触发同心激活涟漪与高亮核光晕，并支持一键切换三套发布会主题色（默认 Emerald、Cobalt、Amber）。首屏加载时仅展示占据 >= 84% 视觉焦点的实时 60fps 神经网络舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：AI 创业公司、开发者工具创始人、科技发布会视觉设计师、科研团队及需要锐利程序化神经网络主视觉的创意工程师。
- 目标：在 `t = 0.00s` 首帧即刻交付极具科技澄澈感与催眠律动的 60fps 程序化神经网络动效，支持 `window.__vfSeek(t)` 确定性逐帧寻帧、发光多层贝塞尔突触、体积极光光晕、高亮信号包、悬浮极简遥测图例（`96 LAYERS · 1.4ms`）、可切换 Emerald/Cobalt/Amber 三套色板、带静音开关的手势触发玻璃泛音合成脉冲 Web Audio 音效、实时遥测编辑、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：精密未来感科技发布会澄澈美学——深邃黑曜石午夜虚空、雕塑级体积翡翠/钴蓝/琥珀微光、刀锋细弯曲贝塞尔几何与沉静科学秩序感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 遥测标签前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧字体锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/neural.ts`、`src/engine/topology.ts`、`src/engine/bezierMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/volumetricBackdropLayer.ts`、`src/engine/layers/synapseNetworkLayer.ts`、`src/engine/layers/telemetryHudLayer.ts`、`src/audio/synapseSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/NeuralStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderNeuralFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 周期无缝循环，支持 0.5x–2.0x 变速；在 `topology.ts` 中预计算确定性拓扑坐标、弯曲三次贝塞尔控制点与周期信号包时刻表，确保每道推理波在 `t mod 8.0` 处无痕回环、第 0 帧零跳变且对 `window.__vfSeek(t)` 100% 可复现），并在 `window` 上暴露 `window.__vfSeek`、`window.__vfDuration = 8.0` 与 `window.__vfPlay`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TELEMETRY_PRIMARY]、[TELEMETRY_SUB]、[NODE_LABEL]）、3 套发布会预设（螺旋内核 · 96 LAYERS · 1.4ms、平流引擎 · 128 LAYERS · 0.9ms、涡旋视觉 · 64 LAYERS · 2.1ms）、3 套精选着色器色板（深午夜 `#050811` 底上的默认 Emerald `#10B981`/`#34D399`、Cobalt `#3B82F6`/`#38BDF8`、Amber `#F59E0B`/`#FCD34D`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 展示于悬浮极简遥测图例中的虚构 AI 架构或引擎名（默认：「螺旋内核」）。展示于悬浮图例并用作导出 WebM/PNG 文件名前缀的简短虚构 AI 平台或内核名。
- [TELEMETRY_PRIMARY] — 核心等宽架构遥测指标读数（默认：「96 LAYERS · 1.4ms」）。在悬浮遥测胶囊中醒目展示的利落技术发布会指标。
- [TELEMETRY_SUB] — 紧邻指标展示的推理状态副说明（默认：「SYNAPTIC GRAPH · ACTIVE」）。简练大写技术状态说明（严禁包含公历日期或年份）。
- [NODE_LABEL] — 静默蚀刻于中央注意力集群下方的极简层级标识（默认：「ATTN CLUSTER 03」）。轻锚于中央隐藏层下方的简短架构标签。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/neural-network-pulse-shader-loop（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有引擎名、遥测指标、层级标签与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/neural-network-pulse-shader-loop?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
