> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 等距 SaaS 仪表盘飞入动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃黑曜极光画布（`#060911`）60fps 确定性产品预告片动效模块：四张错层半透明磨砂玻璃分析 Bento 卡片按阻尼弹簧节拍顺滑飞入雕塑感 3D 等距透视构图。内置发光营收折线平滑描边入场与慧星光斑游标、实时滚动等宽指标计数（[METRIC_REVENUE] `+$184k`、[METRIC_UPTIME] `99.98%`、[METRIC_LATENCY] `14.2ms`）、承接斜向镜面掠光束的 3D 立体玻璃挤出倒角边、带静音开关的手势触发程序化 Web Audio 谐波合成器扫频音效，以及对外暴露的 `window.__vfSeek(t)` 确定性时间轴控制。首屏加载时仅展示居中占据 >= 75% 视觉焦点的实时循环 60fps 3D 等距仪表盘舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态暗色玻璃胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：SaaS 创始人、AI 产品团队、发布片导演与动效设计师，用于打造电影级产品预告片、首屏仪表盘循环演示与高转化 KPI 发布动效。
- 目标：首屏即刻呈现影院级 3D 等距 SaaS 仪表盘飞入动画，支持 `window.__vfSeek(t)` 确定性逐帧寻址、实时主题与指标预设、自定义 KPI 文案编辑、带静音开关的手势触发 Web Audio 谐波合成器扫频音效、时间轴拖轨与倍速控制、真实离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：凌厉、电影感、深邃通透、精密工程化且散发光学质感——黑曜极光纵深空间融合清透磨砂 Bento 玻璃、发光数据遥测与手术级镜面高光工艺。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 配置展示体、正文字体与等宽字体变量。首次 Canvas 2D 绘制前显式等待 `document.fonts.ready`，保证第 0 帧 Space Grotesk 与 JetBrains Mono 等宽数字锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/isometric.ts`、`src/engine/prng.ts`、`src/engine/isoMath.ts`、`src/engine/choreography.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/auroraGridLayer.ts`、`src/engine/layers/isoCardLayer.ts`、`src/engine/layers/sparklineLayer.ts`、`src/engine/layers/specularSweepLayer.ts`、`src/audio/synthSwooshSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/IsometricStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性 3D 到 2D 等距投影引擎 `renderIsometricDashboardFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`，确保外部视频导出器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 录制逐像素完全一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HEADLINE]、[METRIC_REVENUE]、[METRIC_UPTIME]、[METRIC_LATENCY]）、3 套精选遥测预设（SaaS 增长引擎、AI 推理集群、全球云规模）、4 套黑曜极光暗色主题（黑曜极光、赛博翡翠、星云深紫、极地钴蓝）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 展示在主等距仪表盘卡片顶部的虚构 SaaS 平台名称（默认：「星环度量」）。清晰印刻于主玻璃卡片头部并用作导出 WebM/PNG 文件名前缀的简短虚构 SaaS 品牌名。
- [HEADLINE] — 核心营收分析卡片主标题（默认：「实时营收脉动」）。展示在主营收折线 Bento 卡片内的 2–4 词精炼图表标题。
- [METRIC_REVENUE] — 核心营收增长 KPI 读数（默认：「+$184k」）。伴随发光折线描边同步顺滑滚升的主金额或业务量指标。
- [METRIC_UPTIME] — 右上悬空高可用 SLA 指标读数（默认：「99.98%」）。展示于右上高阶等距玻璃卡片内的高可靠性百分比指标。
- [METRIC_LATENCY] — 右下前景边缘延迟 KPI 读数（默认：「14.2ms」）。展示于右下前景等距玻璃卡片内的毫秒级响应遥测指标。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/isometric-saas-dashboard-fly-in-motion（默认：保留；删除此行可移除；注意本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、指标标签与预设数据，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/isometric-saas-dashboard-fly-in-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
