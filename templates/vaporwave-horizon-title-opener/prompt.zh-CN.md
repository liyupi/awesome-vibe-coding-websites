> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 蒸汽波地平线片头标题动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血暮靛紫（`#110826`）60fps 确定性蒸汽波与复古合成器波地平线片头动效模块，面向虚构电子厂牌 [BRAND]（「暮波声像」）。从 `t = 0.00s` 首帧起，标志性全出血 Canvas 2D 地平线场景即已炽热满载且锐利清晰——绝非昏暗空屏或残缺画面——呈现微光闪烁的暮靛紫星空、发光低多边形线框远山、稳坐地平线的耀眼橘红至品红条纹落日（`#FF9E2C` -> `#FF4D79` -> `#D91E85`）、迎面丝滑奔涌的无限透视霓虹激光网格，以及醒目的虹彩斜角镀铬展示字（[TITLE_MAIN]，默认 `MIDNIGHT SIGNAL`）配动态四角镜面星芒与清晰 [SUBTITLE_TAG] 副标。在 `window.__vfSeek(t)` 驱动的 7.2 秒确定性无缝循环中，透视网格以整数周期匀速向前推进，落日水平切条随节律顺滑下移，金属光泽渐层斜扫过镀铬字边，星芒在字母锐角清脆闪烁。首屏加载时仅展示占据 >= 86% 视觉焦点的全出血 60fps 蒸汽波地平线舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：合成器波音乐人、独立游戏预告导演、直播片头制作者、独立创作者以及打造复古未来感片头序列的品牌设计师。
- 目标：在 `t = 0.00s` 首帧即刻交付极具辨识度且锐利炫目的 60fps 蒸汽波地平线片头动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、平滑滚动的透视霓虹网格、耀眼条纹橘红品红落日、带动态星芒的虹彩镀铬主标题（`MIDNIGHT SIGNAL`）、手势触发模拟复古合成器铺底音 Web Audio 开关、实时自定义标题输入、3 套蒸汽波霓虹配色、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：经典模拟复古未来主义影院质感——深邃暮靛紫夜空、电光品红与激光青透视几何、炽热蜜橘落日余晖以及镜面级闪耀虹彩镀铬字体。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/orbitron (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/orbitron/700.css`、`800.css`、`900.css`；`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线与等宽字体令牌。绘制 Canvas 2D 镀铬字前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧斜角字形锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/vaporwave.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/twilightSkyLayer.ts`、`src/engine/layers/stripedSunLayer.ts`、`src/engine/layers/perspectiveGridLayer.ts`、`src/engine/layers/chromeTitleLayer.ts`、`src/audio/synthPadSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/VaporwaveStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderVaporwaveFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.2)` 驱动（432 帧 = 7.2s 60fps 无缝循环，支持 0.5x–2.0x 变速）：采用整数周期透视 Z 深度滚动（每 7.2 秒精确滚过 12 格）、周期性条纹落日切片、确定性镀铬扫光与四角菱形星芒。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.2` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TITLE_MAIN]、[SUBTITLE_TAG]、[SIGNAL_CODE]）、3 套复古合成器波标题预设（`MIDNIGHT SIGNAL`、`NEON HORIZON`、`SYNTH ODYSSEY`）、3 套蒸汽波霓虹配色（默认 Sunset Magenta `#FF9E2C`/`#FF2AA4`/`#22E4FF`、Miami Cyan `#22E4FF`/`#A855F7`/`#F472B6`、Solar Dusk `#FBBF24`/`#F43F5E`/`#818CF8`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于镀铬主标上方的虚构合成器厂牌或工作室名（默认：「暮波声像」）。展示于精致微标头并用作导出 WebM/PNG 文件名前缀的简短虚构厂牌名。
- [TITLE_MAIN] — 居中横跨蒸汽波地平线的虹彩镀铬展示主标题（默认：「MIDNIGHT SIGNAL」）。2 至 3 个粗体大写词，以闪耀斜角镀铬 `Orbitron` 搭配镜面星芒渲染。
- [SUBTITLE_TAG] — 发光电光青宽字距副标题，清晰悬于镀铬主标之下（默认：「合成波典藏 · 高保真立体声」）。简练宽字距复古副标，严禁包含任何公历年份或真实作品名。
- [SIGNAL_CODE] — 置于下地平线边轨的复古广播频道代号（默认：「CH-04 · 模拟锁定」）。简短虚构广播呼号（严禁出现任何公历年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/vaporwave-horizon-title-opener（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标、副标、频道呼号与预设文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/vaporwave-horizon-title-opener?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
