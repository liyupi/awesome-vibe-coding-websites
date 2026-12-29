> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 青花瓷墨浪品牌片头动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血清透骨瓷白（`#FAFBFD`）60fps 确定性青花瓷东方奢华品牌片头动效，面向虚构制瓷工坊 [BRAND]（「蓝窑青花」）。在 `t = 0.00s` 首帧，博物馆级青花瓷构图即已清雅点亮、纹饰精微且锐利明晰——绝非空白白底——程序化窑变钴蓝（`#1D4ED8`）祥云卷草纹章与对称如意云肩边饰框定典雅宽字距 `Cormorant Garamond` 衬线主标题（`[TITLE_MAIN] · [EDITION_SUB]`，默认 `QINGHUA · ATELIER EDITION`，深靛蓝 `#1E3A8A`），从容悬浮于画幅下三分之一处流淌的多层青花釉浪涟漪之上。在经由 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，五重和谐青花釉浪以半透明湿钴水墨渐变悠然起伏，精细祥云团花纹饰同步轻柔呼吸，柔和明亮的瓷釉镜面反光斜向掠过骨瓷胎面，令瓷质光泽跃然屏上且绝不降低文字对比度。首屏加载时仅展示居中占据 >= 84% 视觉焦点的实时 60fps 青花瓷釉舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：高定工艺工坊、陶瓷与青花瓷品牌、精致餐饮影像团队、艺术博物馆展览、香氛屋及追求清雅青花东方片头的编辑级动效设计师。
- 目标：在 `t = 0.00s` 首帧即刻交付典雅完整的 60fps 青花瓷墨浪品牌片头，支持 `window.__vfSeek(t)` 确定性逐帧定位、精致钴蓝祥云纹章、多层流动窑变钴蓝釉浪、瓷釉镜面扫光、带静音开关的手势触发清越瓷磬 Web Audio 声效、实时自定义标题与版本、3 套窑釉色板、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部 CDN 的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：传世青花博物馆级静奢美学——清透骨瓷玉白釉底、深邃窑变钴蓝与靛青晕染、精妙卷云花卉线描与从容编辑秩序。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/cormorant-garamond/400.css`、`500.css`、`600.css`、`700.css`、`400-italic.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义衬线体、无衬线体与等宽字体令牌。绘制 Canvas 2D 衬线排版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧古典字形锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/porcelain.ts`、`src/engine/glazeMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/boneChinaLayer.ts`、`src/engine/layers/cloudMedallionLayer.ts`、`src/engine/layers/cobaltWaveLayer.ts`、`src/engine/layers/porcelainTitleLayer.ts`、`src/engine/layers/glazeShimmerLayer.ts`、`src/audio/porcelainChimeSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/PorcelainStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderPorcelainFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），在 `glazeMath.ts` 中对五重钴蓝釉浪、祥云呼吸周期与斜向瓷釉镜面扫光全部采用严格整数时间谐波与闭式周期函数，确保 `t = 0.00s` 与 `t = 8.00s` 对 `window.__vfSeek(t)` 逐像素零接缝重合，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TITLE_MAIN]、[EDITION_SUB]、[SEAL_MOTTO]）、3 套奢华青花预设（Qinghua · Atelier Edition、Lanyao · Glaze Study、Cobalt Sea · Kiln Reserve）、3 套陶瓷窑釉色板（默认 Bone-China Cobalt `#FAFBFD`/`#1D4ED8`/`#1E3A8A`、Imperial Midnight Kiln `#F3F6FB`/`#1E40AF`/`#172554`、Celadon Mist Glaze `#F4F9F7`/`#0F766E`/`#134E4A`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 镌刻在顶部青花冠徽内的虚构制瓷工坊名称（默认：「蓝窑青花」）。展示于上方莲瓣纹章内并用作导出 WebM/PNG 文件名前缀的简短虚构陶瓷工坊或高定工艺品牌名。
- [TITLE_MAIN] — 居中悬浮于骨瓷画心的典雅衬线展示主标（默认：「QINGHUA」）。1 至 2 个雅致大写奢华词汇，以深靛蓝宽字距 `Cormorant Garamond` 衬线呈现。
- [EDITION_SUB] — 细密钴蓝卷云分割符下方的典藏或工坊版本标示（默认：「ATELIER EDITION」）。凝练宽字距大写版本标识（视觉组合为 `QINGHUA · ATELIER EDITION`，零公历年份）。
- [SEAL_MOTTO] — 锚定于下细线与釉浪之间的精微陶瓷材质铭文（默认：「KILN COBALT · BONE CHINA GLAZE」）。呈现于流动青花釉浪之上的简短诗意工艺副标（不含公历日期或真实品牌）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/porcelain-ink-wave-title-sting（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标、版本标示、工坊署名与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/porcelain-ink-wave-title-sting?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
