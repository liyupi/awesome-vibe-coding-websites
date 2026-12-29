> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 桌面到移动端响应式变形动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血精致黑曜石板画布（`#090C13`）60fps 确定性 SaaS 响应式展示动效模块，居中呈现一枚极简抽象磨砂玻璃悬浮视口（严格杜绝任何商用硬件专利轮廓、刘海或灵动岛缺口），并在 `t = 0.00s` 首帧即以鲜活饱满的 1440px 桌面三栏 Bento 仪表盘完整亮相。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，外层玻璃画框、圆角弧度、自适应导航壳层（左侧导航轨 → 紧凑顶栏 → 移动端底部标签栏）以及全部内部 Bento 卡片均经由丝滑弹簧矩形插值，连续跨越三大断点流畅变形：桌面端（1440px）→ 平板端（768px）→ 移动端（390px）→ 弹回桌面端（1440px）。视口上方悬停一枚锐利的实时等宽像素宽度标尺胶囊（`DESKTOP · 1440px` → `TABLET · 768px` → `MOBILE · 390px`），连接精密建筑感游标刻度细线与三枚断点指示胶囊。搭配断点锁定时触发的手势门控清脆机械点击 Web Audio 音效、3 套 SaaS Bento 预设、4 套深色玻璃配色、实时品牌与 KPI 编辑、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及 React/Motion、GSAP、Plain HTML 三引擎实时同步代码抽屉。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 响应式变形舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）。

- 受众：SaaS 创始人、设计系统工程师、产品设计师与创意代理总监，用于在首屏循环视觉、产品发布短片与社交媒体展示流畅的跨断点响应式工艺。
- 目标：在第 0 帧即刻交付极具几何精密感与丝滑流畅度的 60fps 桌面-平板-移动端响应式 Bento 变形动效，支持 `window.__vfSeek(t)` 确定性寻帧、顺滑 FLIP 弹簧卡片矩形插值、实时等宽像素标尺计数器、带静音开关的手势触发清脆机械点击转场音效、3 套 SaaS Bento 预设、实时文案/指标编辑、4 套深色玻璃配色、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：极简、磨砂玻璃建筑精密感、富触感的 Bento 流体秩序——深邃黑曜石板底色与电光钴蓝-紫罗兰高光边线、翡翠绿实时指标及丝滑布局几何相得益彰。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 关键指标数字与宽度标尺读数前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧字形锐利。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/responsiveMorph.ts`、`src/engine/layoutSpring.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/stageGridLayer.ts`、`src/engine/layers/viewportFrameLayer.ts`、`src/engine/layers/bentoTilesLayer.ts`、`src/engine/layers/widthTickerLayer.ts`、`src/audio/tactileClickSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/ResponsiveMorphStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderResponsiveMorphFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），采用解析弹簧阻尼 FLIP 矩形插值算法在桌面（1440px）、平板（768px）与移动（390px）三套卡片布局间丝滑过渡，杜绝任何中段卡片重叠或文字裁切，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HERO_METRIC]、[HERO_LABEL]、[DELTA_BADGE]）、3 套精选 SaaS 仪表盘预设（Analytics Suite、Cloud Telemetry、Commerce Pulse）、4 套黑曜玻璃配色方案（默认 Obsidian Cobalt、Midnight Emerald、Slate Violet、Graphite Coral）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 展示于变形视口顶栏的虚构 SaaS 产品名称（默认：「矢流云析」）。显示于响应式界面壳层并用作导出 WebM/PNG 文件名前缀的简短虚构应用名。
- [HERO_METRIC] — 展示于核心 Bento 曲线卡内的主等宽指标数字（默认：「$84,920」）。贯穿三大断点锚定主折线图卡片的醒目等宽 KPI 数值。
- [HERO_LABEL] — 描述核心指标卡的精炼副标题（默认：「月度净交易额」）。排布于主折线 KPI 上方的 2–4 字清晰指标说明。
- [DELTA_BADGE] — 固定于主指标旁的正向增长徽标（默认：「+18.4% 实时」）。体现实时增速或可用率的精炼翡翠状态徽标（严禁出现公历日期或年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/desktop-to-mobile-responsive-morph（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有指标标签、应用壳层标题与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/desktop-to-mobile-responsive-morph?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
