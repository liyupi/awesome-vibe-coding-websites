> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 赛博朋克战术 HUD 故障标题动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深碳黑（`#07080D`）60fps 确定性赛博朋克战术 HUD 故障标题片头动效，采用 45° 斜切战术青（`#00F0FF`）与信号品红（`#FF2A85`）瞄准角括号框定锐利几何无衬线与等宽标题（[TITLE_MAIN] [STATUS_TAG]，默认 `NEURAL CORE // ONLINE`）。在 `t = 0.00s` 首帧，战术 HUD 瞄准画框、45° 斜切角括号、高对比等离子白主标题、细密背景准星网格与实时坐标遥测栏即已锁定成型、清晰易读——绝非黑屏、未点亮或乱码不可辨。在 `window.__vfSeek(t)` 驱动的 7.2 秒确定性无缝循环中，耀眼的水平战术青激光扫描束扫过视窗，受控的确定性 RGB 色差微脉冲触发干脆利落的青/品红微切片同时始终保持核心白色主字一目了然，滚动方位角与矢量遥测读数与当前锁定状态 100% 同步一致。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 赛博 HUD 舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：AI 产品发布营销团队、科幻创作者、游戏工作室、网络安全主题演讲者及打造高冲击力科技标题片头的开发者工具创始人。
- 目标：在 `t = 0.00s` 首帧即刻交付锐利易读的 60fps 赛博朋克 HUD 故障标题动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、45° 斜切青/品红瞄准支架、受控 RGB 色差微脉冲、水平激光扫描束、滚动坐标遥测、带静音开关的手势触发 HUD 锁定合成啾鸣声效、实时自定义标题输入、3 套赛博霓虹配色、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：高工艺战术科幻精密感——深邃碳黑虚空、手术刀般锐利的霓虹青与信号品红边缘光、克制可控的色差故障微脉冲以及军工级清晰遥测排版。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、等宽体与无衬线字体令牌。绘制 Canvas 2D HUD 排版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧字形锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/cyberHud.ts`、`src/engine/noiseSeed.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/hudGridLayer.ts`、`src/engine/layers/chamferBracketsLayer.ts`、`src/engine/layers/glitchTitleLayer.ts`、`src/engine/layers/telemetryScanLayer.ts`、`src/audio/hudSynthSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/CyberHudStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderCyberHudFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.2)` 驱动（432 帧 = 7.2s 60fps 无缝循环，支持 0.5x–2.0x 变速；在 `noiseSeed.ts` 中采用确定性种子脉冲窗口，令每一次 RGB 色差微裂、扫描束移动与遥测坐标对 `window.__vfSeek(t)` 100% 可复现），并在 `window` 上暴露 `window.__vfSeek`、`window.__vfDuration = 7.2` 与 `window.__vfPlay`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TITLE_MAIN]、[STATUS_TAG]、[SECTOR_CODE]）、3 套科幻代号预设（Neural Core // Online、Protocol Zero // Active、Quantum Mesh // Ready）、3 套赛博霓虹配色方案（默认 Tactical Cyan/Magenta `#00F0FF`/`#FF2A85`、Acid Matrix `#39FF88`/`#00F0FF`、Crimson Overdrive `#FF2A55`/`#F59E0B`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 印制于顶部 HUD 轨道的虚构科技部门呼号（默认：「矢量实验室」）。展示于 HUD 画框角落并用作导出 WebM/PNG 文件名前缀的简短虚构科幻研发机构呼号。
- [TITLE_MAIN] — 斜杠分隔符前的赛博朋克粗体主标题（默认：「NEURAL CORE」）。2 至 3 个大写词汇，以等离子白 `Space Grotesk` 锐利渲染于瞄准视窗中央。
- [STATUS_TAG] — 与主标题同行或上下叠排的等宽斜杠状态标签（默认：「// ONLINE」）。以发光战术青 `JetBrains Mono` 呈现的简短大写战术状态标签。
- [SECTOR_CODE] — 显示于底部支架轨的技术 HUD 扇区代号（默认：「SEC-04 · LOCK ENGAGED」）。简练虚构 HUD 编号（严禁包含公历日期、年份或真实作品名）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/cyberpunk-hud-glitch-title-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标题、状态标签、扇区代号与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cyberpunk-hud-glitch-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
