> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 圆柱动态文字循环特效

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你的自定义内容，其余视觉、架构与交互细节保持不变。

## 简介
一个纯全屏 100vw x 100vh 工作室级动效模块，在冷峻的瑞士建筑网格舞台上为 [BRAND] 呈现倾斜的多层 3D 旋转圆柱体动态排印循环特效，完整支持确定性 60fps `renderAt(t)` 播放、实时文案/材质/倾角自定义、浏览器本地离线 60fps WebM 与 2x PNG 导出、可选 Web Audio 机械共鸣音效，以及可一键复制的 Web、HyperFrames 与 Remotion 代码片段。

- 目标受众：制作产品发布影片、短视频与首屏片头动效的产品营销人员、动态设计师、独立创始人及视频剪辑师。
- 核心目标：提供一款开箱即用、广电级精度的 3D 动态文字视觉特效资产，在 1440x900 桌面端与 390x844 移动端于 `t=0` 瞬间即呈现极具气势的巅峰构图，并支持纯净离线导出。
- 整体调性：锐利、建筑感、工业级精度的瑞士动态平面设计，零营销干扰元素。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源在 CDN 托管下使用相对路径正常解析。
  - 在 `src/main.tsx` 中引入 `@fontsource/syne/700.css`、`@fontsource/syne/800.css`、`@fontsource/space-grotesk/500.css`、`@fontsource/space-grotesk/700.css`、`@fontsource/jetbrains-mono/400.css` 与 `@fontsource/jetbrains-mono/600.css`，并在烘焙离屏 Canvas 字形条带前等待 `document.fonts.ready` 完成。
  - 将所有可编辑默认值（[BRAND]、[PRIMARY_PHRASE]、[SECONDARY_PHRASE]、[MICRO_TAG]、[ACCENT_COLOR]）及材质主题预设集中维护在 `src/content.ts` 中。
  - 在 `src/engine/cylinderEngine.ts` 中实现确定性 3D 圆柱数学模型与 Canvas 2D 透视条带渲染器，导出 `renderAt(ctx, width, height, tSeconds, config)` 并在舞台组件中将其绑定至 `window.__vfRenderAt(t)`。
  - 在 `src/engine/audioEngine.ts` 中实现可选 Web Audio API 合成引擎（低通旋转机械共鸣与相位过零微弱金属滴答声），默认严格静音，直至用户主动点击音频开关。

## 变量
- [BRAND] — 品牌或工作室名称（默认：「层界工坊」）。用于顶部技术细环与生成代码导出中的简短品牌标识。
- [PRIMARY_PHRASE] — 主中心圆柱短语（默认：「零延迟算力引擎」）。渲染在最大中央 3D 排印环带上的粗犷核心宣言。
- [SECONDARY_PHRASE] — 次级反向旋转短语（默认：「为纯粹极速而生」）。渲染在下方反向旋转圆柱环带上的互补标语。
- [MICRO_TAG] — 顶部遥测微环文案（默认：「层界核心 · 第四代架构 · 60FPS 动态引擎」）。沿上方等宽微环无缝重复的技术标注（严禁包含公历日期）。
- [ACCENT_COLOR] — 信号强调色 HEX（默认：`#FF3B1D`）。用于分隔菱形箭头、激活态指示器与边缘辉光的高辨识度信号色。
- [CREDIT] — 在页脚保留一个低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-cylinder-kinetic-text-loop-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请保持相同长度、语气与结构改写所有标题、文案、标签与画面文字；布局、配色、字体与动效规范保持不变。
将全部文案、资源路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换内容。

## 设计规范
### 色彩系统
- 石墨舞台深黑 `#090A0C` — 全视口建筑级工作室主背景画布
- 瑞士校准网格灰 `#1B1E26` — 间距 48px 的锐利正交背景网格线与套准十字标
- 钛白主字色 `#F5F7FA` — 高对比度前表面圆柱展示文字与高光边缘
- 朱红信号橙 `#FF3B1D` — 圆柱短语分隔符、光学套准刻度与交互激活态核心强调色
- 暗钢内壁灰 `#6B7384` — 圆柱背面内壁透视文字与次级轴线遥测标记
- 瓷白印刷底色 `#F4F3EE` — 浅色印刷工作室预设背景，支持一键黑墨反转切换

### 字体排版
- 核心圆柱展示体：Syne (OFL)，字重 700/800
- 次级动态环带与界面：Space Grotesk (OFL)，字重 500/700
- 遥测微环与时间码：JetBrains Mono (OFL)，字重 400/600

### 布局与动效
- 间距规范：全出血 100vw x 100vh 舞台且零外边距；右下角悬浮控制胶囊距视口底边与右边各 16px；可折叠抽屉在桌面端限宽 340px、移动端为 calc(100vw - 32px)，内边距 16px。
- 圆角规范：网格校准标记与画幅裁切线采用 2px 锐利建筑折角；右下角控制胶囊使用 9999px 全圆角，可折叠悬浮抽屉采用 14px 圆角。
- 动效细节：确定性 6.0 秒无缝相位循环，第 1 环顺时针旋转整 1 圈，第 2 主视觉环逆时针旋转整 1 圈，第 3 环顺时针旋转整 1 圈，确保 t=0 与 t=6.0 首尾完全无缝衔接。
- 动效细节：真 3D 圆柱透视投影：将每条离屏排印纹理切分为 120 条竖向细带映射至 (x = R * sin(theta), y = bandY, z = R * cos(theta))，应用 X 俯仰角（默认 -14deg）与 Z 滚转角（默认 -9deg）旋转矩阵，按 (focalLength + z) 执行透视除法并严格按从后到前的深度顺序绘制。
- 动效细节：程序化镜面扫光通过 pow(max(0, cos(theta - lightAngle)), 6) 调制前表面条带亮度，并在掠射轮廓边缘（|sin(theta)| > 0.88）叠加 1.5px 细腻的朱红色差微光。
- 动效细节：柔和的正弦垂直呼吸起伏（+/- 4px）以及拖拽时间轴或切换材质预设时的阻尼过渡；遵循 prefers-reduced-motion，在系统开启减弱动态效果时定格于锐利的 t=0 主视觉角度直至用户点击播放。
- 视觉画面：100% 程序化 HTML5 Canvas 2D 渲染，基于高分辨率离屏排印条带烘焙、数学 3D 透视变形、细腻程序化 SVG/Canvas 胶片颗粒与瑞士套准十字标构建，零外部图片 URL 或位图素材。

## 页面与区块
### [BRAND] — 3D 圆柱动态文字循环特效 (`index.html`)
1. **纯全屏 3D 圆柱工作室舞台** — 铺满 100vw x 100vh，无任何顶栏、侧边栏、营销文案或页脚。背景绘制瑞士校准网格（在 `#090A0C` 深底上每 48px 铺设 `#1B1E26` 极细网格线），四角带锐利套准十字标（+）、柔和径向棚拍衰减暗角，并在用户选择 16:9、9:16 或 1:1 模式时呈现安全画幅裁切辅助线。舞台中央悬浮极具雕塑感的三层 3D 旋转文字圆柱：第 1 层为 JetBrains Mono 600 上方微环，无缝循环「[MICRO_TAG] // 」；第 2 层为 Syne 800 巨型主展示环，循环「[PRIMARY_PHRASE]」并以锐利的 [ACCENT_COLOR] 菱形双箭头分隔；第 3 层为 Space Grotesk 700 反向旋转次级环，循环「[SECONDARY_PHRASE]」并以镂空建筑胶囊标记分隔。极细的高光水平圆环描边勾勒出圆柱上下轮廓，使其立体体积感一目了然。在 `t=0` 帧，「[PRIMARY_PHRASE]」恰好居中铺展于高光正面弧段，左上曲面的金属高光清晰可见，中空圆柱后壁的暗调反向文字若隐若现。
   布局：固定全屏 `<canvas>`，按 `window.devicePixelRatio`（上限 2x 以保证高帧率）清晰缩放。在 1440x900 桌面端，圆柱直径约占视口宽度的 68%，三层环带纵向间距利落分明；在 390x844 竖屏移动端，响应式投影自动将圆柱半径缩放至适配 92% 宽度并微调焦距与层间距，确保三层文字均粗壮清晰、零裁切、零重叠。
   动效：页面加载即通过 `requestAnimationFrame` 以 60fps 持续流畅播放，按循环周期（默认 6.0s，支持 0.25x 至 2.5x 倍速）推进确定性时间轴 `t`。暴露 `window.__vfRenderAt = (seconds: number) => void`，调用时暂停自动播放并同步渲染指定秒数 `seconds` 的精确画面，便于逐帧捕获与 QA 检测。点击画布可切换播放/暂停，水平拖拽可顺滑擦洗圆柱旋转相位。
2. **极简右下角悬浮控制胶囊** — 固定在距离底边与右边各 16px 处，外层容器必须带有 `data-vf-stage-chrome` 属性。默认以极简单行半透明胶囊形态折叠展示，包含：播放/暂停图标按钮、紧凑型交互时间轴进度条与等宽实时时间码（`00.00s / 06.00s`）、Web Audio 静音/开启按钮（默认静音）、自定义抽屉按钮（Sliders 图标）、导出按钮（Download 图标）与代码抽屉按钮（Code2 图标）。初始加载保持折叠，让 3D 圆柱主视觉独占 98% 画面空间。
   布局：`fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-white/15 bg-[#0E1015]/85 backdrop-blur-md px-3 py-1.5 shadow-2xl`。在 390px 移动端自动压缩进度条宽度并将最大宽度限制在 `calc(100vw - 32px)` 内，零横向溢出。
   动效：所有图标按钮具备 160ms `cubic-bezier(0.22, 1, 0.36, 1)` 悬停与按压回弹阻尼；当前激活的抽屉按钮以 [ACCENT_COLOR] 高亮。
3. **可折叠实时自定义与离线导出抽屉** — 点击自定义或导出按钮后，从右下角 `[data-vf-stage-chrome]` 容器内向上平滑展开（严格包裹在同一个 `data-vf-stage-chrome` 根节点内以确保缩略图抓拍时自动隐藏）。自定义面板提供品牌名（`[BRAND]`）、主展示短语（`[PRIMARY_PHRASE]`）、次级反向短语（`[SECONDARY_PHRASE]`）、顶部微环文案（`[MICRO_TAG]`）的实时受控输入框，信号强调色取色器与 HEX 输入框，3 套一键材质与舞台预设（「冷峻瑞士信号」深石墨底 + 朱红、「瓷白印刷油墨」暖纸 `#F4F3EE` + 墨黑、「酸性液态铬」深空黑 + 电光黄绿 `#D8FF3E`），以及旋转速度（0.25x–2.5x）、轴向俯仰倾角（-28deg 至 +28deg）、滚转角度（-20deg 至 +20deg）滑块和画幅安全框切换器（`Full Stage`、`16:9`、`9:16`、`1:1`）。导出面板提供两项纯浏览器本地离线导出功能：「导出 2x PNG」（按所选画幅比例将当前精确时间戳 `t` 渲染至 2 倍分辨率离屏 Canvas 并下载 `cylinder-kinetic-fx-2x.png`）与「导出 60fps WebM」（基于离屏 Canvas + `captureStream(60)` + `MediaRecorder` 并自动回退 VP9/VP8 编码，以 60fps 录制一个完整无缝循环并带实时进度条，自动下载无水印 `cylinder-kinetic-fx-60fps.webm`）。
   布局：锚定在右下角胶囊上方（`w-[340px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-2xl border border-white/15 bg-[#0E1015]/95 backdrop-blur-xl p-4`），配 11px 大写等宽分组标签与 32px 易触控输入框。
   动效：180ms 弹性向上展开（`opacity 0->1, translateY 8px->0`）；每次按键均实时无闪烁重烘离屏文字条带。
4. **可折叠 Web、HyperFrames 与 Remotion 代码抽屉** — 点击代码按钮后从右下角 `[data-vf-stage-chrome]` 胶囊上方展开，提供三个格式整洁、带语法高亮且动态注入用户当前文案、强调色、材质预设、倾角与倍速参数的代码标签页：（1）`Web` — 独立自包含 HTML5 + Canvas 代码片段，直接接入 `renderAt(t)` 与 `requestAnimationFrame`；（2）`HyperFrames` — 声明式 HyperFrames HTML 场景组件，配置 `data-start='0' data-duration='6'` 并通过 `window.__hfSeek(t)` 驱动 `renderAt(t)`；（3）`Remotion` — 规范的 TypeScript React 合成组件，使用 `useCurrentFrame()` 与 `useVideoConfig()` 在强类型 Canvas ref 上驱动 `renderAt(frame / fps)`。附带一键「复制代码」按钮及勾选确认提示。
   布局：锚定在右下角胶囊上方（`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-2xl border border-white/15 bg-[#0E1015]/95 backdrop-blur-xl overflow-hidden`），含三段式切换顶栏、12px JetBrains Mono 可滚动代码视口与固定底部复制栏。
   动效：标签瞬时切换并配强调色下划线滑块，复制后展示 1.5s「已复制」状态徽章。

## 素材
- font：通过 npm 包自托管 `@fontsource/syne` (700, 800)、`@fontsource/space-grotesk` (500, 700) 与 `@fontsource/jetbrains-mono` (400, 600)，由 Vite 本地打包，严禁引用任何外部字体 CDN。
- icon：仅在右下角可折叠 `[data-vf-stage-chrome]` 控制胶囊与抽屉内使用 `lucide-react` (ISC) 图标；舞台背景、圆柱套准十字标与分隔几何符号全部在 HTML5 Canvas 上程序化绘制。

## 禁忌事项
- 严禁在工作室画布周围添加任何常驻顶部导航栏、侧边栏、页脚、营销大标题区块或定价卡片。
- 严禁遗漏右下角悬浮控制胶囊及其可折叠自定义、导出、代码抽屉外层包裹元素的 `data-vf-stage-chrome` 属性。
- 严禁在 `t=0` 呈现空白、全黑或渐隐初始帧；首帧绘制及 `window.__vfRenderAt(0)` 必须清晰呈现完整受光的 3D 动态文字圆柱。
- 严禁出现任何公历日期、年份、真实品牌名、竞品名称，以及任何外部图片、字体或脚本 CDN 链接。
- 严禁在页面加载时自动播放 Web Audio；音频上下文必须在用户主动点击静音/开启按钮后方可启动。
- 严禁输出 Source Map 或包含后端接口请求；执行 `npm run build` 必须向 `dist/` 输出纯净压缩静态文件，并在 1440x900 与 390x844 分辨率下保持零控制台报错。

---
— 提示词由 VibeFather 出品 · https://vibefather.ai/t/3d-cylinder-kinetic-text-loop-fx · CC BY-NC 4.0（非商业免费；商业用途需持有 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
