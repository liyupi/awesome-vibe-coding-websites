> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 聚光光标产品导览缩放动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血黑曜极光画布（`#080B12`）60fps 确定性 SaaS 新功能发布镜头推拉导览动效模块。自 `t = 0.00s` 首帧起，一座精雕细琢的微型磨砂玻璃 SaaS 应用窗口（[BRAND]「光流工作台」）即以 `1.00x` 原始焦距居中锐利呈现，内置工作区标题栏、分段筛选标签（「Overview」| [TAB_ACTIVE]「Automations」|「Metrics」）及结构化自动化工作流卡片，同时一枚发光矢量聚光光标已悬停在标签栏附近并投射柔和玻璃径向光晕。在由 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，光标沿自然贝塞尔曲线顺滑滑行、点击分段筛选标签、触发丝滑弹性镜头推进（`1.00x -> 1.45x`）聚焦到交互式自动化开关行（[TOGGLE_TITLE]「Zero-Downtime Edge Sync」），伴随清脆同心点击涟漪拨动开关、见证实时状态徽章翻转为翡翠绿（[STATUS_LIVE]「Deployed · 18ms」），再优雅拉回 `1.00x` 无缝循环，并配有手势触发的清脆点击/弹出 Web Audio 声效（带静音开关）。首屏加载时仅展示居中占据 >= 80% 视觉焦点的实时循环 60fps 极光玻璃舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：SaaS 创始人、产品营销人员、设计工程师与发布片创作者，用于无需繁琐录屏即可产出高级光标聚焦功能发布短片。
- 目标：在第 0 帧即刻交付锐利通透、交互感十足的 60fps SaaS 聚光光标导览动效，支持 `window.__vfSeek(t)` 确定性逐帧寻址、实时工作流文案自定义、极光玻璃主题预设、带静音开关的手势触发清脆点击与开关弹出声效、时间轴拖轨与倍速控制、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：锐利、现代 SaaS 玻璃感、极光纵深、弹性触感与高管清晰度——磨砂黑曜界面被电光青光标聚光与实时翡翠绿部署确认点亮。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义界面展示字、等宽字体与正文字体令牌。绘制 Canvas 2D 界面标签前显式等待 `document.fonts.ready` 并立即重绘，确保第 0 帧微型应用窗口文字锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/walkthrough.ts`、`src/engine/cameraRig.ts`、`src/engine/cursorPath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/auroraBackdropLayer.ts`、`src/engine/layers/appWindowLayer.ts`、`src/engine/layers/automationRowsLayer.ts`、`src/engine/layers/spotlightCursorLayer.ts`、`src/audio/uiClickPopSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/WalkthroughStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderWalkthroughFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`，确保无头视频录制器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TAB_ACTIVE]、[TOGGLE_TITLE]、[STATUS_LIVE]）、伴随工作区规则卡片（「Regional Failover Mesh」、「Adaptive Rate Guard」）、3 套一键导览预设（边缘自动化部署、AI 安全护栏开关、实时缓存同步）、3 套极光玻璃配色（默认黑曜极光、午夜玫瑰、北欧冷岩）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 展示在微型磨砂应用窗口顶部栏的虚构 SaaS 工作区品牌名（默认：「光流工作台」）。显示于微型窗口面包屑并用作导出 WebM/PNG 文件名前缀的简短虚构产品名。
- [TAB_ACTIVE] — 聚光光标首先点击的目标分段筛选标签文案（默认：「Automations」）。开场光标滑行并点击的窗口中段筛选标签。
- [TOGGLE_TITLE] — 弹性镜头拉近聚焦的核心自动化开关行标题（默认：「Zero-Downtime Edge Sync」）。在 1.45x 镜头放大特写下被拨动开启的主交互功能行。
- [STATUS_LIVE] — 开关激活瞬间翻转为翡翠绿的实时状态徽章文案（默认：「Deployed · 18ms」）。带脉动圆点的锐利等宽确认胶囊文字。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/spotlight-cursor-walkthrough-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写工作区名称、分段标签、规则行标题、状态徽章与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/spotlight-cursor-walkthrough-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
