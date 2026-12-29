> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 侘寂水墨笔触标题动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血本色未漂白和纸（`#F3EFE6`）60fps 确定性日式侘寂水墨品牌片头与标题动效模块，面向虚构手作窑坊 [BRAND]（「空窑器物」）。在 `t = 0.00s` 首帧，空灵静谧的核心构图即已优雅栖息于和纸之上——绝非空白白纸或隐没文字——包含由逼真多束干笔飞白（kasure）笔触绘就的手刷松烟墨圆相（enso）弧线、居于其间锐利从容的 `Cormorant Garamond` 衬线主标（[TITLE_MAIN] · [VOLUME_SUB]，默认 `QUIET CRAFT · VOLUME I`）、纤细竖向墨线、微暖漂浮窑灰尘粒，以及稳落画角的一枚朱砂红（`#C43B2B`）几何篆刻落款印章。在 `window.__vfSeek(t)` 驱动的 7.5 秒确定性无缝循环中，圆相墨弧轻盈收完干笔飞白尾锋，细腻湿墨晕染触须（nijimi）沿和纸纤维柔和渗化，朱砂印章完成克制凝重的钤印微震，窑灰微尘于静谧留白间缓缓浮游并无痕回归 `t = 0.00s`。首屏加载时仅展示居中占据 >= 84% 视觉焦点的实时 60fps 侘寂和纸舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：陶艺工作室、器物手作主理人、建筑纪录片导演、茶室空间、独立出版机构以及打造东方静谧水墨片头的创作者。
- 目标：在 `t = 0.00s` 首帧即刻交付意境深远且清晰饱满的 60fps 侘寂水墨圆相笔触标题动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、逼真多笔锋飞白质感与毛细墨韵渗化、朱砂几何印章落款脉动、浮游窑灰微粒、手势触发青铜寺钟泛音 Web Audio 开关、实时自定义标题与印文输入、3 套典藏和纸配色、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：沉静内敛的日式侘寂器物美学——未漂白手工和纸、深润松烟炭墨笔锋、克制朱砂印章点睛以及极具呼吸感的建筑留白。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/cormorant-garamond/400.css`、`500.css`、`600.css`、`700.css`、`400-italic.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义衬线、无衬线与等宽字体令牌。绘制 Canvas 2D 题字前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧精准对齐。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/wabiInk.ts`、`src/engine/seededNoise.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/washiPaperLayer.ts`、`src/engine/layers/sumiEnsoLayer.ts`、`src/engine/layers/inkTendrilsLayer.ts`、`src/engine/layers/hankoSealLayer.ts`、`src/engine/layers/kilnAshLayer.ts`、`src/audio/templeBellSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/WabiInkStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderWabiInkFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝循环，支持 0.5x–2.0x 变速）：依托 `seededNoise.ts` 中的确定性种子笔毛轨迹，使 28 束干笔圆相墨弧、毛细墨韵触须、朱砂落款印章微震与闭式周期窑灰微尘对 `window.__vfSeek(t)` 100% 像素级可复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.5` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TITLE_MAIN]、[VOLUME_SUB]、[SEAL_MARK]）、3 套静谧题字预设（`Quiet Craft · Volume I`、`Raw Clay · Kiln Study`、`Morning Moss · Monograph`）、3 套典藏和纸配色（默认 Unbleached Washi `#F3EFE6`、Warm Cedar Paper `#EDE5D5`、Cool Mist Washi `#EEF0EB`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于下边缘细线旁的虚构器物工坊名（默认：「空窑器物」）。静静点缀于底部注记并用作导出 WebM/PNG 文件名前缀的简短虚构手作工坊名。
- [TITLE_MAIN] — 环抱于水墨圆相弧内的从容衬线主标题（默认：「静造之器」）。2 至 3 个沉静雅致的大写词汇，以深松烟炭墨 `Cormorant Garamond` 锐利渲染。
- [VOLUME_SUB] — 与主标题优雅配对的宽字距卷册副标（默认：「卷壹」）。精炼大字距卷册标识，与主标组成如 `QUIET CRAFT · VOLUME I`（严禁包含公历年份或日期）。
- [SEAL_MARK] — 篆刻于朱砂几何落款印章内的简短印文（默认：「空窑」）。2 至 4 个利落字符，以阴刻负空间几何纹饰嵌于朱砂印章中。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/wabi-sabi-ink-brush-reveal-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标、卷册副标、印文与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 未漂白原浆和纸 `#F3EFE6` — 全出血 100dvh 原生手工和纸舞台，织入细腻程序化楮皮纤维
- 陈年楮皮纸边 `#E5DEC9` — 温润手抄纸缘暗角与若隐若现的天然植物纤维点缀
- 深润松烟炭墨 `#1C1A18` — 湿润浓墨圆相主笔锋、沉静 `Cormorant Garamond` 主标题与清晰排印
- 淡墨水韵晕染 `#4E4942` — 沿纸纹毛细渗化的柔和墨韵触须与次级干笔飞白拉丝
- 窑灰石青 `#7D766A` — 雅致副标字距、`1px` 书法校准细线与轻盈漂浮窑灰微尘
- 朱砂落款印泥 `#C43B2B` — 手工雕刻画角几何篆刻印章、激活控件高亮与画龙点睛之暖朱砂
- 苔藓青黛墨 `#556852` — 备选和纸主题的静谧草木点缀色与代码抽屉复制成功勾选确认色

### 字体
- 从容衬线主标题（`QUIET CRAFT`）与卷册副标：Cormorant Garamond (OFL)，字重 400/500/600/700
- 宽字距工坊微注、控制弹层与胶囊标签：Inter (OFL)，字重 400/500/600
- 几何落款印刻细节、时间码与代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 本色未漂白和纸（`#F3EFE6`）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端以宽裕沉静的东方留白环抱一轮有机手刷松烟墨圆相弧（直径约 `440px`，右上方保留自然未闭合缺口）并略作非对称侘寂偏置，柔和托举居中的锐利衬线主标 `QUIET CRAFT`（64px–72px `Cormorant Garamond 600`，考究宽字距）、精致 `48px` 墨线与下方 `VOLUME I`，同时在构图右下象限稳妥落置一枚 `54px x 54px` 朱砂红（`#C43B2B`）手工几何印章，与右下角悬浮胶囊保持宽裕间距。9:16 与 390x844 竖屏移动端中，圆相弧优雅缩至约 76% 视口宽并居于衬线标题与朱砂印章之上，紧凑折叠胶囊上方预留 `>= 72px` 安全净空且零元素遮挡。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：朱砂几何印章边缘采用 `4px` 手工微蚀刻圆角；右下角悬浮操作胶囊采用 `999px` 全胶囊圆角；暖和纸控制/导出弹层采用 `14px` 宁静圆角；输入框、预设按钮与配色色块采用 `8px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 `renderWabiInkFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每缕笔毛飞白、墨韵触须渗化、朱砂钤印脉动与窑灰漂移轨迹 100% 像素级可复现。
- 动效：关键第 0 帧即刻从容成画（0.00s–1.20s）：绝不允许开场为空白和纸或隐形文字！在 `t = 0.00s` 首帧，28 束多笔锋松烟墨圆相弧即已优雅挥洒至约 82% 弧程并呈现浓墨核心与真实干笔飞白，`QUIET CRAFT · VOLUME I` 衬线主标锐利可读，朱砂几何落款印章亦已清晰稳驻画角。
- 动效：干笔尾锋收笔与墨韵毛细渗化（0.00s–2.20s）：开篇 1.80 秒内，圆相尾端干笔飞白纤丝自 82% 有机延展收锋至 100%，同时 18 缕种子化淡墨触须（nijimi）从墨色最润泽处向外轻柔毛细渗出 `6px–18px` 融入和纸纤维。
- 动效：朱砂落款印章钤印微震（2.20s–3.40s）：朱砂红几何印章（`#C43B2B`）执行一次内敛沉稳的触感钤印脉动（380ms 内由 `1.07 -> 1.00` 轻压落定，并渗出一圈极淡的半透明朱砂纸纹吸墨光晕），与可选的青铜寺钟 Web Audio 泛音清响精准同频。
- 动效：禅意静驻与无痕周期回环（3.40s–7.50s）：3.40s–5.70s 完整圆相、渗墨触须、题字与朱砂印章静驻于澄明平衡态，期间 28 枚半透明窑灰微尘沿柔和正弦气流缓缓上升；5.70s–7.50s 最外梢干笔纤丝与最淡外圈渗墨轻轻呼气收回到与 `t = 0.00s` 完全一致的几何态（绝不抹除圆相或标题）实现无痕循环。点击舞台可触发一次新的印章微震并轮换预设，空格键切换播放/暂停。遵循 `prefers-reduced-motion: reduce` 时确定性定格于 `t = 2.80s`（完整圆相、墨韵触须、清晰题字与已钤朱砂印章），同时编辑、拖轨与导出保持可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 未漂白和纸（`#F3EFE6`）构图：平铺确定性楮皮纸纤维、28 束手刷松烟墨圆相弧配干笔飞白质感、种子化毛细淡墨触须、阴刻几何框线朱砂印章与漂浮窑灰微尘。零外部笔刷 PNG、图库书法或第三方商标。

## 页面与区块
### 侘寂水墨笔触标题动效 (`index.html`)
1. **全出血和纸 60fps 水墨笔触舞台** — 视口在 100dvh 下直接展开为全出血本色未漂白和纸舞台（`#F3EFE6`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与均衡 390x844 竖屏移动端均居中占据 >= 84% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderWabiInkFrame(ctx, w, h, elapsedSec, config)`：（1）`washiPaperLayer.ts` 绘制细腻原生未漂白和纸（`#F3EFE6`），织入确定性楮皮微纤维、温润陈年纸缘暗角（`#E5DEC9`）与柔和纸粒（Alpha 导出模式自动隐藏以导出纯 `alpha=0` 透明水墨片头）；（2）`sumiEnsoLayer.ts` 绘出有机且略带手工缺憾的 28 束松烟墨圆相弧（深松烟炭墨 `#1C1A18` 配尾梢干笔飞白），在 `t = 0.00s` 即已完成 82% 优雅弧程并柔顺收笔；（3）`inkTendrilsLayer.ts` 让 18 缕淡墨毛细触须自浓墨弯弧处柔和渗入和纸纤维，绝不侵扰中央题字净区；（4）`hankoSealLayer.ts` 绘制沉静 `Cormorant Garamond` 衬线主标（[TITLE_MAIN]，默认 `QUIET CRAFT`）、极细分割线、宽字距 [VOLUME_SUB]（`VOLUME I`）、克制 [BRAND] 窑坊注记以及嵌有 [SEAL_MARK] 篆刻纹饰的朱砂几何印章（`#C43B2B`）及其钤印渗墨微震；（5）`kilnAshLayer.ts` 驱动 28 枚闭式周期半透明窑灰微尘于静谧留白中缓缓飘散，全程严禁出现公历年份。点击舞台循环切换 3 套静谧侘寂标题预设，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 未漂白和纸（`#F3EFE6`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 占据 >= 84% 视觉焦点，1440x900 桌面端与 390x844 竖屏移动端（比例雅致的圆相、清晰衬线标题、利落画角朱砂印章，紧凑悬浮胶囊上方预留 `>= 72px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.5s 侘寂水墨圆相收笔、墨韵渗化、朱砂钤印微震与窑灰飘浮循环，第 0 帧即优雅完整呈现，支持点击切换预设与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态暖和纸磨砂胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯粹呈现水墨画作，同时实时访客保持即时掌控。采用温润半透明纸石玻璃材质（`rgba(248,244,236,0.92)`、`backdrop-blur-xl`、`1px rgba(28,26,24,0.12)` 细描边、松烟炭墨 `#1C1A18` 图标文字），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Web Audio 青铜寺钟泛音清响开关，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮侘寂水墨与时间轴弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以朱砂落款印泥（`#C43B2B`）配暖纸白文字高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：140ms 温润卡位按压回弹（`scale 0.97`）配细微朱砂聚焦框。
3. **按需侘寂题字、和纸配色与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开沉静和纸玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 `alpha=0` 真透明水墨片头叠加）；（2）静谧题字预设——3 枚一键切换按钮（`Quiet Craft · Volume I`、`Raw Clay · Kiln Study`、`Morning Moss · Monograph`）；（3）自定义题字与印文编辑器——实时修改 [TITLE_MAIN]、[VOLUME_SUB]、[BRAND] 与 [SEAL_MARK] 并瞬间重绘于 60fps 画布；（4）典藏和纸配色——3 套宁静纸墨方案（默认 Unbleached Washi `#F3EFE6`、Warm Cedar Paper `#EDE5D5`、Cool Mist Washi `#EEF0EB`）；（5）播放与墨韵渗化控制——确定性时间轴拖轨滑块（0.00s–7.50s，实时显示如 `F168 / 450` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及墨韵晕染强度滑块（0.4x–1.5x）；（6）手势触发 Web Audio 寺钟音效开关（「Temple Bell SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成余韵悠长的青铜颂钵/寺钟非谐泛音清响并与朱砂印章钤印时刻精准同频（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.5s 450 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 暖和纸玻璃面板（`bg-[#F8F4EC]/96 backdrop-blur-2xl border border-[#1C1A18]/14 rounded-2xl p-4 shadow-2xl text-[#1C1A18]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 柔和展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深松烟炭色代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [TITLE_MAIN]、[VOLUME_SUB]、[BRAND]、[SEAL_MARK]、典藏和纸配色、墨韵晕染强度、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 侘寂水墨圆相与朱砂落款印章组件，内置确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 墨刷揭示模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 水墨圆相与印章标题动效，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」苔藓青黛墨（`#556852`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#1A1816]/97 backdrop-blur-2xl border-l border-[#E5DEC9]/18 text-[#F3EFE6]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：230ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和暖色遮罩。

## 素材
- font：通过 `@fontsource/cormorant-garamond`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Cormorant Garamond（400/500/600/700 + 斜体）、Inter（400/500/600）与 JetBrains Mono（400/500）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Feather 与 Stamp 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 原浆和纸纤维、28 束手刷松烟墨圆相弧配干笔飞白、毛细淡墨触须、朱砂几何印章与窑灰微尘。零外部笔刷纹理或图库图片。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血未漂白和纸（#F3EFE6）100dvh 舞台必须将水墨圆相、衬线主标与朱砂印章居中占据 >= 84% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.20s` 出现空白和纸或隐藏文字：从 `t = 0.00s` 首帧起，手刷松烟墨圆相弧、沉静 `QUIET CRAFT · VOLUME I` 衬线主标以及锐利朱砂几何印章必须已优雅成画且清晰可读。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用真实日本器物品牌、书法家名号或受版权保护的笔触素材，且严禁在任何位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端居中留白从容雅致（悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/wabi-sabi-ink-brush-reveal-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
