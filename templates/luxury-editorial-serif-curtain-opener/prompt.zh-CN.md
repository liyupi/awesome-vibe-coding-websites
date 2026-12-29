> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 奢华杂志衬线开场幕布 60fps 动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃黑曜炭黑（#0B0A09）60fps 确定性动效模块，呈现电影级奢华杂志衬线片头开场：一道锐利香槟金细线如幕布般自中心向两侧掠开，切分出清晰水平遮罩线，令高对比 Cormorant Garamond 展示衬线主标题（[HEADLINE_LINE_1] 与 [HEADLINE_LINE_2]）、克制副标题（[SUB_CAPTION]）与专刊章节标签（[MONOGRAPH_TAG] / [BRAND]）在轻盈漂浮的暖色光斑粒子中从容浮现。首屏加载时仅展示全出血实时 60fps 动效舞台与右下角一枚折叠态半透明深色玻璃悬浮操作胶囊（高度 `<= 40px`，携带 `data-vf-stage-chrome` 属性）；控制/导出弹层与多引擎右侧滑出代码抽屉均严格按需展开。

- 受众：创意总监、时尚与奢华品牌团队、建筑事务所、杂志影像创作者以及打造静奢片头卡与专刊章节开场的动效设计师。
- 目标：交付一座首屏即占领视口的博物馆级黑曜与香槟金 60fps 衬线幕布开场动效，支持实时编辑文案、专刊标签开关、配色、暖色光斑与画幅比例（16:9、9:16、1:1、Alpha），并离线导出无水印确定性 60fps WebM、2x PNG 以及零 CDN 的 HyperFrames、Remotion 与 Web React Motion 代码。
- 语气：静奢克制、雕塑感、建筑秩序、高对比杂志美学与从容气度——深邃黑曜绒黑基底交映温润香槟金精密线条与博物馆专刊仪式感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对资源路径独立部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/cormorant-garamond/300.css`、`400.css`、`500.css`、`600.css`、`400-italic.css`、`600-italic.css`；`@fontsource/plus-jakarta-sans/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 绑定衬线、无衬线与等宽字体变量。首次 Canvas 2D 绘制前显式等待 `document.fonts.ready` 并预加载 Cormorant Garamond 字重，确保第 0 帧高对比衬线笔画锐利清晰。
  - 将项目划分为 18 个高内聚模块化 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/opener.ts`、`src/engine/easing.ts`、`src/engine/bokehField.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/obsidianBackdropLayer.ts`、`src/engine/layers/bokehParticleLayer.ts`、`src/engine/layers/curtainRuleLayer.ts`、`src/engine/layers/serifTitleLayer.ts`、`src/engine/layers/folioChromeLayer.ts`、`src/audio/atelierChimeSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/EditorialOpenerStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性归一化时间引擎 `renderEditorialOpenerFrame(ctx, width, height, t, config)`，其中 `t in [0, 1]` 由 `frame / totalFrames` 线性映射（默认 360 帧 = 6.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），确保实时播放、手动拖轨、2x PNG 快照、Alpha 透明渲染与离线 60fps WebM 录制逐帧像素一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HEADLINE_LINE_1]、[HEADLINE_LINE_2]、[SUB_CAPTION]、[MONOGRAPH_TAG]）、3 套精选杂志预设（Monograph Opener、Atelier Lookbook、Film Title Card）、4 套静奢暗色配色方案、各画幅导出分辨率（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 虚构工坊、刊物或品牌馆名称（默认：「薇瑞森工坊」）。以舒展小型大写字母克制排印并用作导出 WebM/PNG 文件名前缀的简短虚构品牌名。
- [HEADLINE_LINE_1] — 展示衬线主标题第一行（默认：「静谧之境」）。自香槟金幕布细线上方优雅浮现的精炼主标题首行。
- [HEADLINE_LINE_2] — 展示衬线主标题第二行（默认：「建筑光影录」）。与首行呼应的展示衬线主标题次行（可选 Cormorant Garamond 优雅斜体），共同构成视觉核心。
- [SUB_CAPTION] — 细线下方的精致杂志副标题（默认：「关于巨石阴影与雕塑黄铜的静默手记」）。在香槟金细线下方对称展开的单行静奢导语。
- [MONOGRAPH_TAG] — 可选专刊章节或期号标签（默认：「专刊第四卷 · 光与形」）。舒展字距的章节书眉标签（严禁使用真实公历日期或年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 署名链接指向 https://vibefather.ai/t/luxury-editorial-serif-curtain-opener（默认：保留；删除此行可移除；注意本纯舞台动效按禁忌要求无页脚且界面不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、副标题与标签，保持相近字数、语气与结构不变；布局、配色、排版与动效规范严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/luxury-editorial-serif-curtain-opener?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
