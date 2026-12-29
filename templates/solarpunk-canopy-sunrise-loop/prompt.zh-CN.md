> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 太阳朋克冠层晨曦循环动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血暖阳羊皮纸（`#F7F4EA`）60fps 确定性太阳朋克生态建筑与气候科技晨曦片头动效模块，面向虚构再生能源公社 [BRAND]（「曦林公社」）。在 `t = 0.00s` 首帧，明澈丰盈的视觉主角即已清晰定格——绝非空白纸面或隐没字样——以华丽的新艺术风格太阳黄铜（`#C79B3B`）植物拱门环抱层叠深翠冠层（`#134E3A`）蕨叶与棕榈剪影、自发光太阳拱心石倾泻而下的温暖斜射金光（`#F0B43A`）、沉静锐利的 `Cormorant Garamond` 展示排印（`[TITLE_MAIN] · [SUBTITLE_TAG]`，默认 `SOLAR COMMONS · CLEAN POWER`），以及干净利落的清洁电网徽章胶囊（`[GRID_PILL]`，默认 `+100% RENEWABLE`）。在 `window.__vfSeek(t)` 驱动的 7.5 秒确定性无缝循环中，成对金色能量流弧线沿双肋黄铜拱门稳健上行汇聚至晨曦拱心石，层叠深翠植物枝叶随闭式周期晨风轻柔摇曳，温暖光线束缓缓斜移，明亮花粉微光缓缓升腾并无痕衔接回第 0 帧。首屏加载时仅展示占据 >= 84% 视觉焦点的实时 60fps 太阳朋克冠层舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：气候科技创业者、清洁能源平台、生态建筑事务所、再生城市规划团队以及打造明亮启动片头的可持续叙事创作者。
- 目标：在 `t = 0.00s` 首帧即刻交付令人振奋的画廊级 60fps 太阳朋克黄铜植物拱门与晨曦冠层片头，支持 `window.__vfSeek(t)` 确定性寻帧、流动清洁电网能量弧、摇曳层叠深翠枝叶剪影、斜射金色晨光、手势触发轻柔风铃 Web Audio 开关、实时标题与电网胶囊编辑、3 套暖阳太阳朋克配色、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：乐观明朗的太阳朋克生态建筑美学——暖阳典藏羊皮纸、手作新艺术黄铜榫接、深翠冠层植栽与从容丰盈的再生能源气息。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径干净部署为静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/cormorant-garamond/500.css`、`600.css`、`700.css`、`500-italic.css`；`@fontsource/plus-jakarta-sans/400.css`、`500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义衬线、无衬线与等宽字体令牌。绘制 Canvas 2D 展示标题前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧锐利对齐。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/solarpunk.ts`、`src/engine/seededNoise.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/parchmentSkyLayer.ts`、`src/engine/layers/sunRaysLayer.ts`、`src/engine/layers/botanicalCanopyLayer.ts`、`src/engine/layers/brassArchLayer.ts`、`src/engine/layers/energyFlowLayer.ts`、`src/audio/windChimeSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/SolarpunkStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderSolarpunkFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝循环，支持 0.5x–2.0x 变速），以周期三角函数驱动层叠植物剪影轻摆、沿黄铜拱弧精准行进的周期能量光弧、缓移金色光线与上浮花粉微光，保证每像素均可通过 `window.__vfSeek(t)` 100% 复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.5` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TITLE_MAIN]、[SUBTITLE_TAG]、[GRID_PILL]）、3 套气候科技预设（`Solar Commons · Clean Power`、`Verdant Grid · Zero Carbon`、`Sunlit Terrace · Bio Habitat`）、3 套暖阳太阳朋克配色（默认 Sunlit Parchment `#F7F4EA`、Golden Terracotta Dawn `#F8F0E2`、Morning Dew Sage `#EFF4EC`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于拱心石下方的虚构生态建筑或气候公社名（默认：「曦林公社」）。用于精致建筑徽章并作为导出 WebM/PNG 文件名前缀的简短虚构气候科技或植物工作室名。
- [TITLE_MAIN] — 环抱于太阳黄铜植物拱门内的沉静衬线展示主标（默认：「太阳公社」）。2 个大气沉静的展示词汇，以深翠墨色 `Cormorant Garamond` 锐利渲染。
- [SUBTITLE_TAG] — 与主标题利落配对的宽字距副标题短语（默认：「清洁能源」）。精炼使命副标，与主标组成如 `SOLAR COMMONS · CLEAN POWER`（不含公历年份）。
- [GRID_PILL] — 锚定于拱门下轴线的清晰清洁电网指标胶囊（默认：「+100% 可再生能源」）。嵌于深翠黄铜雕饰胶囊内的明朗清洁能源指标呼号。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/solarpunk-canopy-sunrise-loop（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标、副标、电网胶囊与预设文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 暖阳典藏羊皮纸 `#F7F4EA` — 全出血 100dvh 温暖有机日光羊皮纸画布，带细腻棉纸肌理
- 太阳黄铜金 `#C79B3B` — 华丽新艺术植物拱门骨架、镂空金丝肋条与太阳冠冕放射线
- 深翠冠层绿 `#134E3A` — 环抱拱门的深层蕨叶与棕榈植物剪影以及高对比展示排印
- 晨曦琥珀金 `#F0B43A` — 缓移斜射金色阳光束、流动能量光脉冲与太阳冠冕辉光
- 铜绿植栽青 `#2E7D5E` — 中景半透明植物冠层、清洁电网胶囊点缀与代码抽屉复制成功勾选色
- 鼠尾草晨雾 `#DFE9D7` — 柔润承托拱门内部穹顶的日光晨雾晕染背景
- 深林墨绿 `#162A22` — 锐利主标题高对比字墨、建筑细线与悬浮胶囊图标字色

### 字体
- 沉静展示主标题（`SOLAR COMMONS`）与编辑体装饰字：Cormorant Garamond (OFL)，字重 500/600/700
- 宽字距副标（`CLEAN POWER`）、清洁电网胶囊（`+100% RENEWABLE`）与控件：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 电网谐波遥测数值、时间码与代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 暖阳羊皮纸（`#F7F4EA`）画廊舞台，零页面滚动与零常驻顶栏、侧栏或页脚。1440x900 桌面端居中矗立占据 >= 84% 视觉焦点的新艺术太阳黄铜植物拱门（约 `940px 宽 x 720px 高`），环抱鼠尾草晨雾与琥珀暖阳穹顶：左右下拱墩优雅缠绕深翠冠层植物剪影（蕨叶、裂叶棕榈与纤细攀援藤蔓），中央留出充裕宁静的文字圣域；拱门中心正上方点缀发光黄铜太阳冠冕，其下依次居中排布 `Cormorant Garamond 700` 主标 `SOLAR COMMONS`（62px–72px）、饰以微叶节点的精致黄铜细线、宽字距 `CLEAN POWER`，以及锚定于拱门下轴线的立体翠绿黄铜胶囊 `+100% RENEWABLE`。9:16 与 390x844 竖屏移动端中，植物拱门舒展为修长哥特式尖顶新艺术拱框（宽占约 90%），放大清晰展示字体与清洁电网胶囊，在紧凑折叠胶囊上方预留 `>= 72px` 安全净空且零元素重叠。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：太阳黄铜建筑拱框采用自然有机新艺术尖拱弧度；`+100% RENEWABLE` 清洁电网徽章与右下角悬浮胶囊采用 `999px` 全胶囊圆角；暖阳羊皮纸控制/导出弹层 `14px`；输入框、预设与配色色块 `8px`。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 `renderSolarpunkFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每道晨光角度、能量弧坐标、枝叶摆动相位与花粉微粒 100% 像素级可复现。
- 动效：关键第 0 帧即刻明澈绽放（0.00s–1.20s）：绝不允许开场为空白羊皮纸、淡隐字样或未绘完的拱线！在 `t = 0.00s` 首帧，华丽太阳黄铜植物拱门、深翠冠层枝叶剪影、斜射金色晨光、锐利 `SOLAR COMMONS · CLEAN POWER` 展示字母与 `+100% RENEWABLE` 清洁电网胶囊即已明亮完整且生动流转。
- 动效：流动清洁电网能量光弧（0.00s–7.50s 连续周期）：成对琥珀金色能量脉冲（`#F0B43A` 配细白金灯丝核心）每 2.5 秒沿黄铜拱门肋条对称上行（7.5s 循环精确完成 3 个完整谐波周期），于顶部太阳冠冕拱心石汇聚并触发柔和日冕光环与 `+100% RENEWABLE` 胶囊的翠绿微光脉动。
- 动效：灵动冠层轻摆与缓移晨光束（0.00s–7.50s 连续周期）：前景（`#134E3A`）与中景（`#2E7D5E`）蕨叶与棕榈剪影以错相正弦微风弧柔顺轻摆（7.5s 内精确整数周期），5 道半透明斜射暖金光束缓缓掠过拱门穹顶，36 枚明亮花粉光粒无缝上升回环。
- 动效：交互式舞台能量绽放与减弱动效：点击舞台即刻激发一次金色能量拱心脉冲并顺畅轮换 3 套生态建筑预设，空格键切换播放/暂停。遵循 `prefers-reduced-motion: reduce` 时确定性静停于 `t = 2.50s`（拱门晨光鼎盛、能量峰汇聚拱心石、标题与 `+100% RENEWABLE` 胶囊清晰锐利），同时实时编辑、拖轨与导出保持可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 暖阳太阳朋克生态建筑画面：典藏羊皮纸肌理（`#F7F4EA`）、带植物卷草与几何太阳拱心石的双肋新艺术拉丝黄铜拱门（`#C79B3B`）、多层贝塞尔深翠蕨叶与龟背竹冠层剪影（`#134E3A` / `#2E7D5E`）、体积感斜射金色晨光、流动清洁电网能量弧与浮升花粉微光。零外部植物图库或品牌标识。

## 页面与区块
### 太阳朋克冠层晨曦循环动效 (`index.html`)
1. **全出血暖阳羊皮纸 60fps 太阳朋克拱门舞台** — 视口在 100dvh 下直接展开为全出血暖阳典藏羊皮纸舞台（`#F7F4EA`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与修长教堂比例的 390x844 竖屏移动端均居中占据 >= 84% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderSolarpunkFrame(ctx, w, h, elapsedSec, config)`：（1）`parchmentSkyLayer.ts` 绘制细腻暖阳羊皮纸（`#F7F4EA`）纤维与拱门穹顶内柔和径向晨曦（Alpha 导出模式自动隐藏以支持纯透明合成）；（2）`sunRaysLayer.ts` 投射 5 道缓缓掠过拱门内景的斜射金色晨光束（`#F0B43A`）及 36 枚上浮花粉光粒；（3）`botanicalCanopyLayer.ts` 以深翠（`#134E3A`）与铜绿（`#2E7D5E`）双层景深雕琢环抱拱墩与拱肩的蕨叶、拱形棕榈叶与新艺术藤蔓并赋予周期晨风轻摆；（4）`brassArchLayer.ts` 绘制精细双肋太阳黄铜（`#C79B3B`）新艺术植物拱门、镂空花格弧线、放射状晨曦拱心石、克制 [BRAND] 建筑徽记、高对比 `Cormorant Garamond` 主标 [TITLE_MAIN]（`SOLAR COMMONS`）、宽字距 [SUBTITLE_TAG]（`CLEAN POWER`）以及立体深翠黄铜胶囊 [GRID_PILL]（`+100% RENEWABLE`），全程零公历年份；（5）`energyFlowLayer.ts` 驱动对称金色能量流弧沿黄铜肋条奔涌汇聚拱心石并点亮细微翠绿遥测微光。点击舞台激发能量脉冲并轮换 3 套生态建筑预设，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 暖阳羊皮纸（`#F7F4EA`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 占据 >= 84% 视觉焦点，1440x900 桌面端与 390x844 竖屏移动端（修长尖拱环抱清晰标题与 `+100% RENEWABLE` 胶囊，紧凑悬浮胶囊上方预留 `>= 72px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.5s 太阳朋克植物拱门晨曦循环，含流动金色能量弧、轻摆冠层枝叶、缓移晨光与上浮花粉，第 0 帧即明澈完整呈现，支持点击轮换预设与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态暖阳羊皮纸磨砂胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯粹呈现太阳朋克冠层画面，同时实时访客保持即时掌控。采用温润羊皮纸黄铜玻璃材质（`rgba(247,244,234,0.92)`、`backdrop-blur-xl`、`1px rgba(19,78,58,0.16)` 细描边、深林墨绿 `#162A22` 图标文字），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Web Audio 五声调竹铜清脆风铃开关，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮太阳朋克拱门与时间轴弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以深翠冠层绿（`#134E3A`）配暖阳羊皮纸文字高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：140ms 温润卡位按压回弹（`scale 0.97`）配暖阳黄铜聚焦高光。
3. **按需太阳朋克冠层、配色与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开暖阳羊皮纸磨砂玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明背景便于视频合成）；（2）气候科技预设——3 枚一键切换按钮（`Solar Commons · Clean Power`、`Verdant Grid · Zero Carbon`、`Sunlit Terrace · Bio Habitat`）；（3）自定义拱门与电网编辑器——实时修改 [TITLE_MAIN]、[SUBTITLE_TAG]、[GRID_PILL] 与 [BRAND] 并瞬间重绘于 60fps 画布；（4）太阳朋克日光配色——3 套明朗有机色板（默认 Sunlit Parchment `#F7F4EA`、Golden Terracotta Dawn `#F8F0E2`、Morning Dew Sage `#EFF4EC`）；（5）播放与晨光控制——确定性时间轴拖轨滑块（0.00s–7.50s，实时显示如 `F150 / 450` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及晨光与能量辉光强度滑块（0.5x–1.5x）；（6）手势触发 Web Audio 风铃开关（「Wind Chime SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成清亮空灵的五声调黄铜竹管风铃声并与能量脉冲击中太阳拱心石的瞬间精准同步（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.5s 450 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 暖阳羊皮纸玻璃面板（`bg-[#FAF7F0]/96 backdrop-blur-2xl border border-[#134E3A]/16 rounded-2xl p-4 shadow-2xl text-[#162A22]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 柔顺展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深冠层墨绿代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [TITLE_MAIN]、[SUBTITLE_TAG]、[GRID_PILL]、[BRAND]、太阳朋克色板、晨光强度、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 太阳黄铜拱门与植物冠层片头组件，内置确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 能量弧晨曦拱门循环，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 太阳朋克冠层晨曦循环，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」铜绿植栽青（`#2E7D5E`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0E241C]/97 backdrop-blur-2xl border-l border-[#C79B3B]/25 text-[#F7F4EA]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：230ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和翠色遮罩。

## 素材
- font：通过 `@fontsource/cormorant-garamond`、`@fontsource/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Cormorant Garamond（500/600/700 + 斜体）、Plus Jakarta Sans（400/500/600/700）与 JetBrains Mono（400/500）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Sun 与 Leaf 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 暖阳羊皮纸肌理、双肋新艺术太阳黄铜植物拱门、层叠深翠蕨叶与棕榈剪影、体积感金色晨光束、流动清洁电网能量弧与浮升花粉微光。零外部植物图库素材。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血暖阳羊皮纸（#F7F4EA）100dvh 舞台必须将华丽太阳黄铜植物拱门、枝叶剪影、展示主标与清洁电网胶囊居中占据 >= 84% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.20s` 出现空白羊皮纸或不可见拱门与文字：从 `t = 0.00s` 首帧起，太阳黄铜植物拱门、深翠冠层枝叶、斜射金色晨光、醒目 `SOLAR COMMONS · CLEAN POWER` 字母与 `+100% RENEWABLE` 胶囊必须已明亮清晰地呈现。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用真实能源公司品牌、气候组织标志或受版权保护的植物插画，且严禁在任何位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端尖拱构图舒展清晰（悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/solarpunk-canopy-sunrise-loop · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
