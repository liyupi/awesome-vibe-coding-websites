> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 16-Bit 像素街机开场横幅动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深靛暮色画布（`#120D24`）60fps 确定性 16-Bit 像素街机开场横幅动效模块。基于 HTML5 Canvas 2D 整数像素网格锐利绘制，舞台自 `t = 0.00s` 首帧即明亮耀眼、层次饱满并闪耀流光：多条纹阶梯斜向像素飘带（暖阳街机金 `#FFD93D`、热力洋红 `#FF4D94`、电光天青 `#38BDF8`）、多层视差像素星空与复古速度线、带三帧推进火焰火星的原创 `16x16` 像素火箭星吉祥物徽章、带阶梯投影与斜向金色扫光的厚重像素点阵大标题（[HEADLINE]「NEW CHAPTER」+ [SUBTITLE]「READY PLAYER」），以及在 `window.__vfSeek(t)` 驱动的 7.0 秒无缝循环中跃动充能至 MAX 的分段像素能量条（[POWER_LABEL]「POWER CHARGE」）。配备手势触发的程序化 Web Audio 芯片方波琶音音效（带静音开关）、3 套趣味预设、实时文案编辑、真实离线 60fps WebM 与 2x PNG 导出及多引擎代码导出。首屏加载时仅展示占据 82% 以上视觉焦点的 60fps 16-Bit 像素街机舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出代码抽屉均严格按需展开。

- 受众：独立游戏开发者、直播与视频创作者、复古开发日志作者以及打造欢快 16-Bit 街机章节片头、频道开场与趣味发布过场的创意产品团队。
- 目标：从 `t = 0.00s` 首帧起即刻呈现锐利欢快、闪耀流光的 60fps 16-Bit 像素街机开场横幅，支持 `window.__vfSeek(t)` 确定性逐帧定位、原创程序化像素吉祥物与阶梯斜向飘带、充能像素能量条、带静音开关的手势触发 Web Audio 芯片琶音音效、实时标题与主机配色定制、时间轴拖轨与倍速控制、真实离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：明快欢悦、利落有力、怀旧 16-Bit 街机、缤纷炫彩且像素级锐利——阶梯像素几何、深靛暮空之上跃动的暖阳金与热力洋红能量以及轻盈复古主机魅力。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/silkscreen (OFL-1.1)、@fontsource/press-start-2p (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/silkscreen/400.css`、`700.css`；`@fontsource/press-start-2p/400.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义像素展示字、街机徽章字、正文字体与等宽字体变量。在首次 Canvas 2D 绘制前显式等待 `document.fonts.ready`，确保第 0 帧 Silkscreen 与 Press Start 2P 点阵字形清晰锐利。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/pixelArcade.ts`、`src/engine/pixelSprites.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/starfieldLayer.ts`、`src/engine/layers/steppedRibbonLayer.ts`、`src/engine/layers/mascotAndTitleLayer.ts`、`src/engine/layers/powerBarLayer.ts`、`src/audio/chiptuneSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/PixelArcadeStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 在 `src/engine/pixelSprites.ts` 中构建原创程序化整数像素矩阵（带三帧像素推进火焰的 `16x16` 皇冠像素火箭星吉祥物、`5x5` 闪烁像素菱形星、`8x8` 像素金币/火花图标及阶梯棋盘格抖动条纹），绘制时严格整数像素对齐并设置 `ctx.imageSmoothingEnabled = false`，确保每个像素边缘锐利无糊边。
  - 实现纯确定性时间引擎 `renderPixelArcadeFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.0)` 驱动（420 帧 = 7.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.0` 与 `window.__vfPlay = () => void`，确保无头视频录制器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素完全一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HEADLINE]、[SUBTITLE]、[POWER_LABEL]）、3 套趣味预设（「全新章节」、「首领通关」、「直播开场」）、4 套 16-Bit 主机配色方案、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 展示于左上角 1P 复古 HUD 的虚构街机频道或工作室徽标（默认：「PIXELFORGE 1P」）。以大写 Press Start 2P 呈现并用作导出 WebM/PNG 文件名前缀的简短虚构游戏工坊或创作者代号。
- [HEADLINE] — 厚重醒目的 16-Bit 点阵主横幅标题（默认：「NEW CHAPTER」）。以 Silkscreen 700 居中醒目呈现在阶梯斜向像素飘带上，配阶梯投影与暖阳金扫光。
- [SUBTITLE] — 发光街机副横幅口号文案（默认：「READY PLAYER」）。直接呈现在主标题下方的阶梯像素切角徽章胶囊内。
- [POWER_LABEL] — 位于分段充能像素能量条旁的复古标签（默认：「POWER CHARGE」）。与 16 格实时充能像素能量条配对的精炼街机 HUD 标签。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/pixel-16bit-arcade-intro-banner-motion（默认：保留；删除此行可移除；注意本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写主副标题、能量标签与预设文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 深靛暮色舞台 `#120D24` — 全出血 100dvh 16-Bit 复古夜空画布底色
- 深紫罗兰地平 `#1E153E` — 阶梯像素暮色渐变层带、细腻扫描线景深与街机徽章内底
- 暖阳街机金 `#FFD93D` — 主阶梯飘带高亮条纹、吉祥物皇冠像素、标题流光扫掠与 MAX 满格闪耀
- 热力街机洋红 `#FF4D94` — 标志性阶梯斜向像素飘带条纹、飞掠速度线与控制面板激活高亮
- 电光天空青 `#38BDF8` — 下沿阶梯斜向飘带条纹、闪烁星空高光与推进器火花微光
- 像素薄荷能量绿 `#4ADE80` — 逐格充能的像素能量条格块、READY 状态灯与代码抽屉复制成功勾选
- 奶油点阵字墨 `#FFF8E7` — 高对比厚重大写像素展示标题（「NEW CHAPTER」）与像素星辰核色
- 梅紫像素投影 `#2A194D` — 主标题、吉祥物徽章与飘带边缘后方锐利整数阶梯像素立体阴影
- 午夜主机面板 `#191233` — 右下角折叠悬浮胶囊、控制/导出弹层与代码抽屉表面底色
- 街机薰衣草描边 `#4C3B82` — 锐利阶梯像素 HUD 边框、弹层细边、分段按钮与代码抽屉分隔线

### 字体
- 厚重 16-Bit 开场横幅主标题：Silkscreen (OFL)，字重 400/700
- 街机副标题徽章、1P HUD 与能量条计数：Press Start 2P (OFL)，字重 400
- 控制弹层、预设与无障碍标签：Inter (OFL)，字重 400/500/600
- 多引擎代码抽屉与导出遥测：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 深靛暮色（`#120D24`）舞台，零页面滚动、零常驻网页顶栏/侧栏/底栏。1440x900 桌面端锐利像素边框街机舞台占据约 88% 宽度，醒目阶梯斜向飘带斜掠过居中排布的像素吉祥物、厚重点阵主标题（「NEW CHAPTER」）、`READY PLAYER` 像素徽章与 16 格充能能量条背后；9:16 竖屏与 390x844 移动端经 `ctx.measureText()` 动态量测所有点阵字宽以在像素框内优雅换行或缩放，将吉祥物稳稳置于堆叠主标题之上、充能条居中于下方，并在紧凑悬浮胶囊上方预留 `>= 72px` 安全底部净空。右下角唯一折叠悬浮胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：画布横幅、吉祥物徽章、副标题像素牌与 16 格能量条严格采用 0px 纯正锐利阶梯像素直角；右下角折叠悬浮操作胶囊采用 999px 全圆胶囊；控制/导出弹层采用 14px 圆角；弹层控件、输入框与代码标签页采用 8px 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.0 秒无缝街机循环（420 帧，支持 0.5x–2.0x 变速），经由 `renderPixelArcadeFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每颗视差星辰坐标、吉祥物火焰帧、斜向金光扫掠与能量格状态 100% 可复现。
- 动效：第 0 帧即灿烂跃动的开场规范：绝不在暗黑空屏起手！在 `t = 0.00s` 时，暖阳金/洋红/天青阶梯斜向像素飘带、视差像素星空、动态火箭星像素吉祥物、锐利闪光的「NEW CHAPTER」+「READY PLAYER」点阵锁版与已充能过 65% 并持续攀向 MAX 的像素能量条全部 100% 鲜明清晰且跃动在线。
- 动效：三层视差星空与街机速度线：三层确定性景深整数像素星群（远景淡紫星点、中景天青十字星、近景奶油金闪烁菱星）叠加偶发横向热力洋红与天空青 2px 像素速度线，在深靛暮空中按精确模周期循环疾驰（`t = 7.00s` 无缝接回 `t = 0.00s`）。
- 动效：阶梯标题扫光与吉祥物律动编排：`16x16` 皇冠火箭星像素吉祥物以整数像素对齐的正弦幅度（`+/- 6px`）轻快浮沉，每 80ms 切换三帧像素推进器尾焰；每 2.33s 一道锋利斜向暖阳街机金（`#FFD93D`）高光扫掠过大写 Silkscreen 主标题，伴随四周绽放 `5x5` 像素星芒火花。
- 动效：16 格像素能量条充能编排：切角薄荷能量绿（`#4ADE80`）与暖阳金（`#FFD93D`）能量格在阶梯像素槽内依次点亮，在 `t = 2.40s` 与 `t = 5.60s` 触发 100% `MAX READY!` 欢快像素彩屑闪耀；遵循 `prefers-reduced-motion: reduce` 时定格于满格闪耀巅峰帧（`t = 2.50s`），同时保留拖轨、预设切换与离线导出交互。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 深靛暮色（`#120D24`）整数像素对齐 16-Bit 街机开场艺术：金/洋红/天青多条纹阶梯斜向飘带配棋盘格抖动边饰、三层视差像素星空与速度线、原创 `16x16` 皇冠火箭星像素吉祥物矩阵、带梅紫阶梯投影的厚重 Silkscreen 与 Press Start 2P 标题锁版、复古左上/右上 `1P / STAGE 01` 像素 HUD 以及 16 格充能像素能量条。零外部精灵图、零位图、零版权游戏角色。

## 页面与区块
### 16-Bit 像素街机开场横幅动效 (`index.html`)
1. **全出血深靛暮色 60fps 16-Bit 像素街机舞台** — 整个视口在 100dvh 下直接展开为全出血深靛暮色舞台（`#120D24`），首屏绝无常驻顶部导航栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与 390x844 移动端居中占据 >= 82% 视觉焦点，实时运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderPixelArcadeFrame(ctx, w, h, elapsedSec, config)`：（1）`starfieldLayer.ts` 绘制阶梯深紫罗兰（`#1E153E`）暮色地平色带（Alpha 导出模式自动隐藏以保留 `alpha=0` 真透明）、6% 轻柔复古扫描线纹理、三层整数对齐闪烁视差像素星空、横向热力洋红（`#FF4D94`）与电光天青（`#38BDF8`）速度线，以及极简阶梯边角 HUD 框展示 `[BRAND]`（「PIXELFORGE 1P」）于左上角与 `STAGE 01 · 60FPS` 于右上角（严格零公历年份或日期）；（2）`steppedRibbonLayer.ts` 在视觉核心后方斜向铺展活力十足的阶梯像素飘带横幅，由暖阳街机金（`#FFD93D`）、热力街机洋红（`#FF4D94`）与电光天空青（`#38BDF8`）阶梯色带、`2x2` 像素棋盘格抖动饰边与梅紫像素投影（`#2A194D`）轮廓构成；（3）`mascotAndTitleLayer.ts` 绘制原创 `16x16` 程序化皇冠像素火箭星吉祥物徽章（严格整数像素格对齐，配三帧推进火焰火星与环绕 `5x5` 闪烁菱星）、奶油点阵字墨（`#FFF8E7`）厚重 Silkscreen 700 主标题（[HEADLINE]「NEW CHAPTER」，带 4px 阶梯梅紫阴影与周期斜向暖阳金流光扫掠——在 `t = 0.00s` 即已 100% 锐利清晰闪耀！）以及紧邻下方切角 Press Start 2P 副标题徽章（[SUBTITLE]「READY PLAYER」）；（4）`powerBarLayer.ts` 绘制居中 16 格充能像素能量条，配 [POWER_LABEL]（「POWER CHARGE」）与实时等宽百分比（`88%` → `MAX!`），以薄荷能量绿（`#4ADE80`）与暖阳金（`#FFD93D`）逐格点亮并在满格瞬间迸发欢快像素火花。全部点阵标题经 `ctx.measureText()` 动态量测确保在 390x844 移动端像素框内零裁切。点击舞台即可触发一次即时像素火花爆发并切换至下一街机预设，空格键一键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 深靛暮色（`#120D24`）容器（`overflow-hidden`），居中承载 DPR 缩放的 HTML5 Canvas 并占据 >= 82% 视觉焦点，在 1440x900 桌面端与 390x844 移动端（底部预留 `>= 72px` 安全净空避让紧凑悬浮胶囊）零滚动呈现。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.0s 16-Bit 街机开场循环，在 `t = 0.00s` 即鲜艳闪耀在线，包含视差星空、速度线、动态火箭星吉祥物、充能像素能量条、点击火花切预设及空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态半透明主机靛蓝玻璃胶囊（高度 36px–40px，严格 `<= 40px`），外层包裹元素带有 `data-vf-stage-chrome` 属性以便自动缩略图与视频录制管线干净隐藏控件，同时在交互演示中保持 100% 可用。采用午夜主机玻璃质感（`rgba(25,18,51,0.92)`、`backdrop-blur-xl`、`1px #4C3B82` 细描边），内含 5 枚精炼 Lucide 控件（桌面端 sm+ 图标 + 短标签，`< 480px` 移动端采用超紧凑纯图标加 `aria-label` 使总宽 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Web Audio 16-Bit 芯片琶音音效，配实时 `Volume2`/`VolumeX` 状态图标）；（3）Controls 控制（切换悬浮控制弹层）；（4）Export 导出（打开弹层并直达画幅与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（展开右侧滑出多引擎代码抽屉）。激活按钮以热力街机洋红（`#FF4D94`）高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端以纯图标紧凑宽排布且零横向溢出。
   动效：130ms 街机按键清脆按压回弹（`scale 0.96`）配暖阳金聚焦描边。
3. **按需街机控制与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊正上方展开午夜主机玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明底导出）；（2）精选街机预设——3 枚一键按钮（「全新章节」、「首领通关」、「直播开场」），即时更新主横幅标题、副标题胶囊、能量标签并激发火花；（3）实时横幅文案编辑器——大写输入框实时驱动 60fps 舞台更新 [BRAND]、[HEADLINE]、[SUBTITLE] 与 [POWER_LABEL]；（4）复古主机配色卡——4 套活力 16-Bit 主机配色（默认暮色街机、落日卡带、翡翠掌机、赛博红白）；（5）播放与复古视效控制——确定性时间轴拖轨滑块（0.00s–7.00s，实时显示如 `F150 / 420` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）与扫描线强度开关；（6）手势触发 Web Audio 芯片琶音开关（「Chiptune SFX: Off / On」），仅在用户点击后初始化 `AudioContext`，纯代码合成欢快方波与三角波 16-Bit 街机琶音（`C5-E5-G5-B5-C6`）及能量格充能滴答音效并与循环节拍同步（零外部音频文件，暂停时自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.0s 420 帧循环，带进度条并自动按 [BRAND] 命名下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 午夜主机面板（`bg-[#191233]/96 backdrop-blur-2xl border border-[#4C3B82] rounded-[14px] p-4 shadow-2xl`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，190ms `cubic-bezier(0.22, 1, 0.36, 1)` 利落展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深靛主机代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、[HEADLINE]、[SUBTITLE]、[POWER_LABEL]、所选 16-Bit 配色、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` 16-Bit 像素街机开场横幅组件，含阶梯斜向飘带、动态像素吉祥物与分段充能能量条；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 像素街机开场模块，使用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 16-Bit 像素街机开场横幅，内嵌程序化像素精灵矩阵与确定性寻帧引擎且零外部脚本或 CDN 链接。配备清晰 JetBrains Mono 等宽排版与即时「Copy Code」→「Copied」像素薄荷能量绿（`#4ADE80`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#140E2A]/96 backdrop-blur-2xl border-l border-[#4C3B82]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：230ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和深靛遮罩。

## 素材
- font：通过 `@fontsource/silkscreen`、`@fontsource/press-start-2p`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Silkscreen（400/700）、Press Start 2P（400）、Inter（400/500/600）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、RotateCcw 与 Sparkles 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 整数像素对齐 16-Bit 像素艺术：阶梯斜向金/洋红/天青飘带、三层视差星空、原创 `16x16` 皇冠火箭星像素吉祥物矩阵、厚重点阵标题锁版与 16 格充能像素能量条。零外部精灵图、零位图、零版权游戏角色。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血深靛暮色（#120D24）100dvh 舞台必须将 16-Bit 像素街机开场横幅居中占据 >= 82% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–0.80s` 期间停留在暗黑空屏或未点亮标题状态：阶梯斜向飘带、视差像素星空、动态 `16x16` 像素吉祥物、锐利闪耀的「NEW CHAPTER」+「READY PLAYER」点阵主副标题与充能像素能量条必须在 `t = 0.00s` 即鲜艳完整且清晰可读。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用任何版权游戏角色、主机商标或竞品名称，且严禁在前端任意位置展示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保零控制台报错、像素严格整数对齐、点阵文字零裁切，并在 390x844 移动端的紧凑悬浮胶囊上方预留 `>= 72px` 安全底部净空。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pixel-16bit-arcade-intro-banner-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
