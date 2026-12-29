> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 复古 35mm 胶片灼烧转场动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血浓郁意式浓黑画布（`#0D0A08`）60fps 确定性 35mm 胶片电影片头转场动效模块，配备地道齿孔片门画框、流动有机胶片颗粒，以及在两块杂志级电影标题版（[PLATE_A_TITLE] 与 [PLATE_B_TITLE]）之间璀璨漫涌的程序化 Canvas 2D 琥珀绯红漏光与化学灼烧转场。在 `t = 0.00s` 首帧，标题版 A（`ACT I · GOLDEN HOUR`）即已清晰居中、沐浴于温润钨丝光晕之中，饱满呈现大号 `Playfair Display` 衬线标题、暖褐胶片乳剂底色、细腻暗角、利落左右 35mm 齿孔、复古片边编码，以及已然轻舔右侧片门边缘的一抹琥珀绯红晕光。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，一层层叠加混合的模拟胶片灼烧与有机火焰云雾自右向左对角绽放，以炽热白金卤素光核瞬间擦除揭示冷调夜幕标题版 B（`ACT II · MIDNIGHT REEL`），随后反向灼烧顺滑回归标题版 A。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 35mm 电影舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：影像创作者、创意总监、杂志感视频制作人、时尚与精品酒店品牌及发布营销团队，用于快速打造富有触感的 35mm 模拟章节转场与电影感作品集短片。
- 目标：在第 0 帧即刻交付温润且极具触感的 60fps 35mm 胶片灼烧转场动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、地道 35mm 齿孔画框、24fps 量化有机胶片颗粒、标题版 A/B 间璀璨琥珀绯红漏光切换、带静音开关的手势触发柔和胶片放映机声效、实时自定义标题文字输入、3 套胶片影调预设、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：温润、怀旧、富触感的 35mm 模拟电影美学——深邃意式浓黑影调、焙烤琥珀漏光、朱红化学晕光、细腻有机胶片颗粒与克制典雅的电影衬线排版。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/playfair-display (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/playfair-display/600.css`、`700.css`、`600-italic.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 衬线标题版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧杂志衬线字形锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/filmBurn.ts`、`src/engine/grainTile.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/sprocketGateLayer.ts`、`src/engine/layers/titlePlatesLayer.ts`、`src/engine/layers/filmBurnLeakLayer.ts`、`src/engine/layers/organicGrainLayer.ts`、`src/audio/projectorSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/FilmBurnStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderFilmBurnFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速；在 `grainTile.ts` 中按量化 24fps 胶片帧 `Math.floor(t * 24)` 预生成确定性种子颗粒瓦片，令胶片颗粒如真实赛璐珞般灵动跳动同时对 `window.__vfSeek(t)` 100% 确定可复现），并在 `window` 上暴露 `window.__vfSeek`、`window.__vfDuration = 8.0` 与 `window.__vfPlay`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[PLATE_A_TITLE]、[PLATE_B_TITLE]、[SUB_CAPTION]）、3 套精选电影章节预设（Golden Hour / Midnight Reel、Prologue / Epilogue、Chapter I / Chapter II）、3 套模拟胶片影调（默认 Amber Tungsten、Crimson Halation、Sepia Daylight）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 精微蚀刻于 35mm 片门边缘的虚构电影厂牌或编辑室印记（默认：「胶片印社」）。展示于 35mm 片边顶栏并用作导出 WebM/PNG 文件名前缀的简短虚构影像品牌名。
- [PLATE_A_TITLE] — 标题版 A 主展示衬线标题（默认：「ACT I · GOLDEN HOUR」）。以温润象牙白 `Playfair Display` 衬线呈现的开场电影章节主标题。
- [PLATE_B_TITLE] — 胶片灼烧转场后揭示的对比标题版 B 主展示衬线标题（默认：「ACT II · MIDNIGHT REEL」）。随琥珀绯红漏光退散后清晰显露的夜幕章节主标题。
- [SUB_CAPTION] — 主标题下方技术感 35mm 电影片边编码副说明（默认：「ANAMORPHIC 35MM · REEL 01」）。简短大写胶片遥测副标题（严禁包含真实胶片品牌或公历年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/warm-35mm-film-burn-wipe-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有电影标题版、片边印记与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/warm-35mm-film-burn-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
