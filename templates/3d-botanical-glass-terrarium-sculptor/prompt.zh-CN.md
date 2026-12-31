> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 植物玻璃微景观塑形工坊

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程细节保持不变。

## 简介
为 [BRAND] 构建一款宁静、富有触感的 Three.js 3D 几何玻璃植物微景观塑形器与封闭生态微气候模拟器。在洒满阳光的暖纸建筑级工作室桌面上，交互式 WebGL 舞台居中呈现 [VESSEL_TITLE]，支持切换多面体黄铜玻璃器皿，完整展现四层清晰可见的地质基质分层（鹅卵石排水层、活性炭过滤层、黄金水苔保湿层与塑形深色植物腐殖土），支持点击土壤直接种植与缩放旋转程序化 3D 蕨类叶片、天鹅绒苔藓丘、风化沉木、层叠板岩与微型蘑菇群，支持实时喷雾水汽、湿度凝露水珠与日照时辰光影切换、克制细腻的 Web Audio 玻璃喷雾与温室氛围音效，以及离线 2x PNG 纪念图版渲染导出与 JSON 造景存档读写。

- 受众：创意开发者、交互式 3D 设计师、植物美学创作者、静谧网页体验爱好者，以及探索高质感程序化 WebGL 工艺的作品集访客。
- 目标：打造首帧即呈现丰茂策划造景、60fps 流畅运行、兼具愉悦塑形与喷雾触感的浏览器原生 3D 植物工坊，并可离线导出博物馆级 2x PNG 植物纪念图版。
- 语气：宁静、富有触感、建筑感、画册编辑气质、植物学严谨克制、从容不迫，杜绝营销浮夸与占位凑字。

## 技术栈
- 框架：Vite 5 + React 18 + TS + Three.js
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './'、build.sourcemap: false 与 build.minify: 'esbuild'，确保静态产物可在任意子路径下稳定运行。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中映射 font-display、font-sans 与 font-mono。
  - 初始化 THREE.WebGLRenderer 时启用 antialias: true、alpha: false、powerPreference: 'high-performance'、preserveDrawingBuffer: true、outputColorSpace: THREE.SRGBColorSpace、toneMapping: THREE.ACESFilmicToneMapping、toneMappingExposure: 1.12 与 PCFSoftShadowMap，并将 pixelRatio 限制在 Math.min(window.devicePixelRatio, 2)。
  - 严禁使用 HalfFloatType/FloatType 离屏渲染目标、PMREMGenerator RoomEnvironment 通道或 MeshPhysicalMaterial transmission 透射通道，避免在软件 WebGL 或无头 Chromium 下渲染黑屏或暗沉；使用自定义 GLSL Fresnel + 窗景高光反射 + 程序化 Voronoi 凝露水珠 ShaderMaterial（transparent: true, depthWrite: false）搭配金属焊锡拉丝黄铜棱框表现清透建筑级玻璃质感。
  - 项目代码清晰拆分至 src/content.ts（统一维护品牌、器皿、植物物种分类、生态预设、基质层说明与工坊文案）、src/three/createVessel.ts、src/three/createSubstrate.ts、src/three/createBotanicals.ts、src/three/createGlassShader.ts、src/three/TerrariumStage.ts、src/audio/conservatoryAudio.ts、src/utils/exportKeepsake.ts，以及 src/components/ 下的模块化界面组件。
  - 当桌面端右侧工坊抽屉展开时，平滑施加水平相机构图偏移（camera.setViewOffset 或目标点偏移），确保玻璃微景观视觉居中于左侧无遮挡画布区域并留足呼吸边距。
  - 完整遵循 prefers-reduced-motion：减弱叶片微风摆动、浮尘漂移与镜头过渡速率，同时保留塑形、喷雾、日照调节与 PNG 导出全部交互功能；卸载时完整释放所有 WebGL 资源。

## 变量
- [BRAND] — 植物玻璃工坊名称（默认：「青璃器物」）。虚构的温室玻璃工作室或植物造景品牌。
- [VESSEL_TITLE] — 微景观作品编号与题名（默认：「四号 蕨苔板岩多面体」）。显示在页眉与纪念图版导出中的典藏作品名。
- [STUDIO_PLACE] — 工作室副标题（默认：「夏至温室植物工坊」）。显示于纪念图版版权落款的简短工坊署名。
- [CURATOR] — 植物塑形策展人（默认：「林栖禾」）。显示在纪念植物图版上的虚构主创署名。
- [BIOME_NOTE] — 微气候生态注解（默认：「温带云雾林封闭微气候」）。默认策划生态造景的简短生境标签。
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-botanical-glass-terrarium-sculptor（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案以默认变量为例撰写。如果你的变量值不同，请按同样篇幅、语气与结构重写每一处标题、段落、标签与画面内容；布局、色彩、字体与动效保持原规范不变。
将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-botanical-glass-terrarium-sculptor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
