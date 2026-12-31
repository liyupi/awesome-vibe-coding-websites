> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 深海载人潜器海沟探索器

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程细节保持不变。

## 简介
为 [BRAND] 构建一款博物馆级交互式 Three.js 3D 深海科考载人潜器与深渊海沟声纳地形探索器。全视口 WebGL 舞台呈现 [VESSEL_NAME] 穿越 [TRENCH_NAME]，从暮光带（200m）一路下潜至超深渊海沟底部（10,900m）的完整过程，内置多部件程序化钛合金耐压球舱、安全赭色浮力整流罩、双关节液压采样机械臂、可旋转导管推进器、双束体积聚光灯锥、漂浮生物发光海雪、海底热液烟囱、实时 3D 主动声纳测深扫频着色器、实时静水压遥测 HUD、纯代码 Web Audio 声纳与耐压壳应力音频合成，以及离线 2x PNG 任务遥测图版与 JSON 下潜日志导出。

- 受众：交互式 3D Web 爱好者、创意开发者、海洋科学教育者、科学可视化工作室，以及探索高水准浏览器端 WebGL 应用的访客。
- 目标：打造流畅 60fps 的浏览器原生 3D 海洋科考模拟器，首屏即呈现强烈戏剧张力，支持沉浸式深度驾驶与机械结构检视，并可在离线状态下导出高分辨率任务遥测图版。
- 语气：科学严谨、电影级质感、精密工程化、在深渊高压下沉着克制，杜绝空洞营销腔或占位凑字。

## 技术栈
- 框架：Vite 5 + React 18 + TS + Three.js
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './'、build.sourcemap: false 与 build.minify: 'esbuild'，确保静态文件在任意子路径下稳定运行。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/ibm-plex-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中映射 font-display、font-sans 与 font-mono。
  - 初始化 THREE.WebGLRenderer 时配置 antialias: true、alpha: false、powerPreference: 'high-performance'、preserveDrawingBuffer: true、outputColorSpace: THREE.SRGBColorSpace、toneMapping: THREE.ACESFilmicToneMapping 与 toneMappingExposure: 1.22，将 pixelRatio 限制在 Math.min(window.devicePixelRatio, 2)。
  - 避免使用 HalfFloatType/FloatType 离屏渲染目标、PMREMGenerator RoomEnvironment 通道与 MeshPhysicalMaterial transmission 透射通道，确保场景在软件 WebGL 或无头 Chromium 下依然具备饱满金属反差、绝不黑屏；通过程序化 CanvasTexture 凹凸/粗糙度/反照率贴图与多光源深渊布光系统实现精致 PBR 表面质感。
  - 代码结构清晰拆分至 src/content.ts（统一管理品牌、潜器、海沟、水层带、样本与任务文案）、src/three/createSubmersible.ts、src/three/createTrenchTerrain.ts、src/three/createOceanEffects.ts、src/three/SubmersibleStage.ts、src/audio/abyssalAudio.ts、src/utils/exportDiveLog.ts，以及 src/components/ 下的模块化 HUD 组件。
  - 完整遵循 prefers-reduced-motion：开启减弱动态效果时降低环境浮沉、海雪漂移速率与镜头过渡速度，同时保留全部交互驾驶、声纳扫描与导出功能。
  - 仅在 Canvas WebGL 上下文创建失败时展示简洁降级提示，并在组件卸载时完整释放所有几何体、材质、贴图与 AnimationFrame 句柄。

## 变量
- [BRAND] — 海洋科考机构名称（默认：「深渊勘测院」）。虚构的深海科考机构或远征队名称。
- [VESSEL_NAME] — 载人潜器呼号（默认：「沧溟七号 DSV-7」）。虚构的深海科考载人潜器代号。
- [TRENCH_NAME] — 深渊海沟勘测区（默认：「克马德克裂谷扇区」）。正在执行测绘任务的海沟或洋脊扇区。
- [MISSION_CODE] — 科考潜次编号（默认：「HD-09 深渊测绘」）。显示于 HUD 与导出任务图版的简短代号。
- [LEAD_PILOT] — 首席潜航员（默认：「林昭宁博士」）。显示在任务遥测与下潜日志导出中的虚构主潜航员姓名。
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-deep-sea-submersible-trench-explorer（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案以默认变量为例撰写。如果你的变量值不同，请按同样篇幅、语气与结构重写每一处标题、段落、标签与画面内容；布局、色彩、字体与动效保持原规范不变。
将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-deep-sea-submersible-trench-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
