> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 杂志画册 3D 翻页动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血暖色博物馆奶油纸（`#F5F0E6`）60fps 确定性画册与建筑专著 3D 翻页动效模块，面向虚构艺术出版机构 [BRAND]（「素理印社」）。在 `t = 0.00s` 首帧，一本触感细腻的精装亚麻画册对页即已居中平展于画廊展台之上，柔和桌面投影、立体书脊中缝阴影、高对比经典 `Cormorant Garamond` 衬线主标题（[SPREAD_ONE]，默认 `ISSUE 01 · FORM`）、克制编排的注释栏以及极简几何建筑版画均已锐利呈现、构图均衡——绝非空白桌面、合拢封面或模糊过渡帧。在 `window.__vfSeek(t)` 驱动的 7.8 秒确定性无缝循环中，右侧书页以逼真的 3D 透视弧度优雅掀起并跨越书脊向左翻折，伴随立体纸面弯折光影、折脊高光与书脊投射阴影，依次丝滑呈现三组策展对页（`ISSUE 01 · FORM`、`ISSUE 02 · LIGHT`、`ISSUE 03 · CRAFT`）并无痕回归首对页。首屏加载时仅展示居中占据 >= 82% 视觉焦点的实时 60fps 杂志翻页舞台与右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 `<= 40px`）；控制/导出弹层与右侧滑出的 React/Motion、GSAP、Plain HTML 代码抽屉均严格按需展开。

- 受众：建筑事务所、奢华创意工作室、时尚 Lookbook 艺术指导、平面编辑设计师以及在影像中展现纸本美学的品牌导演。
- 目标：在 `t = 0.00s` 首帧即刻交付触感细腻、锐利清晰的 60fps 3D 透视杂志对页翻页动效，支持 `window.__vfSeek(t)` 确定性逐帧定位、逼真纸张弯折光影与三组策展对页（`ISSUE 01 · FORM`、`ISSUE 02 · LIGHT`、`ISSUE 03 · CRAFT`）、手势触发柔和翻纸拟音 Web Audio 开关、实时对页标题编辑、3 套博物馆纸感配色、离线 60fps WebM 与 2x PNG 导出，以及零外部网络请求的 React/Motion、GSAP、Plain HTML 实时同步代码标签页。
- 语气：静奢博物馆建筑专著质感——暖调典藏棉纸、从容经典衬线排版、日光洒落的几何建筑构图与舒缓真实的纸页物理翻折。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2020', outDir: 'dist' }`，确保 `dist/` 以相对路径直接部署为纯静态文件。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体（`@fontsource/cormorant-garamond/400.css`、`500.css`、`600.css`、`700.css`、`400-italic.css`、`600-italic.css`；`@fontsource/plus-jakarta-sans/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在 `src/index.css` 中通过 `@theme` 定义衬线、无衬线与等宽字体令牌。缓存离屏书页画布前显式等待 `document.fonts.ready` 并在就绪后立即重绘，确保第 0 帧经典衬线字形锐利清晰。
  - 将项目划分为清晰模块化的 TypeScript/TSX 源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/magazine.ts`、`src/engine/easing.ts`、`src/engine/spreadPainter.ts`、`src/engine/pageFlip3d.ts`、`src/engine/canvasRenderer.ts`、`src/engine/layers/museumBackdropLayer.ts`、`src/engine/layers/bookCoverLayer.ts`、`src/audio/paperTurnSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/MagazineStage.tsx`、`src/components/FloatingActionCapsule.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 实现纯确定性时间引擎 `renderMagazineFrame(ctx, width, height, elapsedSec, config)`，严格由流逝秒数 `t in [0, 7.8)` 驱动（468 帧 = 7.8s 60fps 无缝循环，支持 0.5x–2.0x 变速）：通过 `spreadPainter.ts` 将每组对页的左右页预渲染至高 DPI 离屏画布，并在 `pageFlip3d.ts` 中将翻动中的右页细分为 32 条弯曲竖向网格带进行 3D 透视投影，完整模拟纸页弧度抬升、折脊高光、投射于下方新揭开右页的动态背阴，以及翻越 `90deg` 后的纸背微暖着色。在 `window` 上暴露 `window.__vfSeek = (t: number) => void`、`window.__vfDuration = 7.8` 与 `window.__vfPlay = () => void`。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[SPREAD_ONE]、[SPREAD_TWO]、[SPREAD_THREE]）、3 组策展专著对页规格（几何建筑版画：FORM 的庭院拱廊、LIGHT 的天光穹顶中庭、CRAFT 的木石榫卯静物）、3 套博物馆画册纸感配色（默认 Museum Cream `#F5F0E6`、Warm Travertine `#EFE8DA`、Archival Linen `#F7F4EE`）、画幅尺寸规格（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）与导出文件名辅助函数。

## 变量
- [BRAND] — 轻印于页眉书口处的虚构出版机构名（默认：「素理印社」）。展示于对页页眉并用作导出 WebM/PNG 文件名前缀的简短虚构画册印社名。
- [SPREAD_ONE] — 首帧即刻呈现的第一组策展对页标题（默认：「ISSUE 01 · 形制」）。第一对页的简练期号与主题词（不含公历日期或年份）。
- [SPREAD_TWO] — 首次 3D 翻页后揭晓的第二组策展对页标题（默认：「ISSUE 02 · 光影」）。第二对页的简练期号与主题词。
- [SPREAD_THREE] — 第二次 3D 翻页后揭晓的第三组策展对页标题（默认：「ISSUE 03 · 造物」）。第三对页的简练期号与主题词。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/editorial-magazine-cover-flip（默认：保留；删除此行可移除；本纯动效舞台按下方禁忌要求无页脚且视觉上不渲染署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有刊头、期号主题、图版题注与预设文案，保持相近长度、语气与结构不变；布局、配色、排版与动效严格按本文执行。
请将全部文案、预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

## 设计规范
### 配色
- 博物馆奶油展台 `#F5F0E6` — 全出血 100dvh 暖调典藏画廊桌面，环抱居中展开的建筑专著
- 典藏纯棉书页 `#FCF9F2` — 细腻无涂布哑光纸面，作为左右翻开对页的纯净基底
- 石灰岩装帧沙色 `#E4DAC8` — 精致内凹书封硬壳边缘、叠层切口纸边与柔和暗影过渡
- 黑曜石排印墨黑 `#1C1917` — 高对比经典 `Cormorant Garamond` 衬线主标、页码数字与 `1px` 排版细线
- 暖调石墨石青 `#57534E` — 从容克制的页眉栏、图版注释与细腻正文章节节选
- 陶土砖红版画色 `#B85D3B` — `ISSUE 01 · FORM` 标志性暖调建筑版画主题色与激活控件高亮色
- 日光赭石黄铜 `#C4954E` — `ISSUE 02 · LIGHT` 对角天光光束建筑版画主题色
- 苔灰胡桃木褐 `#5E6E5B` — `ISSUE 03 · CRAFT` 极简器物榫卯版画主题色与代码复制勾选确认色

### 字体
- 画册专著主标题、斜体期号与版画编号：Cormorant Garamond (OFL)，字重 400/500/600/700
- 页眉跑马、图版说明、控制弹层与胶囊按钮：Plus Jakarta Sans (OFL)，字重 400/500/600
- 对页页码、时间码与代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全出血 `100vw x 100dvh` 暖色博物馆奶油（`#F5F0E6`）画廊舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端展开的建筑专著居中占据约 78% 宽 × 74% 高，配有逼真 `12px` 亚麻精装封面边沿、左右两侧 6 层叠页切口细线、柔和桌面接触阴影与雕塑感中央书脊沟壑阴影：左页遵循瑞士编辑留白规范（顶部书口 [BRAND]、58px–68px 醒目 `Cormorant Garamond` 主题大字配斜体期号、精致 `1px` 细分割线、克制文章摘要段落、底部页码 `014`）；右页在宽裕典藏白边内框定程序化极简几何建筑版画并配图注（`PLATE I — COURTYARD PROPORTION`，页码 `015`）。9:16 与 390x844 竖屏移动端中，展开画册居中缩放至约 93% 宽度并放大高对比编辑排版字号，紧凑折叠胶囊上方预留 `>= 72px` 安全净空，令每组期号与版画清晰优雅且零横向溢出。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 `<= 40px`）。
- 圆角：亚麻书封边缘采用 `3px` 精装微圆角，翻动纸页采用 `1px` 利落书角；右下角悬浮操作胶囊采用 `999px` 全胶囊圆角；暖象牙色控制/导出弹层采用 `14px` 雅致圆角；输入框、对页跳转芯片与配色色块采用 `8px` 圆角。
- 动效：严格由流逝秒数 `t` 驱动的确定性 60fps 7.8 秒无缝循环（468 帧，支持 0.5x–2.0x 变速），经由 `renderMagazineFrame(ctx, w, h, t, config)` 纯函数计算并对外暴露 `window.__vfSeek(t)`，确保每个 3D 折角、曲面纸页高光与投射页影 100% 像素级可复现。
- 动效：关键第 0 帧即刻典雅展开（0.00s–1.10s）：绝不允许出现合拢封面、空白书页或模糊残影！在 `t = 0.00s` 首帧，展开的 `ISSUE 01 · FORM` 对页即已居中落定，经典 `Cormorant Garamond` 衬线字体与陶土拱廊几何建筑版画锐利清晰，书脊谷影层次分明，并伴随极轻柔的右下纸角微翘预告。
- 动效：第 1 次翻页——`ISSUE 01 · FORM` 至 `ISSUE 02 · LIGHT`（1.10s–2.60s）：右页在 1.50 秒内（缓入缓出编辑曲线）柔和掀起并沿 3D 弧线跨越中脊翻向左侧，通过 32 条竖向网格带呈现透视拱起、折脊日光高光、扫过下方 `ISSUE 02 · LIGHT` 金色中庭版画的柔暗页影，以及翻面后承接 `ISSUE 02` 左页文字的温润纸背色阶，并于 `t = 2.60s` 利落落平。
- 动效：第 2 段静赏与第 2 次翻页——`ISSUE 02 · LIGHT` 至 `ISSUE 03 · CRAFT`（2.60s–5.20s）：2.60s–3.70s 停驻静赏 `ISSUE 02 · LIGHT`（确保中段截帧落在极度清晰的静展对页），随后以 1.50 秒优雅 3D 翻页（3.70s–5.20s）揭晓 `ISSUE 03 · CRAFT` 的苔灰木石榫卯几何版画。
- 动效：第 3 段静赏与无痕回归翻页（5.20s–7.80s）：5.20s–6.30s 静赏 `ISSUE 03 · CRAFT`，随后以 1.50 秒最终 3D 翻页（6.30s–7.80s）无痕回到 `ISSUE 01 · FORM`，使 `t = 7.80s` 与 `t = 0.00s` 完全吻合。点击画册左右半区可确定性跳转上/下一期，空格键切换播放/暂停。遵循 `prefers-reduced-motion: reduce` 时静停于 `t = 0.00s`（极锐利展开的 `ISSUE 01 · FORM` 对页），同时切换、编辑、拖轨与导出完全可用。
- 视觉风格：100% 程序化高 DPI HTML5 Canvas 2D 暖色博物馆奶油（`#F5F0E6`）画廊对页：亚麻精装封面边、多页叠层书口切线、细腻棉纸纹理、3 幅原创极简几何建筑版画（FORM 陶土庭院拱廊、LIGHT 日光赭石天窗中庭、CRAFT 苔灰杉木榫卯静物）、32 条曲面 3D 透视翻页着影与动态书脊折光。零外部照片或真实杂志商标。

## 页面与区块
### 杂志画册 3D 翻页动效 (`index.html`)
1. **全出血博物馆奶油 60fps 3D 杂志对页舞台** — 视口在 100dvh 下直接展开为全出血暖色博物馆奶油画廊舞台（`#F5F0E6`），首屏绝无常驻顶栏、绝无常驻侧栏、绝无重型底部时间轴，也无页面页脚。在 1440x900 桌面端与适配的 390x844 竖屏移动端均居中占据 >= 82% 视觉焦点，运行由 `window.__vfSeek(t)` 驱动的确定性 60fps HTML5 Canvas 2D 引擎 `renderMagazineFrame(ctx, w, h, elapsedSec, config)`：（1）`museumBackdropLayer.ts` 绘制暖色博物馆奶油（`#F5F0E6`）建筑阅览桌面，辅以极细腻程序化典藏纸纤维与柔和定向自然光衰减（Alpha 导出模式自动隐藏以供透明合成）；（2）`bookCoverLayer.ts` 刻画精致亚麻封皮包边、左右两侧叠层切口纸纹、柔和桌面接触阴影以及雕塑感中央书脊沟壑；（3）`spreadPainter.ts` 为全部 3 组策展对页绘制高 DPI 锐利左右书页——[SPREAD_ONE]（`ISSUE 01 · FORM` 配陶土庭院拱廊版画）、[SPREAD_TWO]（`ISSUE 02 · LIGHT` 配日光天窗中庭版画）与 [SPREAD_THREE]（`ISSUE 03 · CRAFT` 配苔灰木石榫卯版画）——每组均呈现考究的 `Cormorant Garamond` 衬线主标、[BRAND] 页眉、极细分割线、凝练建筑随笔与对页页码（`014 / 015`、`028 / 029`、`042 / 043`），严格零出现公历年份；（4）`pageFlip3d.ts` 执行平滑确定性 32 条曲面 3D 透视翻页，细腻渲染纸页弧形拱升、折脊高光带、扫过下方揭露书页的立体阴影以及翻面纸背渐层。点击书页直接推进至下一组翻页，空格键切换播放/暂停。
   布局：固定 `100vw x 100dvh` 暖色博物馆奶油（`#F5F0E6`）容器（`overflow-hidden`），居中承载 DPR 缩放 HTML5 Canvas 占据 >= 82% 视觉焦点，1440x900 桌面端与 390x844 竖屏移动端（清晰放大排版比例、紧凑悬浮胶囊上方预留 `>= 72px` 安全净空）全程零滚动。
   动效：加载即自动播放由 `window.__vfSeek(t)` 控制的 60fps 确定性 7.8s 三对页 3D 透视杂志翻页循环，第 0 帧即优雅展开 `ISSUE 01 · FORM` 且丝滑折光，支持点击翻页与空格键播放/暂停。
2. **右下角折叠悬浮微型操作胶囊** — 首屏加载时唯一可见的常驻 UI 控件，是固定于右下角的一枚极简折叠态暖象牙磨砂胶囊（高度 36px–40px，严格 `<= 40px`），外层固定包裹节点带有 `data-vf-stage-chrome` 属性以便自动缩略图与悬停视频纯粹展示杂志对页，同时实时访客保持即时掌控。采用温润半透明石象牙玻璃材质（`rgba(252,249,242,0.92)`、`backdrop-blur-xl`、`1px rgba(28,25,23,0.12)` 细描边、深墨色 `#1C1917` 图标文字），内置 5 枚 Lucide 控件（sm+ 桌面端图标 + 短标签，`< 480px` 移动端纯图标紧凑排布宽度 `<= 210px`）：（1）Play / Pause 播放暂停（`Space` 快捷键）；（2）Audio Mute / Unmute 音效开关（手势触发的程序化 Web Audio 柔和翻纸拟音开关，配 `Volume2`/`VolumeX` 指示）；（3）Controls 控制（切换悬浮对页与时间轴弹层）；（4）Export 导出（直达画幅/Alpha 与 60fps WebM / 2x PNG 导出区）；（5）Code 代码（滑出右侧多引擎代码抽屉）。激活按钮以黑曜石排印墨黑（`#1C1917`）配暖奶油字色高亮。页面任意位置严格零出现 `VibeFather` 或 `Template by VibeFather` 字样。
   布局：`fixed bottom-4 right-4 z-30` 包裹 `data-vf-stage-chrome`，`inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full`，高度严格 `<= 40px`，390x844 移动端紧凑纯图标布局且零横向溢出。
   动效：140ms 清脆卡位按压回弹（`scale 0.97`）配柔和暖调细影过渡。
3. **按需杂志对页、纸感配色与导出弹层** — 初始加载严格关闭。点击 Controls 或 Export 在右下角胶囊上方展开暖典藏象牙玻璃弹层（`w-[360px] max-w-[calc(100vw-24px)]`、`max-h-[min(80dvh,640px)]` 内部纵向滚动，支持关闭键、外部点击或 `Esc` 关闭，整体包裹于 `data-vf-stage-chrome` 内）。包含：（1）画幅切换器——`16:9`（1920x1080）、`9:16`（1080x1920）、`1:1`（1080x1080）与 `Alpha`（1920x1080 透明展台便于后期合成）；（2）对页快捷跳转——3 枚触感芯片（`01 · FORM`、`02 · LIGHT`、`03 · CRAFT`）经由 `window.__vfSeek` 精准定位至对应静展或翻页亮点帧；（3）实时刊头与期号编辑器——实时修改 [BRAND]、[SPREAD_ONE]、[SPREAD_TWO] 与 [SPREAD_THREE] 并瞬间重绘于 60fps 画布；（4）博物馆纸感配色——3 套典藏暖纸基调（默认 Museum Cream `#F5F0E6`、Warm Travertine `#EFE8DA`、Archival Linen `#F7F4EE`）；（5）播放与纸页卷曲控制——确定性时间轴拖轨滑块（0.00s–7.80s，实时显示如 `F156 / 468` 帧号，直连 `window.__vfSeek`）、倍速滑块（0.5x–2.0x）以及纸页卷曲深度滑块（0.6x–1.4x）；（6）手势触发 Web Audio 翻纸拟音开关（「Paper Turn SFX: Off / On」），严格在用户点击后初始化 `AudioContext`，纯代码合成带通滤波典藏纸张沙沙声与轻盈落页声并精准同步每次 3D 翻页（零外部音频文件，暂停自动静音）；（7）真实浏览器离线导出——主按钮「Export 60fps WebM」（离屏 `HTMLCanvasElement` + `captureStream(60)` + `MediaRecorder` VP9/VP8 渲染完整 7.8s 468 帧循环，带进度条并按 [BRAND] 自动下载 `.webm`）与「Export 2x PNG」（2 倍分辨率捕获当前确定性帧，Alpha 模式下保留 `alpha=0` 真透明）。
   布局：`fixed bottom-16 right-4 z-40` 暖典藏玻璃面板（`bg-[#FCF9F2]/96 backdrop-blur-2xl border border-[#1C1917]/14 rounded-2xl p-4 shadow-2xl text-[#1C1917]`），包裹于 `data-vf-stage-chrome` 内，触控热区 >= 36px。
   动效：以右下角为原点，200ms `cubic-bezier(0.22, 1, 0.36, 1)` 优雅展开。
4. **按需多引擎右侧滑出代码抽屉** — 初始加载严格关闭。点击右下角胶囊中的 Code 按钮，自右侧滑出暖炭墨色代码抽屉（`w-[520px] max-w-[100vw]`、`z-40`，支持关闭键、遮罩点击或 `Esc` 关闭，标注 `data-vf-stage-chrome`），提供三个与当前 [BRAND]、[SPREAD_ONE]、[SPREAD_TWO]、[SPREAD_THREE]、博物馆配色、卷曲深度、倍速与画幅实时同步的一键复制标签页：（1）`React / Motion`——模块化 React + `motion/react` + Canvas 2D 3D 透视杂志翻页组件，内置确定性时间属性；（2）`GSAP`——绑定 `window.__vfSeek(t)` 的确定性 GSAP 时间轴 + Canvas 2D 杂志对页翻转模块，采用本地 ES 模块导入（零外部 CDN 链接）；（3）`Plain HTML`——完全自包含的单文件原生 HTML + CSS + Canvas 2D 杂志翻页动效，内置确定性寻帧引擎且零外部脚本或 CDN URL。采用清晰 JetBrains Mono 等宽排版并配「Copy Code」→「Copied」苔灰胡桃木褐（`#5E6E5B`）勾选确认。
   布局：`fixed inset-y-0 right-0 z-40 flex flex-col bg-[#1A1715]/97 backdrop-blur-2xl border-l border-[#E4DAC8]/18 text-[#F5F0E6]`，配备吸顶标签栏与独立滚动 JetBrains Mono 代码视口。
   动效：230ms `cubic-bezier(0.22, 1, 0.36, 1)` 水平滑入并叠加柔和暖色遮罩。

## 素材
- font：通过 `@fontsource/cormorant-garamond`、`@fontsource/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Cormorant Garamond（400/500/600/700 + 斜体）、Plus Jakarta Sans（400/500/600）与 JetBrains Mono（400/500）。零外部字体 CDN 链接。
- icon：安装 `lucide-react`（ISC）用于悬浮胶囊、控制弹层与代码抽屉中的 Play、Pause、Volume2、VolumeX、SlidersHorizontal、Download、Code2、Copy、Check、X、BookOpen 与 Layers 图标。
- image：100% 程序化高 DPI HTML5 Canvas 2D 博物馆奶油画册对页，含典藏棉纸颗粒、3 幅极简几何建筑版画、书脊阴影与 32 条曲面 3D 透视翻页效果。零外部照片或真实杂志标志。
- video：100% 客户端离线导出，通过离屏 `HTMLCanvasElement`、`captureStream(60)` 与 `MediaRecorder`（VP9/VP8 WebM）及 2x PNG `toBlob()` 在浏览器本地生成并下载。

## 禁忌事项
- 首屏加载时绝不允许出现常驻顶部标题栏、常驻侧栏、常驻重型底部时间轴或页面页脚；全出血暖色博物馆奶油（#F5F0E6）100dvh 舞台必须将展开的杂志对页居中占据 >= 82% 视觉焦点，且仅保留右下角一枚带 `data-vf-stage-chrome` 属性的折叠态悬浮胶囊（高度 <= 40px）。
- 严禁在 `t = 0.00s–1.10s` 出现空白展台、合拢封面或模糊文字：在 `t = 0.00s` 首帧，展开的 `ISSUE 01 · FORM` 对页、经典衬线主标及其清晰几何建筑版画必须已完整居中且锐利可读。
- 界面、悬浮胶囊、画布、弹层与可复制代码片段中严格零出现 `VibeFather` 或 `Template by VibeFather` 字符串（本纯动效舞台视觉上省略 [CREDIT]），且任何位置禁止出现 `Vibe Motion` 措辞。
- 严禁使用真实杂志刊头、出版社品牌或受版权保护摄影（如 Kinfolk、Cereal、Monocle、Wallpaper*、Vogue、Architectural Digest），且严禁在任何位置显示公历日期或出版年份。
- 禁止任何后端接口、远程 API 端点、统计脚本或运行时外部 HTTP 请求。
- 严禁在 `index.html`、TypeScript 源码或可复制的 `React / Motion`、`GSAP`、`Plain HTML` 代码标签页中出现任何外部 CDN URL（禁止 fonts.googleapis、fonts.gstatic、unpkg、jsdelivr 或 cdnjs 链接）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；交互操作仅使用 `<button>` 元素或 `href='#'`。
- 生产构建禁用 Source Map（在 `vite.config.ts` 中配置 `build.sourcemap: false`），并保持 `dist/` 体积远低于 20 MB。
- 严禁在首屏加载时自动播放 Web Audio；必须在用户显式点击音频静音/开启按钮后才初始化 `AudioContext`，且禁止加载外部 `.mp3`/`.wav` 文件。
- 严禁结合 `clip-path: inset(...)` 与 `IntersectionObserver` 隐藏元素；确保 1440x900 桌面端与 390x844 竖屏移动端均零控制台报错、移动端对页排版清晰优雅（悬浮胶囊上方预留 `>= 72px` 安全净空）且零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-magazine-cover-flip · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
