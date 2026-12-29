> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黏土风 3D 应用特性弹跳动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血暖哑光奶白（`#FBF6F0`）60fps 确定性黏土拟态（Claymorphism）3D 消费级应用特性高光轮播动效模块，面向虚构应用工作室 [BRAND]（「鹅卵石日记」）。在 `t = 0.00s` 首帧，三枚丰润雕塑感的 3D 哑光粉彩黏土特性卡片——开心果绿（`#A7E3C2`，展示 `[CARD_ONE]`，默认 `Zero Setup`）、珊瑚粉橙（`#FF9F89`，展示 `[CARD_TWO]`，默认 `Instant Sync`）与天空淡紫（`#C4B5FD`，展示 `[CARD_THREE]`，默认 `Works Offline`）——即已饱满轻盈地悬浮于占据 >= 84% 视觉焦点的画面中央，拥有饱满 `32px` 大圆角、细腻左上柔光内倒角与右下温润内阴影、彩色桌面漫射投影、专属 3D 黏土微雕塑图标以及超大立体黏土勾选球徽章。在 `window.__vfSeek(t)` 驱动的 6.8 秒确定性无缝循环中，三枚黏土卡片沿错相正弦曲线优雅轻浮，并依次执行富有弹性挤压与拉伸形变的弹簧微压，将各自的超大 3D 哑光勾选球逐一弹出并绽开粉彩黏土微珠火花，最后齐齐定格于欢快已勾选状态并柔顺回弹至第 0 帧。首屏加载时仅展示实时 60fps 黏土拟态舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：消费级应用创始人、移动端体验设计师、独立 SaaS 开发者以及打造温暖触感 3D 特性展示片的产品市场团队。
- 目标：在 `t = 0.00s` 首帧即刻呈现极富触感与欢愉气质的 60fps 黏土拟态 3D 应用特性弹跳动效，支持 `window.__vfSeek(t)` 确定性寻帧、开心果绿/珊瑚橙/天空紫三卡真实内外双重哑光黏土光影、错落弹簧挤压与超大 3D 勾选球弹跳（`Zero Setup`、`Instant Sync`、`Works Offline`）、手势触发温润木琴马林巴清脆弹音 Web Audio 开关、实时卡片文案编辑、3 套粉彩黏土色板、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：欢快丰润的雕塑触感温度——哑光粉彩软陶黏土、柔和暖阳奶白棚灯、Q 弹弹簧挤压物理与明朗易读的视觉层次。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/nunito (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径干净部署为静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/nunito/600.css`、`700.css`、`800.css`、`900.css`；`@fontsource/plus-jakarta-sans/400.css`、`500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线与等宽字体令牌。绘制 Canvas 2D 圆润卡片主标前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧居中锐利。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/clay.ts`、`src/engine/springPhysics.ts`、`src/engine/clayPrimitives.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/creamBackdropLayer.ts`、`src/engine/layers/clayCardsLayer.ts`、`src/engine/layers/confettiBeadsLayer.ts`、`src/audio/marimbaPopSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/ClayStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderClayFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 6.8)` 驱动（408 帧 = 6.8s 60fps 无缝循环，支持 0.5x–2.0x 变速），借助 `springPhysics.ts` 中的解析欠阻尼弹簧公式与 `clayPrimitives.ts` 中的多层柔光内倒角/内阴影/漫射投影绘制器，使每张卡片挤压比、3D 勾选球过冲回弹与粉彩微珠抛物线均可通过 `window.__vfSeek(t)` 100% 像素级复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 6.8` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[CARD_ONE]、[CARD_TWO]、[CARD_THREE]）、3 套消费级应用预设（`Zero Setup · Instant Sync · Works Offline`、`Fast Scan · Cloud Vault · Family Share`、`No Ads · Daily Streak · Dark Mode`）、3 套粉彩黏土色板（默认 Pastel Trio `#FBF6F0`、Sorbet Peach & Mint `#FDF7F2`、Cloud Berry Studio `#F6F5FB`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻盈悬浮于三卡上方微型黏土胶囊中的虚构消费级应用名（默认：「鹅卵石日记」）。点缀于三卡之上并用作导出 WebM/PNG 文件名前缀的简短亲和虚构应用名。
- [CARD_ONE] — 开心果绿（`#A7E3C2`）雕塑 3D 哑光黏土卡片上的特性主标（默认：「零配置即用」）。2 至 3 个利落价值卖点词，醒目呈现于第一张丰润黏土卡片。
- [CARD_TWO] — 珊瑚粉橙（`#FF9F89`）雕塑 3D 哑光黏土卡片上的特性主标（默认：「毫秒级同步」）。2 至 3 个利落价值卖点词，醒目呈现于中央丰润黏土卡片。
- [CARD_THREE] — 天空淡紫（`#C4B5FD`）雕塑 3D 哑光黏土卡片上的特性主标（默认：「离线畅用」）。2 至 3 个利落价值卖点词，醒目呈现于第三张丰润黏土卡片。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/claymorphism-3d-app-feature-pop（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有卡片主标、卖点微注、应用名与预设文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/claymorphism-3d-app-feature-pop?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
