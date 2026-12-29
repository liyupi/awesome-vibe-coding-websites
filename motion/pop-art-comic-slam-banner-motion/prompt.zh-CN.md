> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 波普艺术漫画冲击横幅动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血暖调漫画纸底（`#FFFDF5`）60fps 确定性本戴（Ben-Day）半调网点波普艺术漫画发布片头动效模块，面向虚构独立创意厂牌 [BRAND]（「爆响印社」），四周饰以利落 `3px` 炭黑漫画框线（`#111111`）。在 `t = 0.00s` 首帧，充满张力的波普艺术画面即已爆发定格、锐利端正——零空白纸底、零模糊过渡——呈现持续旋转的放射状半调速度线、明艳金丝雀黄（`#FACC15`）与猩红（`#EF4444`）双层锯齿星爆漫画块、硬边偏移阴影大字主标（[HEADLINE_MAIN]，默认 `LAUNCH DAY!`）、倾斜印刷青丝带副标（[SUB_BANNER]，默认 `NEW DROP`），以及首枚稳稳落位的粗描边对话气泡徽章（`60FPS!`）。在 `window.__vfSeek(t)` 驱动的 7.0 秒确定性无缝循环中，多枚粗黑描边对话气泡徽章（由 [BUBBLE_BADGES] 解析的 `60FPS!`、`ZERO CODE!`、`SHIP NOW!`）伴随干脆的弹性挤压拉伸物理逐一弹入四角平衡标注区，同时本戴网点随节拍微脉、放射速度线匀速旋转并无痕回归 `t = 0.00s`。首屏加载时仅展示居中占据 >= 86% 视觉焦点的实时 60fps 波普漫画舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：独立开发者、产品营销团队、视频与社媒创作者、独立游戏工作室以及打造高辨识度复古波普发布宣传片头的设计团队。
- 目标：从 `t = 0.00s` 首帧即刻呈现色彩炽烈、线条如刀的 60fps 本戴半调波普艺术漫画冲击横幅，支持 `window.__vfSeek(t)` 确定性逐帧寻址、暖漫画纸配 `3px` 炭黑画格框线、金丝雀黄与猩红双层星爆块配硬阴影偏移排印（`LAUNCH DAY! · NEW DROP`）、旋转放射速度线、弹性对话气泡徽章（`60FPS!`、`ZERO CODE!`、`SHIP NOW!`）、手势触发趣味漫画啵声 Web Audio 开关、实时标语与气泡编辑、3 套复古 CMYK 印刷配色、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：高能中世纪波普漫画印刷美学——温润复古新闻纸底、粗重利落 `3px` 炭黑描边、高饱和 CMYK 金黄/猩红/青三原色、本戴半调网点与明快弹簧节奏。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/bangers (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/bangers/400.css`；`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义漫画展示、无衬线与等宽字体令牌。绘制 Canvas 2D 星爆大字与对话气泡前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧锐利成画。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/popArt.ts`、`src/engine/springMath.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/comicStockLayer.ts`、`src/engine/layers/speedLinesLayer.ts`、`src/engine/layers/starburstPanelLayer.ts`、`src/engine/layers/speechBubblesLayer.ts`、`src/engine/layers/panelFrameLayer.ts`、`src/audio/comicPopSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/PopArtStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderPopArtFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.0)` 驱动（420 帧 = 7.0s 60fps 无缝循环，支持 0.5x–2.0x 变速）：采用整数扇叶对称旋转周期与 `springMath.ts` 闭式阻尼弹性过冲曲线，确保每颗本戴网点、锯齿星爆顶点、硬黑偏移投影与弹性对话气泡对 `window.__vfSeek(t)` 100% 像素级可复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HEADLINE_MAIN]、[SUB_BANNER]、[BUBBLE_BADGES]）、3 套漫画发布预设（`LAUNCH DAY! · NEW DROP`、`MEGA UPDATE! · V2 LIVE`、`FLASH SALE! · ALL ACCESS`）、3 套 CMYK 印刷配色（默认 Classic Newsprint 金黄/猩红/青配 `#FFFDF5`、Electric Zine 洋红/青柠/钴蓝配 `#FFFDF2`、Midnight Pulp 暖金/珊瑚红/绿松石配 `#F8F4E6`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 印于左上角漫画方框的虚构厂牌落款（默认：「爆响印社」）。显示于利落漫画角标并用作导出 WebM/PNG 文件名前缀的简短虚构创意厂牌名。
- [HEADLINE_MAIN] — 居中猛击于星爆核心的粗描边偏移漫画主标（默认：「正式发布！」）。1 至 3 词极具冲击力的大写口号，采用粗黑描边配硬投影的 `Bangers` 字体渲染。
- [SUB_BANNER] — 锚定于主标正下方的倾斜次级丝带副标（默认：「全新上线」）。置于倾斜 CMYK 丝带中的精炼 2–3 词副标（严禁包含公历日期或年份）。
- [BUBBLE_BADGES] — 以竖线分隔的三枚弹性对话气泡喊话徽章（默认：「60FPS! | 零代码! | 立即启航!」）。以 ` | ` 分隔的三枚短促漫画口号，带 `3px` 炭黑描边弹入四角对话气泡。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/pop-art-comic-slam-banner-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标、丝带副标、气泡口号与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 暖调漫画原纸 `#FFFDF5` — 全出血 100dvh 复古新闻漫画纸舞台底色，辅以细腻暖调本戴纸纹
- 炭黑漫画墨线 `#111111` — 锐利 `3px` 漫画画格边框、星爆与气泡描边、`6px` 硬边偏移投影与粗体字墨
- 金丝雀星爆黄 `#FACC15` — 核心 18 角锯齿星爆主填色、左上厂牌角标底色与激活胶囊高亮
- 猩红动感叠影 `#EF4444` — 星爆下层错位叠印红影、高能对话气泡底色与放射状本戴红点
- 印刷青丝带蓝 `#06B6D4` — 倾斜 `NEW DROP` 丝带条、交替放射半调网点与 `60FPS!` 气泡亮点
- 钴蓝套印点缀 `#2563EB` — 次级漫画徽章描边层次与画角印刷套准十字细节
- 复古新闻浅米 `#F3ECD8` — 放射速度线交替暖米射线与柔和纸缘过渡
- 信号薄荷绿 `#10B981` — 对话气泡高光点缀色（`SHIP NOW!`）与代码抽屉复制成功勾选确认色

### 字体
- 爆发力漫画星爆主标（`LAUNCH DAY!`）与对话气泡喊话：Bangers (OFL)，字重 400
- 倾斜丝带副标（`NEW DROP`）、角标印记、控制弹层与操作胶囊：Space Grotesk (OFL)，字重 500/600/700
- 期号编码标签、帧号读数与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 暖调漫画原纸（`#FFFDF5`）舞台，四周内缩 `20px` 框入利落 `3px` 炭黑漫画框线（`#111111`），零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端以中心辐射旋转的速度线与本戴网点为底，正中锚定醒目的金丝雀黄与猩红双层 18 角漫画星爆（约 `760px x 450px`），承载约 `104px` `Bangers` 粗黑描边配 `6px` 实黑硬投影的 `LAUNCH DAY!` 与下方倾斜印刷青 `NEW DROP` 丝带（占据 >= 86% 视觉焦点）。三枚粗描边对话气泡（左上 `60FPS!`、右上 `ZERO CODE!`、左下 `SHIP NOW!`）均衡分布于画格四周留白处，绝不遮挡星爆文字且远离右下角折叠悬浮胶囊（距边缘 16px，高度 `<= 40px`）。9:16 与 390x844 竖屏移动端中，漫画外框收紧至 `12px` 边距，星爆等比缩至约 `340px` 宽居中，三枚气泡利落落位于星爆上下而不碰边、不压字，紧凑纯图标胶囊上方预留 `>= 76px` 安全净空。
- 圆角：`0px` 利落直角 `3px` 漫画外框与角标方盒；锐角多尖星爆多边形与带尖尾漫画对话云朵气泡；右下角悬浮操作胶囊采用 `999px` 全胶囊圆角（配粗 `2px` 黑框与硬偏移投影）；粗框波普控制/导出弹层采用 `12px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.0 秒无缝循环（420 帧，支持 0.5x–2.0x 变速），经由 `renderPopArtFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每道旋转速度线、本戴网点脉动、星爆微倾与对话气泡弹性挤压拉伸 100% 像素级可复现。
- 动效：关键第 0 帧即刻爆发成画（0.00s–1.20s）：绝不允许开场为空白米纸或缩放虚焦！在 `t = 0.00s` 首帧，`3px` 炭黑漫画框线、旋转放射本戴半调速度线、金丝雀黄与猩红星爆块、锐利硬阴影 `LAUNCH DAY!` + `NEW DROP` 标题以及首枚 `60FPS!` 对话气泡即已饱满锐利、一览无余。
- 动效：阶段一——星爆微震与错落对话气泡弹入（0.00s–2.20s）：中央星爆执行一次利落的漫画重击微弹（`scale 1.00 -> 1.045 -> 1.00`，零模糊），随后 `ZERO CODE!` 于 `t = 0.45s` 弹入右上位、`SHIP NOW!` 于 `t = 0.95s` 弹入左下位，运用清脆阻尼弹性过冲（420ms 内以 scaleX/scaleY 挤压拉伸稳稳落定）并伴随迷你漫画墨线火花与可选趣味漫画啵声 Web Audio 音效。
- 动效：阶段二——高能波普定格与半调律动（2.20s–5.40s）：三枚对话气泡徽章（`60FPS!`、`ZERO CODE!`、`SHIP NOW!`）与 `LAUNCH DAY! · NEW DROP` 星爆同台高燃呈现，24 道放射速度线以恒定角速度连续旋转（7.0s 恰好走完 1 个完整扇叶对称步长以实现无痕接缝），本戴网点随节拍微微向外脉动，每枚气泡依次轻快晃动点睛。
- 动效：阶段三——利落收尾回环至第 0 帧同构（5.40s–7.00s）：5.60s–6.60s 间第二、三枚气泡做一次俏皮的卡通回弹收束，同时中央星爆与 `60FPS!` 始终稳固清晰，于 `t = 7.00s` 精准衔接 `t = 0.00s` 零空白帧。点击漫画画格任意处可触发即时冲击波并切换 3 套发布预设，空格键切换播放/暂停。遵循 `prefers-reduced-motion: reduce` 时确定性静驻于 `t = 2.80s`（星爆、主标与全部三枚对话气泡均已清晰锁定），同时编辑、拖轨与导出保持可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 复古波普漫画印刷美术：暖新闻纸底（`#FFFDF5`）、`3px` 炭黑外框配角标方盒、24 道旋转放射速度线叠加斜向本戴半调网点矩阵、金黄/猩红双层尖刺星爆配 `6px` 硬黑影、倾斜印刷青副标丝带、粗描边带尖尾对话气泡与动感墨线火花，以及微克制的 CMYK 印刷套色质感。零外部剪贴画、受版权保护漫画角色或图库位图。

## 页面与区块
### 波普艺术漫画冲击横幅动效 (`index.html`)
1. **全出血暖调漫画纸 60fps 星爆舞台** — 视口在 100dvh 下直接展开为全出血暖调复古漫画纸舞台（`#FFFDF5`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 `3px` 炭黑漫画框线（`#111111`）内居中占据 >= 86% 视觉焦点，1440x900 桌面端与适配 390x844 竖屏移动端均实时运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderPopArtFrame(ctx, w, h, elapsedSec, config)`：（1）`comicStockLayer.ts` 绘制暖调漫画新闻纸底（`#FFFDF5`，Alpha 导出模式自动跳过以导出纯 `alpha=0` 透明星爆与气泡贴层）及细腻纸粒；（2）`speedLinesLayer.ts` 驱动 24 道放射状漫画动作扇叶叠加清晰本戴半调网点矩阵匀速旋转；（3）`starburstPanelLayer.ts` 自 `t = 0.00s` 即刻锐利绘出猩红错位底影与金丝雀黄 18 角锯齿星爆、`3px` 炭黑描边、硬投影 `Bangers` 大字（[HEADLINE_MAIN]，默认 `LAUNCH DAY!`）与倾斜印刷青丝带（[SUB_BANNER]，默认 `NEW DROP`）；（4）`speechBubblesLayer.ts` 以弹性挤压拉伸物理驱动三枚粗黑描边对话气泡（由 [BUBBLE_BADGES] 解析的 `60FPS!`、`ZERO CODE!`、`SHIP NOW!`）与漫画火花线；（5）`panelFrameLayer.ts` 以锐利 `3px` 炭黑外框（`#111111`）和紧凑左上角 [BRAND] 厂牌方盒利落收边，全程严禁出现公历年份。点击漫画舞台触发活力冲击并切换 3 套发布预设，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 暖调漫画纸（`#FFFDF5`）容器（`overflow-hidden`），在 `3px` 炭黑漫画框线内居中承载 DPR 缩放 HTML5 Canvas 占据 >= 86% 视觉焦点，1440x900 桌面端与 390x844 竖屏移动端（等比星爆配互不遮挡的气泡徽章，紧凑胶囊上方预留 `>= 76px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 驱动的 60fps 确定性 7.0s 波普半调速度线旋转、星爆微震与对话气泡弹性连跳循环，第 0 帧即鲜明锐利呈现，支持点击切换预设与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态波普黑框胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯粹呈现漫画画格，同时实时访客保持即时掌控。采用暖新闻纸底（`#FFFDF5`）配利落 `2px` 炭黑描边（`#111111`）、`3px` 硬黑偏移投影与纯黑 `#111111` 图标文字，内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Web Audio 趣味漫画啵声开关，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮漫画文案与印刷配色弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以金丝雀星爆黄（`#FACC15`）配炭黑（`#111111`）文字高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：120ms 利落漫画按压位移（`translate 1px 1px`、硬影收紧）配明黄激活底色。
3. **按需漫画文案、半调配色与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开粗框波普漫画弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 `alpha=0` 真透明漫画星爆与气泡贴层）；（2）漫画发布预设——3 枚一键切换按钮（`LAUNCH DAY! · NEW DROP`、`MEGA UPDATE! · V2 LIVE`、`FLASH SALE! · ALL ACCESS`）；（3）自定义横幅与气泡编辑器——实时修改 [HEADLINE_MAIN]、[SUB_BANNER]、[BRAND] 与 [BUBBLE_BADGES] 并瞬间重绘于 60fps 画布；（4）复古 CMYK 印刷配色——3 套明快波普方案（默认 `Classic Newsprint`、`Electric Zine`、`Midnight Pulp`）；（5）播放与半调网点控制——确定性时间轴拖轨滑块（0.00s–7.00s，实时显示如 `F168 / 420` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及本戴网点密度滑块；（6）手势触发 Web Audio 漫画啵声开关（「Comic Pop SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成清脆复古上扬音高漫画啵声并与每枚气泡弹入精准同步（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.0s 420 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 炭黑粗框波普面板（`bg-[#FFFDF5] border-2 border-[#111111] shadow-[5px_5px_0_#111111] rounded-2xl p-4 text-[#111111]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，180ms `cubic-bezier(0.22, 1, 0.36, 1)` 利落弹出。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深墨色代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [HEADLINE_MAIN]、[SUB_BANNER]、[BRAND]、[BUBBLE_BADGES]、波普印刷配色、半调密度、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 本戴半调漫画星爆与弹性气泡组件，内置确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 漫画冲击横幅模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 波普漫画星爆片头，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」信号薄荷绿（`#10B981`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#141414]/98 border-l-2 border-[#FACC15]/50 text-[#FFFDF5]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：210ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加墨色遮罩。

## 素材
- font：通过 `@fontsource/bangers`、`@fontsource/space-grotesk` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Bangers（400）、Space Grotesk（500/600/700）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Zap 与 Sparkles 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 暖调漫画纸纹、`3px` 炭黑画格框线、旋转放射速度线、本戴半调网点矩阵、金黄/猩红双层星爆多边形、倾斜青色丝带与粗黑描边对话气泡。零外部漫画剪贴画或受版权保护画作。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；`3px` 炭黑画格内的全出血暖调漫画纸（#FFFDF5）100dvh 舞台必须将星爆块与对话气泡居中占据 >= 86% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.20s` 出现空白米纸或虚焦文字：在 `t = 0.00s` 首帧，`3px` 炭黑画格框、旋转放射半调速度线、金黄与猩红漫画星爆、锐利硬影 `LAUNCH DAY! · NEW DROP` 主标以及首枚对话气泡必须已鲜明绘制且清晰可读。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁影射真实漫画出版商、超级英雄 IP 或受版权保护波普画作，且严禁在任何位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端气泡零裁切（紧凑胶囊上方预留 `>= 76px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pop-art-comic-slam-banner-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
