> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动感双轨徽标走马灯动效舞台

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 占位变量，其余设计、交互与工程约束保持不变。

## 简介
为 [BRAND] 打造的极简纯舞台 60fps 原子动效模块，铺满纯摄影棚白（#FFFFFF）100dvh 全屏画布。画布中央呈现丝滑的双轨反向流动品牌几何徽标走马灯丝带：上轨展示原创抽象几何工作室徽标与字标（[MARQUEE_MARKS_TOP]），下轨反向流转另一组原创徽标（[MARQUEE_MARKS_BOTTOM]），上方配以克制的微排印眉标（[EYEBROW_LABEL]）；整体配备光学磨砂边缘渐隐遮罩、细腻的谐波速度倾斜曲线（velocity skew）以及掠过卡片边缘的对角镜面高光扫光。底层由确定性 `t in [0, 1]` HTML5 Canvas 2D 渲染引擎驱动，首屏仅在右下角停靠一枚默认折叠的半透明浮窗胶囊（高度 <= 40px），展开后可呼出毛玻璃「控制 / 导出」浮层（支持 16:9、9:16、1:1、Alpha 透明通道切换、实时文案/配色/速度调节、手势触发 Web Audio 音效、离线 60fps WebM 视频与 2x PNG 导出），以及右侧滑出式代码抽屉，提供零 CDN 的一键复制选项卡：HTML+GSAP (HyperFrames)、Remotion TSX 与 React Motion。

- 目标受众：需要制作首屏合作品牌丝带、产品发布预告片及透明通道动效贴片的设计工程师、动效设计师、初创团队创始人与视频创作者。
- 核心目标：首屏以纯粹的摄影棚白（#FFFFFF）干净填满 100dvh，并让 60fps 双轨动感徽标丝带居中占据 75% 以上视觉面积自动流畅循环；同时将实时参数调节、离线 60fps WebM / 2x PNG 导出及零 CDN 代码生成收纳进右下角一枚默认折叠的极简半透明胶囊内。
- 风格基调：瑞士光学极简主义、利落的建筑级比例精度、丝绒般柔顺的动能质感，零仪表盘杂讯。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态产物至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中使用 Vite 6 搭配 `@vitejs/plugin-react` 与 `@tailwindcss/vite`，配置 `base: './'` 以及 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重（`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`），并在首次 Canvas 2D 文本测量前等待 `document.fonts.ready`，确保画布排版首帧清晰无回退闪烁。
  - 将工程清晰拆分为 17 个模块化 TypeScript 文件：`index.html`、`vite.config.ts`、`src/main.tsx`、`src/index.css`、`src/types.ts`、`src/content.ts`、`src/engine/math.ts`、`src/engine/glyphs.ts`、`src/engine/renderer.ts`、`src/engine/exporter.ts`、`src/engine/audio.ts`、`src/engine/codegen.ts`、`src/components/MotionCanvas.tsx`、`src/components/FloatingPill.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx` 以及 `src/App.tsx`。
  - 确保 `src/engine/renderer.ts` 中的 `renderFrame(ctx, width, height, t, state)` 为基于归一化循环相位 `t in [0, 1]` 的纯确定性函数，使 60fps 实时预览、时间轴手动拖拽、单遍离线 60fps WebM 录制以及 2x PNG 静帧导出产出的像素完全一致。
  - 将全部可编辑文案、默认预设、配色方案定义及程序化几何徽标映射集中存放在 `src/content.ts` 中。

## 变量
- [BRAND] — 工作室或产品名称（默认：「隼翼实验室」）。用于页面 `<title>`、下载文件名以及导出代码片段注释。
- [EYEBROW_LABEL] — 丝带微排印眉标（默认：「专为高速工程团队打造」）。精致呈现于双轨走马灯上方的宽字距眉标文案。
- [MARQUEE_MARKS_TOP] — 上轨工作室名称列表，逗号分隔（默认：「北纬几何, 日晷网格, 矢流造物, 极昼工坊, 整石研造, 动量律所」）。6 个原创虚构工作室或平台名称，各自匹配独立程序化几何徽标。
- [MARQUEE_MARKS_BOTTOM] — 下轨工作室名称列表，逗号分隔（默认：「以太光学, 采石场, 模架设计, 视差引擎, 流明声学, 青苔视觉」）。6 个原创虚构工作室名称，在下轨以相反方向匀速流动。
- [ACCENT_PRESET] — 默认镜面高光配色预设（默认：「钴蓝棱镜」）。4 套内置摄影棚浅色方案之一：钴蓝棱镜（Cobalt Prism）、信号朱红（Signal Vermilion）、翡翠石英（Emerald Quartz）或黑曜极简（Obsidian Mono）。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/kinetic-marquee-logo-ribbon-motion 的小号 "Template by VibeFather" 署名链接（默认开启；删除本行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你的变量值不同，请按相同字数篇幅、语调与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
请将全部文案、素材路径与链接统一收纳在一个内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 摄影棚纯白 `#FFFFFF` — 全屏 100dvh 动效舞台底色，以及左右光学磨砂边缘渐隐遮罩的融合基准色。
- 陶瓷卡片白 `#F8FAFC` — 立体徽标走马灯胶囊底色与柔和的建筑级卡片承托面。
- 银灰细线 `#E2E8F0` — 精致的 1px 卡片描边、瑞士式安全框定位刻度线与毛玻璃胶囊分隔线。
- 精密石墨黑 `#0B0F19` — 主几何徽标墨色、走马灯品牌字标排印与胶囊激活态高对比文字色。
- 冷静板岩灰 `#64748B` — 顶部微眉标文案、次级参数读数与未激活状态图标色。
- 钴蓝棱镜 `#1D4ED8` — 主视觉强调色，用于几何徽标核心着色、激活徽章与导出主按钮高亮。
- 青光镜面闪耀 `#0EA5E9` — 掠过走马灯的对角光学高光扫光带与卡片边缘反射高光。
- 信号朱红 `#E11D48` — 瑞士暖色系备选强调预设，可在控制浮层的实时配色切换器中一键启用。

### 字体排版
- 走马灯字标与展示标签：Space Grotesk (OFL)，字重 500/600/700
- 悬浮控制面板与抽屉界面：Inter (OFL)，字重 400/500/600
- 时间码、画幅尺寸与代码抽屉：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：全屏 100dvh 视口且零外围冗余工具栏。居中动效构图占据视口宽高的 75% 至 88%，四周保留充裕的纯白呼吸留白；上下两条走马灯轨道垂直间距为 20px，徽标卡片水平间距为 24px（在 9:16 与 1:1 画幅下等比缩放）。悬浮控制胶囊锚定于视口右下角内缩 16px 处。
- 圆角：立体徽标卡片采用 16px 圆角；右下角折叠态悬浮控制胶囊与顶部微眉标胶囊采用 9999px 全圆角；毛玻璃控制/导出浮层外框采用 20px 圆角；右侧滑出式代码抽屉左侧边缘采用 16px 圆角。
- 动效：纯由归一化相位 `t in [0, 1]` 驱动的确定性 60fps 循环，默认单周期 6.0 秒（支持 0.5x、1x、1.5x、2x 变速倍率），采用严格整数倍轨道无缝衔接，确保 `t = 1.0` 与 `t = 0.0` 零跳帧闭合。
- 动效：双轨反向流转：上轨在每个完整周期内精确向左平移一个完整模块序列宽度，下轨以 0.35 相位偏移精确向右平移一个完整序列宽度，形成交错编织的流动韵律。
- 动效：谐波速度倾斜曲线：水平推进速度叠加细腻的正弦脉冲 `v(t) = 1 + 0.22 * sin(2 * PI * t)`，并将卡片水平斜切 `skewX`（-3.8deg 至 +3.8deg，与瞬时加速度成正比）与之耦合，呈现富有弹性的物理惯性而不损字标可读性。
- 动效：对角镜面高光扫光：一条 22deg 倾角的柔和发光带（`#0EA5E9` 与 `#FFFFFF` 混合光学渐变）每周期两次掠过双轨，经过时瞬间提亮卡片 1px 描边、增强几何徽标强调色饱和度，并在每个徽标上投射细腻的高光掠影。
- 动效：光学磨砂边缘渐隐遮罩：在离屏丝带合成层上使用 Canvas `destination-in` 遮罩，于左右两端各 18% 宽度区域施加多段平滑羽化渐隐，使进出视野的徽标卡片无痕融入 `#FFFFFF`（或在 Alpha 模式下平滑衰减至纯透明 alpha 0）。
- 动效：遵循 `prefers-reduced-motion` 偏好：检测到减少动态效果时自动停驻在极具美感的平衡构图帧（`t = 0.28`，镜面高光恰好照亮中央徽标），同时依然允许手动点击播放、拖拽进度条与导出。
- 视觉与图像：100% 在 HTML5 Canvas 2D 内由代码实时绘制的矢量几何图形。包含十二枚完全原创的抽象几何工作室徽标（光圈菱形、双轨道同心环、阶梯棱镜折线、剖分经纬圆盘、模块化括号绳结、三面切角六边形、同心波纹门、错位四方阵、动感丝带弧、放射指南星、倒角独石碑、双切光学透镜），具备亚像素锐度。零外部位图照片，零真实企业 Logo。

## 页面与区块
### [BRAND] — 动感双轨徽标走马灯动效舞台 (`index.html`)
1. **纯白全屏 60fps 动效舞台** — 以纯粹的 `#FFFFFF`（在 Alpha 模式下浏览器预览阶段衬以极其克制的光学透明棋盘格）完整铺满 100dvh x 100vw。高 DPI HTML5 Canvas 居中占据 75% 以上视口面积，首屏加载即自动流畅循环，绝无常驻顶部栏、右侧检查器、底部重型时间轴或页脚。画布内精细绘制：(1) 使用 `#E2E8F0` 勾勒的微细建筑定位角标，清晰界定当前画幅安全区（桌面端默认 16:9，在 390x844 移动端自动适配且零裁切）；(2) 顶部精致眉标微胶囊展示 [EYEBROW_LABEL]，两侧饰以 1px 水平细线与轻缓脉动的钴蓝棱镜圆点；(3) 双轨反向流动的动感徽标丝带，上轨呈列 6 枚卡片（[MARQUEE_MARKS_TOP]），下轨呈列 6 枚卡片（[MARQUEE_MARKS_BOTTOM]），每枚 `#F8FAFC` 陶瓷质感卡片左侧绘制专属程序化几何矢量徽标，右侧配以紧凑字距的粗体 Space Grotesk 品牌字标；(4) 通过离屏合成实现的左右多段光学磨砂边缘渐隐遮罩，让卡片末端无痕消融于 `#FFFFFF`（Alpha 模式下消融至纯 alpha 0）；(5) 掠过双轨的对角镜面高光光束，沿途点亮卡片边框与徽标细节。轻点画布任意空白处即可平滑切换播放与暂停。
   布局：固定 `100dvh` 全屏视口弹性居中布局，在 1440x900 桌面端与 390x844 移动端均保持零滚动条、零横向溢出。在 16:9（1280x720）、9:16（720x1280）、1:1（1080x1080）与 Alpha 模式间切换时，画布自动等比贴合视口并以完整视网膜 DPR 锐利渲染。
   动效：60fps `requestAnimationFrame` 持续驱动确定性相位 `t in [0, 1]`，同步执行速度倾斜曲线、双轨反向流转与镜面扫光，支持空格键或点击画布即时暂停/继续。
2. **右下角悬浮控制胶囊** — 停靠于视口右下角的一枚极简纤薄半透明胶囊，首屏默认折叠，确保纯白动效舞台纯净无干扰。胶囊内以极细分割线排布四个紧凑控件：播放/暂停图标按钮、「控制（Controls）」按钮、「导出（Export）」按钮与「代码（Code）」按钮。打开面板时对应按钮显示微妙激活圆点；仅在录制 WebM 视频期间于胶囊内联呈现录制百分比进度。界面中绝不出现任何 VibeFather 文案或署名链接。
   布局：固定定位 `bottom-4 right-4 z-30`，高度严格控制在 `38px`（`<= 40px`），采用 `rgba(255,255,255,0.82)` 磨砂半透明基底搭配 `backdrop-blur-md`、1px `#E2E8F0` 描边与轻柔环境投影，水平紧凑排布，在 390px 移动端亦游刃有余且不遮挡居中丝带。
   动效：150ms 触感悬停着色、0.97 轻压回弹反馈，以及 180ms 弹性透明缩放过渡。
3. **悬浮毛玻璃控制与导出浮层** — 仅在用户点击胶囊上的「控制」或「导出」时于胶囊正上方优雅展开（首屏默认关闭；支持点击外部区域、关闭图标或按 Escape 键收起）。顶部采用利落的分段标签切换「定制」与「导出」区域（或紧凑分组呈现）：(1) 画幅与透明通道切换胶囊（'16:9'、'9:16'、'1:1'、'Alpha'），清晰标注精确输出分辨率（1280x720、720x1280、1080x1080）；(2) 紧凑型确定性 `t` 进度微调滑块（0.00s 至 6.00s）与变速倍率胶囊（'0.5x'、'1x'、'1.5x'、'2x'）；(3) 实时文案输入框，可直接修改眉标、上轨品牌名与下轨品牌名并即时刷新 Canvas；(4) 4 套摄影棚配色色板切换器（钴蓝棱镜 `#1D4ED8`/`#0EA5E9`、信号朱红 `#E11D48`/`#FB7185`、翡翠石英 `#059669`/`#10B981`、黑曜极简 `#0B0F19`/`#64748B`，默认初始化为 [ACCENT_PRESET]）以及速度倾斜强度切换（柔和 / 动感 / 零倾斜）；(5) 手势触发式程序化 Web Audio 音效开关（默认静音，仅在用户主动取消静音后于手势内初始化 AudioContext，实时合成细腻的玻璃扫光泛音与机械刻度轻响，零外部音频文件）；(6) 真正的离线导出按钮：「导出 60fps WebM」（使用 MediaRecorder VP9/VP8 单遍确定性捕捉完整 `t: 0 -> 1` 循环，按钮内实时显示进度条并自动下载 `<brand-slug>-marquee.webm`）与「导出 2x PNG」（以当前 `t` 离屏 2x DPR 渲染高清静帧，Alpha 模式下完整保留透明通道，自动下载 `<brand-slug>-marquee-2x.png`）。
   布局：固定定位 `bottom-16 right-4 z-40`，桌面端宽 `340px`，390px 移动端自适应 `calc(100vw - 32px)` 且不超过 `340px`，最大高度 `72dvh`（必要时内部平滑滚动），采用 `rgba(255,255,255,0.92)` 浅色毛玻璃、`backdrop-blur-xl`、1px `#E2E8F0` 描边及细腻层次阴影。
   动效：200ms `cubic-bezier(0.16, 1, 0.3, 1)` 自胶囊锚点向上 8px 轻盈浮现；导出 60fps WebM 按钮内部呈现丝滑的进度填充动画。
4. **右侧滑出式多引擎代码抽屉** — 仅在点击悬浮胶囊中的「代码」时自右侧边缘滑出（首屏默认关闭）。提供三个一键复制选项卡，并实时同步用户当前修改的文案、配色、画幅比例与播放速度：(1) `HTML+GSAP (HyperFrames)` — 生成独立的 HyperFrames 兼容 HTML 与 ES 模块脚本，通过本地 `'gsap'` 导入并暴露确定性进度钩子 `window.__hfSeek(t)`；(2) `Remotion TSX` — 生成规范的 Remotion Composition 组件，结合 `useCurrentFrame`、`useVideoConfig` 与 `interpolate` 确定性复现双轨走马灯与镜面扫光；(3) `React Motion` — 生成开箱即用的 React + `'motion/react'` 模块化组件。内置高对比度「复制代码」按钮，点击后显示 1.8 秒「已复制」反馈并附带零 CDN 说明。所有生成代码严格不含任何外部 CDN 链接或 VibeFather 字样。
   布局：固定定位 `inset-y-3 right-3 z-50`，桌面端宽 `460px`，390px 移动端自适应 `calc(100vw - 24px)`，采用 `rgba(255,255,255,0.96)` 浅色毛玻璃面板搭配 `#0B0F19` 清晰标题与 `#0F172A` 深色等宽代码视窗，配柔和半透明遮罩层支持点击关闭。
   动效：240ms 弹簧式右侧滑入并伴随背景遮罩淡入；选项卡底部下划线即时平滑切换。

## 素材
- font：通过 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`（OFL-1.1）本地自托管 Space Grotesk（字重 500/600/700）、Inter（字重 400/500/600）与 JetBrains Mono（字重 400/500）。严禁加载外部字体 CDN。
- icon：仅使用 `lucide-react`（ISC 协议）绘制右下角悬浮胶囊、控制浮层与代码抽屉内的极简功能图标（Play、Pause、SlidersHorizontal、Download、Code2、Volume2、VolumeX、Copy、Check、X、Sparkles、Film、Image）。
- image：100% 在 `src/engine/glyphs.ts` 中由代码程序化绘制并直接输出至 HTML5 Canvas 2D 的十二枚原创抽象几何工作室矢量徽标，零外部位图下载、零商标风险、零外部图像请求。

## 禁忌事项
- 严禁在首屏渲染常驻顶部工具栏、常驻右侧属性检查器、常驻底部重型时间轴控制台或页面页脚；初始视口必须呈现纯粹的摄影棚白（#FFFFFF）100dvh 全屏动效舞台，仅在右下角保留一枚默认折叠且高度 <= 40px 的半透明悬浮胶囊。
- 严禁在渲染后的界面、Canvas 画面、页脚或可复制代码片段中出现任何 VibeFather 或 'Template by VibeFather' 字样（省略页脚且不在舞台内渲染 [CREDIT]）。
- 严禁在任何可见 UI 文案、代码注释、标题或导出片段中使用 'Vibe Motion' 短语；统一使用「动效模块（Motion Block）」或「60fps 动效（60fps Motion）」。
- 严禁绘制或引用真实公司 Logo、商标图形、真实客户品牌名称或 Simple Icons 品牌轮廓；全部徽标均须为 `src/engine/glyphs.ts` 中原创程序化绘制的抽象几何矢量图形。
- 严禁在 `index.html`、TypeScript 源码或生成的 HTML+GSAP / Remotion / React Motion 代码片段中出现任何外部 CDN URL（禁止 fonts.googleapis.com、unpkg.com、cdn.jsdelivr.net、cdnjs.cloudflare.com）。
- 严禁在任何位置使用 `href='./'` 或裸目录链接；仅在确需锚点元素时使用 `href='#'`，所有交互控件均优先使用 `<button>`。
- 严禁在界面、走马灯卡片或导出代码中出现任何公历日期或年份。
- 严禁在页面加载时自动播放 Web Audio；必须严格等待用户主动点击音效开关后再创建并唤醒 AudioContext，且不得引入任何外部 `.mp3` 或 `.wav` 文件。
- 严禁在生产构建中输出 source map（须在 `vite.config.ts` 中配置 `build.sourcemap: false`），确保 `dist/` 体积远小于 20 MB，且绝不使用 `clip-path` 搭配 `IntersectionObserver` 隐藏首屏可见元素。
- 零后端、零远程 API 调用、在 1440x900 桌面端与 390x844 移动端均做到零横向溢出与零控制台报错。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/kinetic-marquee-logo-ribbon-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
