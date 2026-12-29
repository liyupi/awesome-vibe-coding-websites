> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 光学玻璃卡片轮播 60fps 动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血纯粹摄影棚纯白（#FFFFFF）60fps 确定性动效模块，呈现一组丝滑通透的 3D 磨砂光学玻璃功能亮点卡片堆叠，自动依次轻盈掀离、倾斜滑弧并循环切牌展示 4 张精炼产品亮点卡片，融合多层建筑级景深柔影、斜向镜面高光掠扫以及由纯 `t in [0, 1]` Canvas 2D 引擎驱动的程序化卡片微图表。首屏加载时仅呈现居中占据 75% 以上视觉焦点的实时循环 60fps 动效舞台与右下角一枚折叠态半透明微型操作胶囊（高度 `<= 40px`）；悬浮控制/导出弹层与右侧滑出多引擎代码抽屉均严格按需展开。

- 受众：产品设计师、设计工程师、SaaS 发布营销团队以及打造清爽浅色模式产品亮点片与画廊级展示循环的创意开发者。
- 目标：提供一座首屏即占领视觉焦点的博物馆纯白 60fps 3D 光学玻璃卡片切牌动效模块，支持实时修改品牌与四卡文案、一键切换卡组预设与影棚光学配色、在 16:9 / 9:16 / 1:1 / Alpha 画幅间无缝切换、可选手势触发轻柔切牌微音效，并离线导出确定性 60fps WebM、2x 高清 PNG 与零 CDN 依赖的 HyperFrames、Remotion 和 React Motion 代码。
- 语气：建筑感、轻盈通透、光学质感、丝滑从容、瑞士极简——纯粹摄影棚纯白日光清晰度与折射玻璃层次交相呼应。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite` 以及 `build: { sourcemap: false, target: 'es2020' }`，确保 `dist/` 以相对资源路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重（`@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`、`800.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 绑定展示体、正文字体与等宽字体变量。
  - 将项目划分为 19 个高内聚模块化 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/deck.ts`、`src/engine/easing.ts`、`src/engine/kinematics.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/stageShadowLayer.ts`、`src/engine/layers/glassCardLayer.ts`、`src/engine/layers/specularSheenLayer.ts`、`src/engine/layers/cardVisualsLayer.ts`、`src/engine/layers/deckIndicatorLayer.ts`、`src/audio/cardShuffleSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/GlassStackStage.tsx`、`src/components/FloatingActionPill.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性归一化时间引擎 `renderGlassDeckFrame(ctx, width, height, t, config)`，其中 `t in [0, 1]` 由 `frame / totalFrames` 线性映射（默认 480 帧 = 8.0s 60fps 无缝循环 = 4 段等长 2.0s 切牌节拍），确保实时播放、手动拖轨、2x PNG 截图、Alpha 透明渲染与离线 60fps WebM 录制逐帧完全一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[CARD_1_TITLE]、[CARD_2_TITLE]、[CARD_3_TITLE]、[CARD_4_TITLE]）、3 套精选 4 卡功能预设（Product Highlights、Design System Pillars、Launch Metrics Deck）、4 套纯白影棚光学配色方案、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 卡片顶部展示的虚构产品或工作室名称（默认：「莹珀视界」）。展示于磨砂玻璃卡片微页眉并用作导出 WebM/PNG 文件名前缀的简短虚构品牌名。
- [CARD_1_TITLE] — 第 1 张光学玻璃亮点卡片主标题（默认：「亚毫秒网格同步」）。第 01 号卡片的精炼 4–8 字产品亮点标题。
- [CARD_2_TITLE] — 第 2 张光学玻璃亮点卡片主标题（默认：「光学流渲染引擎」）。第 02 号卡片的精炼 4–8 字产品亮点标题。
- [CARD_3_TITLE] — 第 3 张光学玻璃亮点卡片主标题（默认：「自适应护盾金库」）。第 03 号卡片的精炼 4–8 字产品亮点标题。
- [CARD_4_TITLE] — 第 4 张光学玻璃亮点卡片主标题（默认：「边缘算力织网」）。第 04 号卡片的精炼 4–8 字产品亮点标题。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 署名链接指向 https://vibefather.ai/t/glass-card-stack-shuffle-motion（默认：保留；删除此行可移除；注意本纯舞台动效模块按下方禁忌要求无页脚且界面不渲染任何署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、标签与卡片说明，保持相近字数、语气与结构不变；布局、配色、排版与动效规范严格按本文执行。
请将全部文案、卡组预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/glass-card-stack-shuffle-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
