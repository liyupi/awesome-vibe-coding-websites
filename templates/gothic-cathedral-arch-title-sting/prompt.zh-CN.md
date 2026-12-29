> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 哥特尖拱玫瑰花窗片头动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血极黑曜石（`#09080A`）60fps 确定性新哥特教堂出版与电影预告片头动效，面向虚构暗黑学院出版印记 [BRAND]（「鸦羽典藏」）。在 `t = 0.00s` 首帧，庄严建筑圣殿构图即已炽然点亮、雕塑感凌厉且清晰非凡——绝非暗屏慢淡入——以锡灰石雕花丝（`#6B6670`）与牛血猩红（`#8C1D2C`）双线模压勾勒的宏伟哥特尖拱、对称三叶石尖饰、缓速旋转的 12 瓣几何玫瑰花窗石格光轮，以及沐浴在暖琥珀烛光呼吸中的高对比骨白羊皮纸（`#EAE4D7`）`Cinzel` 铭文主标（`[TITLE_MAIN] · [VOLUME_SUB]`，默认 `NOCTURNE · VOLUME IX`）全部完整呈现在画心。在经由 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，几何哥特玫瑰花窗石格在深黑曜对比核心后方以精确 30° 对称周期缓速旋转，暖琥珀烛光轻柔呼吸掠过石雕尖拱肋线与猩红彩窗棱角，36 颗种子香灰余烬在穹顶暗影中悠然升腾。首屏加载时仅展示居中占据 >= 84% 视觉焦点的实时 60fps 新哥特教堂舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：暗黑学院风格出版社、独立电影预告片导演、哥特文学印记、交响音乐会宣发及奇幻游戏工作室。
- 目标：在 `t = 0.00s` 首帧即刻交付极具戏剧张力的 60fps 哥特教堂尖拱片头动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、12 重对称缓转玫瑰花窗石格、暖琥珀烛光呼吸、飘浮香灰余烬、带静音开关的手势触发柔和教堂管风琴和弦 Web Audio 声效、实时自定义标题与卷次、3 套圣殿色板、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部 CDN 的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：庄严新哥特教堂戏剧美学——极黑曜石殿墙、骨白羊皮纸铭刻大字、深沉牛血猩红彩窗微光、锡灰石雕花丝与静谧暖琥珀烛影。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/cinzel (OFL-1.1)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/cinzel/500.css`、`600.css`、`700.css`；`@fontsource/cormorant-garamond/400.css`、`500.css`、`600.css`、`400-italic.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、衬线体、无衬线体与等宽字体令牌。绘制 Canvas 2D 铭刻排版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧哥特大字锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/gothic.ts`、`src/engine/traceryMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/sanctuaryStoneLayer.ts`、`src/engine/layers/roseWindowLayer.ts`、`src/engine/layers/lancetArchLayer.ts`、`src/engine/layers/gothicTitleLayer.ts`、`src/engine/layers/candlelightEmbersLayer.ts`、`src/audio/organChordSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/GothicStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderGothicFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），在 `traceryMath.ts` 中采用严格 12 重玫瑰花窗旋转对称（`(2 * Math.PI / 12) * (t / 8.0)`）、周期暖烛光谐波与闭式余烬漂移函数，确保 `t = 0.00s` 与 `t = 8.00s` 对 `window.__vfSeek(t)` 零接缝重合，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TITLE_MAIN]、[VOLUME_SUB]、[SUB_EPIGRAPH]）、3 套哥特出版预设（Nocturne · Volume IX、Requiem · Folio III、Vespers · Act II）、3 套圣殿色板（默认 Obsidian Oxblood `#09080A`/`#8C1D2C`/`#EAE4D7`、Crypt Slate Silver `#08090C`/`#5B6B82`/`#E5E7EB`、Sanctuary Amber Velvet `#0C0807`/`#9A3412`/`#F3E8D2`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 镌刻在尖拱基座石台上的虚构新哥特出版印记或制片厂名称（默认：「鸦羽典藏」）。雕铭于尖拱下方并用作导出 WebM/PNG 文件名前缀的简短虚构出版或哥特厂牌名。
- [TITLE_MAIN] — 庄重雕版新哥特展示主标题（默认：「NOCTURNE」）。以骨白羊皮纸 `Cinzel` 衬线排布的 1 至 2 个威严大写词汇。
- [VOLUME_SUB] — 嵌于牛血猩红菱徽下方的罗马数字卷次或章节标识（默认：「VOLUME IX」）。简短卷册标示（视觉组合为 `NOCTURNE · VOLUME IX`，零公历年份）。
- [SUB_EPIGRAPH] — 落于下拱石台之上的诗意斜体 `Cormorant` 题词（默认：「AN ANTHOLOGY OF SHADOW & STONE」）。凝练幽邃的卷首题铭（不含公历日期或真实出版社）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/gothic-cathedral-arch-title-sting（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标、卷次、题词与出版预设，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/gothic-cathedral-arch-title-sting?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
