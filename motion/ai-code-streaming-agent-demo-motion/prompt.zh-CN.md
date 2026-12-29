> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 代码流式智能体演示动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血黑曜玻璃画布（`#080B12`）60fps 确定性产品发布动效模块，呈现一款从 `t = 0.00s` 首帧即已内容充盈、排版清晰且流光溢彩的分屏 AI 编程智能体工作台。在由 `window.__vfSeek(t)` 驱动的 8.0 秒无缝循环中，左栏呈现结构化智能体工具调用状态胶囊并以 60fps 逐字符丝滑流式输出语法高亮 TSX 代码（配发亮青色光标），右栏实时预览区同步平滑演化为精致渲染的 SaaS UI 卡片（[CARD_TITLE]「Edge Compute Tier」），带有清脆绿色校验勾选、动态指标能量条以及发光薄荷翡翠部署延迟徽章（[DEPLOY_BADGE]「420ms live」）。配备手势触发的柔和键击与部署完成和弦 Web Audio 声效（带静音开关）、3 套精选提示词预设、实时文案编辑、真实离线 60fps WebM 与 2x PNG 导出及实时 React/Motion、GSAP、Plain HTML 代码导出。首屏加载时仅展示占据 82% 以上视觉焦点的 60fps 分屏 AI 工作台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出代码抽屉均严格按需展开。

- 受众：AI 开发者工具创始人、SaaS 发布营销团队、产品设计师以及打造高质感编程智能体发布预告片、首屏演示循环与社交传播短片的独立开发者。
- 目标：自 `t = 0.00s` 首帧即刻呈现内容饱满、视觉极简锐利的 60fps 分屏 AI 编程智能体演示动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、整字符粒度 TSX 代码流式输出、带勾选与部署徽章的实时 UI 卡片演化、精选提示词预设、带静音开关的手势触发柔和键击提示音、时间轴拖轨与倍速控制、真实离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：极简克制、黑曜玻璃质感、精密工程、沉静而高效——磨砂深色玻璃分屏融合锐利语法霓虹高光、电靛聚焦描边与令人愉悦的翡翠绿上线确认。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示字体、正文字体与等宽字体变量。在首次 Canvas 2D 绘制前显式等待 `document.fonts.ready`，确保第 0 帧代码语法 Token 与 UI 卡片字形清晰锐利。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/agentDemo.ts`、`src/engine/tsxTokens.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/windowFrameLayer.ts`、`src/engine/layers/codeStreamPaneLayer.ts`、`src/engine/layers/livePreviewPaneLayer.ts`、`src/audio/keystrokeChimeSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/AgentDemoStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderAgentDemoFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`，确保无头视频录制器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素完全一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[PROMPT]、[CARD_TITLE]、[DEPLOY_BADGE]）、3 套精选预设（「计费卡片」、「分析小组件」、「部署清单」）对应的预分词语法高亮 TSX 代码段、4 套黑曜玻璃配色方案、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 展示于分屏窗口顶栏的虚构 AI 编程智能体工作室名称（默认：「流光织码智能体」）。呈现在顶部工作区框架并用作导出 WebM/PNG 文件名前缀的简短虚构 AI 开发工具品牌名。
- [PROMPT] — 显示于活跃智能体提示栏中的自然语言任务指令（默认：「构建带边缘部署状态的实时算力卡片」）。展示在分屏工作区顶部的精炼单行编程指令。
- [CARD_TITLE] — 右侧实时预览区渲染 SaaS UI 卡片的主标题（默认：「边缘算力套餐」）。展示在右侧玻璃态渲染预览卡内部的核心标题。
- [DEPLOY_BADGE] — 展示在预览区顶部的实时边缘部署延迟徽章文案（默认：「420ms live」）。呈现在发光薄荷翡翠部署胶囊内的精简上线确认读数。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ai-code-streaming-agent-demo-motion（默认：保留；删除此行可移除；注意本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写提示词、预览卡片标题、状态项与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 黑曜玻璃舞台 `#080B12` — 全出血 100dvh 摄影棚背景与深邃黑曜海军蓝底幕
- 磨砂窗口面板 `#0F1420` — 悬浮分屏 AI 编程工作区主窗口与右侧预览区底面
- 编辑器深炭井 `#0A0E17` — 左侧流式代码编辑区底面、提示词胶囊凹槽与右侧预览卡内底
- 镜面高光细边 `#222C42` — 勾勒工作区窗口、中缝分割线、工具步骤胶囊与预览卡的 1px 玻璃高光描边
- 电靛蓝点缀 `#818CF8` — TSX 语法关键字、运行中智能体脉冲灯、提示图标着色与控制面板激活高亮
- 薄荷翡翠上线绿 `#34D399` — 校验勾选标志、已完成智能体步骤徽章、`420ms live` 部署胶囊与字符串语法色
- 天空青色高光 `#38BDF8` — JSX 属性名、类型标注、发光流式输入光标与实时指标条高光色
- 暖琥珀数值色 `#FBBF24` — 代码数字字面量、状态角标点缀与构建遥测读数
- 澄澈棚白字墨 `#F8FAFC` — 渲染 UI 卡片主标题、当前提示词文本与清晰指标数字
- 静谧代码板岩灰 `#8A97B0` — 行号槽、语法标点符号、预览卡副标题与工作区辅助元数据

### 字体
- 渲染 UI 预览卡标题与工作区品牌：Plus Jakarta Sans (OFL)，字重 500/600/700
- 提示栏、工具步骤胶囊、勾选列表与控制 UI：Inter (OFL)，字重 400/500/600
- 语法高亮 TSX 代码流、延迟徽章与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 黑曜玻璃（`#080B12`）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端磨砂分屏 AI 编程工作区居中占据约 86% 宽度与 78% 高度，左栏 52% 代码流与右栏 48% 实时 UI 预览由 1px 镜面高光线精准切分；9:16 竖屏与 390x844 移动端工作区自动重排为上下双栏布局（上方为精炼语法高亮 TSX 代码流，下方为带绿色勾选与 `420ms live` 徽章的完整渲染卡片），并在紧凑悬浮胶囊上方预留 `>= 72px` 安全底部净空。右下角唯一折叠悬浮胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：悬浮分屏工作区主窗口采用 18px 磨砂玻璃圆角；右侧渲染 SaaS 预览卡采用 14px 圆角；智能体步骤胶囊、`420ms live` 部署徽章与右下角悬浮操作胶囊采用 999px 全圆胶囊；控制/导出弹层采用 16px 圆角；输入框与代码标签页采用 10px 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 `renderAgentDemoFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每个流式输出字符索引、语法高亮、卡片演化浮现与部署脉冲 100% 可复现。
- 动效：第 0 帧即饱满充盈的开场规范：绝不在空白黑屏编辑器起手！在 `t = 0.00s` 时，左栏已清晰呈现 2 枚已完成工具步骤胶囊（`✓ Read design.tokens`、`✓ Scaffold EdgeCard.tsx`）、1 枚进行中胶囊（`● Writing metrics & status`）与 11 行锐利语法着色 TSX 代码，同时实时流式续写第 12–18 行；右栏同步已完整亮出玻璃态 [CARD_TITLE] 预览卡片、指标抬头、动态容量条与 2 枚绿色勾选，让 `t = 0.00s–0.80s` 一开场即具备极强产品力与辨识度。
- 动效：严格整字符粒度 TSX 代码流式输出（0.00s–4.60s）：字符严格按完整字形步进追加（绝不通过任意像素裁切拦腰截断字符），紧随一道 2px 天空青色（`#38BDF8`）发光光标与柔和电靛当前行高亮带；每当关键代码块写入完成（状态徽章、指标波形条、第三条校验项），右侧预览卡对应模块以顺滑弹性上浮（`8px -> 0px`，`easeOutCubic`）清晰点亮。
- 动效：实时部署确认与校验高光（4.60s–6.80s）：全部 3 枚智能体步骤胶囊锁定为薄荷翡翠（`#34D399`）勾选态，右侧卡片掠过一道细腻斜向玻璃镜面流光，发光的 `[DEPLOY_BADGE]`（「420ms live」）徽章轻盈绽放翡翠光晕脉冲，随后在 6.80s–8.00s 经 1.20s 确定性平滑衔接回 `t = 0.00s` 的充盈流式开场状态。
- 动效：工作区顶沿流动柔和电靛-翡翠呼吸边缘光；遵循 `prefers-reduced-motion: reduce` 时定格于完整展示巅峰帧（`t = 5.40s`），清晰呈现全部代码、3 枚绿色勾选与发光 `420ms live` 徽章，同时保留拖轨、预设切换与离线导出交互。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 黑曜玻璃（`#080B12`）分屏 AI 工作台插画：柔和顶置电靛翡翠氛围晕光、中性极简悬浮暗色玻璃应用壳层、精炼提示栏、结构化智能体工具调用胶囊、带行号槽与发光光标的 JetBrains Mono 语法着色 TSX 编辑器，以及带实时指标波形条、三枚薄荷翡翠校验勾选与发光 `420ms live` 部署徽章的磨砂 SaaS 预览卡。零外部截图、零位图、零真实 IDE 商标。

## 页面与区块
### AI 代码流式智能体演示动效 (`index.html`)
1. **全出血黑曜玻璃 60fps AI 智能体工作台** — 整个视口在 100dvh 下直接展开为全出血黑曜玻璃舞台（`#080B12`），首屏绝无常驻顶部导航栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与 390x844 移动端居中占据 >= 82% 视觉焦点，实时运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderAgentDemoFrame(ctx, w, h, elapsedSec, config)`：（1）`windowFrameLayer.ts` 绘制黑曜玻璃底幕与柔和电靛-翡翠摄影棚氛围微光（Alpha 导出模式自动隐藏以保留 `alpha=0` 真透明）、磨砂悬浮工作区窗口（`#0F1420`）配 1px 镜面高光细边（`#222C42`），顶部极简工作区栏展示 [BRAND]（「流光织码智能体」）、提示词胶囊展示 [PROMPT]（「构建带边缘部署状态的实时算力卡片」），右侧展示实时阶段胶囊（`Streaming · 60FPS` 平滑过渡为 `[DEPLOY_BADGE]`「420ms live」）；（2）`codeStreamPaneLayer.ts` 绘制左侧代码编辑区（`#0A0E17`），上方为 3 枚结构化智能体步骤胶囊（`Read tokens.ts`、`Scaffold Card.tsx`、`Verify edge bundle`）配确定性进度图标，下方为锐利 JetBrains Mono 语法高亮 TSX 代码流（电靛关键字、天空青属性、薄荷翡翠字符串、暖琥珀数值、板岩灰标点）——在 `t = 0.00s` 即已清晰排布 11 行代码，并严格以整字符步进流式输出第 12–18 行，配天空青发光光标与当前行微光高亮带；（3）`livePreviewPaneLayer.ts` 在右侧微点阵预览背景上渲染立体磨砂 SaaS UI 卡片（[CARD_TITLE]「边缘算力套餐」、粗体等宽指标 `99.98% uptime`、动态薄荷翡翠+天空青分段容量条、三行带动态绿色勾选的能力清单——`Sub-20ms cold starts`、`Zero-config edge cache`、`Instant rollback`——以及卡片右上角发光薄荷翡翠 `[DEPLOY_BADGE]`「420ms live」徽章）。在 390x844 移动端或 9:16 竖屏模式下双栏自动垂直堆叠并动态适配字号，确保零代码或卡片文案被裁切溢出。点击工作区可即刻切换至下一套精选 AI 提示词预设，空格键一键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 黑曜玻璃（`#080B12`）容器（`overflow-hidden`），居中承载 DPR 缩放的 HTML5 Canvas 并占据 >= 82% 视觉焦点，在 1440x900 桌面端与 390x844 移动端（竖屏上下双栏并在紧凑悬浮胶囊上方预留 `>= 72px` 安全净空）零滚动呈现。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 8.0s 分屏代码流与 UI 卡片演化循环，在 `t = 0.00s` 即内容饱满、流光清晰，支持整字符 TSX 输入、实时勾选点亮、部署徽章流光、点击切预设及空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态半透明深色玻璃胶囊（高度 36px–40px，严格 `<= 40px`），外层包裹元素带有 `data-vf-stage-chrome` 属性以便自动缩略图与视频录制管线干净隐藏控件，同时在交互演示中保持 100% 可用。采用磨砂黑曜玻璃质感（`rgba(15,20,32,0.9)`、`backdrop-blur-xl`、`1px #222C42` 细描边），内含 5 枚精炼 Lucide 控件（桌面端 sm+ 图标 + 短标签，`< 480px` 移动端采用超紧凑纯图标加 `aria-label` 使总宽 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Web Audio 柔和键击与部署和弦音效，配实时 `Volume2`/`VolumeX` 状态图标）；（3）Controls 控制（切换悬浮控制弹层）；（4）Export 导出（打开弹层并直达画幅与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（展开右侧滑出多引擎代码抽屉）。激活按钮以电靛蓝（`#818CF8`）高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端以纯图标紧凑宽排布且零横向溢出。
   动效：140ms 清脆触感按压回弹（`scale 0.97`）与柔和电靛聚焦光环。
3. **按需智能体演示控制与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊正上方展开黑曜玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明底导出）；（2）精选智能体提示词预设——3 枚一键按钮（「计费卡片」、「分析小组件」、「部署清单」），即刻切换提示词、流式 TSX 代码段、工具步骤与右侧实时渲染预览卡；（3）实时品牌、提示词、卡片标题与部署徽章编辑器——输入框实时驱动 60fps 舞台更新 [BRAND]、[PROMPT]、[CARD_TITLE] 与 [DEPLOY_BADGE]；（4）黑曜玻璃配色卡——4 套克制深色玻璃配色（默认黑曜电靛、午夜翡翠、板岩紫罗兰、石墨琥珀）；（5）播放与流式速度控制——确定性时间轴拖轨滑块（0.00s–8.00s，实时显示如 `F180 / 480` 帧号，直连 `window.__vfSeek`）与倍速滑块（0.5x–2.0x）；（6）手势触发 Web Audio 键击与提示音开关（「Keystroke Chime SFX: Off / On」），仅在用户点击后初始化 `AudioContext`，纯代码合成代码流输出期间的轻柔机械键击声与部署徽章锁位时的温暖纯五度双音提示和弦（零外部音频文件，暂停时自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 8.0s 480 帧循环，带进度条并自动按 [BRAND] 命名下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 黑曜玻璃面板（`bg-[#0F1420]/96 backdrop-blur-2xl border border-[#222C42] rounded-2xl p-4 shadow-2xl`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出黑曜代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、[PROMPT]、[CARD_TITLE]、[DEPLOY_BADGE]、活跃预设、配色、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` 分屏 AI 代码流式输出与实时 UI 预览卡组件，含语法 Token 步进与翡翠部署徽章；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 分屏智能体演示模块，使用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D AI 代码流演示页面，内置确定性寻帧引擎且零外部脚本或 CDN 链接。配备清晰 JetBrains Mono 等宽排版与即时「Copy Code」→「Copied」薄荷翡翠上线绿（`#34D399`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0A0E17]/96 backdrop-blur-2xl border-l border-[#222C42]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：240ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和黑曜遮罩。

## 素材
- font：通过 `@fontsource/plus-jakarta-sans`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Plus Jakarta Sans（500/600/700）、Inter（400/500/600）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、RotateCcw 与 Terminal 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 磨砂黑曜玻璃分屏 AI 编程工作台、工具调用胶囊、语法高亮 TSX 代码流以及带勾选与部署延迟胶囊的实时渲染 SaaS UI 卡片。零外部截图、零位图、零真实 IDE 商标。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血黑曜玻璃（#080B12）100dvh 舞台必须将分屏 AI 编程工作区居中占据 >= 82% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–0.80s` 期间停留在空白黑屏编辑器或空预览栏：在 `t = 0.00s` 时，左栏必须已呈现清晰语法着色 TSX 代码行与智能体步骤胶囊并持续输入新字符，右栏必须已亮出带绿色勾选与实时部署徽章的渲染 SaaS UI 卡片。
- 严禁拦腰裁切代码字符；流式 TSX 输出必须严格按完整字符边界步进。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用任何真实 AI IDE、编程智能体或大模型品牌名与竞品名称，且严禁在前端任意位置展示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保零控制台报错、移动端垂直分栏清晰无文字裁切，并在 390x844 紧凑悬浮胶囊上方预留 `>= 72px` 安全底部净空。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-code-streaming-agent-demo-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
