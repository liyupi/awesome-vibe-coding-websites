> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 装饰艺术耀日盛典片头动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血深邃黑曜翡翠（`#0B1211`）60fps 确定性装饰艺术电影节与盛典标题卡动效，以阶梯双线香槟金边框（`#D8B25C`）、转角金字塔折纹与缓速旋转的几何耀日扇面框定典雅宽字距 `Cinzel` 衬线标题（[TITLE_MAIN] 配 [ACT_LABEL]，默认 `GRAND PREMIERE · ACT I`）。在 `t = 0.00s` 首帧，整幅华丽黑金盛典构图即已明亮呈现、庄重均衡且锐利非凡——双层阶梯建筑黄铜画框、被深邃黑曜翡翠对比徽章柔化托底的对称耀日射线、精致鎏金象牙白衬线大字、纤巧几何菱形分割符以及飘浮金色微尘全部就位。在 `window.__vfSeek(t)` 驱动的 8.0 秒确定性无缝循环中，24 瓣几何 Art Deco 耀日扇面精准旋转一个对称周期（15°），璀璨镜面黄铜光束斜向掠过金框与衬线字形，金色尘埃微粒优雅漫浮。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 装饰艺术盛典舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：电影节主办方、奢华精品酒店品牌、颁奖典礼制作人、剧院总监及打造华贵 Art Deco 标题卡的电影短片创作者。
- 目标：在 `t = 0.00s` 首帧即刻交付雍容清晰的 60fps 装饰艺术耀日盛典标题卡，支持 `window.__vfSeek(t)` 确定性逐帧定位、阶梯双线香槟金边框、无缝旋转几何耀日扇面、镜面黄铜光束扫光、飘浮金色微尘、带静音开关的手势触发轻柔竖琴微光 Web Audio 声效、实时自定义标题输入、3 套奢华 Art Deco 配色、时间轴拖轨、真实浏览器离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：爵士时代华贵影院礼序——深邃黑曜翡翠丝绒、建筑感阶梯香槟金几何、镜面黄铜高光扫束、庄重雕版衬线风度与静谧剧场仪式感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/cinzel (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/cinzel/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线体与等宽字体令牌。绘制 Canvas 2D 衬线排版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧雕版 `Cinzel` 字形锐利呈现。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/artDeco.ts`、`src/engine/dustField.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/sunburstFanLayer.ts`、`src/engine/layers/steppedFrameLayer.ts`、`src/engine/layers/galaTitleLayer.ts`、`src/engine/layers/brassShimmerLayer.ts`、`src/audio/harpShimmerSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/ArtDecoStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderArtDecoFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 8.0)` 驱动（480 帧 = 8.0s 60fps 无缝循环，支持 0.5x–2.0x 变速；24 瓣几何耀日严格按 `(2 * Math.PI / 24) * (t / 8.0)` 旋转，42 颗确定性种子金尘微粒采用周期回环函数，确保 `t = 0.00s` 与 `t = 8.00s` 对 `window.__vfSeek(t)` 零接缝重合），并在 `window` 上暴露 `window.__vfSeek`、`window.__vfDuration = 8.0` 与 `window.__vfPlay`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[TITLE_MAIN]、[ACT_LABEL]、[SUB_CAPTION]）、3 套奢华盛典预设（Grand Premiere · Act I、Nocturne Gala · Overture、Golden Honors · Finale）、3 套 Art Deco 配色方案（默认 Obsidian Emerald `#0B1211`/`#D8B25C`、Midnight Velvet `#0A0C16`/`#E2C275`、Onyx Rose Brass `#110B0E`/`#DFA67B`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 镌刻在顶部拱形纹章内的虚构影院殿堂或盛典机构名（默认：「奥蕾莉亚大剧院」）。展示于顶部阶梯纹章内并用作导出 WebM/PNG 文件名前缀的简短虚构剧院或盛典名称。
- [TITLE_MAIN] — 宽字距 Art Deco 衬线盛典主标题（默认：「GRAND PREMIERE」）。2 至 3 个典雅大写词汇，以鎏金象牙白 `Cinzel` 衬线呈现。
- [ACT_LABEL] — 菱形分割符下方的礼仪幕次或章节标示（默认：「ACT I」）。简短罗马数字幕次标示（视觉上组合呈现为 `GRAND PREMIERE · ACT I`，零公历年份）。
- [SUB_CAPTION] — 下方黄铜细线上精微宽字距演出副标（默认：「AN EVENING OF CINEMA & GOLD」）。凝练高雅的盛典导语（严禁包含公历日期、年份或真实电影节名）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/art-deco-sunburst-gala-title-motion（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标题、幕次标示、机构署名与预设内容，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 黑曜翡翠深幕 `#0B1211` — 全出血 100dvh 丝绒黑曜翡翠盛典底色与中央高对比度徽章托底
- 深孔雀石绒晕 `#12211E` — 自画心晕开的馥郁径向翡翠暗光，烘托几何耀日扇面纵深
- 香槟鎏金 `#D8B25C` — 招牌阶梯双线 Art Deco 边框、转角金字塔折纹与主耀日射线几何
- 锻磨古铜金 `#A68236` — 内嵌凹线细边、交替深金射线及雕版装饰层次阴影
- 镜面黄铜高光 `#FFF1C2` — 斜向掠过的璀璨黄铜光束、菱形拱心石耀斑与明亮飘浮金尘
- 象牙盛典墨白 `#FAF3E0` — 庄重宽字距 Cinzel 衬线主标题字色，呈现博物馆级清晰可读性
- 沉静古青铜 `#8A7344` — 精致内框刻度、下方剧院徽记副标与纤细几何金丝线
- 翡翠同步确认绿 `#10B981` — 精微播放状态指示圆点与代码抽屉复制成功勾选确认色

### 字体
- 庄重宽字距 Art Deco 盛典展示衬线：Cinzel (OFL)，字重 500/600/700
- 控制弹层输入框、配色方案与胶囊标签：Inter (OFL)，字重 400/500/600
- 帧数计与右侧滑出代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 深邃黑曜翡翠（`#0B1211`）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端阶梯双线香槟金 Art Deco 建筑画框对称居中占据约 86% 宽 × 80% 高：精密阶梯金字塔转角稳固锚定四角，缓速旋转的 24 瓣几何耀日自正心向外绽放并由柔和丝绒黑曜翡翠对比徽章托底，宽字距 `Cinzel` 大字（`GRAND PREMIERE · ACT I`）端居视觉中心且上下留白从容。9:16 与 390x844 竖屏移动端重构为庄重典雅的竖版剧院节目单画框（约 90% 宽 × 76% 高，悬浮胶囊上方预留 `>= 72px` 安全净空），将 `GRAND` / `PREMIERE` 叠排于精巧金菱分隔线与 `· ACT I ·` 之上，机构副标 `>= 12px` 且零横向溢出。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：所有 Art Deco 双层边框、转角金字塔与耀日扇面几何严格采用 `0px` 利落建筑阶梯直角与 45° 菱形斜角（复古几何装饰内绝无软圆角）；右下角悬浮操作胶囊采用 `999px` 全胶囊圆角；深黑曜控制/导出弹层采用 `14px` 利落圆角；配色色块、输入框与代码抽屉标签页采用 `8px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 `renderArtDecoFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，依托精确 24 重旋转对称令 `t = 0.00s` 与 `t = 8.00s` 零跳变无缝衔接。
- 动效：关键第 0 帧即刻丰满点亮（0.00s–0.90s）：绝不允许开场暗幕渐入！在 `t = 0.00s` 首帧，阶梯双线香槟金 Art Deco 边框（`#D8B25C`）、转角金字塔折纹、温润发光的几何耀日扇面、飘浮金尘以及清晰宽字距 `Cinzel` 衬线标题（`GRAND PREMIERE · ACT I`）均已华彩绽放、均衡稳重。
- 动效：连续几何耀日扇面缓转（0.00s–8.00s）：双层交错 Art Deco 耀日几何（24 瓣交替渐细香槟鎏金与锻磨古铜金射线配阶梯同心折纹弧）以恒定角速度（每 8.0s 循环精确转过 15°）在柔和黑曜翡翠对比徽章后方悠然旋转，任意角度下主标题始终清晰醒目。
- 动效：镜面黄铜光束斜掠扫光（1.10s–3.70s 与 4.70s–7.30s）：两道斜向镜面黄铜高光扫束（`#FFF1C2` 加法线性炫光，精准裁切作用于金框描边、转角拱心石与主标题字缘高光）依次对角掠过画卡——首道自左下向右上拂过并于 `t = 2.40s` 点燃顶部菱形冠饰耀芒，次道柔和回扫并于 `t = 6.00s` 达到温润反光峰值。
- 动效：飘浮金色微尘与减弱动效回退：42 颗确定性种子金尘微粒分层分布（柔焦微光尘点 + 精巧四角黄铜星芒），沿周期正弦轨迹轻柔升腾漂移。遵循 `prefers-reduced-motion: reduce` 时确定性定格于 `t = 2.35s`（金色冠饰扫光峰值清晰照亮阶梯金框与衬线大字），同时拖轨、自定义输入与导出保持完全可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 深邃黑曜翡翠（`#0B1211`）装饰艺术黑金盛典片头卡：建筑阶梯双线香槟金（`#D8B25C`）金字塔边框、缓转 24 瓣几何 Art Deco 耀日扇面与阶梯折纹弧、斜向镜面黄铜光束、42 颗飘浮金色尘埃以及宽字距 `Cinzel` 雕版衬线大字。零外部金箔贴图、零照片、零真实电影节商标。

## 页面与区块
### 装饰艺术耀日盛典片头动效 (`index.html`)
1. **全出血黑曜翡翠装饰艺术耀日舞台** — 视口在 100dvh 下直接展开为全出血深邃黑曜翡翠盛典舞台（`#0B1211`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与典雅竖版节目单 390x844 移动端均居中占据 >= 82% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderArtDecoFrame(ctx, w, h, elapsedSec, config)`：（1）`sunburstFanLayer.ts` 绘制馥郁径向深孔雀石绒晕（`#12211E`）舞台纵深（Alpha 导出模式下金框外围严格转为 `alpha=0` 真透明）以及缓速旋转的 24 瓣几何 Art Deco 耀日扇面与阶梯同心金折弧，并在画心柔化叠加黑曜翡翠对比徽章确保文字轮廓始终锐利跳脱；（2）`steppedFrameLayer.ts` 精密绘制招牌阶梯双线香槟金（`#D8B25C`）与锻磨古铜金（`#A68236`）Art Deco 外框、多层金字塔转角缺口、纤细内嵌金丝、承载 [BRAND]（`奥蕾莉亚大剧院`）的顶部拱心纹章以及托举 [SUB_CAPTION]（`AN EVENING OF CINEMA & GOLD`）的下对称金栏，零公历年份；（3）`galaTitleLayer.ts` 以象牙盛典墨白（`#FAF3E0`）配柔和鎏金渐变高光呈现庄重宽字距 `Cinzel 600/700` 雕版衬线主标题 [TITLE_MAIN]（`GRAND PREMIERE`），两侧辅以精致金阶折线、居中菱形拱心石纹饰及 [ACT_LABEL]（`· ACT I ·`）；（4）`brassShimmerLayer.ts` 驱动璀璨镜面黄铜高光（`#FFF1C2`）斜向光束利落掠过金框描边、转角拱心石与字形高光棱，并伴随 42 颗无缝回环飘浮的金色尘埃。点击舞台立即触发一道璀璨黄铜扫光，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 深邃黑曜翡翠（`#0B1211`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 并占据 >= 82% 视觉焦点，1440x900 桌面端与 390x844 竖屏移动端（典雅竖版 Deco 节目单画框，叠排衬线大字、副标 `>= 12px`，悬浮胶囊上方预留 `>= 72px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 8.0s Art Deco 耀日盛典循环，第 0 帧即璀璨点亮，含对称耀日缓转、斜向黄铜镜面扫光、飘浮金尘、点击触发扫光与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态黑曜金边胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯净展示盛典标题卡，同时实时访客保持完全可交互。采用熏黑翡翠玻璃材质（`rgba(11,18,17,0.90)`、`backdrop-blur-xl`、`1px rgba(216,178,92,0.28)` 香槟金细描边、象牙白 `#FAF3E0` 文字），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化轻柔金色竖琴琶音微光声效，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮控制与时间轴弹层）；（4）Export 导出（直达画幅与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以香槟鎏金（`#D8B25C`）配深黑曜墨字高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：140ms 清脆卡位按压回弹（`scale 0.97`）配暖香槟金聚焦光晕。
3. **按需盛典配色、衬线标题与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开黑曜鎏金丝绒玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭按钮、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明外画布便于后期合成）；（2）Art Deco 配色选择器——3 套奢华黑金方案（默认 `Obsidian Emerald` `#0B1211`/`#D8B25C`、`Midnight Velvet` 深靛蓝 `#0A0C16`/`#E2C275`、`Onyx Rose Brass` 绒梅黑 `#110B0E`/`#DFA67B`）；（3）自定义盛典标题编辑器——实时更新 60fps 画布的 [TITLE_MAIN]（`GRAND PREMIERE`）、[ACT_LABEL]（`ACT I`）、[BRAND]（`奥蕾莉亚大剧院`）与 [SUB_CAPTION]（`AN EVENING OF CINEMA & GOLD`）输入框，附 3 套一键盛典预设（Grand Premiere · Act I、Nocturne Gala · Overture、Golden Honors · Finale）与扫光快捷跳转芯片（Opening、Brass Sweep、Crest Glint）；（4）时间轴、倍速与黄铜流光强度——确定性时间轴拖轨滑块（0.00s–8.00s，实时显示如 `F140 / 480` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及镜面流光与金尘密度滑块；（5）手势触发 Web Audio 竖琴微光开关（「Harp Shimmer SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成轻盈空灵的金色竖琴和弦琶音并同步卡点黄铜扫光时刻（零外部音频文件，暂停自动静音）；（6）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 8.0s 480 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 黑曜鎏金玻璃面板（`bg-[#0E1715]/96 backdrop-blur-2xl border border-[#D8B25C]/24 rounded-2xl p-4 shadow-2xl text-[#FAF3E0]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，210ms `cubic-bezier(0.22, 1, 0.36, 1)` 顺滑展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深邃黑曜翡翠代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [TITLE_MAIN]、[ACT_LABEL]、[BRAND]、[SUB_CAPTION]、Art Deco 配色、流光强度、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 装饰艺术耀日盛典标题组件，内置确定性时间属性与阶梯金框；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 缓转耀日与黄铜扫光模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 装饰艺术耀日盛典标题，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」翡翠同步确认绿（`#10B981`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0A100F]/97 backdrop-blur-2xl border-l border-[#D8B25C]/20 text-[#FAF3E0]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：230ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和黑曜遮罩。

## 素材
- font：通过 `@fontsource/cinzel`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Cinzel（500/600/700）、Inter（400/500/600）与 JetBrains Mono（400/500）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Sparkles 与 Crown 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 黑曜翡翠绒面底色、阶梯双线香槟金 Art Deco 边框、缓转 24 瓣几何耀日扇面、斜向镜面黄铜高光扫束与飘浮金色微尘。零外部位图或电影节商标。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血深邃黑曜翡翠（#0B1211）100dvh 舞台必须将 Art Deco 盛典标题卡居中占据 >= 82% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–0.80s` 出现未点亮暗屏或缓慢黑场淡入：阶梯双线香槟金边框、几何耀日扇面、飘浮金尘以及庄重 `GRAND PREMIERE · ACT I` 衬线字必须在第 0 帧即明亮锐利且构图饱满。
- 严禁让旋转耀日射线或镜面光束冲淡或降低中央 `Cinzel` 衬线字对比度，无论 1440x900 桌面端还是 390x844 移动端均须在文字背后稳妥保留柔和深黑曜翡翠对比徽章。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁引用真实电影节、颁奖学院、历史剧院或奢华时尚品牌名，且严禁在前端任意位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端呈现庄重竖版 Deco 节目单构图（副标 `>= 12px`、悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/art-deco-sunburst-gala-title-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
