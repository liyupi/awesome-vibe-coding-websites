> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹深邃极黑画布（#040507），让高光追踪描边与遥测微图示呈现出博物馆级的高对比质感。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。
- **组件即拿即用**：将单品组件完整封装为独立可导出模块，确保开发者和 AI 编程工具可直接粘贴复用，无需拆解任何外围展示脚手架。

---

# 聚光边框 Bento 特性卡片

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局、动效与技术细节保持不变。

## 简介
这是一个面向 [BRAND] 的独立原子化 UI 组件工作室，聚焦展示一枚大比例居中的交互式 Bento 特性卡片：顺滑的指针追踪径向聚光边框、细腻的多层视差 SVG 路由微缩拓扑图、可点击节点遥测检视、收纳于单一材质栏中的 4 套深浅精选材质主题、实时光学参数调校控件、可选 Web Audio 机械触感微音，以及一键复制干净自包含 React + Tailwind 代码的 TSX 导出抽屉。

- 目标受众：[AUDIENCE]，以及在 React 与 Tailwind CSS 中打磨深浅双模高质感 Bento 特性卡片的产品设计师。
- 核心目标：在桌面端与移动端首屏完整呈现一枚光学级聚光边框特性卡片，让访问者即刻体验指针跟随、内部 SVG 视差、节点点击检视与材质切换，并一键复制干净自包含的 React + Tailwind TSX 源码。
- 语气与调性：光学精密、工程化、沉静且富触感——宛如精密机加工光学仪器，而非浮夸的营销渐变页。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/sora (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与架构配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@tailwindcss/vite` 插件与 `build.sourcemap: false`，确保所有静态资源在相对路径托管下稳定解析且零 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/sora`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/ibm-plex-mono`（400、500、600）；严禁通过外部 CDN 加载字体。
  - 将代码库拆分为至少 15 个模块化 TypeScript 文件：`src/content.ts`、`src/types/spotlight.ts`、`src/lib/materials.ts`、`src/lib/telemetryData.ts`、`src/lib/soundEngine.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/hooks/useSpotlightTracker.ts`、`src/components/StudioHeader.tsx`、`src/components/MaterialBar.tsx`、`src/components/SpotlightCard.tsx`、`src/components/EdgeRoutingDiagram.tsx`、`src/components/TuningDock.tsx`、`src/components/CodeDrawer.tsx`、`src/components/ClusterSpecStrip.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 在 `src/index.css` 中通过根节点单一 `[data-material]` 属性绑定全部四种材质外观（`obsidian`、`slate`、`porcelain`、`bronze`）的 CSS 自定义变量，同步控制画布、卡片壳体、聚光峰值、1px 细描边、拓扑连线与文字对比度，杜绝重复的主题切换控件。
  - 在 `useSpotlightTracker.ts` 中通过 `requestAnimationFrame` 线性插值（`lerp 0.18`）直接向卡片 DOM 节点写入聚光坐标（`--spot-x`、`--spot-y`）与视差偏移（`--px-x`、`--px-y`），实现 60fps 丝滑跟随且零 React 重渲染抖动。
  - 在 `src/index.css` 中编写 `@media (hover: none), (pointer: coarse)` 规则以在触屏设备上隐藏全部键盘快捷键帽（`.kbd-hint`），并严格响应 `@media (prefers-reduced-motion: reduce)` 冻结环境巡航与视差位移。
  - 将全部文案、节点遥测规格与默认配置集中于 `src/content.ts` 与 `src/lib/telemetryData.ts`，替换变量后实时卡片与导出的 TSX 源码自动同步更新。

## 变量
- [BRAND] — 工作室 / 平台品牌名（默认：「曦光网格」）。展示在工作室顶栏与微缩拓扑图中的虚构基础设施或软件品牌名。
- [FEATURE_TITLE] — Bento 特性卡片标题（默认：「零跳边缘路由」）。显示在聚光边框卡片中的精炼 2–6 字核心特性标题。
- [FEATURE_SUMMARY] — Bento 特性卡片描述（默认：「在隔离的区域边缘节点间实现亚毫秒级入口调度与确定性故障切换。」）。位于特性标题下方的 1–2 行技术说明。
- [CARD_METRIC] — 默认高亮遥测指标（默认：「0.84 ms p99」）。默认聚焦节点对应的等宽核心指标读数。
- [AUDIENCE] — 目标读者群体（默认：「前端工程师与设计系统团队」）。在简介与技术规格说明中描述目标受众。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/spotlight-border-bento-feature-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。如果你替换了变量值，请将所有标题、段落、标签与图示说明改写为对应内容——保持相近长度、语气与结构；布局、配色、字体与动效规范保持不变。
请将所有文案、资源路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块组织键值，便于后续无需改动组件即可整体替换内容。

## 设计规范
### 配色
- 碳黑工作室舞台 `#090B10` — 默认黑曜石外观工作室背景，配 4% 透明度细线刻度基准与克制顶部漫射光
- 黑曜石卡片内腔 `#11151F` — 默认哑光卡片内表面，精准遮罩于 1.5px 径向聚光边框之内
- 光学青色光束 `#38BDF8` — 主径向聚光边框峰值高光与 SVG 数据包动态脉冲色
- 琥珀信号节点 `#F59E0B` — 辅助光学强调色，高亮当前聚焦区域节点光环与故障切换遥测徽章
- 拉丝板岩机身 `#1E2534` — 拉丝板岩材质卡片内腔，搭配冷钛银 `#CBD5E1` 聚光边缘与 `#121722` 画布
- 磨砂白瓷舞台 `#F4F6F9` — 浅色磨砂白瓷工作室画布，搭配 `#FFFFFF` 卡片内腔、`#0F172A` 深墨主字与 `#0284C7` 光学蔚蓝聚光边框
- 阳极青铜机身 `#241D18` — 温润阳极青铜材质卡片内腔，搭配 `#16120F` 画布与 `#E5A96F` 香槟古铜径向聚光边框
- 光学霜白主字 `#F1F5F9` — 深色材质下的高对比主标题与核心指标读数（对比度 >14:1）
- 冷钢辅字 `#94A3B8` — 辅助说明、拓扑图标注与指针坐标元信息（WCAG AA 对比度 >6:1）

### 字体排版
- 展示标题与卡片主标题：Sora (OFL)，字重 500/600/700
- 界面正文与调校控件：Inter (OFL)，字重 400/500/600
- 拓扑标注、遥测指标与代码：IBM Plex Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：`max-w-5xl` 居中工作室构图；紧凑顶栏桌面端高 56px（移动端 52px）；首屏舞台居中承载最大宽度 520px 的大比例 `SpotlightCard`，内边距 24px（移动端 18px）并保持克制外边距，使卡片本体、内部微缩拓扑图、实时遥测读数与顶栏一键「复制 TSX」操作在 1440x900 桌面端与 390x844 移动端均完整落于首屏之上。
- 圆角：外层聚光边框容器 24px（`rounded-3xl`）配 1.5px 边框环与 22.5px 内遮罩圆角；拓扑舱室 16px（`rounded-2xl`）；材质芯片与调校控件 10px–12px；遥测与坐标胶囊 999px。
- 动效：指针追踪径向聚光边框通过 `requestAnimationFrame`（`lerp 0.18`）平滑插值指针坐标，支持实时调节光斑半径（180px–420px，默认 280px）与边框光强（40%–100%，默认 85%），保持 60fps 丝滑光学响应。
- 动效：指针移入前或在触屏设备上，温和的利萨如（Lissajous）环境轨道以 12s 周期沿卡片边缘缓缓巡航，悬停或触控拖拽时平滑交接给实时指针/触控坐标。
- 动效：SVG 路由拓扑图内部采用三层微视差，随指针移动反向细腻位移：校准网格（±2px）、贝塞尔导流通道（±5px）与可交互节点芯片（±9px），支持「关闭 / 细腻 / 深景」三档调节，开启 `prefers-reduced-motion` 时自动归零。
- 动效：SVG `stroke-dashoffset` 光脉每 2.4s 沿激活路由通道流转，点击任意节点后 220ms 内平滑切换强调路径。
- 动效：可选 Web Audio API 光学轻响合成器（节点切换、材质切换与「复制 TSX」确认时触发 14ms 带通脉冲微音），严格在首次用户手势后初始化，并由顶栏静音开关控制。
- 动效：全面遵守 `prefers-reduced-motion: reduce`，冻结环境巡航轨道、SVG 光脉动画与视差位移，同时保留聚焦时的清晰聚光边框与瞬时材质切换。
- 视觉与图像：100% 原创精密矢量工艺：内联 SVG `EdgeRoutingDiagram` 拓扑图（精准贝塞尔导流曲线、发光节点航点与细线坐标刻度）、面向 [BRAND] 的 24px 几何棱镜 SVG 徽标、透明度 <= 4% 的细微校准点/十字准星画布肌理（零外部图片、零抢眼背景光球或生硬渐变丝带）。

## 页面与区块
### [BRAND] — 聚光边框 Bento 特性卡片工作室（`index.html`）
1. **极简工作室顶栏** — 左侧展示 24px 内联 SVG 光学棱镜徽标、[BRAND] 名称与紧凑等宽芯片「Bento 基础组件」。右侧承载全页唯一的材质外观控制器——单一利落的四材质 `MaterialBar`（「黑曜石」「拉丝板岩」「磨砂白瓷」「阳极青铜」，桌面端呈带标签触感胶囊，390px 移动端呈紧凑材质色点）——后接 Web Audio 静音开关按钮（`Volume2`/`VolumeX`）与主操作一键「复制 TSX」按钮，点击立即复制当前实时配置的独立组件源码并展示 1.8s「已复制」确认态。
   布局：吸顶顶栏，桌面端高 56px、移动端高 52px，`max-w-5xl` 居中容器，左右内边距 16px–24px，底部 1px 细分割线，桌面端与移动端均保持单一清爽横排且绝无重复的明暗切换按钮。
   动效：激活材质指示器在 220ms 内平滑切换；「复制 TSX」按钮按下时呈 100ms `scale(0.96)` 轻压反馈。
2. **居中聚光 Bento 卡片舞台** — 首屏核心展示舞台，居中托起一枚大比例交互式 `SpotlightCard`（桌面端 `max-w-[520px]`，移动端 16px 边距铺满）。卡片上方以克制的单行等宽眉标（「指针追踪聚光边框 · 交互微缩拓扑图」）轻轻引导。卡片结构包含：（1）双层径向聚光边框壳体（1.5px 精密边缘光环叠加针对深浅材质分别校准的柔和内表面镜面微光）；（2）带边框的 SVG `EdgeRoutingDiagram` 拓扑舱室（`aspect-[16/9]`，桌面端约 215px 高，移动端约 180px 高），绘制中央入口核心并经弯曲导流通道连接四个可点击区域边缘节点，全部指标严格自洽：`POP-CORE`（默认聚焦，对应 [CARD_METRIC]「0.84 ms p99」、p50 `0.31 ms`、吞吐 `42.6k req/s`）、`POP-WEST`（`0.62 ms p99`、p50 `0.24 ms`、`38.4k req/s`）、`POP-NORTH`（`0.91 ms p99`、p50 `0.35 ms`、`29.8k req/s`）与 `POP-EAST`（`0.78 ms p99`、p50 `0.29 ms`、`34.2k req/s`）——点击或轻触任意节点即可锁定其路由、点亮对应通道并平滑刷新卡片实时延迟读数；（3）卡片内容主体：含当前聚焦节点徽章（「POP-CORE · 激活路由」）、等宽实时延迟读数、[FEATURE_TITLE] 标题（「零跳边缘路由」）、简洁的 [FEATURE_SUMMARY] 技术描述，以及底部状态栏（左侧交互式「切换路由」触发器 `href='#'` 阻止默认跳转并依次轮换 4 个 PoP 节点，右侧等宽实时坐标胶囊：指针悬停时显示「X 240 · Y 112」，静止或触屏时显示「环境巡航」）。
   布局：桌面端采用 `min-h-[calc(100svh-140px)]` 居中弹性舞台，390px 移动端收紧上下留白（`pt-4 pb-5`），确保整张 Bento 特性卡片、交互拓扑图、指标读数与顶栏「复制 TSX」按钮在 390x844 首屏完整呈现且零裁切、零横向滚动。
   动效：60fps rAF 平滑插值径向聚光追踪，指针移出或触屏时自动切换为柔和环境巡航，三层细腻 SVG 视差跟随，激活通道动态光脉流转，以及锐利的节点选中光环过渡。
3. **紧凑光学调校坞** — 位于主卡片下方 20px 的精炼单行控制条，支持实时检视聚光基础组件的光学表现：（1）聚光半径滑块（180px 至 420px，默认 280px，实时显示 px 数值）；（2）边框光强滑块（40% 至 100%，默认 85%，实时显示 % 数值）；（3）视差深度三档开关（「关闭」「细腻」「深景」，默认「细腻」）；（4）「检视 TSX」按钮，打开 `CodeDrawer` 展示同步反映当前材质、半径、光强与视差参数的完整组件源码。桌面端显示克制的 `.kbd-hint` 快捷键提示（「1–4 切换材质 · Space 巡航开关 · C 复制 TSX」），在触屏设备上自动隐藏。
   布局：居中调校控制坞（`max-w-[680px]`），桌面端单行排布，390px 移动端舒展折叠为 2x2 网格并保证 >=44px 触控热区。
   动效：滑块拇指带柔和强调色聚焦环；未静音时切换视差或巡航模式播放轻柔 Web Audio 光学微音。
4. **遥测核算台账与 Props API** — 位于首屏之下的清爽工程参考带，包含两张均衡面板：（1）集群遥测明细——列出全部四个拓扑节点的精确指标与汇总核算（「总吞吐量：145.0k req/s」= 42.6 + 38.4 + 29.8 + 34.2，「集群均值 p99：0.79 ms」= (0.84 + 0.62 + 0.91 + 0.78) / 4，「丢包率：0.00%」），点击任意表格行亦可联动聚焦主卡片 SVG 图中的对应节点；（2）组件 Props 与表面 Token——清晰列举导出属性（`material`、`spotlightRadius`、`borderIntensity`、`parallaxDepth`、`ambientOrbit`、`activeNodeId`、`onNodeSelect`）并提供唤起 TSX 代码抽屉的快捷按钮。底部以极简单行白标页脚收尾，仅呈现 [BRAND]、「MIT 组件规范」及三个 `href='#'` 占位锚点链接（「材质 Token」「Props API」「减弱动效」）。
   布局：`max-w-5xl` 居中容器，顶部 1px 细描边分隔，`md+` 双列网格在移动端自然堆叠为单列，搭配无日期、无第三方署名的单行页脚。
   动效：点击遥测台账行可平滑联动高亮主卡片内的对应路由节点。
5. **交互式复制 TSX 代码抽屉** — 由「检视 TSX」唤起的无障碍侧滑代码面板（`role='dialog'`，支持 `Escape` 键与遮罩点击关闭），提供两个清晰标签页：`SpotlightFeatureCard.tsx`（干净自包含的 React + TypeScript + Tailwind CSS v4 组件源码，内置 rAF 聚光钩子、4 套材质预设与内联 SVG 微缩拓扑图，零外部 CDN 链接与零第三方品牌痕迹）与 `spotlight.css`（完整自定义属性、径向边框遮罩规则与 `prefers-reduced-motion` 样式）。内置一键「复制代码」按钮（带动画确认态）及字符/行数统计。
   布局：右侧滑出面板（桌面端 `max-w-2xl`，390px 移动端全宽抽屉），吸顶头部，采用 IBM Plex Mono 字体的可滚动代码视图，零页面溢出。
   动效：以 `cubic-bezier(0.16, 1, 0.3, 1)` 在 260ms 内顺滑展开，并配合柔和半透明遮罩。

## 素材
- icon：安装 `lucide-react`（ISC 协议）提供 16px–20px 精细界面图标（`Copy`、`Check`、`Code2`、`Volume2`、`VolumeX`、`Sparkles`、`Sliders`、`Compass`、`Activity`、`X`、`RotateCw`），并手绘面向 [BRAND] 的 24px 内联 SVG 棱镜徽标。
- font：通过 `@fontsource` npm 包（OFL-1.1 协议）在 `src/main.tsx` 中自托管 Sora（字重 500、600、700）、Inter（字重 400、500、600）与 IBM Plex Mono（字重 400、500、600），严禁任何 CDN 字体请求。
- image：无需外部照片或位图；交互式 `EdgeRoutingDiagram` 拓扑图、径向聚光边框渐变与细腻校准画布纹理全部由本地内联 SVG 与 CSS 绘制。

## 禁忌事项
- 严禁在任何可见界面、页头、页脚或导出的 TSX 代码中渲染 'VibeFather'、'Template by VibeFather' 或任何第三方模板署名（在演示渲染中省略可选的 `[CREDIT]` 页脚链接，使工作室 100% 保持 [BRAND] 白标）。
- 严禁在可见界面、遥测数据或可复制代码字符串中出现任何公历日期、版权年份、版本发布日期或真实世界公司/品牌名称。
- 严禁在 `index.html`、CSS、TypeScript 以及可复制 TSX 代码抽屉字符串中引用任何外部 CDN URL（包括 `fonts.googleapis.com`、`unpkg`、`jsdelivr`、外部图标或远程图片）。
- 严禁在四材质 `MaterialBar` 之外额外添加第二个深/浅模式开关：全页仅保留唯一一套统一材质外观切换栏。
- 严禁在主卡片后方堆砌生硬的蓝紫渐变丝带、干扰视线的极光色块或巨大抢眼的背景发光球体；保持工作室画布背景克制且环境光透明度 <= 4–6%。
- 严禁在触屏设备上展示键盘快捷键帽（`<kbd>`）：所有 `.kbd-hint` 标识必须通过 `@media (hover: none), (pointer: coarse)` 隐藏。
- 严禁出现遥测数学矛盾：四个 PoP 节点吞吐（42.6 + 38.4 + 29.8 + 34.2）必须在卡片与台账中精确合计为 `145.0k req/s`，四个 p99 延迟（0.84、0.62、0.91、0.78）均值精确对应 `0.79 ms`。
- 严禁在 390x844 移动端因过大的页头或堆叠杂乱的控件将主 Bento 卡片或一键「复制 TSX」按钮挤出首屏。
- 严禁为占位链接使用裸目录路径或外部 href；所有占位链接一律使用 `href='#'`，零后端/API 请求，`dist/` 零 source map，并在 `vite.config.ts` 中配置 `base: './'`。
- 严禁抄袭或改写受限商业 UI 组件库（如 Aceternity UI 或 Tailwind Plus）的源码或着色器；rAF 聚光追踪器、视差微缩拓扑图与 Web Audio 合成器必须从零原创编写。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spotlight-border-bento-feature-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
