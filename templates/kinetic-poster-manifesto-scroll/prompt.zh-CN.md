> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 瑞士动态宣言海报滚动动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血哑光雪花石膏纸（`#F5F4F0`）60fps 确定性瑞士粗野主义动态宣言海报动效，以醒目信号朱红（`#E03C28`）与极深墨黑（`#111111`）构筑高张力对比，让三层纪念碑级无衬线宣言字带（[BAND_ONE] 默认 `CLARITY OVER NOISE` / [BAND_TWO] 默认 `BUILT FOR SPEED` / [BAND_THREE] 默认 `ZERO BOILERPLATE`）以清晰反向水平速度错落滑行，并由刀锋般锐利的 `1px` 瑞士结构网格细线、边角十字对位标与编号索引栏（`01`、`02`、`03`）精准界定。在 `t = 0.00s` 首帧，全部三条巨幅字带、中央反白信号朱红主带、利落瑞士图号顶栏（[BRAND] 默认 `诺玛印社` 与 [FOLIO_TAG] 默认 `MANIFESTO SPECIMEN · NO. 04`）以及速度索引读数即已饱满锐利、居中定格——绝不以空白画布开场。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，相邻字带以精确整数周期的反向水平速度顺滑穿行，每隔 2.0 秒伴随紧凑节拍脉冲提速与瑞士索引条轻闪。首屏加载时仅展示占据 >= 86% 视觉焦点的实时 60fps 瑞士海报舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：设计代理公司、创意开发者、字体工作室、产品营销团队及追求高冲击力瑞士粗野主义动态宣言视觉的创始人。
- 目标：在 `t = 0.00s` 首帧即刻交付醒目锐利的 60fps 瑞士动态宣言海报，支持 `window.__vfSeek(t)` 确定性逐帧寻帧、三层纪念碑级无衬线宣言字带沿细线瑞士索引轨反向滑行、带静音开关的手势触发节奏机械咔哒 Web Audio 声效、三条宣言实时自定义输入、3 套瑞士配色方案、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：毫不妥协的瑞士粗野主义编辑权威感——典藏哑光雪花石膏纸、高能信号朱红主色带、刀锋纯黑无衬线大字、`1px` 工程细线与严密排版节拍。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。测量并绘制 Canvas 2D 无衬线跑马字带前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧字距与字形锐利精准。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/manifesto.ts`、`src/engine/paperSurface.ts`、`src/engine/kinematics.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/swissGridLayer.ts`、`src/engine/layers/kineticBandsLayer.ts`、`src/engine/layers/indexRailLayer.ts`、`src/audio/swissClickSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/ManifestoStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderManifestoFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速；为每条字带精确测量词组瓦片宽度，使每条带在 8.0s 内恰好行进整数倍周期长度，保证 `t = 8.00s ≡ 0.00s` 像素级无痕回环且对 `window.__vfSeek(t)` 100% 可复现），并在 `window` 上暴露 `window.__vfSeek`、`window.__vfDuration = 8.0` 与 `window.__vfPlay`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[BAND_ONE]、[BAND_TWO]、[BAND_THREE]、[FOLIO_TAG]）、3 套瑞士宣言预设（Clarity / Speed / Boilerplate、Craft / Systems / 60FPS、Form / Signal / Precision）、3 套瑞士配色方案（默认 Alabaster Signal `#F5F4F0`/`#E03C28`/`#111111`、Obsidian Signal `#0E0E0E`/`#E03C28`/`#F5F4F0`、Cobalt Print `#F5F4F0`/`#1D4ED8`/`#111111`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 印制于顶部瑞士图号栏的虚构印社或设计工坊名（默认：「诺玛印社」）。展示于细线瑞士顶栏并用作导出 WebM/PNG 文件名前缀的简短虚构工作室或印坊名。
- [BAND_ONE] — 顶部纪念碑级无衬线宣言主标语（默认：「CLARITY OVER NOISE」）。在 01 号带顺滑向左穿行的 2 至 4 个醒目大写词汇。
- [BAND_TWO] — 中央信号朱红反白反向速度宣言标语（默认：「BUILT FOR SPEED」）。在高冲击力朱红中心带向右反向穿行的 2 至 4 个醒目大写词汇。
- [BAND_THREE] — 底部实心与描边交替节拍宣言标语（默认：「ZERO BOILERPLATE」）。在 03 号带向左穿行的 2 至 4 个醒目大写词汇。
- [FOLIO_TAG] — 展示于右上标轨的瑞士海报样本编号（默认：「MANIFESTO SPECIMEN · NO. 04」）。简短编辑样本图号（严禁包含公历日期或年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kinetic-poster-manifesto-scroll（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写三条宣言标语、印社名、样本图号与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kinetic-poster-manifesto-scroll?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
