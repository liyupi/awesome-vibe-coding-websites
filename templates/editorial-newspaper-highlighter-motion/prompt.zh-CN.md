> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 报刊社论荧光笔划词动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血暖调档案新闻纸画布（`#F4EFE3`）60fps 确定性纪录片报刊划词动效模块，配有克制的 3D 镜头微倾角与柔和景深边缘暗角。自 `t = 0.00s` 首帧起，一份无公历日期的虚构报刊专栏（[BRAND]「经纬纪报」、主标题 [HEADLINE]「为什么专注的小团队能胜过巨头」）即以锐利凸版衬线排版完整入镜，与此同时一支半透明斜头琥珀荧光笔（`#F5B82E`）已然动态划过首句核心金句（[HIGHLIGHT_1]「ship ten times faster」），紧接着朱红编辑记号笔（`#E24A2B`）流畅扫过次句重点（[HIGHLIGHT_2]「zero design debt」），伴随柔和压暗聚光聚焦主引文、利落滑入的页边批注徽章（[MARGIN_NOTE]「KEY FINDING · 01」）、手势触发的柔和毡尖记号笔摩擦声效（带静音开关）、实时自定义金句输入与 `window.__vfSeek(t)` 确定性时间轴控制。首屏加载时仅展示居中占据 >= 80% 视觉焦点的实时循环 60fps 档案新闻纸舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：视频论文创作者、纪录片剪辑师、独立通讯作者、产品营销人员与社媒创作者，用于无需繁重剪辑软件即可制作高质感报刊金句划词动效。
- 目标：在第 0 帧即刻交付真实纸张肌理与自然墨水渗透感的 60fps 报刊荧光笔划词动效，支持 `window.__vfSeek(t)` 确定性逐帧寻址、实时自定义引文与划词编辑、记号笔墨水配色预设、带静音开关的手势触发 Web Audio 毡笔划纸声效、时间轴拖轨与倍速控制、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码导出。
- 语气：档案感、权威、纪录片质感、触感温润——温暖棉浆新闻纸上的铅印炭黑字迹，被通透的琥珀与朱红毡尖荧光笔触点亮。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/playfair-display (OFL-1.1)、@fontsource/newsreader (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/playfair-display/600.css`、`700.css`、`800.css`；`@fontsource/newsreader/400.css`、`500.css`、`600.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 定义社论大衬线、正文衬线、无衬线与等宽字体令牌。绘制 Canvas 2D 排版前显式等待 `document.fonts.ready` 并即时重绘，确保第 0 帧 Playfair Display 与 Newsreader 锐利渲染。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/broadsheet.ts`、`src/engine/paperGrain.ts`、`src/engine/highlighterStroke.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/newsprintPaperLayer.ts`、`src/engine/layers/broadsheetColumnLayer.ts`、`src/engine/layers/markerSweepLayer.ts`、`src/engine/layers/spotlightMarginLayer.ts`、`src/audio/markerSwooshSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/BroadsheetStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderBroadsheetFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.5)` 驱动（450 帧 = 7.5s 60fps 无缝循环，支持 0.5x–2.0x 变速），并在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.5` 与 `window.__vfPlay = () => void`，确保无头视频录制器、时间轴拖轨、实时播放、2x PNG 快照与离线 60fps WebM 导出逐像素一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[HEADLINE]、[HIGHLIGHT_1]、[HIGHLIGHT_2]、[MARGIN_NOTE]）、默认主引文段落（「Independent engineering teams that standardize visual foundations early routinely ship ten times faster while maintaining zero design debt across every product release.」）、3 套一键社论预设（工程效能、设计系统随笔、创始人公开信）、3 套荧光笔墨水配色（默认琥珀配朱红、赭石配绯红、鼠尾草配赭金）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 虚构档案报刊报头名称（严禁真实报纸商标）（默认：「经纬纪报」）。印制在双线报头横栏并用作导出 WebM/PNG 文件名前缀的永恒虚构刊物名。
- [HEADLINE] — 报刊专栏主衬线标题（默认：「为什么专注的小团队能胜过巨头」）。以 Playfair Display 800 排布在核心专栏上方的有力纪录片主标题。
- [HIGHLIGHT_1] — 琥珀半透明荧光笔首先划过的核心短语（默认：「ship ten times faster」）。第 0 帧即动态扫过琥珀高亮（`#F5B82E`）的专栏核心金句片段。
- [HIGHLIGHT_2] — 朱红编辑记号笔随后划过的第二组关键短语（默认：「zero design debt」）。配合页边批注徽章呈现朱红高亮（`#E24A2B`）的重点短语。
- [MARGIN_NOTE] — 紧凑大写页边批注徽章标签（默认：「KEY FINDING · 01」）。顺滑切入高亮引文旁的简短档案印章标语（严禁公历日期或年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/editorial-newspaper-highlighter-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写报头、标题、正文引文、划词短语与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 暖调档案新闻纸 `#F4EFE3` — 全出血 100dvh 纹理棉浆新闻纸底色与报刊主纸基
- 陈旧棉浆纸边 `#E8DFCC` — 细腻纸纤维噪点、档案版面外缘泛黄渐变与折痕微阴影
- 凸版炭黑油墨 `#191714` — 高对比度主衬线大标题、双线报头与核心社论段落油墨色
- 石墨副栏字墨 `#595248` — 周边陪衬报纸正文、首字下沉细节与永恒版次眉脚字色
- 半透明琥珀记号笔 `#F5B82E` — 第一道正片叠底半透明斜头毡尖荧光笔触与自然墨水渗透高亮
- 朱红编辑记号笔 `#E24A2B` — 第二道醒目荧光划词笔触、页边批注强调徽章与手绘括号线
- 档案细分割线 `#C7BAA3` — 清晰 1px 报刊分栏细线、报头双横线与页边引导线
- 纪录片聚光深褐 `#211C16` — 柔和半透明径向压暗暗角，突出当前正在高亮的核心金句
- 暖炭石板胶囊 `#26221D` — 在暖色新闻纸上清晰反差的右下角深炭玻璃悬浮胶囊与弹层底色
- 信号苔绿确认色 `#15803D` — 代码抽屉复制成功勾选提示与活跃播放确认微光

### 字体
- 报刊报头与社论大标题：Playfair Display (OFL)，字重 600/700/800
- 核心新闻专栏正文与引文：Newsreader (OFL)，字重 400/500/600
- 控制弹层标签与预设按钮：Inter (OFL)，字重 400/500/600
- 永恒卷期眉脚、页边批注徽章与代码抽屉：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 暖调档案新闻纸（`#F4EFE3`）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端略带 3D 微倾的宽幅报刊占约 86% 宽 × 84% 高，呈现地道多栏层级（核心聚焦主栏 + 低对比度辅助侧栏 + 右侧页边批注区）；390x844 移动端与 9:16 竖屏模式无缝切换为锐利竖版单栏剪报，占据约 90% 宽 × 82% 高，大号 Playfair Display 标题（有效尺寸 `>= 28px`）配舒展 Newsreader 正文（有效尺寸 `>= 16px`），页边批注徽章工整落位于引文正下方，零裁切、零遮挡、零大片死白。右下角唯一折叠态悬浮胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：报刊剪报纸张边缘采用 4px 利落纸切小圆角；朱红页边批注印章采用 6px 圆角；右下角悬浮胶囊采用 999px 全胶囊圆角；暖炭控制/导出弹层采用 16px 圆角；墨水色板、实时输入框与代码标签页采用 10px 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.5 秒纪录片无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 `renderBroadsheetFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每道斜头荧光笔多边形、镜头微推进、聚光暗角与页边徽章滑入 100% 可复现。
- 动效：关键第 0 帧即刻登场（0.00s–0.80s）：纹理档案报刊栏、报头（`THE MERIDIAN LEDGER · VOL. XIV · EDITION NO. 42`）、粗体 Playfair Display 大标题（`Why Focused Teams Outbuild Giants`）与清晰 Newsreader 核心段落于 `t = 0.00s` 即在 `-2.0°` 纪录片微倾镜头下 100% 锐利呈现，同时半透明琥珀荧光笔（`#F5B82E`）已然划过 [HIGHLIGHT_1]（「ship ten times faster」）约 55% 进度，令首帧瞬间传达鲜明纪录片划词张力。
- 动效：琥珀笔触落位与聚光锁定（0.00s–2.20s）：有机斜头琥珀荧光笔依托确定性 Mulberry32 随机羽化笔锋、18° 斜切起落笔端、起止点轻微积墨与真实 Canvas 正片叠底混合完成 [HIGHLIGHT_1] 全程划词，确保铅印炭黑字母 100% 锐利透出；与此同时镜头平滑微推（`1.00x -> 1.045x`），暖深褐聚光暗角柔和压暗四周辅助栏位。
- 动效：朱红二段划词与页边批注显现（2.20s–4.50s）：明快半透明朱红荧光笔（`#E24A2B`）自左向右动态扫过 [HIGHLIGHT_2]（「zero design debt」），伴随手绘档案括号线勾勒成形并将 [MARGIN_NOTE]（「KEY FINDING · 01」）徽章利落滑入页边（竖屏移动端稳妥锚定于引文下方）。
- 动效：纪录片定格与无缝回归（4.50s–7.50s）：4.50s–6.30s 期间双色荧光笔触、锐利衬线专栏与页边批注徽章伴随 3px 级微幅纪录片镜头漂移稳健停留便于阅读；6.30s–7.50s 朱红笔触柔滑褪回、镜头无缝复位至 `t = 0.00s` 琥珀划词进行态。遵循 `prefers-reduced-motion: reduce` 时定格于双色高亮巅峰帧（`t = 4.90s`），同时保持实时改字、拖轨与导出完全可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 暖调档案新闻纸（`#F4EFE3`）宽幅报刊视觉：离屏缓存的确定性棉浆纤维噪点与微细网点纸纹、无公历日期的双线报头与分栏线、锐利 Playfair Display 与 Newsreader 铅印排版、带正片叠底与端头积墨质感的多层斜头毡尖荧光笔触、手绘页边括号徽章及纪录片柔光暗角。零外部照片、零位图、零真实报社商标。

## 页面与区块
### 报刊社论荧光笔划词动效舞台 (`index.html`)
1. **全出血档案新闻纸 60fps 荧光笔划词舞台** — 整个视口在 100dvh 下直接展开为全出血暖调档案新闻纸舞台（`#F4EFE3`），首屏绝无常驻顶部导航栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与专属 390x844 竖屏移动端几何下居中占据 >= 80% 视觉焦点，实时运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderBroadsheetFrame(ctx, w, h, elapsedSec, config)`：（1）`newsprintPaperLayer.ts` 生成离屏缓存的确定性暖棉浆纤维纸纹（`#F4EFE3` 叠加细腻 `#E8DFCC` 纸纤与压印纸齿，Alpha 导出模式自动隐藏以保留 `alpha=0` 真透明），配纸边微阴影与柔和 3D 纪录片镜头微倾（`-2.0°` 随推镜缓动至 `-0.6°`）；（2）`broadsheetColumnLayer.ts` 排版一份永恒无日期的原创报刊版面，包含双线报头 [BRAND]（「经纬纪报」）、永恒版次条（「VOL. XIV · SPECIAL REPORT · EDITION NO. 42」，严格零公历日期或年份）、醒目 Playfair Display 800 主标题 [HEADLINE]（「为什么专注的小团队能胜过巨头」）、简洁专栏署名线（「SYSTEMS DESK · FEATURE ANALYSIS」）以及包含双划词金句的高可读 Newsreader 主引文段落（「Independent engineering teams that standardize visual foundations early routinely ship ten times faster while maintaining zero design debt across every product release.」），桌面端两侧辅以低对比度背景报栏营造地道报纸纵深，390x844 移动端则精炼为舒展单栏竖版剪报确保每行均 `>= 16px` 清晰易读；（3）`markerSweepLayer.ts` 直接依据 Canvas 文本测量计算 [HIGHLIGHT_1] 与 [HIGHLIGHT_2] 在单行或自动换行下的精准像素包围盒，以半透明琥珀记号笔（`#F5B82E`）与朱红编辑记号笔（`#E24A2B`）扫出带有机羽化毛边、18° 斜切笔头、端头积墨与正片叠底混合的荧光笔触，使下方炭黑字母锐利通透，并在 `t = 0.00s` 首帧即呈现琥珀笔触已划过 `ship ten times faster` 约 55%；（4）`spotlightMarginLayer.ts` 施加柔和径向暖深褐聚光暗角（`#211C16` 最大外缘透明度 `0.24`）令高亮段落如临纪录片灯束，并同步勾勒手绘页边括号与朱红点缀的 [MARGIN_NOTE]（「KEY FINDING · 01」）徽章。点击报刊舞台任意位置即可重播完整划词动画，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 暖调档案新闻纸（`#F4EFE3`）容器（`overflow-hidden`），居中承载 DPR 缩放的 HTML5 Canvas 并占据 >= 80% 视觉焦点，在 1440x900 桌面端与 390x844 竖屏移动端零滚动、零常驻外框。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.5s 纪录片荧光笔划词循环，第 0 帧即呈现琥珀斜头笔触划过 `ship ten times faster`，随后朱红划过 `zero design debt`、聚光聚焦并滑入页边批注徽章。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态暖炭半透明胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹元素带有 `data-vf-stage-chrome` 属性以便自动缩略图与视频录制管线干净隔离纯报刊剪报舞台，同时访客保持完全可交互。采用暖炭石板玻璃质感（`rgba(38,34,29,0.90)`、`backdrop-blur-xl`、`1px rgba(244,239,227,0.16)` 细描边、柔和阴影与象牙白字色），内含 5 枚 Lucide 控件（桌面端图标 + 短标签，390x844 移动端图标优先紧凑排布零横向溢出）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化柔和毡尖记号笔划纸声效，配实时 `Volume2`/`VolumeX` 图标）；（3）Controls 控制（切换引文与墨水控制弹层）；（4）Export 导出（打开弹层并直达画幅与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（展开右侧滑出多引擎代码抽屉）。激活按钮以半透明琥珀记号笔（`#F5B82E`）点亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端零横向溢出。
   动效：140ms 清脆触感按压回弹（`scale 0.97`）配暖琥珀聚焦轮廓。
3. **按需社论引文、墨水与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊正上方展开暖炭玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明底剪报导出）；（2）精选社论预设——3 枚一键按钮（「Engineering Velocity」、「Design Systems Essay」、「Founder Letter」），立即替换报刊标题、完整引文与双段划词短语；（3）实时自定义引文与划词编辑器——实时驱动 60fps 画布更新 [BRAND]、[HEADLINE]、完整可编辑引文文本域、[HIGHLIGHT_1]（琥珀划词）、[HIGHLIGHT_2]（朱红划词）与 [MARGIN_NOTE]；（4）荧光笔墨水配色卡——3 组档案墨水搭配（默认琥珀配朱红、赭石配绯红、鼠尾草配赭金）及 3D 镜头微倾开关；（5）确定性时间轴与倍速——时间轴拖轨滑块（0.00s–7.50s，实时显示如 `F135 / 450` 帧号，直连 `window.__vfSeek` 引擎）与倍速滑块（0.5x–2.0x）；（6）手势触发 Web Audio 毡笔划纸声效开关（「Marker Swoosh SFX: Off / On」），仅在用户点击后初始化 `AudioContext`，纯代码合成与每道划词速度精准同步的柔和带通滤波毡尖摩擦沙沙声（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.5s 450 帧循环，带进度条并自动按 [BRAND] 命名下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 暖炭玻璃面板（`bg-[#26221D]/95 backdrop-blur-2xl border border-[#F4EFE3]/16 rounded-2xl p-4 shadow-2xl text-[#F4EFE3]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，210ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出暖黑曜代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、[HEADLINE]、自定义引文、[HIGHLIGHT_1]、[HIGHLIGHT_2]、[MARGIN_NOTE]、墨水配色、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` 档案报刊引文组件，含琥珀/朱红动态划词与页边批注；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 新闻纸划词模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 报刊社论荧光笔动效，内置确定性寻帧引擎且零外部脚本或 CDN 链接。配备清晰 JetBrains Mono 等宽排版与即时「Copy Code」→「Copied」信号苔绿确认色（`#15803D`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#1C1915]/96 backdrop-blur-2xl border-l border-[#F4EFE3]/14 text-[#F4EFE3]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：250ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和暖炭遮罩。

## 素材
- font：通过 `@fontsource/playfair-display`、`@fontsource/newsreader`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Playfair Display（600/700/800）、Newsreader（400/500/600）、Inter（400/500/600）与 JetBrains Mono（400/500/600）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Highlighter 与 RotateCcw 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 档案棉浆新闻纸纤维肌理、双线社论报头、Playfair Display 与 Newsreader 报刊栏位、有机斜头琥珀/朱红荧光笔触及聚光暗角。零外部照片、零位图、零真实报社徽标。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血暖调档案新闻纸（#F4EFE3）100dvh 舞台必须将报刊划词动效居中占据 >= 80% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–0.80s` 出现空白、淡出或未划词的开场帧：档案报刊专栏必须在第 0 帧即锐利构图呈现，且半透明琥珀荧光笔（#F5B82E）已然清晰划过 [HIGHLIGHT_1]（「ship ten times faster」）。
- 严禁在报头、版次眉脚、页边批注或正文任意位置显示任何公历日期、月份、星期或年份（禁止 2024/2025/2026），仅使用永恒卷期号（如 `VOL. XIV · EDITION NO. 42`）。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用任何真实报纸、出版机构或竞品名称。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 390x844 竖屏移动端具备舒展单栏竖版构图（正文有效字号 >= 16px，页边徽章与角落胶囊零重叠，零控制台报错，零横向溢出）。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-newspaper-highlighter-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
