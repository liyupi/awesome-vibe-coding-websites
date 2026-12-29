> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 全息镭射礼盒 3D 开箱动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深黑曜石（`#07080F`）60fps 确定性 3D 奢华典藏礼盒开箱揭示动效，呈现流光溢彩的棱镜镭射箔等轴测 3D 礼盒、随视角流转的菲涅尔彩虹镜面折边（`#38E8FF`、`#E879F9`、`#FDE68A`、`#818CF8`）、微亮磁吸缝光线、顺滑悬浮升起的磁吸盒盖、被倾斜发光轨道环绕旋的发光多面体水晶奖章，以及利落悬浮磨砂玻璃徽章（[EDITION_BADGE]，默认 `LIMITED EDITION · SERIES 01`）。在 `t = 0.00s` 首帧，熠熠生辉的等轴测全息礼盒、磁吸微光缝线、柔和黑曜石地面焦散倒影以及搭配 [BRAND]（默认 `以太典藏`）的磨砂玻璃悬浮徽章即已居中定格、璀璨夺目——绝不以漆黑空白画布开场。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，磁吸盒盖优雅垂直悬浮升起，多面体水晶奖章沐浴着柔和体积棱镜光柱缓缓升出，周围环绕双层前后穿插的倾斜光环与上升微星芒，随后优雅回落并磁吸合盖无缝复归第 0 帧。首屏加载时仅展示占据 >= 82% 视觉焦点的实时 60fps 开箱舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：新品发布导演、奢华电商与潮玩品牌、游戏及数字藏品工作室、策划年度限量发售的独立 SaaS 创始人与动效设计师。
- 目标：在 `t = 0.00s` 首帧即刻交付璀璨灵动的 60fps 3D 全息典藏礼盒开箱动效，支持 `window.__vfSeek(t)` 确定性逐帧寻帧、解析式棱镜彩虹箔倒角着色、磁吸盒盖平滑悬浮、带真实前后深度交错轨道光环的旋转多面体水晶奖章、悬浮 `LIMITED EDITION · SERIES 01` 磨砂玻璃徽章、带静音开关的手势触发清脆水晶风铃 Web Audio 声效、实时限量文案编辑、3 套全息镭射箔色板、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：雕塑级奢华限量发售光韵——丝绒深黑曜石暗场、刀锋般精致的银虹全息镭射箔折边、折射切割水晶几何与悬浮磨砂玻璃克制美学。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 悬浮限量徽章文字前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧字体锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/unbox.ts`、`src/engine/isoMath.ts`、`src/engine/holographicShader.ts`、`src/engine/timeline.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/stageBackdropLayer.ts`、`src/engine/layers/collectorBoxLayer.ts`、`src/engine/layers/crystalMedallionLayer.ts`、`src/engine/layers/floatingBadgeLayer.ts`、`src/audio/crystalSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/UnboxStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderUnboxFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速；在 `isoMath.ts` 中采用精确 3D 等轴测/透视投影数学，并在 `holographicShader.ts` 中通过解析式多段菲涅尔彩虹箔渐变与由远及近的多面体画家排序渲染，确保零 WebGL 依赖稳锁 60fps 且对 `window.__vfSeek(t)` 100% 可复现），并在 `window` 上暴露 `window.__vfSeek`、`window.__vfDuration = 8.0` 与 `window.__vfPlay`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[EDITION_BADGE]、[MEDALLION_TITLE]、[SERIAL_CODE]）、3 套限量发售预设（以太典藏 · SERIES 01、流光秘匣 · SERIES 02、日冕棱镜 · EDITION 09）、3 套全息镭射箔配色（默认 Prismatic Foil 青/兰紫/香槟金/靛蓝配 `#07080F`、Opal Frost 珠光水蓝/玫粉/银白配 `#080A14`、Solar Chrome 琥珀金/珊瑚红/紫罗兰配 `#09070E`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 浮雕印于限量徽章上方的虚构奢华工坊或典藏署名（默认：「以太典藏」）。展示于礼盒封章并用作导出 WebM/PNG 文件名前缀的简短虚构设计品牌或限量发行名。
- [EDITION_BADGE] — 悬浮磨砂玻璃胶囊内的核心大写限量标签（默认：「LIMITED EDITION · SERIES 01」）。展示于微光磨砂玻璃徽章内的利落典藏系列标（严禁包含公历日期或年份）。
- [MEDALLION_TITLE] — 水晶奖章悬浮巅峰态揭示的精炼奖章名（默认：「PRISM AWARD」）。轻盈展示于序列号旁的 1–2 词奖章徽称。
- [SERIAL_CODE] — 静默蚀刻于徽章下方的等宽典藏限量编号（默认：「NO. 001 / 500 · FOIL SEAL」）。虚构典藏序号印记（零公历年份或真实商标品牌名）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/holographic-product-box-unbox（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写工坊名、限量徽章、奖章称谓、编号与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/holographic-product-box-unbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
