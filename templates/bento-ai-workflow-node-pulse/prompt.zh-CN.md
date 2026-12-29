> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 便当网格 AI 工作流脉冲动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃黑曜石（`#070A10`）60fps 确定性 SaaS AI 产品发布工作流图示动效，面向虚构开发者 AI 运行时平台 [BRAND]（「矢流引擎」）。在 `t = 0.00s` 首帧，极简精密的模块化 Bento 流水线即已完整呈现、微光流转且一目了然——绝非空白暗屏——精炼顶部流水线状态标头（`[PIPELINE_TITLE]`，默认 `AUTONOMOUS AI PIPELINE`）下方错落排布四张圆角深色光学玻璃 Bento 卡片（`[NODE_1]` / `Webhook Trigger` → `[NODE_2]` / `Vector Retrieve` → `[NODE_3]` / `Agent Synthesize` → `[NODE_4]` / `Edge Publish`），以发光翡翠绿（`#10B981`）与电光青（`#22D3EE`）贝塞尔曲线导管相连，并配以清晰实时延迟徽章（`12ms`、`48ms`、`190ms`、`200 OK`）。在经由 `window.__vfSeek(t)` 驱动的 7.2 秒确定性无缝循环中，携带拖尾慧芒的璀璨数据脉冲包沿贝塞尔路径依次疾驰传导，逐一触发每张节点卡片的菲涅尔玻璃边缘高光、状态灯脉动、微型遥测波形图及实时延迟胶囊高亮。首屏加载时仅展示居中占据 >= 84% 视觉焦点的实时 60fps Bento AI 工作流舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：AI 初创公司创始人、开发者工具团队、SaaS 产品营销负责人、科技发布会视频剪辑师及打造精准工作流演示的设计工程师。
- 目标：在 `t = 0.00s` 首帧即刻交付极简锐利的 60fps Bento AI 工作流节点脉冲图示动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、4 张模块化深色玻璃 Bento 节点卡、发光翡翠/青色贝塞尔导管流光脉冲、实时延迟徽章点亮（`12ms`、`48ms`、`190ms`、`200 OK`）、带静音开关的手势触发清透合成器提示音 Web Audio 声效、实时自定义节点名与延迟值、3 套深色极光色板、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部 CDN 的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：外科手术级下一代开发者基建美学——深邃黑曜精确秩序、翡翠至电光青极光光学点缀、利落模块化 Bento 玻璃几何、等宽延迟数字严谨感与节奏清晰的触控反馈。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 卡片排版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧卡片标题与等宽延迟徽章锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/bentoWorkflow.ts`、`src/engine/bezierMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/auroraBackdropLayer.ts`、`src/engine/layers/bezierConduitLayer.ts`、`src/engine/layers/bentoNodeLayer.ts`、`src/engine/layers/telemetryHeaderLayer.ts`、`src/audio/synthPingSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/BentoWorkflowStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderBentoWorkflowFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.2)` 驱动（432 帧 = 7.2s 60fps 无缝循环，支持 0.5x–2.0x 变速），在 `bezierMath.ts` 中采用精确三次贝塞尔弧长参数化与周期极光漂移谐波，确保 `t = 0.00s` 与 `t = 7.20s` 对 `window.__vfSeek(t)` 零接缝重合，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.2` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[PIPELINE_TITLE]、[NODE_1]、[NODE_2]、[NODE_3]、[NODE_4]）、3 套 SaaS AI 工作流预设（Autonomous AI Pipeline · 4-Node、RAG Knowledge Engine · Edge、Code Review Agent · CI Flow）、3 套深色极光色板（默认 Emerald Cyan Obsidian `#070A10`/`#10B981`/`#22D3EE`、Midnight Cobalt Mint `#060914`/`#38BDF8`/`#34D399`、Carbon Amber Teal `#08090B`/`#F59E0B`/`#14B8A6`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于顶部状态条的虚构 AI 基础设施平台名（默认：「矢流引擎」）。展示于顶部流水线状态栏并用作导出 WebM/PNG 文件名前缀的简短虚构开发者 AI 品牌名。
- [PIPELINE_TITLE] — 居中悬浮于 Bento 节点集群上方的凝练工作流主标（默认：「AUTONOMOUS AI PIPELINE」）。描述自动化 AI 流程的 2 至 4 个利落大写词汇。
- [NODE_1] — 第 1 阶段 Bento 节点标题，配 `12ms` 延迟徽章（默认：「Webhook Trigger」）。节点 01 的简短接入触发名称。
- [NODE_2] — 第 2 阶段 Bento 节点标题，配 `48ms` 延迟徽章（默认：「Vector Retrieve」）。节点 02 的简短上下文检索名称。
- [NODE_3] — 第 3 阶段 Bento 节点标题，配 `190ms` 延迟徽章（默认：「Agent Synthesize」）。节点 03 的简短 AI 推理合成名称。
- [NODE_4] — 第 4 阶段 Bento 节点标题，配 `200 OK` 实时状态徽章（默认：「Edge Publish」）。节点 04 的简短边缘发布输出名称。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/bento-ai-workflow-node-pulse（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有平台名称、流水线标题、四节点文案与预设，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bento-ai-workflow-node-pulse?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
