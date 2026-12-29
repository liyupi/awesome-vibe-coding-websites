> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态铬金变形转场动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃午夜黑画布（`#06070B`）60fps 确定性动效模块，呈现电影级液态水银铬金变形转场动画，在两大建筑级高对比度展示场景（`SCENE A · [SCENE_A_TITLE]` 与 `SCENE B · [SCENE_B_TITLE]`）之间顺滑切换。在 `t = 0.00s` 首帧，核心视觉舞台即已丰满、锐利、引人入胜：场景 A（`SCENE A · SYNTHESIS`）以雕塑感银白 `Syne 800` 标题居中排布于精密光学十字准线与旋转镜面玻璃环徽标之上，与此同时一道带有虹彩钴蓝（`#38BDF8`）与紫外薄膜（`#A78BFA`）菲涅尔边缘折射的高光液态铬金新月浪已然沿右侧对角边缘涌动闪烁，随后席卷整个视口丝滑揭示场景 B（`SCENE B · PRECISION`），并在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性双向循环中无缝扫回。首屏加载时仅展示居中占据 >= 78% 视觉焦点的实时循环 60fps 舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：动效设计师、创意总监、产品发布营销人员与创意技术工程师，用于打造未来感 Y2K 作品集转场、首屏片头与高光金属产品发布短片。
- 目标：在第 0 帧即刻交付极具液态镜面物理质感与虹彩折射的 60fps 铬金变形擦除动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、实时场景标题编辑与 Silver/Cobalt/Champagne 金属色系预设、带静音开关的手势触发 Web Audio 金属合成器呼啸声效、时间轴拖轨与倍速控制、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：雕塑感、液态金属、光学折射、前卫 Y2K 电影质感——深邃午夜虚空与镜面抛光水银高光、薄膜棱镜菲涅尔边光形成强烈反差。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/syne/700.css`、`800.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示字体、无衬线体与等宽字体令牌。绘制 Canvas 2D 排版前显式等待 `document.fonts.ready` 并在加载完成后立即重绘，确保第 0 帧 `Syne 800` 标题锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/chromeWipe.ts`、`src/engine/waveField.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/sceneALayer.ts`、`src/engine/layers/sceneBLayer.ts`、`src/engine/layers/liquidChromeLayer.ts`、`src/engine/layers/fresnelEdgeLayer.ts`、`src/audio/chromeWhooshSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/ChromeWipeStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderChromeWipeFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`，确保无头视频录制器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[SCENE_A_TITLE]、[SCENE_B_TITLE]、[SUB_CAPTION]）、3 套一键标题预设（Synthesis / Precision、Liquid / Kinetic、Vision / Artifact）、3 套金属色系涂装（默认 Silver、Cobalt、Champagne）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 精微蚀刻于电影视口遥测角标的虚构工作室或创意品牌名（默认：「光铬工坊」）。展示于边角通道索引并用作导出 WebM/PNG 文件名前缀的简短虚构创意工作室名。
- [SCENE_A_TITLE] — 场景 A 主展示标题（1–2 个利落短词）（默认：「SYNTHESIS」）。液态铬金浪扫过前后在场景 A 居中展示的大号 `Syne 800` 主标题。
- [SCENE_B_TITLE] — 场景 B 对比展示标题（1–2 个利落短词）（默认：「PRECISION」）。随熔融铬金浪横扫舞台动态揭示的高对比度场景 B `Syne 800` 主标题。
- [SUB_CAPTION] — 主标题下方紧凑的技术感等宽副说明（默认：「OPTICAL FLUID ENGINE · 60FPS」）。锚定主标题下方视口遥测基线的简短副标题。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/liquid-chrome-morph-wipe-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有场景标题、通道铭牌与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/liquid-chrome-morph-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
