> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 热成像红外热浪揭示转场动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深紫外暗幕（`#07061A`）60fps 确定性 FLIR 伪彩色红外热成像揭示转场动效模块，面向虚构红外光学实验室 [BRAND]（「炽瞳光学」）。在 `t = 0.00s` 首帧，高饱和红外热场即已耀眼绽放、锐利清晰——绝非空黑虚无——呈现一团绚丽的 Ironbow 铁红热谱热力光晕（`#2E1065` -> `#C026D3` -> `#F97316` -> `#FEF08A`），在居中锐利展示字标（[PRIMARY_READOUT] · [KELVIN_VALUE]，默认 `THERMAL LOCK · 342.6 K`）背后脉动放射，四周配以精密光学瞄准角括号与稳落右侧纵轴的校准开尔文温标柱（`290 K – 360 K`，与右下角胶囊保持宽裕间距）。在 `window.__vfSeek(t)` 驱动的 7.5 秒确定性无缝循环中，丝滑的程序化 Canvas 热场与发光等温轮廓波纹层层向外扩散，同时实时光学遥测徽章与温标游标在 `SCAN MODE` 与 `PEAK SIGNAL`（源自 [MODE_STATES]）之间利落切换并无痕回归 `t = 0.00s`。首屏加载时仅展示居中占据 >= 84% 视觉焦点的实时 60fps 红外热成像舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：动效设计师、AI 与硬科技产品发布团队、创意总监、音乐视觉导演以及制作高对比伪彩色红外片头转场的影像创作者。
- 目标：从 `t = 0.00s` 首帧即刻交付迷人耀眼的 60fps Ironbow FLIR 伪彩色热浪揭示转场，支持 `window.__vfSeek(t)` 确定性逐帧寻址、程序化 Canvas 热力光晕与涟漪等温轮廓线、清晰锐利的 `THERMAL LOCK · 342.6 K` 展示排版、带动态指针的校准纵置开尔文温标柱、`SCAN MODE` 与 `PEAK SIGNAL` 顺畅切换、手势触发声呐脉冲 Web Audio 开关、实时读数与开尔文温度编辑、3 套伪彩色红外调色表、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：高精密红外光学仪器美学——深邃紫外虚空、炽烈 Ironbow 紫红/炽橙/白炽黄热羽、清晰等温轮廓波纹以及严谨克制的科学遥测排印。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示、无衬线与等宽字体令牌。绘制 Canvas 2D 展示文字与开尔文刻度前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧锐利对齐。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/thermal.ts`、`src/engine/ironbowLut.ts`、`src/engine/thermalField.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/heatmapBloomLayer.ts`、`src/engine/layers/isothermContoursLayer.ts`、`src/engine/layers/kelvinScaleLayer.ts`、`src/engine/layers/opticalTelemetryLayer.ts`、`src/audio/sonarPingSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/ThermalStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderThermalFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝循环，支持 0.5x–2.0x 变速）：依托 `ironbowLut.ts` 中预计算的 256 级 RGB Ironbow 色彩查找表，离屏计算低分辨率标量热场并平滑插值放大，再以全 DPR 叠加锐利矢量等温轮廓圈，在零 WebGL 依赖下稳锁 60fps 并对 `window.__vfSeek(t)` 100% 像素级可复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.5` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[PRIMARY_READOUT]、[KELVIN_VALUE]、[MODE_STATES]）、3 套热感揭示预设（`THERMAL LOCK · 342.6 K`、`HEATWAVE CORE · 354.2 K`、`CRYO PULSE · 298.8 K`）、3 套伪彩色红外查找表（默认 Ironbow FLIR `#07061A`/`#2E1065`/`#C026D3`/`#F97316`/`#FEF08A`、Lava Core `#09050B`/`#450A0A`/`#DC2626`/`#F59E0B`/`#FEF9C3`、Arctic IR `#050914`/`#1E1B4B`/`#0284C7`/`#22D3EE`/`#F0FDFA`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于左上光学瞄准角标内的虚构红外光学实验室名（默认：「炽瞳光学」）。显示于瞄准框抬头并用作导出 WebM/PNG 文件名前缀的简短虚构热感机构名。
- [PRIMARY_READOUT] — 浮现于 Ironbow 热浪核心之上的居中粗体展示标题（默认：「热感锁定」）。与实时开尔文温度读数锐利配对的精炼 2 词大写光学标题。
- [KELVIN_VALUE] — 与主标题配对的校准峰值开尔文温度读数（默认：「342.6 K」）。紧随主标展示并与右侧纵置开尔文温标游标同步的科学温标值（严禁包含公历年份）。
- [MODE_STATES] — 以竖线分隔的两段光学转场状态徽章文案（默认：「扫描模式 | 峰值信号」）。以 ` | ` 分隔的两枚简短状态词，随热浪达峰自然切换。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/thermal-heatwave-reveal-transition（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、温标值、状态文案与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/thermal-heatwave-reveal-transition?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
