> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 光学玻璃视口弹簧滚动动效舞台

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 占位变量，其余设计、交互与工程约束保持不变。

## 简介
为 [BRAND] 打造的极简纯舞台 60fps 原子动效模块，铺满深邃曜石黑（#040507）100dvh 全屏画布。画布正中央悬浮一块无边框圆角抽象光学玻璃移动/平板卡片视口（严格杜绝任何商用手机刘海、灵动岛胶囊、镜头凸起或硬件轮廓），以确定性 60fps 弹簧阻尼节奏丝滑滚过三张原创产品亮点卡片（[CARD_1_TITLE]、[CARD_2_TITLE]、[CARD_3_TITLE]），叠加微视差内层景深、焦点卡片微幅放大聚焦以及掠过玻璃平面的对角镜面扫光，并配以利落悬浮的舞台标题（[STAGE_TITLE]）。底层由纯确定性 `t in [0, 1]` HTML5 Canvas 2D 渲染器驱动，首屏仅在右下角停靠一枚默认折叠的半透明暗色玻璃胶囊（高度 <= 40px），展开后可呼出毛玻璃「控制 / 导出」浮层（支持 16:9、9:16、1:1、Alpha 透明通道、视口形态切换、实时文案/配色/速度编辑、手势触发 Web Audio 音效、离线 60fps WebM 视频与 2x PNG 导出），以及右侧滑出式代码抽屉，提供零 CDN 的一键复制选项卡：HTML+GSAP (HyperFrames)、Remotion TSX 与 React Motion。

- 目标受众：制作暗黑模式功能发布短片、SaaS 交互演示片段及精致界面动效贴片的产品设计师、独立软件创始人、开发者工具市场团队与视频制作人。
- 核心目标：首屏以纯粹的曜石黑（#040507）干净填满 100dvh，并让无边框光学玻璃视口弹簧滚动动效居中占据 75% 以上画面自动循环播放；同时将实时文案/配色定制、离线 60fps WebM 与 2x PNG 导出及零 CDN 代码片段全部收纳在右下角一枚默认折叠的极简半透明胶囊（<= 40px）中。
- 风格基调：精密曜石光学质感、雕塑感玻璃奢华细节、富有触感的弹簧编排，零冗余界面干扰。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态产物至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中使用 Vite 6 搭配 `@vitejs/plugin-react` 与 `@tailwindcss/vite`，配置 `base: './'` 以及 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重（`@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并等待 `document.fonts.ready` 以保证首帧 Canvas 2D 字体清晰渲染。
  - 将项目组织为 17 个清晰模块化的 TypeScript 文件：`index.html`、`vite.config.ts`、`src/main.tsx`、`src/index.css`、`src/types.ts`、`src/content.ts`、`src/engine/math.ts`、`src/engine/viewportScene.ts`、`src/engine/renderer.ts`、`src/engine/exporter.ts`、`src/engine/audio.ts`、`src/engine/codegen.ts`、`src/components/MotionCanvas.tsx`、`src/components/FloatingPill.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx` 以及 `src/App.tsx`。
  - 确保 `src/engine/renderer.ts` 中的 `renderFrame(ctx, width, height, t, state)` 为基于归一化相位 `t in [0, 1]` 的纯确定性函数，保证 60fps 实时动画、手动拖拽进度、离线 60fps WebM 循环录制与 2x PNG 静帧导出帧级精确且像素完全一致。
  - 将全部默认亮点卡片数据、遥测折线序列、界面文案及暗色光学强调配色预设集中管理在 `src/content.ts` 中。

## 变量
- [BRAND] — 产品或工作室名称（默认：「奥瑞脉冲」）。用于页面 `<title>`、玻璃视口顶部微标、导出文件名以及生成代码中的注释。
- [STAGE_TITLE] — 展示主标题（默认：「实时精密光学遥测」）。精致排布于悬浮光学玻璃视口一侧或上方的精炼标题。
- [CARD_1_TITLE] — 亮点卡片 1 标题（默认：「亚毫秒级信号路由」）。弹簧滚动玻璃视口中的第一张原创功能亮点卡片。
- [CARD_2_TITLE] — 亮点卡片 2 标题（默认：「自适应光学景深引擎」）。配以程序化微图表可视化的第二张原创功能亮点卡片。
- [CARD_3_TITLE] — 亮点卡片 3 标题（默认：「零漂移帧率合成」）。配以程序化波形遥测图的第三张原创功能亮点卡片。
- [ACCENT_PRESET] — 默认光学强调配色预设（默认：「电光青蓝」）。4 套内置暗色光学配色之一：电光青蓝（Electric Cyan）、翡翠流光（Emerald Flux）、日曜琥珀（Solar Amber）或极光紫棱（Violet Prism）。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/device-frame-scroll-showcase-motion 的小号 "Template by VibeFather" 署名链接（默认开启；删除本行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你的变量值不同，请按相同字数篇幅、语调与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
请将全部文案、素材路径与链接统一收纳在一个内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 曜石黑底 `#040507` — 全屏 100dvh 动效舞台深空背景，提供零眩光的高级暗场对比度。
- 烟熏光学玻璃 `#0C1018` — 无边框圆角视口玻璃板内表面，带有细腻的内部柔光渐变。
- 浮层卡片石板灰 `#131926` — 滚动视口内部的产品亮点卡片承托面，顶部边缘缀有锐利镜面高光。
- 倒角玻璃亮边 `#273247` — 无边框玻璃板与内部亮点卡片四周的精密 1px 光学倒角描边。
- 钛白高光字 `#F8FAFC` — 主卡片标题、核心遥测读数与高对比度舞台排版墨色。
- 雾银灰 `#8A98B0` — 次级卡片说明、坐标轴刻度与克制的悬浮胶囊标签文字。
- 电光青蓝 `#38BDF8` — 主光学强调色，点亮当前聚焦卡片边框、实时遥测折线与玻璃棱边高光。
- 光谱靛蓝 `#818CF8` — 悬浮玻璃视口背后呼吸律动的次级环境体积背光与双色调渐变谐波。

### 字体排版
- 视口特性标题与舞台主标题：Plus Jakarta Sans (OFL)，字重 500/600/700
- 卡片正文与悬浮玻璃界面：Inter (OFL)，字重 400/500/600
- 实时遥测数值、时间码与代码：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全屏 100dvh 曜石黑舞台且零常驻边框工具栏。居中的无边框光学玻璃视口板与细腻环境光晕占据舞台面积的 75% 至 86%，四周留出均衡的深暗呼吸空间；内部亮点卡片采用 18px 内边距与 14px 垂直节律。右下角悬浮控制胶囊距视口边缘内缩 16px。
- 圆角：无边框光学玻璃板采用 30px 连续顺滑大圆角（严格无厚重硬件边框与屏幕开孔），内部亮点卡片采用 18px 圆角，右下角折叠态悬浮控制胶囊采用 9999px 全圆角，暗色毛玻璃控制/导出浮层外框采用 20px 圆角，右侧滑出式代码抽屉左侧边缘采用 16px 圆角。
- 动效：纯由归一化相位 `t in [0, 1]` 驱动的确定性 60fps 循环，默认周期 7.5 秒（支持 0.5x、1x、1.5x、2x 变速倍率），平滑流转 3 个独立焦点停驻段，确保 `t = 1.0` 无缝衔接回到 `t = 0.0` 且零视觉跳变。
- 动效：丝滑分段弹簧阻尼滚动曲线：每 1/3 周期执行一组精调欠阻尼解析弹簧过渡（`zeta = 0.78`, `omega = 13.5`），在各亮点卡片间柔顺滑移，落点伴有极其克制的微幅过冲与舒缓停驻赏析窗口。
- 动效：微视差景深与焦点卡片缩放：当某张亮点卡片进入视口视觉焦点中心时，平滑缩放由 `0.94` 放大至 `1.035`，1px 边框点亮为 `#38BDF8`，内部程序化矢量图表与指标胶囊以相对于卡片本体 `1.28x` 的视差位移同步浮动，同时退场卡片柔和暗淡至 `0.56` 不透明度。
- 动效：持续光学玻璃镜面扫光：倾斜发光光带沿柔和利萨茹曲线（Lissajous curve）掠过倒角玻璃表面，同时微妙的悬浮透视倾角随滚动速度同步偏转玻璃棱边高光 `+-1.2deg`。
- 动效：遵循 `prefers-reduced-motion` 偏好：默认暂停在极具戏剧张力的中心聚焦帧（`t = 0.36`，中央卡片放大且倒角玻璃边承接 `#38BDF8` 高光），仍支持手动点击播放、时间轴拖拽与即时 WebM/PNG 导出。
- 视觉与图像：100% 在 HTML5 Canvas 2D 内由代码绘制的矢量光学图形：无边框烟熏玻璃视口板搭配精密渐变边缘光、低调凹陷极光背光（`#38BDF8` / `#818CF8`），以及搭载实时动态贝塞尔信号曲线、分层同心景深圆环与谐波脉冲柱状图的原创产品亮点卡片。严格杜绝商用手机硬件轮廓、刘海、操作系统状态栏与外部位图。

## 页面与区块
### [BRAND] — 光学玻璃视口弹簧滚动动效舞台 (`index.html`)
1. **纯黑曜石 60fps 动效舞台** — 以纯粹的 `#040507` 曜石黑（在 Alpha 模式下浏览器预览阶段衬以极其低调的暗色透明棋盘格）完整铺满 100dvh x 100vw。高 DPI HTML5 Canvas 居中占据 75% 以上视口面积，首屏自动循环播放，绝无常驻顶栏、侧边栏、底部重型时间轴或页脚。画布内精细绘制：(1) 在视口玻璃板背后轻柔呼吸的低透明度环境径向光晕（`#38BDF8` + `#818CF8`）；(2) 一块抽象无边框圆角光学玻璃视口板（可在控制浮层中切换「竖屏玻璃卡」与「宽幅平板玻璃」比例；严格禁止手机刘海、灵动岛、镜头凸起、侧边实体按键及手机系统状态栏图标），边缘由发光的 1px 倒角渐变描边勾勒；(3) 极简克制的内部玻璃顶栏，仅呈现一枚原创几何品牌徽标 + [BRAND] 字标与 3 枚极细滚动停驻进度圆点；(4) 弹簧循环滚动的 3 张产品亮点卡片堆栈（[CARD_1_TITLE] 配动态贝塞尔延迟曲线与 `'0.42 ms'` 指标胶囊，[CARD_2_TITLE] 配分层视差同心光学圆环与 `'120 Hz'` 徽章，[CARD_3_TITLE] 配动态频谱脉冲波形与 `'99.98%'` 遥测胶囊），以及和谐融入构图的极简悬浮舞台标题（[STAGE_TITLE]）；(5) 缓缓滑过整块玻璃视口表面的对角光学镜面扫光。点击画布即可即时切换播放与暂停。
   布局：固定 `100dvh` 曜石黑全屏弹性居中舞台，在 1440x900 桌面端与 390x844 移动端均实现零滚动条、零横向溢出。自动以完整 `devicePixelRatio` 清晰适配 16:9（1280x720）、9:16（720x1280）、1:1（1080x1080）与 Alpha 画幅。
   动效：60fps `requestAnimationFrame` 持续驱动确定性相位 `t in [0, 1]`，同步呈现解析弹簧停驻滚动、焦点卡片缩放、内部图表微视差、倒角棱边高光捕获以及空格键 / 画布点击播放暂停切换。
2. **右下角悬浮控制胶囊** — 停靠于视口右下角的一枚精致纤薄暗色玻璃半透明胶囊，首屏默认折叠，确保曜石黑展示舞台保持影院级纯粹。内部由细微 `#273247` 分隔线区分四个紧凑高对比控件：播放/暂停图标按钮、「控制（Controls）」按钮、「导出（Export）」按钮与「代码（Code）」按钮。仅在录制 WebM 视频循环期间呈现克制的青蓝录制填充进度。任何位置均不出现 VibeFather 文案或页脚署名。
   布局：固定定位 `bottom-4 right-4 z-30`，高度严格为 `38px`（`<= 40px`），烟熏半透明玻璃基底 `rgba(12,16,24,0.78)` 搭配 `backdrop-blur-md`、1px `rgba(255,255,255,0.12)` 细边与锐利 `#F8FAFC` 图标标签，在 390px 移动端亦不与居中玻璃视口冲突。
   动效：150ms 触感边框提亮悬停反馈、0.97 微压回弹，以及 180ms 浮层激活态平滑指示。
3. **悬浮毛玻璃控制与导出浮层** — 仅当用户点击悬浮胶囊上的「控制」或「导出」时于胶囊上方优雅展开（首屏默认收起；支持点击外部区域、关闭按钮或按 Escape 键关闭）。内含：(1) 画幅与 Alpha 透明通道切换（'16:9'、'9:16'、'1:1'、'Alpha'），清晰标示精确像素分辨率（1280x720、720x1280、1080x1080），以及视口形态切换（'Portrait Card' 竖屏玻璃卡 / 'Tablet Slab' 宽幅平板玻璃）；(2) 紧凑型确定性 `t` 进度微调滑块（0.00s 至 7.50s）与变速倍率选择器（'0.5x'、'1x'、'1.5x'、'2x'）；(3) 实时文案编辑器，支持直接修改品牌名、舞台主标题与全部 3 张亮点卡片标题并即时刷新画布；(4) 4 套暗色光学配色色板（电光青蓝 `#38BDF8`/`#818CF8`、翡翠流光 `#34D399`/`#22D3EE`、日曜琥珀 `#FBBF24`/`#F97316`、极光紫棱 `#A855F7`/`#EC4899`，默认初始化为 [ACCENT_PRESET]）以及镜面扫光开关；(5) 手势触发式 Web Audio 音效开关（默认静音，仅在用户主动开启后合成细腻的低频弹簧滚动阻尼感与晶莹焦点轻响，零外部音频文件）；(6) 真正的离线导出按钮：「导出 60fps WebM」（使用 MediaRecorder VP9/VP8 单遍确定性捕捉完整 `t: 0 -> 1` 循环，实时显示百分比进度并下载 `<brand-slug>-scroll-showcase.webm`）与「导出 2x PNG」（以当前 `t` 离屏 2x 高 DPI 渲染静帧，Alpha 模式下完整保留透明通道，下载 `<brand-slug>-scroll-showcase-2x.png`）。
   布局：固定定位 `bottom-16 right-4 z-40`，桌面端宽 `340px`，390px 移动端为 `calc(100vw - 32px)` 且最大 `340px`，最大高度 `72dvh`（必要时内部柔和滚动），采用深色烟熏毛玻璃 `rgba(12,16,24,0.92)` + `backdrop-blur-xl` + 1px `rgba(255,255,255,0.12)` 描边。
   动效：200ms `cubic-bezier(0.16, 1, 0.3, 1)` 自右下胶囊轻盈上浮淡入；「导出 60fps WebM」按钮内置实时发光青蓝进度填充条。
4. **右侧滑出式多引擎代码抽屉** — 仅当点击悬浮胶囊中的「代码」按钮时自右侧边缘滑出（首屏默认关闭）。提供三个一键复制代码选项卡，并与用户实时编辑的标题、配色方案、视口比例和倍速保持同步：(1) `HTML+GSAP (HyperFrames)` — 输出独立的 HyperFrames 兼容 HTML + ES 模块 GSAP 时间线脚本，通过本地 `'gsap'` 导入并附带确定性 `window.__hfSeek(t)` 钩子；(2) `Remotion TSX` — 输出简洁规范的 Remotion Composition 组件，结合 `useCurrentFrame`、`useVideoConfig`、`spring` 与 `interpolate` 驱动无边框光学玻璃弹簧滚动；(3) `React Motion` — 输出模块化 React + `'motion/react'` 组件。内置「复制代码」按钮与 1.8 秒「已复制」状态提示。所有代码选项卡严格禁止任何外部 CDN URL 与 VibeFather 字样。
   布局：固定定位 `inset-y-3 right-3 z-50`，桌面端宽 `460px`，390px 移动端为 `calc(100vw - 24px)`，暗曜石毛玻璃面板 `rgba(10,14,22,0.96)` 搭配 1px `#273247` 细边，内嵌 `#040507` 深色 JetBrains Mono 代码视区，点击半透明背景遮罩即可关闭。
   动效：240ms 平滑弹簧右侧滑入并伴随遮罩淡入，选项卡切换配有流动指示条。

## 素材
- font：通过 `@fontsource/plus-jakarta-sans`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管 Plus Jakarta Sans（字重 500/600/700）、Inter（字重 400/500/600）与 JetBrains Mono（字重 400/500）。严禁加载外部字体 CDN。
- icon：仅使用 `lucide-react`（ISC 协议）渲染右下角悬浮胶囊、玻璃控制浮层与代码抽屉内的极简控件图标（Play、Pause、SlidersHorizontal、Download、Code2、Volume2、VolumeX、Copy、Check、X、Smartphone、Tablet、Film、Image）。
- image：100% 在 `src/engine/viewportScene.ts` 中由代码程序化绘制并输出至 HTML5 Canvas 2D 的光学矢量图形，涵盖无边框倒角光学玻璃视口、体积背光晕、贝塞尔遥测曲线、同心景深圆环与谐波脉冲柱，零外部位图下载。

## 禁忌事项
- 严格禁止绘制任何商用手机或平板硬件轮廓：严禁出现屏幕刘海、灵动岛胶囊、前置打孔摄像头、听筒格栅、后置相机凸起、金属侧边按键、可识别的移动操作系统状态栏（信号格、电池图标、系统时钟）以及苹果或安卓底部手势横条。该视口必须是纯粹的抽象无边框圆角光学玻璃卡片。
- 严禁在首屏渲染常驻顶部工具栏、常驻右侧检查器侧边栏、常驻底部重型时间轴或页面页脚；初始视口必须呈现纯粹的曜石黑（#040507）100dvh 全屏动效舞台，仅在右下角保留一枚默认折叠且高度 <= 40px 的半透明悬浮胶囊。
- 严禁在渲染后的界面、Canvas 画面、页脚或可复制代码片段中出现任何 VibeFather 或 'Template by VibeFather' 字样（省略页脚且不在舞台内渲染 [CREDIT]）。
- 严禁在界面文案、代码注释、标题或导出片段中使用 'Vibe Motion' 短语；统一使用「动效模块（Motion Block）」或「60fps 动效（60fps Motion）」。
- 严禁在 `index.html`、TypeScript 源码或生成的 HTML+GSAP / Remotion / React Motion 代码片段中包含任何外部 CDN URL（禁止 fonts.googleapis.com、unpkg.com、cdn.jsdelivr.net、cdnjs.cloudflare.com）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；仅在确需锚点时使用 `href='#'`，所有交互控件均采用 `<button>`。
- 严禁在界面或玻璃视口卡片中出现任何公历日期、公历年份、真实公司名称或真实应用截图。
- 严禁在页面加载时自动播放 Web Audio；必须严格在用户主动点击音效取消静音开关后再通过 Web Audio API 实时合成细腻滚动触感音效，且零外部音频文件。
- 严禁输出 source map（须在 `vite.config.ts` 中设置 `build.sourcemap: false`），保持 `dist/` 远小于 20 MB，且绝不使用 `clip-path` 搭配 `IntersectionObserver` 隐藏元素。
- 零后端、零外部 API 调用、在 1440x900 桌面端与 390x844 移动端均保持零横向溢出与零控制台报错。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/device-frame-scroll-showcase-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
