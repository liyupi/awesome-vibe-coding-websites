> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 基于节点的 WebGL 着色器图实验室

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造一套高复杂度可视化节点式 WebGL 程序化着色器与材质创作 IDE，默认预载「[SHADER_NAME]」（[TARGET_API]，[EXPORT_RES]）。整体置身深邃光学暗房石墨底色（`#0C0E13`）、板岩节点卡片（`#151922`）、按数据类型区分的端口着色（Float 青色、Vec2 翡翠绿、Vec3 琥珀金、Color 品红）与微光点阵网格之中，将可无限平移缩放的贝塞尔节点图画布、实时 Three.js WebGL 3D 材质预览舞台与实时 GLSL 编译器深度耦合。每一次节点编辑、滑块拖动、色带节点调节或连线变更，都会触发真实的拓扑 DAG 遍历，编译出语法合法的 GLSL 片元着色器代码，并在 60fps 下零闪烁热更新 Three.js `ShaderMaterial`。内置 20 余种功能完备的节点类型，覆盖输入（`UV`、`Time`、`WorldNormal`、`ViewDir`、`Fresnel`）、程序化纹理（`SimplexNoise2D`、`VoronoiCells`、`FBM`、`DomainWarp`、`Checker`、`Stripes`、`RadialGradient`）、色彩（带多色标交互梯度编辑器的 `ColorRamp`、`MixRGB`、`HSVShift`、`PaletteCosine`）、数学（`Add/Mul/Sin/Pow/Smoothstep/Clamp`、`VecCompose`）与输出（含 BaseColor、Emission、Roughness、BumpHeight、Displacement 的 `MaterialOutput`）。预载 6 套博物馆级程序化材质节点图（虹彩域扭曲、生物荧光沃罗诺伊礁石、阳极氧化拉丝钛金属、等高线岩浆脉络、二向色磨砂玻璃、雕塑卡拉拉大理石），提供 5 种可切换 3D 预览网格（环形结、球体、动态布料波浪、圆角立方体、平面 2D 无缝贴图）并支持自由环绕/线框/自动旋转/暂停时间，附带实时语法高亮生成 GLSL 代码抽屉，以及真正的离线导出（`.glsl` 片元着色器、开箱即用的 Three.js `ShaderMaterial` `.ts`、离屏渲染烘焙的 **2K 无缝 `.png` 贴图**与 `.json` 节点图保存/载入）。

- 受众：创意编程开发者、WebGL/Three.js 工程师、技术美术（TA）、游戏工作室及交互设计机构。
- 目标：交付一款真实可用、视觉摄人心魄的浏览器着色器节点图编译器，连线即实时编译并以 60fps 渲染 3D 程序化着色器。
- 调性：光学暗房级精密感、硬核技术匠艺、流光溢彩的程序化 3D 呈现、零冗余装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中架构 14 个以上模块化 TypeScript 文件：src/engine/（nodeRegistry.ts 定义 20 余种带端口类型与 GLSL 模板的着色器节点；glslLibrary.ts 收录纯净可复用的 GLSL Simplex/Voronoi/FBM/HSV/Fresnel 函数库；glslCompiler.ts 拓扑 DAG 编译器，支持 float<->vec3 类型自动转换、环路检测与 uniform 提取；preview3d.ts Three.js WebGL 渲染器，含影棚轮廓光与离屏 2048x2048 贴图烘焙器）、src/presets/（shaderGraphs.ts 内含 6 套丰富互连的多节点材质图）、src/store/（graphStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、NodePalette.tsx、GraphCanvas.tsx、PreviewViewport.tsx、NodeInspector.tsx、GlslCodeDrawer.tsx）以及 src/exporters/（exportShader.ts）。
  - 在 src/components/GraphCanvas.tsx 中实现流畅节点拖拽、带类型兼容辉光反馈的端口到端口贝塞尔连线拖拽、点击连线断开/删除、画布平移缩放与「适配视图」按钮，以及关键节点上的内联实时迷你滑块。
  - 确保全部 6 套预设及任意节点组合均实现 100% 合法 GLSL 编译：通过 WebGL 错误检查校验着色器编译结果，在编译器状态胶囊中优雅展示警告同时保持上一个有效着色器继续稳定渲染。
  - 在 src/engine/preview3d.ts 中以高视觉保真度渲染 3D 预览网格（结合 Blinn-Phong 平滑光照 + Fresnel 边缘轮廓光 + 来自 BumpHeight 的程序化凹凸法线扰动 + 来自 Displacement 的顶点位移！），令首帧画面即刻惊艳全场。
  - 实现真正的离线导出：原生 `.glsl`、可复制/下载的 Three.js `ShaderMaterial` `.ts`、经 WebGL 离屏渲染目标烘焙的真实 2048×2048 无缝 `.png` 贴图，以及 `.json` 节点图保存/载入。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端与 prefers-reduced-motion 全面验证全部 6 套预设、网格切换、节点参数调节、实时 GLSL 代码抽屉与导出流程，确保零 WebGL/控制台报错。

## 变量
- [BRAND] — 着色器工作室名称（默认值：「棱镜图坊」）。虚构的着色器节点图 IDE 名称
- [SHADER_NAME] — 默认着色器图标题（默认值：「虹彩域扭曲」）。初始加载的程序化着色器预设
- [TARGET_API] — 着色器目标标签（默认值：「GLSL ES 3.0 / Three.js」）。目标图形 API 徽章
- [EXPORT_RES] — 贴图烘焙分辨率标签（默认值：「2048×2048 无缝贴图」）。烘焙贴图导出分辨率徽章
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/node-based-webgl-shader-graph-lab 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/node-based-webgl-shader-graph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
