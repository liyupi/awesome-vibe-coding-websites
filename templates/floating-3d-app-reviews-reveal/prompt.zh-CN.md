> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 悬浮 3D 应用评价揭示动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃黑曜极光画布（`#060912`）60fps 确定性 SaaS 口碑社会证明动效模块，为虚构产品 [BRAND]（「微流云」）呈现悬浮于发光综合评分徽标（[RATING_BADGE]，「4.98 ★ · 14,200 创作者」）下方的 3D 透视磨砂玻璃评价卡片轮播。在 `t = 0.00s` 首帧，完整 3D 轮播构图即已大气居中、通透明亮且清晰可读——居中主评价卡（[REVIEW_1_QUOTE]）优雅夹在两张具透视纵深的侧翼玻璃卡之间，金色五星闪耀、镜面玻璃高光掠过斜切顶边，背后流淌柔和的蓝紫极光云雾。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，虚拟镜头丝滑滑过 3 位虚构评价者焦点（林知夏、高桥澈、苏莱娅·门德斯），依次从左至右点亮金色五星与清脆星芒微光，并让镜面边光轻扫每张聚焦卡片，最终无缝衔接回 `t = 0.00s`。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 3D 玻璃评价舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：SaaS 创始人、增长营销团队、产品设计师与独立开发者，用于制作高转化口碑预告片、首屏循环视觉与发布宣传片。
- 目标：在 `t = 0.00s` 首帧即刻交付通透抓人的 60fps 3D 磨砂玻璃评价轮播，支持 `window.__vfSeek(t)` 确定性寻帧、发光综合评分徽标、顺序金色五星点亮、3 位评价者丝滑镜头聚焦、镜面边缘微光、带静音开关的手势触发清脆水晶风铃 Web Audio 音效、实时评语与预设编辑、4 套极光玻璃配色、浏览器离线 60fps WebM 与 2x PNG 导出，以及零 CDN 的 React/Motion、GSAP、Plain HTML 代码标签页。
- 语气：通透黑曜极光质感、光学玻璃高级感与高信任社会证明——深邃午夜纵深映衬磨砂玻璃折射、极光微光与炽热五星流金。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`、`800.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 评价文本前显式等待 `document.fonts.ready` 并立即重绘，确保第 0 帧字形锐利。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/reviews.ts`、`src/engine/easing.ts`、`src/engine/carouselMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/auroraBackdropLayer.ts`、`src/engine/layers/aggregateBadgeLayer.ts`、`src/engine/layers/glassCard3DLayer.ts`、`src/engine/layers/starIgnitionLayer.ts`、`src/audio/crystalChimeSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/ReviewsStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderReviewsFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），通过数学 3D 透视卡片投影、画家算法深度排序、多层磨砂玻璃着色、斜切镜面边光扫描与顺序五星点亮渲染画面，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`，确保无头录屏、手动拖轨、实时播放、2x PNG 与离线 60fps WebM 导出逐帧一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[RATING_BADGE]、[REVIEW_1_QUOTE]、[REVIEW_2_QUOTE]、[REVIEW_3_QUOTE]）、虚构评价者资料、3 套口碑预设（Maker Launch、Design Studio、Enterprise Scale）、4 套黑曜极光玻璃配色（默认 Obsidian Aurora、Emerald Borealis、Velvet Amethyst、Polar Cyan）、画幅尺寸（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 口碑揭示动效中展示的虚构 SaaS 产品名称（默认：「微流云」）。展示于认证徽标顶栏并用作导出 WebM/PNG 文件名前缀的简短虚构产品名。
- [RATING_BADGE] — 悬浮于 3D 评价轮播上方的发光综合评分与用户量胶囊（默认：「4.98 ★ · 14,200 位创作者」）。精炼直观的综合评分与好评人数读数。
- [REVIEW_1_QUOTE] — 第一张焦点评价卡片引语（t=0 首帧居中主卡）（默认：「一夜之间替代了四款零散工具，上线首周转化率直接跃升 38%。」）。展示于焦点卡 1 的精炼虚构客户评价。
- [REVIEW_2_QUOTE] — 第二张焦点评价卡片引语（默认：「从原型到上线全程零摩擦，每一处像素细节开箱即如手工雕琢。」）。展示于焦点卡 2 的精炼虚构客户评价。
- [REVIEW_3_QUOTE] — 第三张焦点评价卡片引语（默认：「整个产品团队一个下午就完成迁移，这是我们日常用过最从容的工作流。」）。展示于焦点卡 3 的精炼虚构客户评价。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/floating-3d-app-reviews-reveal（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有评价者资料、引语与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/floating-3d-app-reviews-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
