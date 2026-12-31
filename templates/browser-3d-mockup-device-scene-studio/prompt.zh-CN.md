> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器 3D 设备样机场景工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值；其余设计、布局与动效保持不变。

## 简介
为 [BRAND] 构建一款博物馆级、零后端的浏览器端 Three.js 3D 无品牌设备样机与产品发布大片工作室，默认打开 [PROJECT_NAME] 工作空间。应用启动后直接进入深色磨砂玻璃交互式 WebGL 舞台，呈现三台由代码精密塑形、完全无品牌标识的 3D 设备（可调开合角度的哑光钛金属笔记本、极简无边框智能手机与悬浮倒角平板）。用户可在 4 套精心编排的首屏场景预设（悬浮双机、等轴测矩阵、戏剧低仰角、轨道旋转展示台）之间一键切换，将任意 PNG/JPG/WebP 截图拖放映射到独立设备屏幕上或选用 4 套高分辨率内置程序化 UI 界面作品，自由调节屏幕光泽反射、机身材质、双侧轮廓光与网格渐变背景，切换画幅比例（16:9、4:3、1:1、9:16），试听细腻的 Web Audio 机械快门与拨盘音效，并在浏览器本地离线导出清晰的 2x/4K PNG 发布静帧（支持不透明或透明抠图）或 60fps 轨道旋转 WebM 视频。

- 目标受众：需要制作首屏展示图、更新日志视觉与旋转展示视频的产品设计师、SaaS 创始人、独立开发者、设计工程师与产品营销团队。
- 核心目标：打开页面即置身于黑曜石玻璃包裹的质感 3D 硬件摄影棚中，访客几秒内即可旋转悬浮设备、替换屏幕画面、微调电影级布光并本地导出 4K PNG 或 60fps WebM 发布素材。
- 整体调性：电影感、建筑几何感、精密工程化的深色玻璃工业设计工作室——克制自信、双色高光点缀、零营销废话。

## 技术栈
- 框架：Vite 5 + React 18 + TS + Three.js
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保任意子路径静态托管正常且不生成 source map。
  - 在 Tailwind CSS 中配置主题色令牌：深曜石舞台底色 (`#06080E`)、磨砂碳黑玻璃面板 (`#0E131F`)、高对比钛白文字 (`#F3F6FC`)、冷钢辅助文字 (`#8E99B2`)、电光青轮廓强调色 (`#22D3EE`)、电影珊瑚橙强调色 (`#F97316`)、摄影棚紫罗兰辉光 (`#818CF8`) 与渲染翡翠绿 (`#10B981`)。
  - 在 `src/main.tsx` 中直接导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），零外部字体 CDN 请求。
  - 将全部工作室文案、变量默认值（[BRAND]、[PROJECT_NAME]、[TAGLINE]、[EXPORT_PREFIX]、[STUDIO_DOMAIN]）、场景预设变换与镜头坐标、机身材质配置、布光氛围、网格渐变背景方案、内置 UI 屏幕元数据、一键发布配方及键盘快捷键集中存放在单一 `src/content.ts` 模块中。
  - 将 3D 与媒体引擎拆分为清晰的 TypeScript 模块：`src/studio/deviceGeometry.ts`（程序化无品牌 3D 几何体构建器，包含倒角哑光钛金属铰链笔记本及其凹陷键盘区、程序化键帽 CanvasTexture、玻璃触控板、铝制转轴圆柱、极简无边框手机与悬浮倒角平板——严禁任何商用硬件 Logo、刘海或标志性摄像头岛）、`src/studio/screenArtworks.ts`（4 套高 DPI 2x 程序化 Canvas2D UI 界面作品，同时提供 16:10 桌面/平板与 9:19.5 手机画幅：脉动分析、以太 IDE、至日支付、韵律音频）、`src/studio/backdropCanvas.ts`（程序化网格渐变背景与柔和地面投影纹理生成器）、`src/studio/MockupStage.ts`（原生 Three.js 场景控制器，集成 OrbitControls、平滑阻尼预设插值、实时贴图切换、防眩光光泽玻璃反射层、旋转展示台动画、ResizeObserver 及完整 WebGL 资源释放）、`src/studio/studioAudio.ts`（严格在用户交互后初始化的程序化 Web Audio 机械预设拨盘、相机快门与导出提示音引擎）以及 `src/studio/exporter.ts`（离线 2x/4K 高分辨率 PNG 渲染导出器，支持不透明背景或透明抠图，以及自动协商编码格式的 60fps MediaRecorder WebM 轨道视频录制器）。
  - WebGL 无头环境与跨 GPU 稳定性铁律：以 `{ antialias: true, alpha: true, preserveDrawingBuffer: true, powerPreference: 'high-performance' }` 初始化 WebGLRenderer，启用 `ACESFilmicToneMapping`、`toneMappingExposure = 1.12`、`SRGBColorSpace`，并将 `pixelRatio` 上限锁定为 `Math.min(window.devicePixelRatio, 2)`。严禁使用 `PMREMGenerator`、`RoomEnvironment`、`HalfFloatType` 渲染目标、`EffectComposer` 浮点通道或外部 HDRI/EXR 文件，以免在无头 Chromium 和软件 WebGL 中出现黑屏。应使用 5 光源摄影棚布光体系（HemisphereLight + 开启 2048x2048 PCFSoftShadowMap 软阴影的主光 DirectionalLight + 电光青轮廓 DirectionalLight + 暖珊瑚橙逆向轮廓 DirectionalLight + 顶部柔光箱 PointLight），配合程序化拉丝金属 CanvasTexture 粗糙度/凹凸贴图，并在每块设备屏幕前叠加一块倾斜半透明对角高光反射平面。
  - 确保通过拖放或文件选择器上传的自定义截图经由 `FileReader` data URL 载入离屏等比裁剪的 CanvasTexture，从而保证 WebGL 与 Canvas2D 的 4K PNG / WebM 导出绝不触发画布污染或 CORS 报错。
  - 在项目根目录创建 `ASSETS.md`，完整记录所有自托管 Fontsource 字体包、Lucide 图标与 100% 程序化生成的 Three.js / Canvas2D / Web Audio 资产。

## 变量
- [BRAND] — 工作室品牌名（默认：「帧境 3D」）。展示在顶部工具栏、页面标题与页脚的虚构 3D 样机工作室名称。
- [PROJECT_NAME] — 默认当前场景项目名（默认：「星轨发布视觉套件」）。展示在顶部工作区标题栏并写入导出文件信息的可编辑场景名。
- [TAGLINE] — 工作室副标题（默认：「零后端 Three.js 3D 设备样机与旋转大片工作室」）。展示在发布配方区与页脚版权栏的简洁定位语。
- [EXPORT_PREFIX] — 导出文件名前缀（默认：「stageframe-mockup」）。保存 4K PNG 静帧与 60fps WebM 旋转视频时使用的小写文件名前缀。
- [STUDIO_DOMAIN] — 虚构工作室域名（默认：「stageframe.studio」）。展示在内置屏幕作品模拟地址栏与页脚中的虚构域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/browser-3d-device-mockup-scene-studio（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面内容；布局、配色、字体与动效严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件（例如 `src/content.ts`）中并按区块索引，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-3d-mockup-device-scene-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
