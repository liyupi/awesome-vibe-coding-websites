> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑蓝图正交立面绘制动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血氰版普鲁士蓝（`#0A2540`）60fps 确定性建筑制图与 CAD 正交立面揭示动效模块，面向虚构建筑事务所 [BRAND]（「青衡制图」）。在 `t = 0.00s` 首帧，精密严谨的建筑图纸即已清晰入画——绝非空白蓝纸——包含锐利 `1px` 白色主次建筑网格线、图框坐标刻度、线条利落的现代主义悬挑展亭正交立面（轻盈悬挑屋面、玻璃幕墙竖梃、纤细钢构立柱、架空露台与地下基础基准线），以及规范的等宽制图标题标注（[DRAWING_TITLE]，默认 `CANTILEVER PAVILION · SOUTH ELEVATION`）。在 `window.__vfSeek(t)` 驱动的 7.5 秒确定性无缝循环中，一道发光青色 CAD 十字准线（`#38BDF8`）携实时 X/Y 毫米坐标沿主结构轴平稳扫掠，顺次绘出精准尺寸延伸箭头（由 [SPAN_DIMENSIONS] 解析的 `14,400 mm`、`4,800 mm`、`SCALE 1:50`）、斜向结构剖面填充线与技术修订标注（[REVISION_CODE]，默认 `SHEET A-102 · REV C · VERIFIED`），随后无痕回归 `t = 0.00s`。首屏加载时仅展示居中占据 >= 84% 视觉焦点的实时 60fps 建筑蓝图舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：建筑事务所、工业与硬件设计团队、工程技术公司、创意前端开发者以及希望展现精密制图工艺的技术创始人。
- 目标：在 `t = 0.00s` 首帧即刻呈现锐利严谨的 60fps 氰版普鲁士蓝 CAD 正交立面动效，支持 `window.__vfSeek(t)` 确定性逐帧寻址、`1px` 白色建筑网格线、发光青色制图十字准线沿结构轴扫掠、动态尺寸箭头（`14,400 mm`、`4,800 mm`、`SCALE 1:50`）与技术修订引线标注、手势触发机械制图笔滴答 Web Audio 开关、实时立面规格编辑、3 套专业工程蓝图配色、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：精密建筑氰版蓝图工程美学——深沉普鲁士蓝晒图纸、纤毫毕现的 `1px` 白色制图墨线、发光青色 CAD 十字准线遥测以及克制规整的等宽工程排印。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/ibm-plex-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示、无衬线与等宽字体令牌。绘制 Canvas 2D CAD 尺寸标注与图签文字前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧锐利对齐。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/blueprint.ts`、`src/engine/draftingMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/cyanotypeGridLayer.ts`、`src/engine/layers/pavilionElevationLayer.ts`、`src/engine/layers/dimensionArrowsLayer.ts`、`src/engine/layers/draftingCrosshairLayer.ts`、`src/engine/layers/revisionCalloutsLayer.ts`、`src/audio/draftingTickSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/BlueprintStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderBlueprintFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝循环，支持 0.5x–2.0x 变速）：采用半像素对齐描边（`Math.round(x) + 0.5`），确保 `1px` 网格线、现代主义展亭正交立面、动态尺寸延伸箭头与发光青色十字准线坐标对 `window.__vfSeek(t)` 100% 像素级可复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.5` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[DRAWING_TITLE]、[SPAN_DIMENSIONS]、[REVISION_CODE]）、3 套建筑立面预设（`Cantilever Pavilion · 1:50`、`Atrium Skylight Hall · 1:100`、`Coastal Timber Deck · 1:25`）、3 套工程制图配色（默认 Cyanotype Prussian `#0A2540`、Midnight CAD Slate `#08182B`、Architectural Indigo `#0E1F47`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 蚀刻于制图图签中的虚构建筑或工程事务所名（默认：「青衡制图」）。清晰呈现于左上角工程微标并用作导出 WebM/PNG 文件名前缀的简短虚构建筑机构名。
- [DRAWING_TITLE] — 以工程大写样式渲染的建筑正交立面图名（默认：「悬挑展亭 · 南立面图」）。呈现于技术图签区的精炼建筑立面名称（严禁包含公历年份或日期）。
- [SPAN_DIMENSIONS] — 以竖线分隔的三项工程尺寸标注（总跨度、立面高度、比例尺，默认：「14,400 mm | 4,800 mm | SCALE 1:50」）。以 ` | ` 分隔的三项 CAD 尺寸参数，分别映射至顶部水平跨度箭头、右侧竖向高度箭头与比例尺铭牌。
- [REVISION_CODE] — 技术图号与修订校验标注码（默认：「图号 A-102 · C版 · 已核验」）。虚构 CAD 图纸索引与修订标识（严禁包含公历年份或日期）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/blueprint-orthographic-draw-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有图名、尺寸参数、修订标注与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/blueprint-orthographic-draw-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
