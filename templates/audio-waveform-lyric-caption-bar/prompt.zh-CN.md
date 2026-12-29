> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 声波律动歌词字幕条

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃午夜极光画布（`#080A12`）60fps 确定性播客与短视频动态音频字幕模块，服务于虚构创作者品牌 [BRAND]（「律声坊」）。在 `t = 0.00s` 首帧，整套核心声波字幕构图即已鲜活饱满、层级分明——柔和极光微光胶囊内嵌一组 48 柱对称谐波均衡器频谱，以电光翡翠绿（`#10B981`）与霓虹极光青（`#22D3EE`）饱满跃动；其下方铺陈粗体 Plus Jakarta Sans 动态字幕（[SCRIPT_TEXT]），当前正在朗读的词语轻巧放大并绽放电光翠青辉光与顺滑弹簧下划线，辅以精炼的节目徽标（[SHOW_BADGE] · [SPEAKER_NAME]）。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，逐词高亮随 48 柱对称频谱节奏富有韵律地掠过所选脚本预设（Product Launch、Podcast Clip、Creator Hook）的每个词，并无痕衔接回 `t = 0.00s`。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 声波字幕舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：播客制作人、短视频创作者、独立创始人与社交媒体剪辑师，用于为产品视频与透明通道叠加层添加极具律动感的动态声波字幕。
- 目标：在 `t = 0.00s` 首帧即刻交付饱满跃动的 60fps 48 柱对称均衡器与逐词动态字幕引擎，支持 `window.__vfSeek(t)` 确定性寻帧、当前朗读词微幅缩放弹出与弹簧下划线、3 套实时脚本预设切换（Product Launch、Podcast Clip、Creator Hook）、自定义字幕编辑、手势触发 Web Audio Lo-Fi 律动脉冲开关、4 套极光配色、16:9/9:16/1:1/Alpha 离线 60fps WebM 与 2x PNG 导出，以及零 CDN 的 React/Motion、GSAP、Plain HTML 代码标签页。
- 语气：创作者录音棚律动活力、轻快弹性节奏与通透午夜极光美学——电光翡翠与霓虹青谐波浪潮映衬醒目大号口播动态字效。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`、`800.css`；`@fontsource/space-grotesk/600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。测量 Canvas 2D 词盒与下划线跨度前显式等待 `document.fonts.ready` 并立即重绘，确保第 0 帧像素精准对齐。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/captionBar.ts`、`src/engine/easing.ts`、`src/engine/lyricLayout.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/midnightAuroraLayer.ts`、`src/engine/layers/equalizer48Layer.ts`、`src/engine/layers/kineticCaptionLayer.ts`、`src/engine/layers/playheadStripLayer.ts`、`src/audio/lofiPulseSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/CaptionStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderCaptionFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），计算音节加权逐词时间窗、基于实测词盒的平滑弹簧下划线插值（换行时优雅过渡无拉伸畸变）以及与朗读词包络紧密联动的 48 柱对称多谐波均衡器高度，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[SHOW_BADGE]、[SCRIPT_TEXT]、[SPEAKER_NAME]）、3 套精选脚本预设（Product Launch、Podcast Clip、Creator Hook）、4 套极光配色方案（默认 Emerald Cyan、Violet Pulse、Solar Coral、Mint Neon）、画幅尺寸（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 展示于顶部微胶囊的虚构工作室或播客品牌名（默认：「律声坊」）。显示于声波字幕条顶栏并用作导出 WebM/PNG 文件名前缀的简短虚构创作者品牌名。
- [SHOW_BADGE] — 当前脚本预设或节目标签徽标（默认：「产品发布 · 实时音轨」）。位于 48 柱均衡器上方的精炼短标签（严禁包含公历日期或年份）。
- [SCRIPT_TEXT] — 按 60fps 逐词高亮的口播字幕语句（默认：「把灵光一现的草图，变成两秒内抓住每位观众目光的交互故事。」）。10–18 词的利落口播文案，随电光辉光与弹簧下划线逐词点亮。
- [SPEAKER_NAME] — 位于字幕条底部的虚构主讲人或主播署名（默认：「周明澜 · 主播与创作者」）。展示于字幕模块底栏的精炼虚构主讲人信息。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/audio-waveform-lyric-caption-bar（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有脚本预设与主讲人文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 午夜棚拍深空 `#080A12` — 发光声波字幕台下方的全出血 100dvh 深邃底布
- 极光磨砂音舱 `#101524` — 容纳 48 柱均衡器与动态歌词舞台的半透明圆角字幕舱
- 均衡器轨道槽 `#1A2236` — 柔和下沉声波轨道底槽、未播进度条与 1px 利落边框
- 电光翡翠脉冲 `#10B981` — 频谱核心高峰音柱、当前高亮词渐变起点与发光弹簧下划线
- 霓虹极光青光 `#22D3EE` — 中外围谐波音柱、当前高亮词渐变终点与柔和发光晕散
- 灵动电光紫罗兰 `#8B5CF6` — 频谱背后柔和极光云带与均衡器外缘谐波过渡色
- 朗读核心纯白 `#F8FAFC` — 高亮朗读词核心字面、徽标主文字与清晰播放头圆点
- 已读词银灰 `#CBD5E1` — 高亮掠过后依然清晰明亮的已读字幕字色
- 待读词浅雾灰 `#64748B` — 等待轮播节拍的未读字幕字色，保持舒适可读性

### 字体
- 粗体逐词动态高亮字幕：Plus Jakarta Sans (OFL)，字重 500/600/700/800
- 脚本预设切换芯片与主讲人署名：Space Grotesk (OFL)，字重 600/700
- 实时时间码、频段读数与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 深邃午夜（`#080A12`）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端，宽敞的发光磨砂声波字幕台居中占据约 84% 宽 × 68% 高：顶部极简信息条（[BRAND] + [SHOW_BADGE] + 词进度），中上半区舒展排布占卡宽约 86% 的 48 柱对称均衡器，中下半区呈大号自动换行动态字幕（约 44px–50px Plus Jakarta Sans 800）配发光弹簧下划线，底部收束主讲人与进度细条；9:16 与 390x844 竖屏移动端，48 柱对称频谱紧凑横贯卡片内宽，下方搭配 24px–28px 醒目换行字幕并在胶囊上方留足 `>= 72px` 安全净空。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：悬浮午夜字幕舱采用 28px 灵动光学圆角（移动端 20px）；全部 48 枚圆润均衡器柱体、活跃词微光胶囊、滑动弹簧下划线、脚本预设徽标与右下角悬浮胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 16px 圆角；配色色块、输入框与代码标签页采用 10px 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 `renderCaptionFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每根音柱高度、当前词缩放弹出、电光辉光与弹簧下划线位置 100% 逐像素可复现。
- 动效：关键第 0 帧即刻饱满登场（0.00s–0.80s）：绝不允许静默平线或暗淡未高亮字幕开场！在 `t = 0.00s` 首帧，全部 48 枚对称均衡器音柱即以丰满钟形谐波曲线高亮跃动（中心电光翡翠渐变至两侧霓虹青紫并附柔和镜面倒影），下方粗体动态字幕已鲜明点亮首个活跃词，呈现 1.09x 轻盈缩放弹出、翠青辉光与稳锁其下的发光弹簧下划线。
- 动效：48 柱对称谐波均衡器物理：0..47 号音柱以中轴（第 23、24 柱峰值最高）严格镜面对称，由 5 组整数周期谐波振荡器叠加当前朗读词音节起音衰减包络确定性合成，律动有机悦目并在 `t = 8.0s -> 0.0s` 无缝闭合。
- 动效：逐词动态高亮与弹性弹簧下划线：[SCRIPT_TEXT] 中每个词按音节长度在 8.0s 内分配时间槽；词语激活瞬间以弹性曲线放大至 1.09x（微抬 -2px），点亮电光翡翠脉冲（`#10B981`）至霓虹极光青光（`#22D3EE`）渐变字面与柔和径向晕光，圆润发光弹簧下划线在同行相邻词间丝滑横移（跨行时干净消隐并弹性重生），已读词自然落回清晰已读词银灰（`#CBD5E1`）。
- 动效：实时预设联动与减弱动态降级：在 Product Launch、Podcast Clip 与 Creator Hook 间切换即时重新测量词盒并同步 48 柱频谱律动。遵循 `prefers-reduced-motion: reduce` 时确定性定格在富有表现力的中段展示帧（`t = 2.40s`，48 柱对称峰值饱满、焦点词翠青高亮配弹簧下划线），同时预设切换、文本编辑、拖轨与导出保持完全可交互。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 午夜极光声波字幕可视化：翠青紫多瓣环境极光底晕、磨砂暗色字幕舱、带镜面底倒影与浮顶峰点的 48 柱对称圆角胶囊均衡器、大号逐词发光字幕与弹性渐变下划线、程序化同心圆主讲人徽标及纤细发光进度条。零外部图片、零音频文件、零受版权保护歌词。

## 页面与区块
### 声波律动歌词字幕条舞台 (`index.html`)
1. **全出血午夜极光 60fps 声波与动态字幕舞台** — 视口在 100dvh 下直接展开为全出血深邃午夜舞台（`#080A12`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与专属 390x844 竖屏移动端均居中占据 >= 82% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderCaptionFrame(ctx, w, h, elapsedSec, config)`：（1）`midnightAuroraLayer.ts` 渲染深邃午夜底布（`#080A12`）与轻柔呼吸的翠青紫极光光晕（Alpha 模式下干净剔除以实现 `alpha=0` 真透明视频叠加层）以及带 1px 镜面边框的极光磨砂音舱（`#101524`），顶栏精炼呈现 [BRAND]、[SHOW_BADGE] 与发光实时脉冲徽标；（2）`equalizer48Layer.ts` 绘制 48 枚以中轴镜像对称的圆润竖向均衡器音柱，色彩自中心电光翡翠脉冲（`#10B981`）过渡至中段霓虹极光青光（`#22D3EE`）与外缘灵动电光紫罗兰（`#8B5CF6`），附悬浮峰值光点与基线下方柔和镜像倒影，且从 `t = 0.00s` 首帧即饱满跃动；（3）`kineticCaptionLayer.ts` 将 [SCRIPT_TEXT] 优雅换行为高冲击力粗体行（Plus Jakarta Sans 800），当前朗读词以 1.09x 灵动弹出并焕发翠青渐变字面与微光胶囊光晕，弹性发光下划线随语音节拍逐词丝滑滑行，已读词与待读词层级清晰；（4）`playheadStripLayer.ts` 在音舱底部绘制精炼信息条，包含纯代码同心圆主讲人头像徽标、[SPEAKER_NAME]、实时时间码（`00:02.4 / 00:08.0`）与纤细发光进度线。点击舞台循环切换 3 套内置脚本预设（Product Launch、Podcast Clip、Creator Hook），空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 深邃午夜（`#080A12`）容器（`overflow-hidden`），居中承载 DPR 缩放的 HTML5 Canvas 并占据 >= 82% 视觉焦点，兼顾 1440x900 桌面端与 390x844 竖屏移动端（响应式 48 柱频谱、字幕 `>= 24px`、胶囊上方预留 `>= 72px` 安全净空），全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 8.0s 48 柱对称均衡器与逐词动态字幕循环，第 0 帧即饱满跃动高亮，支持当前词弹性缩放、发光下划线滑移、点击切脚本及空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态极光玻璃胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性，令自动缩略图与悬停视频录制干净隔离纯声波字幕舞台，同时保留实时访客完整控制力。采用午夜磨砂玻璃质感（`rgba(16,21,36,0.9)`、`backdrop-blur-xl`、`1px rgba(34,211,238,0.22)` 描边），内含 5 枚利落 Lucide 控件（sm+ 桌面端图标 + 短文字，`< 480px` 移动端超紧凑纯图标带 `aria-label` 确保宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Lo-Fi 律动脉冲音效，配 `Volume2`/`VolumeX` 状态指示）；（3）Controls 控制（展开脚本预设与时间轴弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以电光翡翠脉冲（`#10B981`）点亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标排布且零横向溢出。
   动效：140ms 清脆触感按压回弹（`scale 0.97`）配翠青边光微晕。
3. **按需脚本预设、字幕编辑与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开暗色极光玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920 竖屏短视频）、`1:1`（1080x1080 方形切片）与 `Alpha`（1920x1080 `alpha=0` 真透明字幕叠加层）；（2）实时脚本预设切换器——3 枚一键按钮（Product Launch、Podcast Clip、Creator Hook），即时切换 [SHOW_BADGE]、[SCRIPT_TEXT]、[SPEAKER_NAME] 与频谱能量曲线；（3）自定义字幕与主讲人编辑器——实时更新画布上的 [BRAND]、[SHOW_BADGE]、[SCRIPT_TEXT] 与 [SPEAKER_NAME]；（4）极光配色方案——4 套明快暗黑创作者配色（默认 Emerald Cyan、Violet Pulse、Solar Coral、Mint Neon）；（5）播放与声波参数——确定性时间轴滑块（0.00s–8.00s，实时显示帧号如 `F144 / 480`，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）与均衡器跳动灵敏度滑块；（6）手势触发 Web Audio Lo-Fi 律动开关（「Lo-Fi Pulse SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成温润低音脉冲、柔和滤波电钢五度和弦与细腻踩镲节拍并与频谱同步（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 8.0s 480 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 磨砂午夜面板（`bg-[#101524]/96 backdrop-blur-2xl border border-[#22D3EE]/20 rounded-2xl p-4 shadow-2xl`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深色午夜代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、[SHOW_BADGE]、[SCRIPT_TEXT]、[SPEAKER_NAME]、脚本预设、极光配色、倍速及画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 48 柱对称均衡器与逐词高亮字幕组件，支持确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 声波与弹簧下划线字幕模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 48 柱均衡器与动态歌词字幕条，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」电光翡翠脉冲（`#10B981`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0B0F1A]/96 backdrop-blur-2xl border-l border-[#22D3EE]/18`，配备吸顶标签切换栏与独立滚动 JetBrains Mono 代码视口。
   动效：240ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和午夜遮罩。

## 素材
- font：通过 `@fontsource/plus-jakarta-sans`、`@fontsource/space-grotesk` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Plus Jakarta Sans（500/600/700/800）、Space Grotesk（600/700）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、AudioLines 与 Sparkles 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 午夜极光字幕舱、带镜面倒影的 48 柱对称圆角谐波均衡器、发光逐词字幕排版、弹簧下划线与同心几何主讲人徽标。零外部照片、零位图、零版权物料。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血深邃午夜（#080A12）100dvh 舞台必须将 48 柱均衡器与动态字幕条居中占据 >= 82% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–0.80s` 出现零高度平线或空白未高亮文本开场：在 `t = 0.00s` 首帧，发光 48 柱对称均衡器频谱必须已饱满跃动于粗体动态字幕上方，并高亮呈现当前翠青发光词与弹簧下划线。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用受版权保护歌词、真实播客网络、音乐 App 或社交媒体商标，且严禁在前端任意位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端居中构图清晰（字幕 `>= 24px`、悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/audio-waveform-lyric-caption-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
