> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 中世纪黑胶旋转片头动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血亚麻奶白（`#F6F1E5`）60fps 确定性中世纪现代高保真黑胶唱机与唱片封套片头动效模块，面向虚构音频厂牌 [BRAND]（「日晷高保真」）。在 `t = 0.00s` 首帧，完整的黄金年代高保真视觉主体即已鲜明锐利并顺滑旋转——绝非空白底色、暗屏或淡入缺失——将放置于温润胡桃木棕（`#5C3D2E`）倒角底座、拉丝黄铜转盘上匀速旋转的细密纹路黑胶 LP，与印有芥末赭黄（`#D99B26`）原子星芒、焦橙（`#D45B2A`）几何色块以及高对比中世纪主标组合 `[SIDE_LABEL] · [TITLE_MAIN]`（默认 `SIDE A · GOLDEN GROOVE`）和宽字距规格栏 `[CATALOG_CODE]` 的厚磅亚麻唱片封套雅致并置。在 `window.__vfSeek(t)` 驱动的 7.2 秒确定性无缝循环中，唱片纹路在流动径向高光带下流转生辉，拉丝黄铜唱臂以柔顺阻尼轻落外圈导槽并自唱针尖端荡开细腻金色声波弧，封套原子星芒随律微闪，暖阳微尘轻缓浮游后优雅归位至第 0 帧几何态。首屏加载时仅展示占据 >= 84% 视觉焦点的实时 60fps 中世纪黑胶舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：播客主理人、音频制作工作室、独立电台品牌、黑胶再版厂牌、温润编辑风设计机构以及打造复古质感片头的视频创作者。
- 目标：在 `t = 0.00s` 首帧即刻呈现极富触感的 60fps 中世纪现代黑胶旋转与原子星芒封套品牌片头，支持 `window.__vfSeek(t)` 确定性寻帧、丝滑拉丝黄铜唱臂落针编排、动态唱片沟槽高光、手势触发温暖模拟黑胶和弦 Web Audio 开关、实时标题与压片规格编辑、3 套典藏中世纪配色、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：黄金年代中世纪高保真温度——织纹亚麻奶白、擦油胡桃木、拉丝古董黄铜、芥末赭黄原子星芒与笃定利落的焦橙平面印刷工艺。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径干净部署为静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/fraunces/500.css`、`600.css`、`700.css`、`800.css`、`600-italic.css`；`@fontsource/dm-sans/400.css`、`500.css`、`600.css`、`700.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义展示体、无衬线与等宽字体令牌。绘制 Canvas 2D 唱片封套排版前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧精准对齐。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/vinyl.ts`、`src/engine/easing.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/linenBackdropLayer.ts`、`src/engine/layers/recordSleeveLayer.ts`、`src/engine/layers/turntablePlatterLayer.ts`、`src/engine/layers/tonearmLayer.ts`、`src/engine/layers/soundWavesLayer.ts`、`src/audio/vinylChordSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/VinylStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderVinylFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.2)` 驱动（432 帧 = 7.2s 60fps 无缝循环，支持 0.5x–2.0x 变速），黑胶盘面在 7.2s 循环内精确完成整数圈旋转（4 整圈 = 33.33 RPM 观感），同心高光平滑掠过 48 道程序化微纹沟槽，S 形拉丝黄铜唱臂顺滑落入音轨并无痕回抬，细腻声波弧与浮尘通过 `window.__vfSeek(t)` 100% 周期可复现。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.2` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[SIDE_LABEL]、[TITLE_MAIN]、[CATALOG_CODE]）、3 套中世纪音频预设（`Side A · Golden Groove`、`Side B · Walnut Lounge`、`LP 04 · Brass & Tape`）、3 套典藏中世纪配色（默认 Linen & Walnut `#F6F1E5`、Palm Springs Teal `#F2EFE6`、Studio Terracotta `#F4ECE1`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 印于黑胶中心盘标与封套底栏的虚构高保真厂牌或播客名（默认：「日晷高保真」）。展示于芥末黄 LP 中心标并用作导出 WebM/PNG 文件名前缀的简短虚构音频厂牌名。
- [SIDE_LABEL] — 与中世纪主标题搭配的简短唱片面次标签（默认：「A 面」）。精炼大写面次或期号标识，如 `SIDE A`、`SIDE B` 或 `EP. 01`（不含公历年份）。
- [TITLE_MAIN] — 印于原子星芒唱片封套上的醒目中世纪展示主标（默认：「金色律动」）。2 至 3 个利落大气的展示词汇，以极具表现力的 `Fraunces` 字体渲染于旋转黑胶盘旁。
- [CATALOG_CODE] — 封套下缘宽字距高保真压片规格说明（默认：「立体声 · 33⅓ 转 · 密纹长放」）。地道复古音频保真规格文字（严禁包含公历日期或发行年份）。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mid-century-vinyl-spin-intro（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有主标、面次标签、厂牌名与规格文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 亚麻奶白底纸 `#F6F1E5` — 全出血 100dvh 温润典藏亚麻织纹舞台背景，环抱唱机与唱片封套
- 胡桃木底座棕 `#5C3D2E` — 擦油实木唱机底座、利落中世纪封套边框线与主要印墨
- 芥末赭黄金 `#D99B26` — 旋转中的 LP 中心圆标、八角原子星芒几何纹饰与声波涟漪弧
- 焦橙印刷红 `#D45B2A` — 中世纪封套几何色块、唱针落槽指示灯与悬浮胶囊激活高亮
- 深焙黑胶墨 `#211713` — 高光微纹黑胶 LP 盘体、醒目封套主标文字与深沉明暗对比
- 拉丝黄铜盘 `#C8A04A` — 精工拉丝金属转盘斜边、S 形唱臂管体与中心主轴帽
- 鳄梨工作室绿 `#6B7F4E` — 唱片封套克制复古几何徽点与代码抽屉复制成功勾选色

### 字体
- 醒目中世纪封套主标（`GOLDEN GROOVE`）与编辑体序号：Fraunces (OFL)，字重 500/600/700/800
- 面次徽标（`SIDE A`）、唱片中心标、控制弹层与胶囊按钮：DM Sans (OFL)，字重 400/500/600/700
- 压片规格参数、时间码与代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 亚麻奶白（`#F6F1E5`）舞台，零页面滚动与零常驻顶栏、侧栏或页脚。1440x900 桌面端居中呈现占据约 84% 视觉焦点的中世纪双联主角构图：左侧为温润圆角胡桃木唱机底座（约 `480px x 480px`），内嵌精工拉丝黄铜转盘环、旋转中的 `430px` 微纹黑胶 LP、带中心轴孔的芥末赭黄圆标以及固定于底座右上角的雕塑感 S 形黄铜唱臂；右侧清晰并置（约 `540px x 480px`，留出 `36px` 雅致间距或 `24px` 层次叠压）厚磅中世纪原子星芒唱片封套，饰以利落焦橙与芥末黄几何弧面、三枚精致八角原子星芒、醒目焦橙 `SIDE A` 胶囊标签、宏伟 `Fraunces 700/800` 主标 `GOLDEN GROOVE`（60px–68px）、细腻水平胡桃木细线与宽字距 `STEREO · 33⅓ RPM · LONG PLAY` 压片徽标。9:16 与 390x844 竖屏移动端自然转为上下堆叠——上方为清晰原子星芒封套主标卡，下方为旋转胡桃木黄铜黑胶唱盘，宽占约 90% 视口并在紧凑折叠胶囊上方预留 `>= 72px` 安全净空且零文字遮挡。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：唱机胡桃木底座 `18px` 柔滑倒角；原子星芒唱片封套 `8px` 挺括卡纸角；右下角悬浮操作胶囊 `999px` 全胶囊圆角；亚麻奶白控制/导出弹层 `14px` 温润圆角；输入框、预设按钮与配色色块 `8px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.2 秒无缝循环（432 帧，支持 0.5x–2.0x 变速），经由 `renderVinylFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保黑胶旋转角度、沟槽高光流转、唱臂落针姿态与星芒闪烁 100% 像素级可复现。
- 动效：关键第 0 帧即刻饱满呈现（0.00s–1.20s）：绝不允许开场为空白奶白舞台、隐藏封套或静止唱片！在 `t = 0.00s` 首帧，微纹黑胶 LP 即已在拉丝黄铜转盘上以恒定角速度顺滑旋转并泛起流动高光，印有醒目 `SIDE A · GOLDEN GROOVE` 的原子星芒唱片封套清晰完整呈现，拉丝黄铜唱臂已悬停于外圈导槽边缘待落。
- 动效：丝滑唱臂落针与音轨啮合（0.00s–1.40s）：开篇 1.40 秒内，S 形拉丝黄铜唱臂以三次缓入缓出优雅内旋 14 度（伴随唱头投影轻柔压实），稳稳落入黑胶外圈音轨，同时转盘侧缘焦橙 `PLAYING · 33⅓` 频闪点温暖亮起。
- 动效：金色律动声波脉动与原子星芒微闪（1.40s–5.80s）：黑胶 LP 在 7.2s 内精确顺滑转满 4 整圈以保证芥末黄中心圆标无痕回环，唱针针尖向外轻轻荡出半透明芥末赭黄与焦橙声波弧，封套上的原子星芒以相位错落的 12 度旋转微光呼吸，细腻暖阳浮尘缓缓飘过亚麻光场。
- 动效：优雅回臂抬升与无痕回环（5.80s–7.20s）：5.80s 至 7.20s 间，唱臂轻柔回旋 14 度恢复至与 `t = 0.00s` 完全一致的外缘待机姿态，而黑胶盘面始终不停转，实现无痕接续第 0 帧。点击舞台触发一次即时落针律动并轮换 3 套中世纪音频预设，空格键切换播放/暂停。遵循 `prefers-reduced-motion: reduce` 时确定性静停于 `t = 2.40s`（黑胶高光饱满、唱臂稳落音轨、封套主标锐利），同时实时编辑、拖轨与导出保持可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 中世纪现代高保真画面：织纹亚麻奶白纸肌理（`#F6F1E5`）、程序化木纹擦油胡桃木唱机底座（`#5C3D2E`）、带细微频闪刻度的拉丝黄铜转盘环、带双叶各向异性旋转高光与芥末黄圆标（`#D99B26`）的 48 纹黑胶 LP、带配重块与唱头投影的雕塑感 S 形黄铜唱臂，以及焦橙（`#D45B2A`）与鳄梨绿（`#6B7F4E`）几何色块的原子星芒唱片封套。零外部专辑图或真实唱机品牌标识。

## 页面与区块
### 中世纪黑胶旋转片头动效 (`index.html`)
1. **全出血亚麻奶白 60fps 黑胶旋转与封套舞台** — 视口在 100dvh 下直接展开为全出血亚麻奶白工作室舞台（`#F6F1E5`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与上下洁净排布的 390x844 竖屏移动端均居中占据 >= 84% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderVinylFrame(ctx, w, h, elapsedSec, config)`：（1）`linenBackdropLayer.ts` 绘制温润典藏亚麻奶白（`#F6F1E5`）细腻织纹与柔和画廊漫射光（Alpha 导出模式自动隐藏以导出纯 `alpha=0` 透明前景）；（2）`turntablePlatterLayer.ts` 刻画圆角擦油胡桃木底座（`#5C3D2E`）横向木纹、内凹铝质频闪点、拉丝黄铜转盘外圈（`#C8A04A`），以及在双叶锥形高光下匀速旋转的 48 纹深焙黑胶 LP（`#211713`）与印有 [BRAND] 与 [SIDE_LABEL] 的芥末赭黄（`#D99B26`）旋转中心圆标；（3）`tonearmLayer.ts` 绘制云台转轴座、拉丝黄铜配重锤、S 形唱臂杆与随高度动态变化盘面投影的倾斜唱头，丝滑完成确定性落针与回臂；（4）`recordSleeveLayer.ts` 于转盘一侧（移动端位于上方）绘制厚磅中世纪唱片封套，组合焦橙（`#D45B2A`）几何半圆、芥末赭黄八角原子星芒、胡桃木线框、醒目 `Fraunces` 展示主标 `[SIDE_LABEL] · [TITLE_MAIN]`（默认 `SIDE A · GOLDEN GROOVE`）、克制鳄梨绿点缀以及宽字距 [CATALOG_CODE] 压片徽标，全程零公历年份；（5）`soundWavesLayer.ts` 自已落针尖释放雅致半透明金色声波弧并点缀缓缓飘浮的暖阳微尘。点击舞台循环切换 3 套中世纪音频预设，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 亚麻奶白（`#F6F1E5`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 占据 >= 84% 视觉焦点，1440x900 桌面端双联并排（胡桃木唱盘 + 原子星芒封套），390x844 竖屏移动端利落上下堆叠（放大清晰标题，紧凑悬浮胶囊上方预留 `>= 72px` 安全净空）且零页面滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.2s 黑胶 LP 旋转、拉丝黄铜唱臂落针、旋转沟槽高光与原子星芒微闪循环，第 0 帧即鲜明转动呈现，支持点击轮换预设与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态暖亚麻磨砂胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯粹呈现中世纪黑胶画面，同时实时访客保持即时掌控。采用温润半透明亚麻胡桃玻璃材质（`rgba(246,241,229,0.92)`、`backdrop-blur-xl`、`1px rgba(92,61,46,0.16)` 细描边、深焙墨 `#211713` 图标文字），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Web Audio 温暖模拟黑胶和弦与落针暖噪开关，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮黑胶与封套控制弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以焦橙印刷红（`#D45B2A`）配暖奶白文字高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：140ms 干脆卡位按压回弹（`scale 0.97`）配暖焦橙聚焦环。
3. **按需中世纪黑胶、配色与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开暖亚麻磨砂玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明背景便于视频合成）；（2）中世纪唱片预设——3 枚一键切换按钮（`Side A · Golden Groove`、`Side B · Walnut Lounge`、`LP 04 · Brass & Tape`）；（3）自定义封套与盘标编辑器——实时修改 [SIDE_LABEL]、[TITLE_MAIN]、[BRAND] 与 [CATALOG_CODE] 并瞬间重绘于 60fps 画布；（4）中世纪配色方案——3 套典藏复古色板（默认 Linen & Walnut `#F6F1E5`、Palm Springs Teal `#F2EFE6`、Studio Terracotta `#F4ECE1`）；（5）播放与旋转控制——确定性时间轴拖轨滑块（0.00s–7.20s，实时显示如 `F144 / 432` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及沟槽高光强度滑块（0.5x–1.5x）；（6）手势触发 Web Audio 黑胶和弦开关（「Vinyl Chord SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成低通滤波复古电钢大九和弦与细微唱针暖噪并与唱臂落槽瞬间精准同步（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.2s 432 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 暖亚麻玻璃面板（`bg-[#FBF8F1]/96 backdrop-blur-2xl border border-[#5C3D2E]/16 rounded-2xl p-4 shadow-2xl text-[#211713]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 柔顺展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出深胡桃浓缩棕代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [SIDE_LABEL]、[TITLE_MAIN]、[BRAND]、[CATALOG_CODE]、中世纪色板、沟槽高光强度、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 中世纪旋转黑胶唱盘与原子星芒封套组件，内置确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 黑胶转盘与唱臂落针模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 中世纪黑胶旋转片头，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」鳄梨工作室绿（`#6B7F4E`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#1F1612]/97 backdrop-blur-2xl border-l border-[#D99B26]/22 text-[#F6F1E5]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：230ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和暖色遮罩。

## 素材
- font：通过 `@fontsource/fraunces`、`@fontsource/dm-sans` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Fraunces（500/600/700/800 + 斜体）、DM Sans（400/500/600/700）与 JetBrains Mono（400/500）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、Disc3 与 Sparkles 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 织纹亚麻奶白肌理、擦油胡桃木纹唱机底座、拉丝黄铜转盘、带芥末黄圆标的 48 纹反光黑胶 LP、S 形黄铜唱臂与中世纪原子星芒唱片封套。零外部专辑图或硬件照片。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血亚麻奶白（#F6F1E5）100dvh 舞台必须将旋转黑胶唱机与原子星芒封套居中占据 >= 84% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.20s` 出现空白奶白画布、空白封套或静止唱片：从 `t = 0.00s` 首帧起，微纹黑胶 LP 必须已在拉丝黄铜转盘上顺滑旋转，并与展示 `SIDE A · GOLDEN GROOVE` 的原子星芒封套清晰同框。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用真实唱片厂牌、真实专辑封面、真实唱机品牌（禁止 Technics、Braun、Dieter Rams 标志、Blue Note、Verve）或高辨识度商用硬件轮廓，且严禁在任何位置显示公历日期或年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端上下排布清晰从容（悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mid-century-vinyl-spin-intro · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
