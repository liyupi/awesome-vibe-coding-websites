> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 瑞士网格章节转场标版动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血瑞士典藏雪花白画布（`#F5F4F0`）60fps 确定性视频编辑章节分隔标版：显性 12 列极细建筑网格线以利落机械节奏绘制展开，醒目的瑞士信号朱红（`#E03C28`）几何擦除块揭晓超大号无衬线章节序号（「01」）、精炼双行章节主标题与克制的实时遥测坐标，稳健定格以保证清晰的阅读停顿，并在纯 `t in [0, 1]` Canvas 2D 循环中干净退场。首屏加载时仅呈现全出血 60fps 瑞士动效舞台与右下角一枚标注 `data-vf-stage-chrome` 的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出多引擎代码抽屉均严格按需展开。

- 受众：视频论文创作者、编辑类纪录片导演、设计工作室、技术科普讲师以及打造锐利国际主义平面风格章节分隔片与栏目转场标版的动效设计师。
- 目标：提供一座首屏即占领画幅、零常驻顶栏与侧栏的苏黎世网格 60fps 章节转场标版，支持实时修改章节号/双行标题/坐标遥测、16:9 / 9:16 / 1:1 / Alpha 画幅切换、手势触发机械快门轻音，以及离线导出确定性 60fps WebM、2x PNG 与零 CDN 依赖的 HyperFrames、Remotion 和 Web 代码。
- 语气：建筑秩序、精密机械、编辑出版感、克制权威、瑞士极简——温润典藏纸张对比、0px 利落直角几何与外科手术级朱红克制美学。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/archivo (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite` 以及 `build: { sourcemap: false, target: 'es2020' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重（`@fontsource/archivo/600.css`、`700.css`、`800.css`、`900.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 配置展示体、正文字体与等宽字体变量。
  - 将项目划分为 19 个高内聚模块化 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/stinger.ts`、`src/engine/prng.ts`、`src/engine/easing.ts`、`src/engine/timeline.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/archivalPaperLayer.ts`、`src/engine/layers/swissGridLayer.ts`、`src/engine/layers/vermilionWipeLayer.ts`、`src/engine/layers/chapterTypographyLayer.ts`、`src/engine/layers/telemetryCoordinatesLayer.ts`、`src/audio/mechanicalTickSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/SwissStingerStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性归一化时间引擎 `renderSwissStingerFrame(ctx, width, height, t, config)`，其中 `t in [0, 1]` 由 `frame / totalFrames` 线性映射（默认 360 帧 = 6.0s 60fps 无缝循环），确保实时播放、时间轴拖轨、2x PNG 快照、Alpha 透明叠加与离线 60fps WebM 录制逐帧一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[CHAPTER_INDEX]、[TITLE_LINE_1]、[TITLE_LINE_2]、[TELEMETRY_COORDS]）、3 套精选编辑章节预设（01 视觉秩序系统、02 动效建筑工艺、03 精密与克制）、4 套瑞士典藏配色、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 虚构编辑系列或出版厂牌名称（默认：「构筑志出版」）。呈现于左上网格轨并用作导出 WebM/PNG 文件名前缀的简洁虚构厂牌名。
- [CHAPTER_INDEX] — 超大号无衬线章节序号（默认：「01」）。以纪念碑比例排版于左侧瑞士网格跨栏内的两位章节编号（如 01、02、04）。
- [TITLE_LINE_1] — 双行编辑章节主标题第一行（默认：「视觉秩序」）。左对齐无衬线主标题的精炼首行文案。
- [TITLE_LINE_2] — 双行编辑章节主标题第二行（默认：「建构法则」）。左对齐无衬线主标题的精炼收尾行文案。
- [TELEMETRY_COORDS] — 克制的运行空间坐标遥测串（默认：「47.3769° N · 08.5417° E · SEC 01/06」）。沿瑞士基线排印的紧凑等宽坐标与章节编号（严禁公历日期或年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/swiss-grid-chapter-stinger-motion（默认：保留；删除此行可移除；注意本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、坐标与标签，保持相近字数、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 典藏雪花白 `#F5F4F0` — 全出血 100dvh 瑞士编辑棉纸画布、摄影棚舞台底面与利落浅纸控制弹层基底
- 暖棉纹理纸 `#EAE8E1` — 微妙的激活列带底染、内嵌面板对比填充与代码抽屉次级背景
- 石墨网格细线 `#D2CFC6` — 显性 1px 12 列纵向/横向建筑网格线与版心边距细线
- 瑞士信号朱红 `#E03C28` — 标志性直角几何擦除块、章节序号标尺、对位脉冲方块与胶囊激活强调色
- 典藏碳素墨 `#111111` — 超大号无衬线章节编号「01」、粗体双行章节标题、印刷套准十字线与主界面文字
- 编辑石墨灰 `#5C5B56` — 实时等宽遥测坐标、列序号数字（01–12）、系列副标题与次级控件说明
- 精密岩板粗线 `#2A2A27` — 承载章节序号与主标题锁定的 2px 结构水平锚定粗线

### 字体
- 超大号章节序号与双行无衬线主标题：Archivo (OFL)，字重 600/700/800/900
- 控制弹层与右下角悬浮胶囊：Inter (OFL)，字重 400/500/600
- 列序号、实时遥测坐标与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 瑞士典藏雪花白画布（`#F5F4F0`），零页面滚动、零常驻顶栏/侧栏/页脚；显性 12 列极细网格铺展于利落的海报版心边距内（1440x900 桌面端 6%，390x844 移动端 5%），超大号章节序号「01」、信号朱红几何锚点、双行主标题与遥测坐标共同占据 >= 75% 视觉主导力。右下角悬浮胶囊距视口边缘 16px；控制弹层采用 16px 内边距与 12px 行距。
- 圆角：画布内全部瑞士几何擦除块、朱红锚点色块、结构分割线与序号框均采用 0px 利落建筑直角；右下角悬浮操作胶囊采用 999px 胶囊圆角；悬浮控制弹层采用 12px 克制边框，分段开关与代码标签页采用 8px 圆角。
- 动效：严格由归一化时间 `t in [0, 1]` 驱动的确定性 60fps 无缝周期循环（默认 360 帧 = 6.0s 基础周期，支持 0.5x–2.0x 变速），专为广播级编辑节奏打造，全程零空白帧。
- 动效：第一阶段——机械感 12 列网格绘制入场（`t = 0.00` 至 `0.22`）：显性 1px 12 列纵线、6 条模数横基线、四角印刷对位十字准星（`+`）与顶轨列序号（01–12）按紧凑交错机械节拍（`cubic-bezier(0.22, 1, 0.36, 1)`）划过雪花白画布，且在 `t = 0.00` 时外框与首批纵线即已动笔显现。
- 动效：第二阶段——朱红几何擦除与排版揭晓（`t = 0.14` 至 `0.38`）：一道 0px 锐利直角的瑞士信号朱红（`#E03C28`）几何色块沿快速指数减速曲线自左向右横扫第 1–12 列，随即水平回撤，揭晓第 1–5 列的纪念碑级 Archivo 900 章节序号（「01」）以及第 6–12 列的左对齐双行无衬线主标题（[TITLE_LINE_1] / [TITLE_LINE_2]），并同步落位朱红竖条与滑动基线粗锚线。
- 动效：第三阶段——稳健编辑定格与实时遥测（`t = 0.38` 至 `0.84`）：整幅瑞士章节海报保持博物馆级的清晰静止以保证广播易读性，同时底部细线轨上的等宽遥测坐标、实时帧相读数（`GRID 12×6 · 60.00 FPS · PH 0.52`）与一枚微型朱红列游标平稳律动。
- 动效：第四阶段——编排式快门退场（`t = 0.84` 至 `1.00`）：利落的朱红退场切片横掠标题区，文字沿列缝干脆遮罩隐去，网格细线以机械秩序收回并无缝衔接至 `t = 0.00`。遵循 `prefers-reduced-motion: reduce` 时定格在经典编辑定格帧（`t = 0.56`），同时完整保留拖轨、实时编辑与 WebM/PNG 导出交互。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 瑞士国际主义平面建构：细腻典藏棉纸微噪点、带套准十字线的显性 12 列极细制图网格、0px 锐利信号朱红几何擦除、纪念碑级无衬线大字与等宽遥测读数，呈现于典藏雪花白画布（`#F5F4F0`）之上。零照片、零位图、零商业硬件或电视台台标。

## 页面与区块
### 瑞士网格章节转场标版动效舞台 (`index.html`)
1. **全出血瑞士雪花白 60fps 编辑标版舞台** — 整个视口在 100dvh 下直接呈现为全出血瑞士典藏雪花白画布（`#F5F4F0`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与 390x844 移动端均利落铺满画幅并运行确定性 60fps HTML5 Canvas 2D 引擎 `renderSwissStingerFrame(ctx, w, h, t, config)`：（1）`archivalPaperLayer.ts` 绘制温润典藏雪花白（`#F5F4F0`）底色、Mulberry32 确定性微棉纸颗粒与极低透明度隔列淡色带（`#EAE8E1`；Alpha 透明模式下自动略去以便标版直接叠加于 `alpha=0` 视频素材之上）；（2）`swissGridLayer.ts` 以精密机械节奏自边缘向全幅绘制显性 1px 12 列纵线与模数横基线（`#D2CFC6`），配以四角细微套准十字准星（`+`）、顶部等宽列序号（`01` 至 `12`）与一条 2px 精密岩板结构横锚线（`#2A2A27`）；（3）`vermilionWipeLayer.ts` 执行 0px 直角瑞士信号朱红（`#E03C28`）几何擦除揭晓与编排式快门退场，并在编辑定格期于 12 列交点精准保留一块外科手术级朱红核心色块与章节指示竖条；（4）`chapterTypographyLayer.ts` 严格沿 12 列网格绘制遮罩揭示的无衬线排版——左侧跨栏为紧密建筑字距的超大号 Archivo 900 章节序号（[CHAPTER_INDEX]「01」）及朱红索引标签（「CHAPTER 01」），右侧跨栏锁定左对齐粗体双行章节标题（[TITLE_LINE_1]「视觉秩序」/ [TITLE_LINE_2]「建构法则」）与细线下方的精炼导语；（5）`telemetryCoordinatesLayer.ts` 在顶轨左端呈现厂牌标识（[BRAND]「构筑志出版」）、顶轨右端呈现网格规格标牌（`12-COL SWISS · 60 FPS`），并在底轨呈现实时等宽遥测坐标（[TELEMETRY_COORDS]「47.3769° N · 08.5417° E · SEC 01/06」）、确定性帧相计数器（`FRM 0216 / 0360`）与游走朱红微标。在 390x844 移动端窄屏或 9:16 竖屏模式下，12 列瑞士布局优雅收敛为严谨纵向海报网格（超大号「01」位于双行标题上方），零裁切且全段清晰可读。16:9 默认模式下雪花白画布无缝填满视口；切换至 9:16、1:1 或 Alpha 模式时居中呈现锁比例高 DPI 画面（Alpha 仅在预览背景显示极淡典藏透明网格，导出保留 `alpha=0` 真透明）。
   布局：固定 `100vw x 100dvh` 典藏雪花白容器（`overflow-hidden`、`bg-[#F5F4F0]`），居中承载 DPR 缩放的 HTML5 Canvas，在 1440x900 桌面端与 390x844 移动端均零滚动、零常驻外框。
   动效：加载即自动运行 60fps 确定性 `t in [0, 1]` 网格绘线 → 朱红几何擦除 → 稳健定格 → 利落退场循环，支持空格键播放/暂停及点击舞台从 `t = 0.00` 重播标版。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻界面控件，是固定于右下角的一枚极简折叠态半透明雪花白胶囊（高度 36px–40px，严格 `<= 40px`），并在外层容器标注 `data-vf-stage-chrome` 属性，确保自动缩略图与视频录制管线干净隐藏控件，同时在实时交互演示中保持 100% 可用。采用利落瑞士磨砂雪花白材质（`rgba(245,244,240,0.92)`、`backdrop-blur-xl`、`1px rgba(17,17,17,0.14)` 极细描边与轻盈 `rgba(17,17,17,0.06)` 阴影），集成 4 枚精炼 Lucide 交互按钮（桌面端图标 + 短标签，390x844 移动端紧凑排布零横向溢出）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Controls 控制（切换瑞士悬浮控制弹层）；（3）Export 导出（打开弹层并直达画幅与 60fps WebM / 2x PNG 导出区）；（4）Code 代码（展开右侧滑出 HyperFrames / Remotion / Web 代码抽屉）。激活按钮以瑞士信号朱红（`#E03C28`）利落高亮。胶囊及页面任意处严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30 inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full` 并携带 `data-vf-stage-chrome` 属性；高度严格 `<= 40px`，390x844 移动端零横向溢出。
   动效：140ms 干脆机械微压反馈（`scale 0.97`）与利落碳素墨聚焦框。
3. **按需瑞士控制与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊正上方展开典藏雪花白弹层（`w-[348px] max-w-[calc(100vw-24px)]`、`max-h-[min(78dvh,610px)]` 内部纵向滚动，支持关闭按钮、外部点击或 `Esc` 关闭，同样包裹于 `data-vf-stage-chrome` 内）。弹层内置：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明底叠层导出）；（2）编辑章节预设——3 枚一键按钮（「01 视觉秩序」、「02 动效工艺」、「03 空间澄明」），即刻更新章节序号、双行主标题与遥测坐标；（3）实时文案编辑框，即时同步 60fps 画布中的 [CHAPTER_INDEX]、[TITLE_LINE_1]、[TITLE_LINE_2]、[BRAND] 与 [TELEMETRY_COORDS]；（4）瑞士典藏配色卡——4 套精选印刷配色（默认苏黎世朱红、巴塞尔钴蓝、典藏赭黄、日内瓦暗墨）；（5）动效与网格滑块——确定性时间轴进度滑块（`t: 0.00–1.00`）、标版倍速滑块（0.5x–2.0x）以及网格对比度与密度滑块（0.4x–1.5x）；（6）严格手势触发的 Web Audio 音效开关（「Shutter SFX: Off / On」），仅在用户点击后初始化 `AudioContext`，纯代码合成网格落锁时的细脆制图笔轻点声与朱红几何擦除瞬间的干脆机械相机快门声（零外部音频文件，暂停时自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（通过离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 `t in [0, 1]` 章节标版，带实时进度条并自动下载 `.webm`）与「Export 2x PNG」（以 2 倍分辨率导出当前确定性帧，Alpha 模式下完整保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 典藏雪花白面板（`bg-[#F5F4F0]/95 backdrop-blur-2xl border border-[#111111]/15 rounded-xl p-4 shadow-xl`），对齐利落且触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 利落弹出。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出典藏雪花白代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前章节编号、双行标题、厂牌名、遥测串、配色、画幅与倍速实时同步的一键复制标签页：（1）`HyperFrames (HTML+GSAP)`——完整独立的确定性 GSAP 时间轴 + Canvas 2D 瑞士 12 列章节标版模块，采用本地 ES 模块导入（零外部 CDN 链接）；（2）`Remotion TSX`——确定性 `useCurrentFrame()` + `useVideoConfig()` TSX 合成组件，按当前配置精准调用 `renderSwissStingerFrame(ctx, width, height, frame / durationInFrames, config)`；（3）`Web (React Motion)`——模块化 React + `motion/react` 瑞士网格章节标版组件，内置朱红裁剪擦除与机械线条绘制动画。采用 JetBrains Mono 清晰排版与即时「Copy Code」→「Copied」朱红/碳墨确认提示。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#F5F4F0]/97 backdrop-blur-2xl border-l border-[#111111]/15`，配吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：240ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并配柔和典藏墨色遮罩。

## 素材
- font：通过 `@fontsource/archivo`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Archivo（600/700/800/900）、Inter（400/500/600）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于右下角操作胶囊、控制弹层与代码抽屉中的 Play、Pause、SlidersHorizontal、Download、Code2、Volume2、VolumeX、Copy、Check、X、Grid3x3 与 Film 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 瑞士国际主义制图建构（典藏棉纸微噪点、显性 12 列极细制图网格、四角套准十字线、0px 锐利信号朱红几何擦除、无衬线大字与等宽遥测坐标）。零外部照片、零位图、零商业硬件边框。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血瑞士典藏雪花白（#F5F4F0）100dvh 动效舞台必须利落呈现显性 12 列网格、朱红几何擦除、超大号章节序号与双行主标题，仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `HyperFrames (HTML+GSAP)`、`Remotion TSX`、`Web (React Motion)` 代码标签页中出现任何外部 CDN URL（禁止 jsDelivr、unpkg、cdnjs 或 Google Fonts 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并确保 `dist/` 总体积远低于 20 MB。
- 严禁提及任何真实出版机构、电视台、设计品牌或软件公司（禁止 Monocle、Braun、Vitra、Swissair、Apple、Adobe、Figma、Linear、Vercel），严禁绘制高辨识度商用硬件轮廓，严禁在任何位置显示真实公历日期或年份。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击 Shutter SFX 开关后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；全出血雪花白瑞士画布必须从 `t = 0.00` 起立即可见，在 1440x900 桌面端与 390x844 移动端均保持零控制台报错与零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/swiss-grid-chapter-stinger-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
