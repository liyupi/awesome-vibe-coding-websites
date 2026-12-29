> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 金属里程碑爆发 60fps 动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃纯黑曜石（#040507）60fps 确定性动效模块，呈现一座极具庆典质感的 3D 拉丝金属里程碑计数器（默认「100K 共建开发者」，并内置「$1M ARR」与「50K Stars」可编辑预设），融合弹性透视机械里程表翻页滚筒、斜向金青体积光束、拉丝金属高光扫掠以及由纯 `t in [0, 1]` Canvas 2D 引擎驱动的悬浮柔焦散景光斑粒子。首屏加载时仅展示居中占据 75% 以上视觉焦点的实时循环 60fps 动效舞台，以及右下角一枚折叠态半透明微型悬浮胶囊（高度 `<= 40px`）；悬浮控制/导出弹层与右侧滑出多引擎代码抽屉均严格按需展开。

- 受众：创业团队创始人、独立开发者、开发者工具团队、开源项目维护者以及为产品发布与社交传播制作暗黑影院级里程碑庆典短片的动效工程师。
- 目标：交付首屏即具发布会主片质感的黑曜石 60fps 金属里程碑动效画布，零常驻界面干扰，支持一键切换预设与实时改词、16:9 / 9:16 / 1:1 / Alpha 画幅切换、可选手势触发机械翻页与清脆和弦微音效，并离线导出确定性 60fps WebM、2x 高清 PNG 与零 CDN 依赖的 HyperFrames、Remotion 和 React Motion 代码。
- 语气：影院感、雕塑级、精密机加工质感、克制庆典氛围——暗色阳极氧化金属与金青体积光影，零视觉杂讯。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/outfit (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite` 以及 `build: { sourcemap: false, target: 'es2020' }`，确保 `dist/` 以相对资源路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重（`@fontsource/outfit/500.css`、`600.css`、`700.css`、`800.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`、`700.css`），并在 `src/index.css` 中通过 `@theme` 绑定展示体、正文字体与等宽字体变量。
  - 将项目划分为 20 个高内聚模块化 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/milestone.ts`、`src/engine/prng.ts`、`src/engine/easing.ts`、`src/engine/timeline.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/volumetricShaftsLayer.ts`、`src/engine/layers/odometerChassisLayer.ts`、`src/engine/layers/metallicDigitsLayer.ts`、`src/engine/layers/bokehBurstLayer.ts`、`src/engine/layers/milestoneMetaLayer.ts`、`src/audio/milestoneSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/MilestoneMotionStage.tsx`、`src/components/FloatingActionPill.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性归一化时间引擎 `renderMilestoneFrame(ctx, width, height, t, config)`，其中 `t in [0, 1]` 由 `frame / totalFrames` 线性映射（默认 360 帧 = 6.0s 60fps 无缝循环），确保实时播放、进度拖拽检视、2x PNG 导出、透明 Alpha 合成与离线 60fps WebM 录制逐像素完全一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[MILESTONE_VALUE]、[MILESTONE_UNIT]、[MILESTONE_TAG]、[SUBTITLE]）、3 套一键里程碑预设（100K Builders、$1M ARR、50K Stars）、4 套黑曜石金属影棚配色主题、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 虚构产品或社区名称（默认：「曜核工坊」）。展示于顶部金属蚀刻里程碑微胶囊内，并用作导出 WebM/PNG 文件名前缀的简短虚构产品名。
- [MILESTONE_VALUE] — 核心 3D 金属里程表主数值（默认：「100K」）。渲染在旋转 3D 金属机械翻页滚筒内的精炼 2–7 字符里程碑数字（如 100K、$1M、50K）。
- [MILESTONE_UNIT] — 雕塑感拉丝金属单位主标题（默认：「共建开发者」）。紧邻或位于 3D 里程表滚筒下方、采用拉丝金属展示体呈现的 1–5 字核心单位标题。
- [MILESTONE_TAG] — 里程碑分类微标签（默认：「社区里程碑」）。在金属里程表主机上方与 [BRAND] 并列展示的精炼分类标签。
- [SUBTITLE] — 庆典副标题说明文案（默认：「跨越每个时区，并肩更快交付」）。以细腻蚀刻质感呈现于核心里程碑锁定区下方的单行庆典标语。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 署名链接指向 https://vibefather.ai/t/3d-kinetic-milestone-burst-motion（默认：保留；删除此行可移除；注意本纯舞台动效模块按下方禁忌要求无页脚且界面不渲染任何署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、标签与说明，保持相近字数、语气与结构不变；布局、配色、排版与动效规范严格按本文执行。
请将全部文案、预设数据与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-kinetic-milestone-burst-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
