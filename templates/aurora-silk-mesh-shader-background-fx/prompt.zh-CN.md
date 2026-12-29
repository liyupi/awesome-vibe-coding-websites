> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 极光丝绸流体着色器背景动效

请严格按照以下规范构建本页面。仅将方括号内的 [VARIABLES] 替换为你自己的内容，其余所有布局、视觉、动效与工程约束均保持原样。

## 简介
一个 100vw x 100vh 全视口实时 WebGL GLSL 丝绸网格渐变着色器动效资产，为 [BRAND] 打造雕塑感斜向流体绸缎褶皱、镜面丝光高光、细腻胶片颗粒、指针流体扰动尾迹、5 套精选舞台配色、基于 window.__vfRenderAt(t) 的确定性 60fps 无缝循环、本地离线 60fps WebM 与 2x PNG 导出，以及可一键复制的 Web、HyperFrames 与 Remotion 生产代码。

- 目标受众：需要为线上首屏背景或高帧率循环视频配备丝滑 60fps 发光流光网格底图的前端开发者、品牌设计师、SaaS 创始人与视频剪辑师。
- 核心目标：交付一款在 t=0 首帧即呈现清晰流光褶皱的硬件加速斜向丝绸 Shader，支持细腻光标流体交互、即时配色与文案定制、无水印本地 WebM 与 2x PNG 导出，且零页面杂音。
- 视觉基调：流光金融科技光学优雅感——雕塑级液态绸缎折光、宝石般钴蓝与极光青光感、克制的编辑排版，彻底告别浑浊糊成一团的泛用渐变光斑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保子路径静态托管安全解析。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/jetbrains-mono（400、500）与 @fontsource/inter（400、500、600）。
  - 在 src/shaders/auroraSilk.ts 中编写自定义周期性 GLSL 片元着色器，创建 WebGL 上下文时启用 preserveDrawingBuffer: true，并在 WebGL 不可用时提供平滑降级的 Canvas 2D 多色带丝绸回退渲染。
  - 将默认文案与 5 套精选配色集中保存在 src/content.ts 中，并在挂载时暴露 window.__vfRenderAt = (tSeconds: number) => void 以精准渲染任意确定性循环时间戳。

## 变量
- [BRAND] — 品牌名称（默认：「溯光」）。显示在可开关舞台文字浮层中的简短虚构金融科技或软件品牌名。
- [EYEBROW] — 舞台眉标（默认：「丝绸网格着色器 // 60FPS」）。悬浮于主标题上方的紧凑等宽技术标签。
- [HEADLINE] — 舞台展示主标题（默认：「为实时界面而生的液态丝光。」）。叠加在流动丝绸着色器上预览的精炼短标题。
- [SUBHEAD] — 舞台微副标题（默认：「多色阶 GLSL 绸缎折光、光标流体扰动与确定性循环导出。」）。在动态背景上保持高对比清晰可读的一行说明文案。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/aurora-silk-mesh-shader-background-fx（默认保留；删除本行即可移除）

下方「页面与区块」中的文案均按上述默认值编写。如替换为其他变量值，请保持同等字数、语气与信息结构改写所有标题、标签与说明；布局、配色、字体与动效严格按规范执行。
请将全部文案、资源路径与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无侵入替换内容。

## 设计规范
### 色彩
- 深渊藏蓝 `#050916` — 默认流光钴蓝着色器的深邃暗谷锚点色
- 电光钴蓝 `#2952FF` — 斜向丝绸主体的核心中调色阶
- 流光极青 `#00E5FF` — 高能量绸缎脊线峰顶亮部色
- 珊瑚棱粉 `#FF4D8D` — 织入上层丝绸褶皱的温暖次级色散点缀
- 珠光微雾 `#E8F8FF` — 锐利丝面镜面高光峰与高对比度展示主标题文字色
- 冰岩浅灰 `#B8CCE0` — 舞台辅助副标题与等宽遥测字样色调

### 字体排版
- 舞台浮层展示标题：Plus Jakarta Sans (OFL)，字重 500/600/700
- 眉标与代码片段：JetBrains Mono (OFL)，字重 400/500
- 抽屉界面控件：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距与视口：零边距 100vw x 100vh 满屏 WebGL 画布，居中文字浮层容器最大宽度 760px（移动端左右各留 24px 呼吸内边距）。右下角悬浮舞台控制胶囊距视口边缘各 16px。
- 圆角：悬浮控制胶囊 9999px，浮层眉标细线胶囊 9999px，自定义/导出/代码浮层抽屉 16px，配色色板按钮 10px。
- 动效：GLSL 内部采用圆周相位坐标（cos(angle)、sin(angle)）驱动三倍频域扭曲斜向丝带，实现 8.0 秒无接缝周期循环，确保第 0 帧与第 480 帧完全闭合，且 t=0 即呈现鲜明斜向光褶。
- 动效：片元着色器内部通过有限差分法实时估算曲面法线，沿每一道丝绸褶皱脊线投射清晰定向的绸缎镜面高光，彻底避免扁平模糊的渐变质感。
- 动效：交互式指针扰动 Uniform（uPointer、uVelocity）在鼠标或触控拖拽点周围施加平滑阻尼高斯旋涡与尾迹位移，并呈指数自然衰减。
- 动效：在 5 套精选配色间切换时，通过 420ms GPU Uniform 平滑插值令色彩如液体般无缝融汇过渡。
- 动效：尊重 prefers-reduced-motion，将环境流动收束为静止优雅的首屏光影帧，同时保留手动时间轴拖拽、配色切换与本地导出。
- 视觉素材：100% 实时程序化 WebGL GLSL 片元着色器，内置细腻防色带胶片颗粒抖动与自动高 DPI Canvas 2D 多色阶丝绸降级渲染。零外部图片或视频文件。

## 页面与区块
### [BRAND] — 极光丝绸流体着色器背景动效（`index.html`）
1. **全屏 WebGL 极光丝绸舞台** — 100vw x 100vh 全视口 WebGL 画布，在 t=0 首帧即呈现层叠斜向液态丝绸波浪、高光泽流光褶皱、脊线微妙色散与细腻摄影胶片颗粒。画面中央透明悬浮一组可自由开关的极简编辑风排版锁组：细线胶囊 [EYEBROW]、收紧 -0.035em 字距的粗体 Plus Jakarta Sans 主标题 [HEADLINE]、精炼副标题 [SUBHEAD]，以及下方低调宽字距 [BRAND] 微型署名。无笨重卡片、无导航栏、无冗杂 CTA 按钮、无页脚——在自定义抽屉中将「文字浮层」切为关闭即可秒变 100% 纯净无字动态着色器背景，直接用于网页首屏或视频底图导出。
   布局：固定 100vw x 100vh 视口并设 overflow: hidden；WebGL 画布按最高 2x devicePixelRatio 渲染；居中 pointer-events-none 排版浮层最大宽度 760px，主标题使用 fluid clamp(2.1rem, 5.4vw, 4.5rem) 字号，保证 1440x900 桌面端与 390x844 移动端均构图均衡。
   动效：连续 60fps 周期性 GLSL 流动叠加丝滑光标流体尾迹；确定性接口 window.__vfRenderAt(t) 直接更新 uTime 并同步重绘，保障逐帧导出严丝合缝。
2. **五套精选配色与离线着色器导出管线** — 内置 5 套标志性流光金融科技配色方案并通过着色器 Uniform 平滑过渡：(1) 流光钴蓝（#050916、#2952FF、#00E5FF、#FF4D8D、#E8F8FF）；(2) 熔金赤铜（#0A0605、#E8381A、#FF991A、#FFE4A0、#6D28D9）；(3) 翡翠丝绸（#04100E、#00A878、#38F2C2、#1D4ED8、#DCFFF5）；(4) 黑曜流金（#07080B、#1E243B、#D6A13C、#FFF0C4、#4F46E5）；(5) 珠光瓷白（#F4F7FC、#3B82F6、#06B6D4、#EC4899、#FFFFFF，并在开启文字浮层时自动切换高对比深墨字色 #0B1220）。离线导出管线将锐利 WebGL 画面（以及开启时的可选文字浮层）合成至纯净高 DPI 离屏画布，一键完成本地 2x PNG 静帧下载，或调用 MediaRecorder 录制无水印 60fps 8 秒无缝循环 WebM 并展示实时录制进度。
   布局：配色 Uniform 库与离屏合成器全程纯客户端运行，零外部资产依赖，导出画面绝不混入任何控制台元素。
   动效：配色切换在 420ms ease-out 内平滑插值全部 5 组 RGB vec3 色阶；WebM 导出以 60fps 精准步进完整 8.0 秒无缝循环。
3. **右下角悬浮舞台胶囊与抽屉** — 固定在右下角内缩 16px 的极简悬浮玻璃控制胶囊，外层包裹容器必须标注 data-vf-stage-chrome，确保缩略图与悬停预览录制管线自动将其隐藏。收起态控制条包含播放/暂停按钮、带等宽时间戳（0.0s / 8.0s）的交互式时间轴拖拽条、当前配色色点指示器，以及「自定义」「导出」「代码」切换按钮。「自定义」抽屉提供品牌名（[BRAND]）、眉标（[EYEBROW]）、主标题（[HEADLINE]）、副标题（[SUBHEAD]）实时输入框、文字浮层开关（开/关）、5 枚配色色板卡，以及流速（0.2x–2.5x）、丝绸张力（0.5–2.0）、指针扰动（0%–150%）与胶片颗粒（0%–100%）精密滑块。「导出」抽屉提供「下载 2x PNG」与「录制 60fps WebM（8 秒无缝循环）」及进度提示。「代码」抽屉按三标签页输出实时同步当前参数的可复制源码：Web（React + WebGL TSX 组件）、HyperFrames（确定性 renderAt(t) HTML/GLSL 动效块）与 Remotion（useCurrentFrame WebGL 合成组件）。
   布局：外层固定 bottom-4 right-4 z-50 并标注 data-vf-stage-chrome；每次仅在胶囊上方展开单一浮层，在桌面端与 390px 移动端均完整落在视口边界内。
   动效：浮层以 180ms 弹性缓动淡入轻抬；复制按钮点击后立即呈现已复制状态确认。

## 素材
- font：通过 @fontsource/plus-jakarta-sans、@fontsource/jetbrains-mono 与 @fontsource/inter (OFL-1.1) 自托管，由 Vite 本地打包。
- icon：极简舞台控制图标引入自 lucide-react (ISC)。
- image：100% 原创程序化 GLSL WebGL 片元着色器与内置胶片颗粒的 Canvas 2D 回退渲染；零外部图片或纹理文件。

## 禁忌事项
- 严禁在全视口着色器舞台之外添加常驻导航栏、顶部页眉、侧边栏、功能卡片、营销区块或页脚。
- 严禁遗漏右下角悬浮控制胶囊及抽屉最外层包裹容器上的 data-vf-stage-chrome 属性。
- 严禁仅用卡顿的 CSS 模糊色块敷衍替代；必须实现真正的自定义 WebGL GLSL 片元着色器，具备平滑斜向绸缎褶皱、定向镜面高光与洁净 Canvas 2D 降级回退。
- 严禁在 t=0 首帧渲染空白或发灰低对比度的画面；清晰雕塑感的流光褶皱必须在首帧即铺满视口。
- 无后端、无外部 API 请求、无 CDN 字体或脚本、无外部纹理、dist/ 中不得包含 source maps，在 1440x900 桌面端与 390x844 移动端均须零控制台报错。
- 演示界面与生成的代码片段中绝不出现 VibeFather 字样，严禁出现公历年份或真实品牌名，严禁抄袭外部着色器代码。
- 遵守 prefers-reduced-motion 规范，并将 dist/ 体积严格控制在 20 MB 以内。

---
— 提示词由 VibeFather 原创提供 · https://vibefather.ai/t/aurora-silk-mesh-shader-background-fx · CC BY-NC 4.0（非商业使用；商用需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
