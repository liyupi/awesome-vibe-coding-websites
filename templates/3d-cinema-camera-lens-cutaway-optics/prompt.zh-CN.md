> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 电影摄影机镜头剖面光学结构

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
为 [BRAND_NAME] 构建一个博物馆级工业光学 3D 电影镜头剖切光学工作室，剖析 '[LENS_MODEL]'（'[OPTICS_SPEC]'、'[RAY_BADGE]'）。风格仿照暗房式德国光学计量实验室（`#0A0B0F` 天鹅绒哑光黑背景、`#141720` 精密遥测卡片、复消色差镀膜翡翠绿 `#10B981`、激光光线琥珀色 `#F59E0B`、对焦刻度青色 `#38BDF8`）：(1) **照片级真实 3D 电影定焦镜头剖切（Three.js）**——机加工哑光阳极氧化电影镜头外壳，带 0.8 模数对焦/光圈黄铜齿轮、发光雕刻 `ft / m` 与 `T1.2–T16` 刻度、拉丝不锈钢 PL 卡口、150° 精密扇形剖切，露出：**11 片单独成型的 `LatheGeometry` 球面、双胶合与非球面光学玻璃元件**（`Crown / Extra-Low Dispersion / High-Index Flint`），呈现发光的翡翠紫多层镀膜反射、精密黑色阳极氧化间隔挡板、**可工作的 9 叶片交叠机械光圈 diaphragm**，从全开 `T1.2` 平滑驱动至针孔般收紧的 `T16`、随对焦距离移动（`0.45m → ∞`）而物理平移的浮动内对焦螺旋导轨，以及安装在后法兰焦距处的发光虹彩 **36×24mm 全画幅 CMOS 传感器**！；(2) **实时 3D 多表面光学光线追迹引擎**——追迹 3D 离轴与轴向光束（外加可切换的 **色散 RGB 模式**，分离红/绿/蓝波长！），使其动态折射穿过全部 11 个曲面玻璃表面，在物理 9 叶片光圈处干净裁剪，并恰好汇聚成 CMOS 传感器平面处的清晰焦点束腰！包含 3 种可选定焦光学设计（`50mm T1.2 Planar`、`28mm T1.5 Wide Retrofocus`、`85mm T1.4 Telephoto`）；(3) **实时光学计量仪表盘**——交互式 **对焦距离（`0.45m–∞`）** 与 **光圈（`T1.2–T16`）** 精密环，驱动实时 **景深近/远/总景深与超焦距**、实时 **散景猫眼与 9 叶片多边形光斑模拟器**，以及随光圈收缩直接响应的实时 **MTF 空间频率锐度图表（10/30 lp/mm）**！；(4) **轴向爆炸视图（`0%–100%`）与 5 台计量相机**（`Cutaway Optical Hero`、`Side Optical Bench 2D Profile`、`9-Blade Iris Macro`、`CMOS Sensor Plane`、`Exploded 11-Element Stack`）；(5) **触感机加工定位档位 Web 音频**——T 档步进上的清脆机械金属咔哒定位声、对焦拉动过程中丝滑阻尼螺旋齿轮低语，以及微妙的玻璃清音（带静音开关）；以及 (6) **真实离线导出**——18 秒光学展示 `.webm` 影片（平滑对焦拉动 + 光圈收缩 + 光线追迹扫掠 + 剖切环绕 + 触感定位音频！）、2x 光学蓝图 `.png`，以及 3D `.obj` 镜头网格导出。

- 受众：电影摄影师、摄影师、光学工程师、工业设计师和视觉科学创作者。
- 目标：构建一个令人难忘的纯代码 3D 电影镜头剖切，其中将 T1.2→T16 转动会明显闭合 9 片金属光圈叶片、在 11 片发光玻璃元件上裁剪实时 3D 折射光线，并以 60fps 重塑 MTF 与散景曲线。
- 基调：德国光学工程精度：哑光黑曜石阳极氧化金属、翡翠绿镜头镀膜、锐利如刀的金色激光光线。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/optics/ 下架构 28–36+ 个模块化 TypeScript 文件（lensPrescriptions.ts：3 个多镜片光学处方 28mm/50mm/85mm，包含表面曲率半径、折射率和阿贝数；rayTracer.ts：精确的序列式 3D 球面 Snell 折射与光圈孔径裁剪求解器，支持 RGB 色散；metrology.ts：景深近/远/超焦距、焦点呼吸和光圈相关 MTF 10/30 lp/mm 计算器）、src/scene/（barrelBuilder.ts：CNC 哑光黑电影镜头剖面外壳、黄铜 0.8 模数对焦/光圈齿轮、雕刻 CanvasTexture 距离刻度和 PL 卡口；glassElements.ts：11 个 LatheGeometry 光学玻璃元件，带祖母绿/紫罗兰 AR 菲涅尔镀膜高光和浮动对焦导轨；irisDiaphragm.ts：9 片铰接重叠钢制光圈叶片，由 T-stop 干净驱动；rayBundleMesh.ts：发光的 3D 光线管汇聚到虹彩 36×24mm CMOS 传感器上；opticsEngine.ts：Three.js 60fps 光照、0–100% 轴向爆炸、18s 光学导演样条和 preserveDrawingBuffer）、src/audio/（detentAudio.ts：程序化金属光圈咔嗒声和阻尼螺旋齿轮拟音，使用 MediaStreamDestination）、src/exporters/（objExporter.ts + webmOpticsFilm.ts）和 src/components/（TopBar.tsx、OpticsViewport.tsx、BokehAndMtfPanel.tsx、LensInspector.tsx、OpticalTimeline.tsx、ExportModal.tsx）。
  - 以清晰的 3/4 光学剖面主视角打开预合成画面，展示 50mm T1.2 定焦镜头，祖母绿-紫罗兰镀膜玻璃元件在哑光黑黄铜齿轮镜筒内闪耀，发光的金青色 3D 光学光线通过全开的 9 叶片光圈干净地折射到虹彩 CMOS 传感器上！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试全部 3 个定焦焦距（28/50/85mm）、T1.2→T16 光圈叶片闭合与光线裁剪、对焦距离 0.45m→∞ 内部元件运动、RGB 色散开关、0–100% 爆炸视图、5 个相机，以及 OBJ/PNG/WebM 导出模态框，且控制台或 WebGL 零错误。

## 变量
- [BRAND_NAME] — 光学品牌名（默认：“Kronos Optik”）。虚构的电影镜头制造商
- [LENS_MODEL] — 默认电影定焦镜头（默认：“Apo-Prime 50mm · T1.2 Cine”）。镜头型号标签
- [OPTICS_SPEC] — 光学结构徽章（默认：“11 Elements / 8 Groups · 9-Blade Iris”）。镜片数量徽章
- [RAY_BADGE] — 模拟徽章（默认：“Live 3D Ray-Trace · DoF & MTF”）。光线追踪能力徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-cinema-camera-lens-cutaway-optics（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-cinema-camera-lens-cutaway-optics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
