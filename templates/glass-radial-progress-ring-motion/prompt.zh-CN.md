> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 玻璃径向进度环基准动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深黑曜石（`#060912`）60fps 确定性高管发布会多环基准评测动效模块，面向虚构软件实验室 [BRAND]（「星曜实验」）。在 `t = 0.00s` 首帧，光影通透的核心构图即已醒目锐利、完整成画——绝非空环轨道或淡出文字——呈现三层同心嵌套的半透明菲涅耳折射玻璃进度环（`Speed 98%`、`Craft 96%`、`Uptime 99.9%`，可通过 [RING_METRICS] 自定义），环绕居中的等宽综合基准得分（[CENTER_SCORE]，默认 `98.4`）与宽字距微副标（[SCORE_LABEL]，默认 `BENCHMARK SCORE`）。在 `window.__vfSeek(t)` 驱动的 7.5 秒确定性无缝循环中，高光轨道光珠沿每条倒角折射玻璃槽平滑巡航并折射菲涅耳边缘光泽，同时精致的折线标注引线与紧凑增幅徽章（`+4.2%`、`+2.8%`、`+0.4%`）依次脉冲锁位并无痕回归 `t = 0.00s`。首屏加载时仅展示居中占据 >= 84% 视觉焦点的实时 60fps 黑曜石玻璃舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：创业公司创始人、发布会视觉设计师、开发者工具市场团队、SaaS 产品总监以及打造高管级基准数据片头的动效设计师。
- 目标：从 `t = 0.00s` 首帧即刻交付极具科技光学质感的高管级 60fps 多环菲涅耳玻璃进度动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、三层嵌套折射玻璃环配高光轨道光珠、居中清晰等宽数字得分（`98.4`）、均衡对称的引线与增幅徽章、手势触发晶透风铃 Web Audio 开关、实时指标与得分编辑、3 套极光黑曜石配色、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：精密克制的高管发布会光学美学——深邃黑曜石底幕、半透明倒角菲涅耳玻璃折射、内敛极光青靛翡翠辉光以及锐利清晰的等宽数据排印。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义展示、无衬线与等宽字体令牌。绘制 Canvas 2D 等宽得分与标注徽章前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧精准对齐。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/glassRings.ts`、`src/engine/easing.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/obsidianAuroraLayer.ts`、`src/engine/layers/fresnelRingsLayer.ts`、`src/engine/layers/orbitalBeadsLayer.ts`、`src/engine/layers/calloutLeadersLayer.ts`、`src/engine/layers/centerReadoutLayer.ts`、`src/audio/crystallineChimeSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/GlassRingStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderGlassRingsFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝循环，支持 0.5x–2.0x 变速），确保每缕菲涅耳玻璃边缘反光、进度弧扫描、轨道高光光珠位置、引线锁位与增幅徽章微光对 `window.__vfSeek(t)` 100% 像素级可复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.5` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[CENTER_SCORE]、[SCORE_LABEL]、[RING_METRICS]）、3 套高管基准预设（`Keynote Core · 98.4`、`Runtime Engine · 99.2`、`Design System · 97.6`）、3 套折射黑曜石配色（默认 Obsidian Aurora 青/靛/翡翠配 `#060912`、Cobalt Prism 冰蓝/靛紫/青绿配 `#050814`、Solstice Glass 琥珀金/青/玫红配 `#08070F`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于同心环组上方的虚构软件实验室或基准套件标识（默认：「星曜实验」）。用于顶部居中克制微标及导出 WebM/PNG 文件名前缀的简短虚构科技品牌名。
- [CENTER_SCORE] — 居于最内层玻璃环核心的等宽综合基准得分（默认：「98.4」）。以高对比等宽数字渲染的醒目分数（如 `98.4` 或 `99.2`）。
- [SCORE_LABEL] — 紧接综合得分下方的宽字距大写指数微标（默认：「综合基准分」）。简短 2 词高管指数说明，严禁包含公历日期或年份。
- [RING_METRICS] — 以竖线分隔的三层外至内玻璃环指标与百分比（默认：「速度 98% | 工艺 96% | 可用性 99.9%」）。以 ` | ` 分隔的三项环形读数（外环、中环、内环），自动解析渲染至对应玻璃轨道与折线标注徽章。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/glass-radial-progress-ring-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有指标、得分与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 深邃黑曜石舞台 `#060912` — 全出血 100dvh 高管发布会暗幕背景，最大化凸显半透明菲涅耳玻璃折射层次
- 极光深渊晕光 `#0F172A` — 同心玻璃环背后的克制径向体积环境辉光
- 菲涅耳折射青 `#38BDF8` — 外环（`Speed 98%`）通透折射边缘高光、轨道光珠光晕与激活胶囊高亮
- 棱镜紫罗兰光泽 `#818CF8` — 中环（`Craft 96%`）半透明玻璃轨道渐变与内部色散反射
- 信号翡翠微光 `#34D399` — 内环（`Uptime 99.9%`）精准进度弧填充、正向增幅徽章高亮与代码复制成功指示
- 磨砂镜面纯白 `#F8FAFC` — 锐利菲涅耳玻璃顶边反光、居中核心等宽得分 `98.4` 与轨道光珠核心高光
- 暗玻轨道槽边 `#1E293B` — 凹刻半透明黑曜石玻璃环槽底轨与精密径向角度刻度
- 石板遥测浅灰 `#94A3B8` — 折线标注引线、精细角度刻度、品牌微标与辅助遥测信息

### 字体
- 居中综合基准等宽得分（`98.4`）与发布会指标主标题：Space Grotesk (OFL)，字重 500/600/700
- 标注徽章文案、控制弹层与胶囊按钮：Inter (OFL)，字重 400/500/600
- 环形百分比（`98%`、`96%`、`99.9%`）、增幅徽章（`+4.2%`）、帧号读数与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 深黑曜石（`#060912`）纯舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端正中锚定三层同心半透明菲涅耳玻璃进度环（外径约 `450px`、中径约 `358px`、内径约 `266px`，单环 `26px` 倒角玻璃管厚配内外双层菲涅耳锐边高光），左右对称延展三条精致折线引线连接暗色磨砂玻璃指标胶囊（`Speed · 98% · +4.2%`、`Craft · 96% · +2.8%`、`Uptime · 99.9% · +0.4%`），留白从容且远离右下角胶囊（占据 >= 84% 视觉焦点）。内环核心呈现 `74px Space Grotesk 700` 等宽综合得分 `98.4`、下方宽字距 `BENCHMARK SCORE` 与克制 [BRAND] 微印。9:16 与 390x844 竖屏移动端中，同心环优雅缩至约 `268px` 居于中上视觉区，三枚磨砂增幅指标胶囊整齐排布于环下方（零文字裁切、字号 `>= 12px`，且紧凑胶囊上方预留 `>= 76px` 安全净空）。右下角唯一折叠态悬浮操作胶囊距边缘 16px（高度 `<= 40px`）。
- 圆角：全圆同心倒角玻璃环配圆润发光端帽与球形轨道高光珠；增幅徽章胶囊与右下角悬浮胶囊采用 `999px` 全胶囊圆角；控制/导出黑曜石玻璃弹层采用 `14px` 圆角；预设按钮、输入框与代码标签页采用 `8px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 `renderGlassRingsFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每处菲涅耳镜面扫光、光珠坐标、引线脉冲与微计数 100% 可复现。
- 动效：关键第 0 帧即刻高光呈现（0.00s–1.20s）：绝不允许开场为空轨道或归零数字！在 `t = 0.00s` 首帧，三层嵌套折射玻璃环即已高亮延展至目标弧程的 86%–92%，居中核心等宽得分 `98.4` 锐利清晰，轨道高光珠已在环道闪耀，三条折线引线与磨砂指标胶囊（`Speed 98%`、`Craft 96%`、`Uptime 99.9%`）皆已端正落位。
- 动效：阶段一——轨道光珠扫掠与精准弧位锁定（0.00s–2.40s）：三层玻璃环自开篇 88% 姿态丝滑推进至各自基准终值（`98%`、`96%`、`99.9%`），高光轨道光珠以 cubic-out 速度沿菲涅耳倒角边疾驰并拖出柔和色散彗尾，在每个终点触发精致锁位光环。
- 动效：阶段二——引线光脉传导与增幅徽章锁亮（2.40s–4.80s）：纤细光学脉冲沿三条 45 度折线引线向外奔涌，以 320ms 错落节拍依次点亮三枚磨砂增幅徽章（`+4.2%`、`+2.8%`、`+0.4%`），与可选的晶透风铃 Web Audio 清响精准同频，背景极光暗涌轻柔呼吸。
- 动效：阶段三——菲涅耳镜面巡光与无痕回环（4.80s–7.50s）：次级镜面反光带沿倒角玻璃环框平滑 360 度巡航一周，同时环端借闭式谐波微幅舒缓回归 `t = 0.00s` 初始弧度（绝不清空或塌缩玻璃环）实现无痕循环。点击环组舞台轮换 3 套高管预设，空格键切换播放/暂停。遵循 `prefers-reduced-motion: reduce` 时确定性静驻于 `t = 3.20s`（三环满值锁位、光珠闪耀、增幅徽章点亮），同时拖轨、编辑与导出保持可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 高管发布会黑曜石玻璃光学构图：径向极光体积氛围、精密角度刻度圈、三层半透明菲涅耳倒角玻璃进度环配多层内折射与高光边、带加色辉光彗尾的轨道光珠、折线引线配锁位光点、磨砂增幅徽章与锐利等宽数字。零外部 PNG、位图或商用智能手表外框。

## 页面与区块
### 玻璃径向进度环基准动效 (`index.html`)
1. **全出血黑曜石 60fps 菲涅耳径向环舞台** — 视口在 100dvh 下直接展开为全出血深黑曜石光学舞台（`#060912`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与适配 390x844 竖屏移动端均居中占据 >= 84% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderGlassRingsFrame(ctx, w, h, elapsedSec, config)`：（1）`obsidianAuroraLayer.ts` 绘制深黑曜石底幕（`#060912`，Alpha 导出模式自动跳过以实现真透明叠加）、柔和呼吸极光体积晕光与外圈精密角度刻度；（2）`fresnelRingsLayer.ts` 渲染三层嵌套半透明倒角玻璃环（外环 Speed 98% 折射青 `#38BDF8`、中环 Craft 96% 紫罗兰 `#818CF8`、内环 Uptime 99.9% 翡翠绿 `#34D399`），配多层暗影景深、色散边缘高光与旋转菲涅耳焦散，自 `t = 0.00s` 即刻耀眼呈现；（3）`orbitalBeadsLayer.ts` 驱动白核高光轨道珠沿每道玻璃环平滑巡航并拖曳渐隐彗尾与锁位微闪；（4）`calloutLeadersLayer.ts` 绘制精密折线标注引线连接各环与暗色磨砂指标胶囊（`Speed 98% · +4.2%`、`Craft 96% · +2.8%`、`Uptime 99.9% · +0.4%`），伴随游走光点并在桌面/移动端均零重叠；（5）`centerReadoutLayer.ts` 渲染居中核心等宽得分（[CENTER_SCORE]，默认 `98.4`）、柔和内镜面反光、宽字距 [SCORE_LABEL]（`BENCHMARK SCORE`）与低调 [BRAND] 实验微标，全程严禁出现公历年份。点击环组舞台轮换 3 套基准预设，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 深黑曜石（`#060912`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 占据 >= 84% 视觉焦点，1440x900 桌面端与 390x844 竖屏移动端（紧凑同心环配下方整齐三胶囊指标区，胶囊上方预留 `>= 76px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 驱动的 60fps 确定性 7.5s 菲涅耳径向进度环、高光轨道光珠与折线引线锁位循环，第 0 帧即醒目高亮呈现，支持点击切换预设与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态黑曜石磨砂胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯粹展示玻璃进度环，同时实时访客保持即时操控。采用深邃半透明暗玻璃材质（`rgba(15,23,42,0.88)`、`backdrop-blur-xl`、`1px rgba(248,250,252,0.14)` 细描边、纯白 `#F8FAFC` 图标文字），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Web Audio 晶透玻璃风铃清响开关，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮基准指标与时间轴弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以菲涅耳折射青（`#38BDF8`）配深黑曜石（`#060912`）文字高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：130ms 利落弹簧按压回弹（`scale 0.97`）配折射青焦点光环。
3. **按需高管指标、玻璃配色与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开精致黑曜石磨砂弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 `alpha=0` 真透明叠加，便于直接合入发布会幻灯片）；（2）高管基准预设——3 枚一键切换按钮（`Keynote Core · 98.4`、`Runtime Engine · 99.2`、`Design System · 97.6`）；（3）自定义基准编辑器——实时修改 [CENTER_SCORE]、[SCORE_LABEL]、[BRAND] 与 [RING_METRICS] 并瞬间重绘于 60fps 画布；（4）黑曜石玻璃配色——3 套暗色折射主题（默认 `Obsidian Aurora`、`Cobalt Prism`、`Solstice Glass`）；（5）确定性时间轴与折射控制——时间轴拖轨滑块（0.00s–7.50s，实时显示如 `F192 / 450` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及菲涅耳辉光强度滑块；（6）手势触发 Web Audio 晶透风铃音效开关（「Crystalline Chime SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成清澈柔和的玻璃谐波风铃声并与各环锁位脉冲精准同步（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.5s 450 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 黑曜石磨砂玻璃面板（`bg-[#0D1324]/96 backdrop-blur-2xl border border-[#F8FAFC]/15 rounded-2xl p-4 shadow-2xl text-[#F8FAFC]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，190ms `cubic-bezier(0.22, 1, 0.36, 1)` 利落展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深黑曜石代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [CENTER_SCORE]、[SCORE_LABEL]、[BRAND]、[RING_METRICS]、玻璃配色、辉光强度、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 三层菲涅耳玻璃径向环组件，内置确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 玻璃进度环模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 菲涅耳径向进度环动效，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」信号翡翠微光（`#34D399`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#080C17]/97 backdrop-blur-2xl border-l border-[#F8FAFC]/14 text-[#F8FAFC]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：220ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和黑曜石遮罩。

## 素材
- font：通过 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Space Grotesk（500/600/700）、Inter（400/500/600）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Sparkles 与 Activity 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 半透明菲涅耳玻璃进度环、高光轨道光珠、径向角度刻度、折线标注引线、磨砂指标胶囊与极光氛围底幕。零外部位图或商用穿戴设备外框。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血深黑曜石（#060912）100dvh 舞台必须将三层菲涅耳玻璃环与指标徽章居中占据 >= 84% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.20s` 出现空白黑曜石画布、归零 0% 轨道或隐藏文字：在 `t = 0.00s` 首帧，三层嵌套菲涅耳玻璃环（`Speed 98%`、`Craft 96%`、`Uptime 99.9%`）、居中核心等宽得分 `98.4`、轨道光珠与折线标注徽章必须已明亮清晰且对齐工整。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁模仿商用智能手表健身圆环配色/图标或真实硬件跑分，且严禁在任何位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端胶囊零重叠（紧凑胶囊上方预留 `>= 76px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/glass-radial-progress-ring-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
