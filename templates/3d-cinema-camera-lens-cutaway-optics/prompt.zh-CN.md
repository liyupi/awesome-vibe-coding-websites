> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 电影摄影机镜头剖面光学

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
为 [BRAND_NAME] 打造一座博物馆级工业光学 **3D 电影摄影机镜头剖面光学工作室**，深度解剖「[LENS_MODEL]」（「[OPTICS_SPEC]」、「[RAY_BADGE]」）。整体视觉如同德国暗房光学计量实验室（`#0A0B0F` 天鹅绒哑光黑背景、`#141720` 精密遥测卡片、复消色差镀膜翡翠绿 `#10B981`、激光光线琥珀黄 `#F59E0B`、对焦刻度青蓝 `#38BDF8`）：(1) **照片级 3D 电影定焦镜头剖面（Three.js）**——CNC 加工哑光阳极氧化电影镜筒，配备 0.8 模数黄铜对焦/光圈跟焦齿轮、夜光雕刻 `ft / m` 与 `T1.2–T16` 刻度环、拉丝不锈钢 PL 卡口，以及 150° 精密扇形剖切口，清晰露出内部结构：**11 片独立建模的 `LatheGeometry` 球面、胶合双合与非球面光学玻璃镜片**（`冕牌玻璃 / 超低色散 ED / 高折射率火石玻璃`），呈现闪耀的翠绿—紫罗兰多层增透镀膜反光；精密黑色阳极氧化隔光环；**真实联动的 9 叶片重叠机械光圈**，可从全开 `T1.2` 平滑收缩至极小针孔 `T16`；随对焦距离变化（`0.45m → ∞`）真实轴向平移的浮动内对焦螺旋导轨；以及安装在后法兰焦距处的流光虹彩 **36×24mm 全画幅 CMOS 传感器**！(2) **实时 3D 多表面光学光线追踪引擎**——追踪 3D 轴上与轴外光线束（并支持一键开启**RGB 色散模式**，分离红/绿/蓝三色波长！），动态穿过全部 11 片曲面玻璃发生真实折射，被物理 9 叶片光圈孔径精准裁切，并在 CMOS 传感器平面清晰汇聚成焦点束腰！内置 3 套可选电影定焦光学处方（`50mm T1.2 普兰纳标头`、`28mm T1.5 广角反望远`、`85mm T1.4 中长焦人像`）；(3) **实时光学计量仪表盘**——交互式**对焦距离（`0.45m–∞`）**与**光圈（`T1.2–T16`）**精密控制环实时驱动**近景深 / 远景深 / 总景深与超焦距**读数、实时**猫眼虚化与 9 边形光斑模拟器**，以及随光圈收缩动态重绘的 **MTF 空间频率锐度曲线图（10/30 lp/mm）**！(4) **轴向爆炸视图（`0%–100%`）与 5 个计量机位**（`剖面光学主视角`、`侧面光具座 2D 剖面`、`9 叶片光圈微距`、`CMOS 传感器平面`、`11 镜片爆炸堆叠`）；(5) **精密机械档位触感 Web Audio**——清脆的金属 T 档光圈定位咔嗒声、跟焦时细腻阻尼的螺旋齿轮低语，以及轻柔玻璃清响（含静音开关）；以及 (6) **真实离线导出功能**——18 秒光学展示 `.webm` 影片（平滑拉焦 + 光圈收缩 + 光线追踪扫描 + 剖面环绕 + 机械档位音效！）、2 倍率光学蓝图 `.png` 与 3D `.obj` 镜头网格模型导出。

- 目标受众：电影摄影师、摄影爱好者、光学工程师、工业设计师与视觉科学创作者。
- 目标：打造令人过目难忘的纯代码 3D 电影镜头剖面实验室——当转动 T1.2→T16 时，9 片金属光圈叶片肉眼可见地闭合，实时裁切穿过 11 片发光镀膜镜片的 3D 折射光束，并以 60fps 实时重塑 MTF 曲线与焦外光斑。
- 语气与氛围：德系光学工程的精密冷峻：哑光黑曜石阳极氧化金属、翠绿镜头镀膜与凌厉如刃的金色激光光束。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在以下目录架构 28–36 个以上模块化 TypeScript 文件：src/optics/（lensPrescriptions.ts 涵盖 28mm/50mm/85mm 三套多镜片光学处方，含曲率半径、折射率与阿贝数；rayTracer.ts 精确顺序 3D 球面斯涅尔折射与光圈孔径裁切求解器，支持 RGB 色散；metrology.ts 近/远/超焦距景深、呼吸效应与随光圈变化的 MTF 10/30 lp/mm 计算器）、src/scene/（barrelBuilder.ts CNC 哑光黑电影剖切镜筒、黄铜 0.8 模数对焦/光圈齿轮、CanvasTexture 雕刻刻度环与 PL 卡口；glassElements.ts 11 片带翠绿/紫罗兰 AR 菲涅耳镀膜高光的 LatheGeometry 光学镜片及浮动对焦导轨；irisDiaphragm.ts 由 T 档精确驱动的 9 片铰接重叠钢制光圈叶片；rayBundleMesh.ts 汇聚至虹彩 36×24mm CMOS 传感器的发光 3D 光束管；opticsEngine.ts Three.js 60fps 布光、0–100% 轴向爆炸、18 秒光学导演样条运镜与 preserveDrawingBuffer）、src/audio/（detentAudio.ts 程序化金属光圈档位声与阻尼螺旋齿轮拟音，接入 MediaStreamDestination）、src/exporters/（objExporter.ts + webmOpticsFilm.ts）以及 src/components/（TopBar.tsx、OpticsViewport.tsx、BokehAndMtfPanel.tsx、LensInspector.tsx、OpticalTimeline.tsx、ExportModal.tsx）。
  - 首屏即以利落的 3/4 光学剖面主视角呈现 50mm T1.2 电影定焦镜头：哑光黑黄铜齿轮镜筒内闪耀着翠绿—紫罗兰镀膜镜片，发光的金青色 3D 光学光线束精准折射穿过全开的 9 叶片光圈，落于虹彩 CMOS 传感器之上！
  - 在 1440x900、1920x1080 与 390x844 移动端运行详尽的 Playwright 验证，逐一测试全部 3 档定焦焦段（28/50/85mm）、T1.2→T16 光圈叶片闭合与光线裁切、0.45m→∞ 对焦距离内部镜片平移、RGB 色散开关、0–100% 爆炸视图、5 个机位以及 OBJ/PNG/WebM 导出弹窗，确保零控制台与 WebGL 报错。

## 变量
- [BRAND_NAME] — 光学品牌名称（默认值："克罗诺斯光学"）。虚构电影镜头制造商
- [LENS_MODEL] — 默认电影定焦型号（默认值："Apo-Prime 50mm · T1.2 电影定焦"）。镜头型号标签
- [OPTICS_SPEC] — 光学结构徽章（默认值："11 片 8 组 · 9 叶片机械光圈"）。镜片结构数量徽章
- [RAY_BADGE] — 仿真能力徽章（默认值："实时 3D 光线追踪 · 景深与 MTF"）。光线追踪能力标签
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/3d-cinema-camera-lens-cutaway-optics（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-cinema-camera-lens-cutaway-optics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
