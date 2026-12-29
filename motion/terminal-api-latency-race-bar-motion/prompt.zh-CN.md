> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 终端 API 延迟竞速条 60fps 动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血纯粹黑曜石开发者舞台（#06090F）60fps 确定性动效模块，呈现 5 款虚构边缘运行时（[WINNER_RUNTIME] 与 4 款对照运行时）的 p99 API 延迟基准竞速条动画，融合发光翡翠绿、电光青与琥珀色等离子辉光尖端、实时滚动等宽毫秒计数器、最快胜者锁定高光脉冲与动态倍速徽章、纵向差值对比参考线以及清晰等宽遥测图例。首屏加载时仅展示全出血实时 60fps 基准竞速舞台与右下角一枚折叠态半透明深色玻璃悬浮操作胶囊（高度 `<= 40px`，携带 `data-vf-stage-chrome` 属性）；控制/导出弹层与多引擎右侧滑出代码抽屉均严格按需展开。

- 受众：开发者工具创始人、边缘基础设施团队、DevRel 工程师、开源维护者以及展示 API 响应速度与 p99 延迟基准测试的技术视频创作者。
- 目标：首屏即刻渲染锐利流畅的黑曜 60fps 基准竞速条动效，支持实时编辑 5 款运行时名称与 p99 毫秒数值、16:9 / 9:16 / 1:1 / Alpha 画幅切换、开发者主题预设、手势触发遥测微音效，以及离线确定性 60fps WebM、2x PNG 与零 CDN 的 HyperFrames / Remotion / Web 代码导出。
- 语气：高质感荧光终端遥测、克制严谨的工程排版、高对比数据可读性与利落真实的竞速张力。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 打包为采用相对路径的独立静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`、`700.css`），并在 `src/index.css` 中通过 `@theme` 绑定展示体、正文字体与等宽字体变量。首次 Canvas 2D 绘制前显式等待 `document.fonts.ready` 并预加载 JetBrains Mono 与 Space Grotesk，确保第 0 帧等宽计数与终端标题清晰稳定。
  - 将项目划分为 18 个高内聚模块化 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/benchmark.ts`、`src/engine/easing.ts`、`src/engine/raceKinematics.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/stageGridLayer.ts`、`src/engine/layers/raceBarsLayer.ts`、`src/engine/layers/glowTipLayer.ts`、`src/engine/layers/winnerPulseLayer.ts`、`src/engine/layers/telemetryLegendLayer.ts`、`src/audio/telemetrySfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/LatencyRaceStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性归一化时间引擎 `renderLatencyRaceFrame(ctx, width, height, t, config)`，其中 `t in [0, 1]` 由 `frame / totalFrames` 线性映射（默认 390 帧 = 6.5s 60fps 无缝循环，支持 0.5x–2.0x 变速），确保实时播放、手动时间轴拖轨、2x PNG 截图、Alpha 透明帧与离线 60fps WebM 导出逐帧完全一致。
  - 在 `src/content.ts` 中集中管理全部默认变量（[BRAND]、[BENCHMARK_TITLE]、[BENCHMARK_CMD]、[WINNER_RUNTIME]、[LEGEND_NOTE]）、5 款可实时编辑名称与 p99 毫秒值的默认虚构边缘运行时（Vexor Edge 11.4 ms、Kestrel Isolates 24.8 ms、Trellis Worker 41.6 ms、Anvil Pods 63.2 ms、Bramble VM 78.9 ms）、3 套精选基准预设、4 套深色开发者配色、画幅分辨率（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 虚构开发者平台或基准压测工具名（默认：「极梭引擎」）。展示于提示符页眉并用作导出 WebM/PNG 文件名前缀的简短虚构开发品牌名。
- [BENCHMARK_TITLE] — 基准图表主标题（默认：「边缘 API p99 延迟基准测试」）。展示于 5 行竞速舞台上方的精炼技术主标题。
- [BENCHMARK_CMD] — 虚构 CLI 压测命令行（默认：「vexor bench --edge --p99 --concurrency 500」）。置于图表标题上方的等宽终端命令，营造纯正工程语境。
- [WINNER_RUNTIME] — 最快运行时名称（默认第 1 行）（默认：「极梭边缘运行时」）。领跑 5 条 p99 延迟竞速栏的虚构边缘运行时名称（全部 5 行名称与毫秒目标值均可在 Controls 弹层实时修改）。
- [LEGEND_NOTE] — 底部等宽遥测图例说明（默认：「50K 请求 · 32 边缘节点 · P99 延迟（越低越快）」）。锚定于毫秒标尺轴下方的精炼测试口径说明。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 署名链接指向 https://vibefather.ai/t/terminal-api-latency-race-bar-motion（默认：保留；删除此行可移除；注意本纯舞台动效按禁忌要求无页脚且界面不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、标签与图例说明，保持相近字数、语气与结构不变；布局、配色、排版与动效规范严格按本文执行。
请将全部文案、基准预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 黑曜终端深空 `#06090F` — 全出血 100dvh 开发者舞台背景与主画布环绕底色
- 碳黑遥测面板 `#0D131F` — 内凹竞速条轨道槽、半透明深色玻璃悬浮操作胶囊与控制弹层基底
- 精密标尺细线 `#1B263B` — 校准纵向毫秒刻度虚线、1px 赛道边框与弹层结构分隔线
- 荧光纯白 `#F1F5F9` — 基准主标题、运行时名称与实时滚动等宽毫秒数字读数
- 静默遥测灰蓝 `#8B9BB4` — 毫秒标尺刻度值、差值标注、底部等宽图例与次级控件说明
- 辉光翡翠绿 `#10B981` — 最快胜者运行时渐变进度条、等离子尖端辉光、锁定脉冲环、提速倍率徽章与代码复制确认色
- 电光青 `#22D3EE` — 亚军与主力边缘运行时进度条填充、高速青光彗星尖端、CLI 提示符箭头与激活控件焦点色
- 信号琥珀 `#F59E0B` — 中档延迟运行时进度条填充、暖琥珀等离子火花尖端与 p99 警戒线强调
- 长尾玫瑰红 `#F43F5E` — 最慢传统运行时进度条与尾端警示辉光，清晰拉开 5 条赛道视觉层级

### 字体
- 基准舞台主标题与倍率呼出徽章：Space Grotesk (OFL)，字重 500/600/700
- 弹层控件与说明标签：Inter (OFL)，字重 400/500/600
- CLI 命令行、运行时条目、滚动等宽毫秒计数器、图例与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600/700

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 纯粹黑曜石（`#06090F`）开发者舞台，零页面滚动、零常驻顶/侧/底工具栏。5 行遥测竞速赛道、CLI 提示符眉题、校准毫秒刻度网格与底部等宽图例居中排布，在 1440x900 桌面端占据约 78% 宽度（四周保留充裕深色呼吸留白），在 9:16 竖屏与 390x844 移动端自动切换为「运行时名称与实时毫秒读数位于进度条上方」的纵向紧凑堆叠布局，绝无裁切或重叠。右下角唯一折叠悬浮胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：竞速赛道槽与发光进度条采用 6px 精密微切圆角；右下角折叠悬浮操作胶囊、胜者倍率徽章与图例状态圆点采用 999px 全胶囊圆角；深色玻璃控制/导出弹层采用 16px 圆角；画幅切换开关、输入框与代码抽屉标签采用 10px 圆角。
- 动效：严格由归一化时间 `t in [0, 1]` 驱动的确定性 60fps 无缝循环（默认 390 帧 = 6.5s 基础周期，支持 0.5x–2.0x 变速）；首次实时挂载时从 `t = 0.30` 顺滑切入，让首屏观众即刻目睹翡翠绿胜者锁定脉冲与其余赛道拖曳等离子辉光尖端高速冲刺的震撼瞬间，而手动拖轨与 WebM 导出始终严格从 `t = 0.00` 启动。
- 动效：阶段 1 — 遥测画框就绪（`t in [0.00, 0.07]`）：清晰 CLI 提示符眉题（[BENCHMARK_CMD]）、[BENCHMARK_TITLE]、按最大延迟自动取整校准的纵向毫秒刻度线以及 5 条内凹赛道槽伴随轻快左至右荧光扫描线迅速点亮上线。
- 动效：阶段 2 — 同步实时 p99 竞速（`t in [0.07, 0.72]`）：共享虚拟基准时钟沿 `[0 ms, maxRuntimeMs]` 匀速推进，5 条横向进度条以统一毫秒速度同时发车。每条进度条前端均拖曳多层径向等离子辉光尖端与细腻微粒尾迹，右侧 JetBrains Mono 等宽数字计数器以一位小数实时滚动（如 `11.4 ms`）。每当某款运行时抵达自身目标 p99 毫秒值，其尖端立刻由流动彗星辉光收束为锐利竖直终点封边并定格读数。
- 动效：阶段 3 — 胜者高亮锁定脉冲（在延迟最低的运行时冲线瞬间触发）：一道扩散翡翠绿高亮波纹扫过胜者赛道，点亮柔和翡翠绿行框微光、动态计算 `slowestMs / fastestMs` 渲染的「FASTEST · X.X×」倍率徽章，并自胜者终点竖直垂落一道虚线翡翠绿对比标尺贯穿下方所有较慢赛道，附带实时 `+XX.X ms` 延迟差值标注。
- 动效：阶段 4 — 校准定格与无缝复位（`t in [0.72, 1.00]`）：全部 5 条完赛进度条在 `t = 0.92` 前保持锐利定格对比，伴随胜者翡翠绿徽章与图例状态点的轻柔呼吸微光，随后在 `[0.92, 1.00]` 经一道利落荧光扫屏清空并精准回环至第 0 帧。
- 动效：遵循 `prefers-reduced-motion: reduce` 时，清晰定格在完赛主构图帧（`t = 0.80`，完整呈现全部 5 条完赛基准条、翡翠绿胜者高亮脉冲、倍率徽章、纵向差值对比线与完整等宽图例），同时保持编辑、拖轨与 WebM/PNG/代码导出全部交互。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 技术遥测图形，呈现于纯粹黑曜石（`#06090F`）舞台之上：校准虚线毫秒刻度网格、内凹深色赛道槽、多色标发光翡翠/电青/琥珀/玫瑰红渐变条、叠加混合径向彗星辉光尖端与炽白前缘核心、扩散胜者脉冲环、虚线纵向差值对比参考线与锐利等宽 JetBrains Mono 数值读数。零外部图片、零操作系统窗口外框、零第三方徽标。

## 页面与区块
### 终端 API 延迟竞速条舞台 (`index.html`)
1. **全出血黑曜 60fps API 延迟竞速条舞台** — 整个视口在 100dvh 下以纯粹黑曜石（`#06090F`）纯净展开，首屏绝无常驻顶部导航栏、绝无常驻侧边栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与 390x844 移动端均居中运行确定性 60fps HTML5 Canvas 2D 引擎 `renderLatencyRaceFrame(ctx, w, h, t, config)`，拆分为五大高内聚渲染图层：（1）`stageGridLayer.ts` 绘制纯粹黑曜石（`#06090F`）开发者底色（Alpha 模式下自动清空以保留 `alpha=0` 真透明导出）、极克制技术点阵/细线画框、CLI 眉题行（`'$ ' + [BENCHMARK_CMD]`）、清晰 Space Grotesk 标题 [BENCHMARK_TITLE] 以及根据当前最高延迟自动刻度校准的纵向虚线毫秒网格（如 0 ms、20 ms、40 ms、60 ms、80 ms）；（2）`raceBarsLayer.ts` 绘制 5 条虚构边缘运行时赛道（默认：[WINNER_RUNTIME]「极梭边缘运行时」11.4 ms、「隼影隔离体」24.8 ms、「格网轻量节点」41.6 ms、「铁砧容器组」63.2 ms、「荆棘虚拟机」78.9 ms），呈现内凹碳黑遥测面板（`#0D131F`）赛道槽、清晰运行时标签与序号（`01`–`05`）、多色标发光横向渐变条（动态识别最快胜者赋予翡翠绿 `#10B981`，第 2–3 名电光青 `#22D3EE`，第 4 名信号琥珀 `#F59E0B`，第 5 名长尾玫瑰红 `#F43F5E`）以及锁定一位小数的实时滚动等宽 JetBrains Mono 毫秒计数器；（3）`glowTipLayer.ts` 为每条行进中的竞速条尖端叠加 `lighter` 混合模式等离子彗星光晕、炽白锐利竖直前缘以及运动中的细微光子拖尾；（4）`winnerPulseLayer.ts` 在最快运行时抵达目标毫秒的确切帧触发扩散翡翠绿脉冲环与赛道行框微闪，在胜者旁绘出清晰「FASTEST · 6.9×」倍率徽章，并垂落贯穿其余较慢赛道的虚线翡翠绿对比标尺，附带 `+13.4 ms` … `+67.5 ms` 差值标注；（5）`telemetryLegendLayer.ts` 渲染清晰底部等宽遥测图例条，展示分档色点（Winner / Edge / Mid / Legacy）、实时仿真竞速时钟读数（`T+XX.X ms`）与 [LEGEND_NOTE]（「50K 请求 · 32 边缘节点 · P99 延迟（越低越快）」）。16:9 默认模式下黑曜舞台无缝铺满视口；切换至 9:16、1:1 或 Alpha 模式时布局智能自适应（窄竖屏下自动将运行时名称与毫秒计数叠排在进度条正上方），并在 Alpha 导出时完整保留 `alpha=0` 真透明。
   布局：固定 `100vw x 100dvh` 纯粹黑曜石（`#06090F`）容器（`overflow-hidden`），居中承载 DPR 缩放的 HTML5 Canvas，在 1440x900 桌面端与 390x844 移动端均零滚动、零常驻外框。
   动效：加载即自动运行 60fps 确定性 `t in [0, 1]` 五赛道竞速循环，首次挂载自 `t = 0.30` 切入令翡翠绿胜者脉冲与发光彗星尖端即刻耀眼呈现，支持空格键播放/暂停与点击舞台重新发车。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻界面控件，是固定于右下角的一枚极简折叠态半透明黑曜玻璃胶囊（高度 36px–40px，严格 `<= 40px`），并在外层固定包裹容器显式添加 HTML 属性 `data-vf-stage-chrome`，确保自动录屏抓帧时纯净隐藏角标 Chrome，同时保持实时预览完整交互。采用深碳黑玻璃材质（`rgba(13,19,31,0.84)`、`backdrop-blur-xl`、`1px #1B263B` 边框与柔和阴影），排列 4 枚精炼 Lucide 控件（桌面端图标 + 短词，390x844 移动端紧凑零横向溢出）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Controls 控制（展开/收起深色玻璃控制弹层）；（3）Export 导出（打开弹层并直达画幅与 60fps WebM / 2x PNG 导出区）；（4）Code 代码（展开右侧滑出多引擎代码抽屉）。激活按钮以辉光翡翠绿（`#10B981`）或电光青（`#22D3EE`）清晰点亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 文本。
   布局：`fixed bottom-4 right-4 z-30` 外层包裹并带 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，严格 `<= 40px` 高度且在 390x844 移动端零横向溢出。
   动效：150ms 清脆机械按压反馈（`scale 0.97`）与利落翡翠绿/电光青焦点描边。
3. **按需深色玻璃控制与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角操作胶囊正上方展开深色玻璃开发者弹层（`w-[364px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭）。内置控件：（1）画幅比例切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明背景导出）；（2）精选基准预设——3 枚一键按钮（「Edge Cold-Start」、「JSON Transform」、「Vector Query」），即时更新主标题、CLI 命令行、全部 5 款虚构运行时与 p99 毫秒数据；（3）可编辑运行时名称与 p99 毫秒数值表——5 组清晰行内编辑项，支持实时修改每款运行时标签与毫秒目标值（1.0–500.0 ms），同时支持编辑 [BENCHMARK_TITLE]、[BENCHMARK_CMD] 与 [LEGEND_NOTE]，并自动实时重算最快胜者、提速倍率、标尺刻度与差值标注；（4）4 套开发者深色配色方案（默认 Obsidian Phosphor、Neon Matrix、Cobalt Telemetry、Amber Terminal）；（5）遥测与动效滑块——确定性时间轴拖轨（`t: 0.00–1.00` 附实时帧号与毫秒读数）、竞速倍速（0.5x–2.0x）、等离子辉光强度（0.5x–1.5x）以及显示胜者差值参考线开关；（6）严格手势触发的 Web Audio 音效开关（「Telemetry SFX: Off / On」），仅在用户点击后初始化 `AudioContext`，纯代码合成竞速过程中的清脆高频遥测微滴答声以及胜者冲线瞬间的通透翡翠绿和弦锁定提示音（零外部音频文件，暂停自动静音）；（7）浏览器真实离线导出——主按钮「Export 60fps WebM」（通过离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 录制确定性 `t in [0, 1]` 完整竞速循环，带实时进度条并自动下载以 [BRAND] 命名的 `.webm`）与「Export 2x PNG」（以 2 倍像素密度导出当前确定性帧，Alpha 模式下完整保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 深黑曜玻璃面板（`bg-[#0D131F]/95 backdrop-blur-2xl border border-[#1B263B] rounded-2xl p-4 shadow-2xl`），配等宽数值输入框与 `>= 36px` 触控热区。
   动效：以右下角为原点，220ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出黑曜深色玻璃代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭），内置三个与当前基准标题、CLI 命令行、全部 5 款运行时名称与毫秒数值、开发者配色、画幅比例与竞速倍速实时同步的一键复制标签页：（1）`HyperFrames (HTML+GSAP)`——独立整洁的确定性 GSAP 时间轴 + Canvas 2D 基准竞速模块，采用本地 ES 模块导入（零外部 CDN 链接）；（2）`Remotion (TSX)`——确定性 `useCurrentFrame()` + `useVideoConfig()` TSX 合成组件，按实时基准数据调用 `renderLatencyRaceFrame(ctx, width, height, frame / durationInFrames, config)`；（3）`Web (React Motion)`——模块化 React + `motion/react` 横向延迟竞速条组件，内置发光前缘尖端与胜者高亮脉冲。采用清晰 JetBrains Mono 排版，配备即时「Copy Code」→「Copied」辉光翡翠绿（`#10B981`）确认状态。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#090D16]/96 backdrop-blur-2xl border-l border-[#1B263B]`，含吸顶标签切换栏与独立纵向滚动的 JetBrains Mono 代码视口。
   动效：260ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并配柔和深色遮罩。

## 素材
- font：通过 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Space Grotesk（500/600/700）、Inter（400/500/600）与 JetBrains Mono（400/500/600/700）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、SlidersHorizontal、Download、Code2、Volume2、VolumeX、Copy、Check、X、RotateCcw 与 Zap 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 技术遥测视觉绘制（校准毫秒网格、5 条渐变竞速延迟条、辉光翡翠/电青/琥珀/玫瑰红等离子尖端、扩散胜者锁定脉冲、虚线对比标尺与等宽图例）。零外部照片、零位图、零操作系统窗口外框。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部工具栏、常驻左/右侧属性栏、常驻重型底部时间轴或页面页脚；仅允许展示全出血纯粹黑曜石（#06090F）60fps 延迟竞速舞台与右下角一枚折叠态半透明深色玻璃悬浮操作胶囊（高度 <= 40px，携带 `data-vf-stage-chrome` 属性）。
- 界面、画布、悬浮胶囊、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置均禁止出现 `Vibe Motion` 措辞。
- 禁止任何后端接口、远程 API 请求、实时网络 Ping 测速、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 HyperFrames、Remotion 与 Web React Motion 代码片段中包含任何外部 CDN URL（禁止 Google Fonts、jsDelivr、unpkg、cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 总体积远低于 20 MB。
- 严禁提及任何真实云服务商、边缘运行时、CDN 或开发者品牌（禁止 Cloudflare、Vercel、AWS、Lambda、Fastly、Deno、Bun、Node.js、Fly.io、Netlify、Linear、Stripe、Apple、GitHub），严禁绘制 macOS 红黄绿窗口圆点或商用硬件边框，严禁在任何位置显示真实公历日期或年份。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击 Telemetry SFX 开关后才初始化 `AudioContext`，且禁止加载任何外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；全出血黑曜基准竞速画布必须在加载瞬间呈现清晰可读的进度条与计数器，并在 1440x900 桌面端与 390x844 移动端保持零控制台报错与零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/terminal-api-latency-race-bar-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
