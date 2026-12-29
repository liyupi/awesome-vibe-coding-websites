> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 极光光学玻璃通知级联动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血极夜极光画布（`#060D18`，叠加柔和的翡翠绿、棱镜青与深靛蓝体积光幕）60fps 确定性动效模块，呈现极具电影感的 3D 透视产品发布级联亮相：4 张通透光学磨砂玻璃通知卡片（「上线部署」、「MRR 里程碑」、「零停机运行」、「全球节点同步」）在错落弹簧编排中自景深向前滑入，配合菲涅耳镜面边缘高光、利落指标徽章、动态微遥测脉冲，以及可选的手势触发 Web Audio 玻璃轻音，全部由纯 `t in [0, 1]` Canvas 2D 引擎驱动。首屏加载时仅展示居中占据 75% 以上视觉焦点的实时循环 60fps 极光动效舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮微型胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出多引擎代码抽屉均严格按需展开。

- 受众：SaaS 创始人、开发者工具团队、产品营销人员以及打造极夜极光风产品发布片、更新日志预告与实时运营动能循环的动效工程师。
- 目标：提供一座开箱即用、影院级质感的极夜极光 60fps 3D 磨砂玻璃通知级联舞台，零常驻顶栏与侧栏，支持实时文案/配色/预设自定义、16:9 / 9:16 / 1:1 / Alpha 画幅切换、手势触发 Web Audio 玻璃清音，并离线导出确定性 60fps WebM、2x PNG 以及零 CDN 依赖的 HyperFrames、Remotion 与 Web 代码。
- 语气：通透微光、氛围沉浸、光学精密、动感轻盈且充满工程秩序——极夜极光景深与手术级磨砂玻璃清晰度、丝滑弹簧物理交融一体。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite` 以及 `build: { sourcemap: false, target: 'es2020' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 配置展示体、正文字体与等宽字体变量。
  - 将项目划分为 19 个高内聚模块化 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/cascade.ts`、`src/engine/prng.ts`、`src/engine/easing.ts`、`src/engine/choreography.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/auroraFieldLayer.ts`、`src/engine/layers/ambientDepthLayer.ts`、`src/engine/layers/glassNotificationLayer.ts`、`src/engine/layers/fresnelRimLayer.ts`、`src/engine/layers/metricBadgeLayer.ts`、`src/audio/glassChimeSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/AuroraCascadeStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性归一化时间引擎 `renderNotificationCascadeFrame(ctx, width, height, t, config)`，其中 `t in [0, 1]` 由 `frame / totalFrames` 线性映射（默认 420 帧 = 7.0s 60fps 无缝循环），确保实时播放、拖轨预览、2x PNG 快照、Alpha 透明渲染与离线 60fps WebM 录制逐帧一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[CARD_1_BADGE]、[CARD_2_BADGE]、[CARD_3_BADGE]、[CARD_4_BADGE]）、3 套精选四卡发布预设（产品发布级联、增长营收脉动、边缘设施遥测）、4 套极夜极光光学配色方案、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 虚构云服务或 SaaS 产品名称（默认：「星澜云」）。轻巧呈现于磨砂玻璃通知通道标签并用作导出 WebM/PNG 文件名前缀的简短虚构产品名。
- [CARD_1_BADGE] — 第 1 张通知卡片指标徽章标题（默认：「上线部署」）。第 01 号通知卡的精炼核心发布事件标题。
- [CARD_2_BADGE] — 第 2 张通知卡片指标徽章标题（默认：「MRR 里程碑」）。第 02 号通知卡的精炼核心发布事件标题。
- [CARD_3_BADGE] — 第 3 张通知卡片指标徽章标题（默认：「零停机运行」）。第 03 号通知卡的精炼核心发布事件标题。
- [CARD_4_BADGE] — 第 4 张通知卡片指标徽章标题（默认：「全球节点同步」）。第 04 号通知卡的精炼核心发布事件标题。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-glass-notification-cascade-motion（默认：保留；删除此行可移除；注意本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、指标与标签，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-glass-notification-cascade-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
