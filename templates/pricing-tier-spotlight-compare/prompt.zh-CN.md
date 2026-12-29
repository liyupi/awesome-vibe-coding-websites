> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 阶梯定价聚光对比动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃黑曜鎏金画布（`#09090B`）60fps 确定性产品发布定价揭示动效模块，为虚构软件产品 [BRAND]（「衡耀协作」）演绎三档精工定价卡片的豪华对比高潮。在 `t = 0.00s` 首帧，完整三档定价架构——顶部利落的月付/年付（「[SAVINGS_BADGE]」，`省 30%`）胶囊开关与下方三张暗黑轻奢定价卡片（[TIER_1_NAME]「启航版」`$0`、居中焦点 [TIER_2_NAME]「专业版」`$29` 配香槟金「最受欢迎」徽标，以及 [TIER_3_NAME]「团队版」`$79`）——即已锐利挺立、层次分明且清晰可读。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，计费切换胶囊自月付丝滑滑向年付（`Save 30%`），等宽数字滚轮顺滑向下滚价（`$29` → `$20`、`$79` → `$55`）并点亮省费微标，同时一束温润香槟金菲涅尔聚光灯斜掠居中专业版卡片，托举卡片前移抬升、点亮鎏金斜切边框并自上而下瀑布般依次点亮 5 枚翡翠勾选徽标，随后优雅回落并无缝衔接回 `t = 0.00s`。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 定价揭示舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：SaaS 创始人、产品营销人员、设计工程师与发布会短片创作者，用于以克制奢华感与强转化力展示清晰的分级定价方案。
- 目标：在 `t = 0.00s` 首帧即刻交付极简轻奢的 60fps 黑曜鎏金三档定价对比动效，支持 `window.__vfSeek(t)` 确定性寻帧、丝滑月付切年付（`Save 30%`）切换、等宽数字向下滚价、居中专业版卡片香槟金菲涅尔聚光灯前移抬升、级联翡翠勾选动画、带静音开关的手势触发柔和鎏金微光 Web Audio 音效、实时自定义档位名与价格编辑、3 套定价预设、4 套暗黑轻奢配色、浏览器离线 60fps WebM 与 2x PNG 导出，以及零 CDN 的 React/Motion、GSAP、Plain HTML 代码标签页。
- 语气：沉静黑曜鎏金轻奢、瑞士极简建筑秩序与高转化商业清晰度——哑光黑曜石卡片在拉丝香槟金菲涅尔光线与锐利翡翠勾选映衬下尽显高级感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/fraunces/500.css`、`600.css`、`700.css`；`@fontsource/plus-jakarta-sans/400.css`、`500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义衬线展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 等宽价格数字与标题前显式等待 `document.fonts.ready` 并立即重绘，确保第 0 帧呈现精致轻奢排版。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/pricing.ts`、`src/engine/easing.ts`、`src/engine/priceRollMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/obsidianStageLayer.ts`、`src/engine/layers/billingToggleLayer.ts`、`src/engine/layers/pricingDeckLayer.ts`、`src/engine/layers/fresnelSpotlightLayer.ts`、`src/audio/goldShimmerSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/PricingStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderPricingFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），精准计算月付切年付滑块运动学、逐位纵向裁切等宽数字滚价（按月价与折扣百分比动态换算 `$0` → `$0`、`$29` → `$20`、`$79` → `$55`）、居中专业版卡片 3D 缩放抬升、斜向香槟金菲涅尔边光与柔和径向聚光晕，以及错峰级联翡翠勾选点亮，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TIER_1_NAME]、[TIER_2_NAME]、[TIER_3_NAME]、[SAVINGS_BADGE]）、默认月付价格（`$0`、`$29`、`$79`）与年付折扣（`30%`）、精炼虚构权益清单、3 套精选定价预设（SaaS Core $0/$29/$79、AI Workspace $0/$39/$99、Design Suite $12/$35/$89）、4 套暗黑轻奢配色（默认 Obsidian Gold、Midnight Platinum、Smoked Rose Gold、Emerald Noir）、画幅尺寸（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 定价卡片组上方克制展示的虚构软件产品名（默认：「衡耀协作」）。显示于极简定价眉标并用作导出 WebM/PNG 文件名前缀的简短虚构产品名。
- [TIER_1_NAME] — 左侧入门档位名称（默认 `$0`）（默认：「启航版」）。精炼 2–4 字入门方案名称。
- [TIER_2_NAME] — 居中聚光焦点主推档位名称（默认 `$29`）（默认：「专业版」）。精炼 2–4 字推荐主推方案名称。
- [TIER_3_NAME] — 右侧团队协作档位名称（默认 `$79`）（默认：「团队版」）。精炼 2–4 字多席位协作方案名称。
- [SAVINGS_BADGE] — 年付优惠胶囊徽标文案（默认：「年付省 30%」）。展示于年付开关旁的简短折扣提示徽标。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/pricing-tier-spotlight-compare（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有档位权益与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pricing-tier-spotlight-compare?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
