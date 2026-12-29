> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 复古机械翻页牌发布计数动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血哑光炭黑画布（`#0C0D10`）60fps 确定性动效模块，呈现精密机加工风格的复古机械翻页发布看板。主行 14 列超大尺寸大写字符翻页片与同步副行遥测信息牌自左向右依次翻涌，依次揭示四大高燃产品发布里程碑（[PHRASE_1]「重磅发布」、[PHRASE_2]「提速 4.8 倍」、[PHRASE_3]「零延迟响应」、[PHRASE_4]「即刻上线」），具备真实上下翻页片明暗受光与动态投影深度、精密中轴金属铰链销、暖琥珀色 LED 指示灯、手势触发的程序化 Web Audio 机械咔哒声效，以及对外暴露的 `window.__vfSeek(t)` 确定性时间轴控制。首屏加载时仅展示居中占据 75% 以上视觉焦点的实时循环 60fps 翻页牌舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：产品创始人、开发者工具团队、发布营销人员以及打造复古工业质感产品发布预告、版本更新片头与里程碑循环动效的动效工程师。
- 目标：首屏即刻呈现工业级精密质感的 60fps 机械翻页发布动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、实时里程碑预设与自定义短语编辑、带静音开关的手势触发 Web Audio 机械咔哒声效、时间轴拖轨与倍速控制、真实离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：触感厚重、精密机加工、工业秩序、富有律动与权威感——哑光深炭阳极氧化铝合金机身搭配暖钨丝琥珀 LED 微光与干脆利落的机械翻页节拍。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/barlow-condensed/600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义窄体展示字、正文字体与等宽字体变量。在首次 Canvas 2D 绘制前显式等待 `document.fonts.ready`，确保第 0 帧 Barlow Condensed 大写字形锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/splitFlap.ts`、`src/engine/drumSequence.ts`、`src/engine/flapPhysics.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/chassisLayer.ts`、`src/engine/layers/flapTileLayer.ts`、`src/engine/layers/ledRailLayer.ts`、`src/engine/layers/telemetryFooterLayer.ts`、`src/audio/mechanicalClackSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/SplitFlapStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderSplitFlapFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`，确保无头视频录制器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素完全一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[PHRASE_1]、[PHRASE_2]、[PHRASE_3]、[PHRASE_4]）、配对副行遥测短语（「边缘引擎」、「亚毫秒核心」、「全球网格」、「即刻部署」）、3 套一键里程碑预设（产品发布里程碑、服务端遥测、硬件新品首发）、4 套机加工配色方案、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 镌刻在机械翻页看板顶部金属面板上的虚构公司或产品名称（默认：「隼翼实验室」）。精致激光刻蚀于深炭铝合金机身铭牌并用作导出 WebM/PNG 文件名前缀的简短虚构科技品牌名。
- [PHRASE_1] — 第 1 阶段翻页牌主标题（最多 14 个大写字符）（默认：「NEW RELEASE」）。14 列主翻页行首先揭示的产品发布里程碑短语。
- [PHRASE_2] — 第 2 阶段翻页牌主标题（最多 14 个大写字符）（默认：「4.8X FASTER」）。突出核心性能倍速或量化突破的第 2 阶段发布里程碑。
- [PHRASE_3] — 第 3 阶段翻页牌主标题（最多 14 个大写字符）（默认：「ZERO LATENCY」）。凸显底层架构低延迟或高可靠性的第 3 阶段发布里程碑。
- [PHRASE_4] — 第 4 阶段翻页牌主标题（最多 14 个大写字符）（默认：「SHIP TODAY」）。以有力行动号召收尾完整循环的第 4 阶段发布里程碑。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/retro-split-flap-launch-counter-motion（默认：保留；删除此行可移除；注意本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主副翻页短语、面板铭牌与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/retro-split-flap-launch-counter-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
