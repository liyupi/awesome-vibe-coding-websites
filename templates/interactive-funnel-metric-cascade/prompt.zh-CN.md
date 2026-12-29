> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式漏斗指标瀑布动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深黑曜石（`#070B12`）60fps 确定性 SaaS 转化漏斗动效模块，面向虚构增长平台 [BRAND]（「隼翼指标」）。在 `t = 0.00s` 首帧，置身精致 Bento 技术画框内的完整四阶发光几何漏斗即已全面点亮、数据齐备且锐利清晰——展示 Traffic `120K`、Signups `18.4K`、Activated `9.2K` 与 Paid Pro `2.8K`，配以数学精准的逐阶转化率徽章（`15.3%`、`50.0%`、`30.4%`）、端到端总转化 `2.3%` 读数，以及顺着每段收窄几何喉道向下流动的发光微粒子流。在 `window.__vfSeek(t)` 驱动的 7.2 秒确定性无缝循环中，一道柔和光能脉冲沿 Traffic 至 Paid Pro 逐阶下落，依次轻柔提速粒子流并脉冲点亮各阶转化率胶囊徽章，同时保证任意单帧下全部四阶数据始终鲜明易读。首屏加载时仅展示居中占据 >= 84% 视觉焦点的 60fps 漏斗舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：SaaS 创始人、增长营销负责人、营收运营团队以及为路演 PPT 与产品发布视频打造锐利转化漏斗动效的演示设计师。
- 目标：在 `t = 0.00s` 首帧即刻交付一目了然且数学严谨的 60fps 四阶转化漏斗动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、流动微粒子束、脉冲式转化率徽章（`15.3%`、`50.0%`、`30.4%`）、带自动百分比重算的实时指标编辑、3 套增长预设、手势触发上行合成拨弦 Web Audio 音效开关、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：精密技术 Bento 清晰质感——深邃黑曜石玻璃、锐利电光青至信号翠绿发光几何、克制等宽数据排版与高管路演级权威感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`、`700.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线与等宽字体令牌。绘制 Canvas 2D 指标前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧字形锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/funnel.ts`、`src/engine/funnelMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/obsidianGridLayer.ts`、`src/engine/layers/funnelGeometryLayer.ts`、`src/engine/layers/particleStreamLayer.ts`、`src/engine/layers/metricBadgesLayer.ts`、`src/audio/synthPluckSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/FunnelStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderFunnelFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.2)` 驱动（432 帧 = 7.2s 60fps 无缝循环，支持 0.5x–2.0x 变速）：所有流动粒子位置采用闭式周期相位回绕（零有状态欧拉漂移），`funnelMath.ts` 解析数值简写（如 `120K`、`18.4K`、`9.2K`、`2.8K`）并自动计算精准阶间转化率（`15.3%`、`50.0%`、`30.4%`）与端到端总转化率（`2.3%`）。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.2` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[FUNNEL_TITLE]、[STAGE_LABELS]、[STAGE_VALUES]）、3 套增长预设（`PLG SaaS` `120K/18.4K/9.2K/2.8K`、`Enterprise Demo` `48K/6.0K/2.7K/810`、`Developer API` `240K/43.2K/21.6K/5.4K`）、3 套深色技术配色方案（默认 Cyan Emerald、Cobalt Violet、Amber Cyan）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 展示于漏斗顶栏芯片的虚构 SaaS 产品名（默认：「隼翼指标」）。显示在技术 Bento 顶栏并用作导出 WebM/PNG 文件名前缀的简短虚构 SaaS 品牌名。
- [FUNNEL_TITLE] — 精炼的大写路演漏斗主标题（默认：「核心增长转化漏斗」）。2 至 4 个清晰词汇概括该转化瀑布（不含公历日期或年份）。
- [STAGE_LABELS] — 自上而下四阶漏斗的名称列表，以逗号分隔（默认：「访问流量, 注册用户, 激活体验, 付费专业版」）。恰好 4 个简短 SaaS 漏斗层级名，渲染于发光几何漏斗梯形内。
- [STAGE_VALUES] — 四阶漏斗对应的体量数值列表，以逗号分隔（默认：「120K, 18.4K, 9.2K, 2.8K」）。恰好 4 个递减数值（支持 K/M 简写）；阶间转化率徽章自动精准换算（15.3%、50.0%、30.4%）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/interactive-funnel-metric-cascade（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、层级标签、数值与预设文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-funnel-metric-cascade?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
