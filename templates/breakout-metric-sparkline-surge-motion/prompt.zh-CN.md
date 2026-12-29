> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 爆发增长指标曲线跃升动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深黑曜石画布（`#070B12`）60fps 确定性融资演示与产品发布增长曲线动效模块，在精密暗色技术风 Bento 卡片内呈现高张力增长突破曲线。自 `t = 0.00s` 首帧起，锐利等宽对齐的顶部 KPI 指标栏（[HEADLINE_METRIC]「+312% ARR」、[RUN_RATE]「$4.82M Run Rate」、环比增幅徽章「↑ 4.1× QoQ」）、虚线坐标网格、底部核心指标条以及发光翡翠渐变曲线前 35% 的跃升弧段便已完整点亮、层次分明；在由 `window.__vfSeek(t)` 驱动的 7.5 秒确定性无缝循环中，曲线携脉动薄荷信标光点一路向上突破，依次弹出三枚互不重叠的里程碑标注徽章（[MILESTONE_1]「Self-Serve Launch」、[MILESTONE_2]「API v2」、[MILESTONE_3]「Enterprise」），并在登顶瞬间迸发庆典翡翠与暖金微星粒子，配合手势触发的柔和递增音高滴答声效（带静音开关）。首屏加载时仅展示居中占据 >= 80% 视觉焦点的实时循环 60fps 增长 Bento 舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：创业公司创始人、融资负责人、产品营销团队与增长分析师，用于制作极具说服力的路演增长曲线片段、产品发布预告与投资人月报可视化。
- 目标：在第 0 帧即刻呈现权威、通透、极具冲击力的 60fps 增长曲线突破动效，支持 `window.__vfSeek(t)` 确定性逐帧寻址、实时 KPI 与里程碑自定义、主题色切换、带静音开关的手势触发递增谐波音高滴答声效、时间轴拖轨与倍速控制、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：高管汇报感、技术精密、发光能量、量化可信、富有动能——深黑曜石 Bento 秩序搭配翡翠等离子增长弧光与锐利等宽数字排版。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示字体、等宽数字与无衬线字体令牌。绘制 Canvas 2D 指标前显式等待 `document.fonts.ready` 并立即重绘，确保第 0 帧等宽 KPI 锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/sparkline.ts`、`src/engine/splineCurve.ts`、`src/engine/peakParticles.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/bentoCardLayer.ts`、`src/engine/layers/gridAxisLayer.ts`、`src/engine/layers/emeraldCurveLayer.ts`、`src/engine/layers/milestoneBadgesLayer.ts`、`src/audio/risingPitchTicksSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/SparklineStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderSparklineFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.5` 与 `window.__vfPlay = () => void`，确保无头视频录制器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HEADLINE_METRIC]、[RUN_RATE]、[MILESTONE_1]、[MILESTONE_2]、[MILESTONE_3]）、底部遥测指标条数据（「NET RETENTION 138%」、「PAYBACK 4.2 MO」、「GROSS MARGIN 86%」）、3 套一键增长预设（SaaS ARR 爆发、API 调用量激增、活跃团队增长）、3 套发光暗色主题（默认翡翠黑曜、电光青蓝、暖金黑曜）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 展示在 Bento 卡片左上角徽标中的虚构创业公司或平台名称（默认：「矢云引擎」）。简洁虚构的 SaaS 或基础设施品牌名，同时用作导出 WebM/PNG 的文件名前缀。
- [HEADLINE_METRIC] — 核心爆发增长 KPI 主指标（默认：「+312% ARR」）。以 Space Grotesk 700 醒目呈现于顶部 KPI 栏的等宽增长主数字。
- [RUN_RATE] — 副标题核心财务或规模年化读数（默认：「$4.82M Run Rate」）。与核心增速并排展示的锐利营收或业务规模指标。
- [MILESTONE_1] — 第 1 阶段拐点里程碑标注徽章（默认：「Self-Serve Launch」）。沿增长曲线前期上扬斜率弹出的首个产品里程碑。
- [MILESTONE_2] — 第 2 阶段加速拐点里程碑标注徽章（默认：「API v2」）。于曲线中段陡峭提速处清晰弹出的关键发布里程碑。
- [MILESTONE_3] — 顶峰突破里程碑标注徽章（默认：「Enterprise」）。登顶爆发瞬间触发庆典粒子火花绽放的终极里程碑。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/breakout-metric-sparkline-surge-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写 KPI 数字、里程碑标签、底部遥测指标与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/breakout-metric-sparkline-surge-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
