> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑折纸翻页转场动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血纯雪花石膏卡纸（`#F8F8F6`）60fps 确定性建筑感 Miura-ori 折纸翻页转场动效，面向虚构建筑空间事务所 [BRAND]（「折空间事务所」）。在 `t = 0.00s` 首帧，立体雕塑感构图即已锐利成型、层次分明且毫不含糊——绝非空白白纸——对称铰接的 Miura-ori 三角与平行四边形纸翼在雪花石膏画布上投下柔和青瓷多边形阴影（`#D8E2DC`），稳稳框定以炭黑建筑墨色（`#1A1C1E`）排布的冷峻几何标题组合（`[SCENE_A_TITLE] · [SCENE_A_SUB]`，默认 `FOLDED SPACE · PAVILION 04`）及纤细建筑制图定位刻度。在经由 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，铰接 Miura-ori 纸面以物理启发式定向朗伯光照着色（迎光 `#FFFFFF` 纸脊对照青瓷 `#D8E2DC` 与青灰 `#C1CEC7` 谷折阴影）平顺折展掠过舞台，将场景 A 利落翻页过渡至场景 B（`[SCENE_B_TITLE] · [SCENE_B_SUB]`，默认 `ARCHITECTURAL LIGHT · FORM & SHADOW`），随后干净回折至与 `t = 0.00s` 完全一致的几何坐标。首屏加载时仅展示居中占据 >= 84% 视觉焦点的实时 60fps 建筑折纸舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：建筑事务所、工业设计团队、美术馆策展人、极简品牌总监及追求立体几何折纸转场美学的动效设计师。
- 目标：在 `t = 0.00s` 首帧即刻交付雕塑感锐利清晰的 60fps Miura-ori 折纸翻页转场动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、动态定向多边形光照与青瓷投影、场景 A 与场景 B 无缝折展切换、带静音开关的手势触发清脆折纸折痕 Web Audio 声效、实时自定义场景 A/B 标题、3 套建筑纸材色板、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部 CDN 的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：建筑折纸精密美学——日光纯雪花石膏卡纸、柔和青瓷多边形投影、数学化 Miura-ori 折展运动学、利落炭黑瑞士几何排版与静谧美术馆克制感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/400.css`、`500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 建筑排版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧几何字形锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/origami.ts`、`src/engine/miuraKinematics.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/paperGrainLayer.ts`、`src/engine/layers/sceneLockupLayer.ts`、`src/engine/layers/origamiWingLayer.ts`、`src/engine/layers/foldWipeLayer.ts`、`src/audio/paperCreaseSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/OrigamiStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderOrigamiFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速），在 `miuraKinematics.ts` 中采用真实 3D 至 2D 投影的 Miura-ori 三角/平行四边形纸面运动学与定向朗伯法线着色，确保 `t = 0.00s` 与 `t = 8.00s` 对 `window.__vfSeek(t)` 零接缝重合，并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 8.0` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[SCENE_A_TITLE]、[SCENE_A_SUB]、[SCENE_B_TITLE]、[SCENE_B_SUB]）、3 套建筑展陈预设（Folded Space · Pavilion 04、Kanso Form · Monograph 02、Crease Study · Atrium 07）、3 套建筑纸材色板（默认 Alabaster Celadon `#F8F8F6`/`#D8E2DC`、Warm Washi Stone `#F4F1EA`/`#DDD6C7`、Slate Blueprint `#ECEFF2`/`#CBD5E1`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 镌刻在下边距作为立面铭牌的虚构建筑空间事务所名称（默认：「折空间事务所」）。以纤细等宽体展示于下边距并用作导出 WebM/PNG 文件名前缀的简短虚构建筑工作室名。
- [SCENE_A_TITLE] — 第 0 帧即刻亮相的场景 A 主几何标题（默认：「FOLDED SPACE」）。在 `t = 0` 立体折纸视窗中央呈现的 2 至 3 个利落大写建筑主题词。
- [SCENE_A_SUB] — 与场景 A 主标题并列排布的展馆或图版编号（默认：「PAVILION 04」）。简短大写展馆标示（视觉组合为 `FOLDED SPACE · PAVILION 04`，零公历年份）。
- [SCENE_B_TITLE] — 铰接 Miura-ori 纸面扫过后揭示的场景 B 副主标题（默认：「ARCHITECTURAL LIGHT」）。折纸转场掠过舞台后清晰显露的 2 至 3 个大写主题词。
- [SCENE_B_SUB] — 锚定于建筑细线标尺下方的场景 B 副说明（默认：「FORM & SHADOW」）。展示于场景 B 主标题组合下方的凝练空间理念短句。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/origami-fold-paper-wipe-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标题、展馆标示、场景副标与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 纯雪花石膏纸白 `#F8F8F6` — 全出血 100dvh 哑光建筑卡纸舞台与平展受光折纸纸面
- 迎光折脊高白 `#FFFFFF` — 承接美术馆侧射日光的上倾山折纸面高光
- 柔和青瓷折影 `#D8E2DC` — 招牌清润青瓷多边形投影，落于扬起三角纸翼与谷折下方
- 深青瓷折谷灰 `#B7C8BE` — 手风琴折展中段大倾角铰接纸背的最深折谷阴影
- 暖羊皮折痕底 `#E8EAE5` — 细腻内凹折痕斜边、静态构图侧翼及建筑立面定位外框
- 炭黑建筑墨色 `#1A1C1E` — 冷峻几何 Space Grotesk 双场景主标题（`FOLDED SPACE · PAVILION 04` 与 `ARCHITECTURAL LIGHT`）
- 石墨制图青灰 `#5C646B` — 精致山折/谷折虚线折痕、坐标刻度与工作室图版编号
- 建筑鼠尾草确认绿 `#2F7D6D` — 激活态悬浮胶囊高亮、实时指示圆点与代码抽屉复制确认色

### 字体
- 冷峻几何建筑双场景主标题（场景 A 与场景 B）：Space Grotesk (OFL)，字重 400/500/600/700
- 控制弹层输入框、色板切换与胶囊标签：Inter (OFL)，字重 400/500/600
- 立面图版刻度、折角读数与代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 纯雪花石膏卡纸（`#F8F8F6`）舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端由雕塑感 Miura-ori 折纸多边形侧翼稳固框定左右与对角建筑视窗（约 88% 宽 × 82% 高），向宁静雪花石膏画心投下多层柔和青瓷多边形阴影（`#D8E2DC`），冷峻 `Space Grotesk` 标题组合（`FOLDED SPACE · PAVILION 04`）锐利居中并辅以建筑制图十字准星与转角折角坐标。转场阶段，6 列 × 4 行铰接 Miura-ori 手风琴折幕携带实时法线受光阴影平滑扫过整个视窗。9:16 与 390x844 竖屏移动端重构为利落竖版建筑海报构图（约 92% 宽 × 78% 高，悬浮胶囊上方预留 `>= 72px` 安全净空），大写主标题清晰叠排且零横向溢出。右下角唯一折叠态悬浮胶囊距边缘 16px（高度 `<= 40px`）。
- 圆角：整个建筑折纸舞台所有纸面折痕与多边形顶点严格采用 `0px` 刀锋锐利直角与几何多边形顶点（折纸几何内零软圆角）；右下角悬浮操作胶囊采用 `999px` 全胶囊圆角；雪花石膏控制/导出弹层采用 `14px` 利落圆角；输入框、预设与色板芯片采用 `8px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 `renderOrigamiFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，数学保证 `t = 8.00s` 与 `t = 0.00s` 几何零跳变精确重合。
- 动效：关键第 0 帧即刻立体呈现（0.00s–1.40s）：绝不允许空白平纸开场！在 `t = 0.00s` 首帧，雕塑感 Miura-ori 三角折纸纸面已然以明晰浮雕层次框定雪花石膏舞台，迎光 `#FFFFFF` 折脊、柔和青瓷多边形阴影（`#D8E2DC`）、细腻山谷折线与炭黑标题组合 `FOLDED SPACE · PAVILION 04` 全部锐利清晰；0.00s–1.40s 间轻柔呼吸日光缓拂静止纸面法线。
- 动效：正向铰接 Miura-ori 折纸翻页（1.40s–3.40s）：一组错落斜向推进的铰接三角与平行四边形折纸波浪自左向右展开扫过视窗（采用利落建筑感 cubic-bezier 缓动），实时投射动态定向青瓷阴影与朗伯受光纸面，沿折痕前沿平滑裁切隐去场景 A 并揭示场景 B（`ARCHITECTURAL LIGHT · FORM & SHADOW`）。
- 动效：场景 B 建筑定格展陈（3.40s–5.40s）：场景 B（`ARCHITECTURAL LIGHT · FORM & SHADOW`）端稳居中，由镜像青瓷折影纸翼托举呈现开阔浮雕质感，微妙仰角日光微光掠过折痕。
- 动效：逆向回折转场与无缝循环（5.40s–8.00s）：5.40s–7.40s 间铰接 Miura-ori 纸面自右向左平顺回折重新揭示场景 A（`FOLDED SPACE · PAVILION 04`），并于 7.40s–8.00s 优雅落回精确 `t = 0.00s` 坐标。点击舞台即刻平滑触发反向折页切换；空格键切换播放/暂停。遵循 `prefers-reduced-motion: reduce` 时确定性定格于 `t = 0.45s`（雕塑感折纸框定 `FOLDED SPACE · PAVILION 04`），拖轨、文字编辑与导出保持完全可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 哑光雪花石膏卡纸纤维肌理（`#F8F8F6`）、真实 3D 投影 Miura-ori 三角与平行四边形折纸网格配朗伯定向光照、多层柔和青瓷投影（`#D8E2DC` / `#B7C8BE`）、1px 山折/谷折折痕线与建筑制图定位刻度。零外部纸张贴图、照片或商标。

## 页面与区块
### 建筑折纸翻页转场动效 (`index.html`)
1. **全出血雪花石膏 Miura-ori 折纸舞台** — 视口在 100dvh 下直接展开为全出血纯雪花石膏卡纸舞台（`#F8F8F6`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与竖版建筑海报 390x844 移动端均居中占据 >= 84% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderOrigamiFrame(ctx, w, h, elapsedSec, config)`：（1）`paperGrainLayer.ts` 绘制确定性细腻哑光纯棉雪花石膏卡纸微纤维肌理（`#F8F8F6`）与建筑制图四角准星、折角标注（Alpha 导出模式下活动折纸多边形外围严格转为 `alpha=0` 真透明）；（2）`sceneLockupLayer.ts` 以炭黑建筑墨色（`#1A1C1E`）锐利呈现场景 A（`[SCENE_A_TITLE] · [SCENE_A_SUB]`，默认 `FOLDED SPACE · PAVILION 04`）与场景 B（`[SCENE_B_TITLE] · [SCENE_B_SUB]`，默认 `ARCHITECTURAL LIGHT · FORM & SHADOW`），配以纤细几何分割线与 [BRAND] 立面落款，零公历年份，并沿动态折纸前沿平滑裁切切换；（3）`origamiWingLayer.ts` 投影在 `t = 0.00s` 即已立体悬浮就位的左右及转角 Miura-ori 三角折纸侧翼，附柔和青瓷多边形投影（`#D8E2DC`）与迎光 `#FFFFFF` 折脊高光；（4）`foldWipeLayer.ts` 在 1.40s–3.40s 与 5.40s–7.40s 转场期驱动铰接手风琴折面平滑掠过画布，实时计算每片三角形法线、朗伯定向日光亮度、1px 折脊/折谷线及扬起纸面下方的真实柔和青瓷投影。点击舞台平滑跳至反向折页转场；空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 纯雪花石膏卡纸（`#F8F8F6`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 并占据 >= 84% 视觉焦点，1440x900 桌面端与 390x844 竖屏移动端（利落竖版建筑海报构图，立面副标 `>= 12px`，悬浮胶囊上方预留 `>= 72px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 8.0s Miura-ori 折纸翻页循环，第 0 帧即呈现立体浮雕折翼与清晰标题，支持动态定向多边形光照、场景 A/B 无缝翻页、点击触发折展与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态建筑雪花石膏胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯净呈现折纸作品，同时实时访客保持完全可交互。采用磨砂雪花石膏青瓷玻璃材质（`rgba(248,248,246,0.92)`、`backdrop-blur-xl`、`1px rgba(26,28,30,0.12)` 制图细线边框、炭黑 `#1A1C1E` 字色），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化清脆卡纸折痕拟音，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮折纸控制与时间轴弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以建筑鼠尾草确认绿（`#2F7D6D`）配纯白字色高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：140ms 清脆卡位按压回弹（`scale 0.97`）配柔和青瓷鼠尾草聚焦环。
3. **按需折纸场景、纸材色板与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开清爽建筑雪花石膏玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭按钮、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明背景合成转场）；（2）建筑展陈预设——3 枚一键按钮（Folded Space · Pavilion 04、Kanso Form · Monograph 02、Crease Study · Atrium 07）；（3）场景 A 与场景 B 实时编辑器——即时更新 60fps 画布的 [SCENE_A_TITLE]、[SCENE_A_SUB]、[SCENE_B_TITLE]、[SCENE_B_SUB] 与 [BRAND] 输入框，附快速跳转相位芯片（Scene A、Mid-Fold、Scene B）；（4）建筑纸材色板——3 套哑光卡纸主题（默认 `Alabaster Celadon` `#F8F8F6`/`#D8E2DC`、`Warm Washi Stone` `#F4F1EA`/`#DDD6C7`、`Slate Blueprint` `#ECEFF2`/`#CBD5E1`）；（5）时间轴、倍速与光照方位角——确定性时间轴拖轨滑块（0.00s–8.00s，实时显示如 `F140 / 480` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及定向日光方位角滑块（实时调控朗伯纸面阴影反差）；（6）手势触发 Web Audio 折纸折痕拟音开关（「Paper Crease SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成带通滤波清脆折纸与卡纸压痕声效并精准卡点正反折展波峰（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 8.0s 480 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 雪花石膏建筑玻璃面板（`bg-[#F8F8F6]/96 backdrop-blur-2xl border border-[#1A1C1E]/14 rounded-2xl p-4 shadow-2xl text-[#1A1C1E]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 利落展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出炭黑制图代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [SCENE_A_TITLE]、[SCENE_A_SUB]、[SCENE_B_TITLE]、[SCENE_B_SUB]、[BRAND]、纸材色板、定向光照方位角、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D Miura-ori 折纸翻页组件，内置确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 铰接折面转场模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D Miura-ori 折纸翻页动效，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」建筑鼠尾草确认绿（`#2F7D6D`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#16191B]/97 backdrop-blur-2xl border-l border-[#D8E2DC]/20 text-[#F8F8F6]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：230ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和雪花石膏青灰遮罩。

## 素材
- font：通过 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Space Grotesk（400/500/600/700）、Inter（400/500/600）与 JetBrains Mono（400/500）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Layers 与 Compass 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 哑光雪花石膏卡纸肌理、3D 投影 Miura-ori 三角与平行四边形纸面几何配朗伯定向光照、柔和青瓷多边形投影与建筑细线定位刻度。零外部纸张贴图或照片。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血纯雪花石膏（#F8F8F6）100dvh 舞台必须将雕塑感 Miura-ori 折纸视窗与主标题居中占据 >= 84% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.20s` 出现空白平纸或隐藏文字：在 `t = 0.00s` 首帧，带柔和青瓷多边形阴影（#D8E2DC）的立体 Miura-ori 三角折面与冷峻 `FOLDED SPACE · PAVILION 04` 标题组合必须已然锐利立体、清晰可辨。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁引用真实建筑事务所、美术馆或纸品品牌名，且严禁在前端任意位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端呈现清爽竖版建筑海报构图（立面副标 `>= 12px`、悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/origami-fold-paper-wipe-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
