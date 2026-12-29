> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 包豪斯动态几何网格开场动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血暖调图纸米白（`#F5F2EA`）60fps 确定性包豪斯几何动态网格开场动效，采用原色绯红（`#D62828`）、钴蓝（`#1D4ED8`）、镉黄（`#EAB308`）与墨黑（`#111111`）互锁几何色块，沿利落 `1px` 辅助构图线轨顺滑滑行并完成精准 90° 机械旋转。在 `t = 0.00s` 首帧，戏剧化的不对称包豪斯海报网格即已锁定成型、饱满呈现——醒目大号几何无衬线 `Space Grotesk` 主标题（[HEADLINE]，默认 `FORM FOLLOWS MOTION`）、粗黑建筑分割线、利落 [SUBTITLE] 副标题、细线构图网格、十字对位标，以及以经典现代主义网格排布的圆、四分之一弧、正方形与直角三角形几何模块。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，几何模块依次执行四段干脆利落的 90° 机械旋转与正交轨道滑动并带弹簧卡位锁定，同时严格守护独立排版区，确保桌面端与移动端任何时刻均零遮挡文字。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 包豪斯海报舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：设计工作室、动态视觉总监、创意代理公司、艺术展览策划及追求博物馆级现代主义开场片头的科技与设计品牌创始人。
- 目标：在 `t = 0.00s` 首帧即刻交付醒目锁定的 60fps 包豪斯动态网格海报，支持 `window.__vfSeek(t)` 确定性逐帧寻帧、圆/方/三角互锁模块沿细线构图轨精准 90° 机械旋转与滑移、带静音开关的手势触发机械木鱼/直尺咔哒 Web Audio 声效、实时自定义标题输入、3 套纸张颜料配色方案、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：博物馆级现代主义精密质感——温润棉质图纸、纯粹克制的红蓝黄三原色颜料、墨黑几何无衬线字形、纤细制图参考线与精准机械卡位节拍。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 排版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧几何无衬线字形锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/bauhaus.ts`、`src/engine/paperGrain.ts`、`src/engine/kinematics.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/draftingRailsLayer.ts`、`src/engine/layers/geometricBlocksLayer.ts`、`src/engine/layers/typographyBlockLayer.ts`、`src/audio/woodblockSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/BauhausStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderBauhausFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速；在 `paperGrain.ts` 中一次性预生成精微确定性棉质图纸纹理离屏瓦片，确保渲染稳锁 60fps 且对 `window.__vfSeek(t)` 100% 可复现），并在 `window` 上暴露 `window.__vfSeek`、`window.__vfDuration = 8.0` 与 `window.__vfPlay`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HEADLINE]、[SUBTITLE]、[FOLIO_CODE]）、3 套现代主义主标题预设（Form Follows Motion、Primary Grid Study、Kinetic Architecture）、3 套包豪斯纸张颜料配色方案（默认 Drafting Paper `#F5F2EA`、Graphite Blueprint `#14161B`、Archival Ochre `#EFE6D0`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 蚀刻在海报底栏构图线上的虚构现代主义设计工坊名（默认：「形构工坊」）。展示于细线边栏并用作导出 WebM/PNG 文件名前缀的简短虚构设计工作室名。
- [HEADLINE] — 大写包豪斯几何展示主标题（默认：「FORM FOLLOWS MOTION」）。2 至 4 个醒目大写词汇，稳稳锁定于独立保护的不对称排版区内。
- [SUBTITLE] — 粗黑分割线下方的现代主义宣言副标题（默认：「GEOMETRIC RHYTHM · MODULAR EDITION」）。简练大写副标文案（严禁包含公历日期或年份）。
- [FOLIO_CODE] — 印制于边轨角落的技术制图网格索引编码（默认：「GRID 04 · 90° DETENT」）。简短海报技术图号编码（零公历年份或真实机构名称）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/bauhaus-kinetic-grid-opener-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标题、副标题、工坊署名与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bauhaus-kinetic-grid-opener-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
