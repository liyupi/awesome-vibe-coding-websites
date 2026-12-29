> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黑色电影百叶窗光影片头动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深天鹅绒黑（`#060607`）60fps 确定性经典银盐黑色电影片头动效模块，面向虚构电影制片厂 [BRAND]（「暮影影业」）。在 `t = 0.00s` 首帧，高对比明暗对照法（chiaroscuro）构图即已极具戏剧张力、光影通透——绝非漆黑空屏或隐没字迹——呈现斜切画面的锐利百叶窗体积光束，精准打亮冷峻象牙银 `Playfair Display` 衬线主标（[TITLE_MAIN]，默认 `SHADOWLINE`）与宽字距大写章节副标（[CHAPTER_SUB]，默认 `CHAPTER IV · THE ARCHIVE`），其间以唯一一枚孤寂猩红圆点（`#DC2626`）点睛，无数细腻银盐尘粒在光束中悠缓漂浮。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，百叶窗叶片以丝滑电影节奏缓缓开合偏转（柔和调节体积光带宽窄与银白半影边缘，同时始终确保标题明亮清晰），微尘随进出光束明暗闪烁、35mm 银盐微粒细密呼吸，随后无痕回归 `t = 0.00s`。首屏加载时仅展示居中占据 >= 86% 视觉焦点的实时 60fps 黑色电影舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：纪录片导演、播客制作人、悬疑推理创作者、杂志艺术总监以及打造高级黑白电影质感片头的创意工作室。
- 目标：从 `t = 0.00s` 首帧即刻呈现极富剧场张力的 60fps 银盐黑色电影百叶窗片头，支持 `window.__vfSeek(t)` 确定性逐帧寻址、锐利斜向体积百叶窗光束、冷峻象牙银衬线标题（`SHADOWLINE` / `CHAPTER IV · THE ARCHIVE`）、孤寂猩红焦点圆点（`#DC2626`）、光束感应漂浮微尘、丝滑百叶窗明暗韵律、手势触发低沉低音提琴拨弦 Web Audio 开关、实时片名与章节编辑、3 套银盐黑白胶片色调、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：典藏级经典黑色电影明暗对照美学——深邃天鹅绒暗影、刀切般斜向银盐百叶窗光柱、冷峻优雅的象牙衬线排版、手术刀般精准的唯一猩红圆点以及从容克制的银幕气度。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/playfair-display (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/playfair-display/400.css`、`500.css`、`600.css`、`700.css`、`400-italic.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义衬线、无衬线与等宽字体令牌。绘制 Canvas 2D `Playfair Display` 黑色电影主标前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧锐利对齐。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/noirTitle.ts`、`src/engine/seededGrain.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/velvetBackdropLayer.ts`、`src/engine/layers/venetianShaftsLayer.ts`、`src/engine/layers/noirTypographyLayer.ts`、`src/engine/layers/dustMotesLayer.ts`、`src/engine/layers/silverHalideGrainLayer.ts`、`src/audio/bassPluckSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/NoirStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderNoirFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速）：采用周期余弦百叶窗叶片调制、闭式周期尘粒轨迹以及 `seededGrain.ts` 确定性平铺银盐胶片颗粒，确保每道斜向光柱、叶片半影边、文字受光梯度与浮尘微光对 `window.__vfSeek(t)` 100% 像素级可复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TITLE_MAIN]、[CHAPTER_SUB]、[CASE_STAMP]）、3 套黑色电影章节预设（`SHADOWLINE · CHAPTER IV`、`GLASS ALIBI · CHAPTER VII`、`VELVET ECHO · EPILOGUE`）、3 套银盐黑白色调（默认 Silver Halide 象牙银/天鹅绒黑/猩红配 `#060607`、Warm Selenium 棕调象牙/黑曜石/猩红配 `#080706`、Cold Tungsten 冷银/午夜暗/绯红配 `#05070B`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于宽银幕细线之上的虚构电影制片厂名（默认：「暮影影业」）。以克制宽字距微大写渲染并用作导出 WebM/PNG 文件名前缀的简短虚构影视机构名。
- [TITLE_MAIN] — 被百叶窗体积光柱照亮的冷峻象牙银衬线主片名（默认：「影线」）。1 至 2 词极具气场的黑色电影主标，以考究字距的 `Playfair Display` 渲染。
- [CHAPTER_SUB] — 以孤寂猩红圆点点睛的宽字距章节副标题（默认：「第四章 · 尘封档案」）。主标题下方的精炼章节题记（严禁包含公历年份或日期）。
- [CASE_STAMP] — 静印于左下宽银幕边缘的胶片档案卷号（默认：「第一卷 · 35MM 银盐版」）。简短虚构胶片卷号标识（严禁包含公历年份或真实影业名称）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/noir-venetian-blind-title-opener（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有片名、章节副标、卷号与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/noir-venetian-blind-title-opener?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
