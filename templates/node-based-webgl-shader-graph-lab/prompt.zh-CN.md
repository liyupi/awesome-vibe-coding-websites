> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 基于节点的 WebGL 着色器图实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个超复杂的可视化基于节点的 WebGL 程序化着色器与材质创作 IDE，预加载 '[SHADER_NAME]'（[TARGET_API]，[EXPORT_RES]）。整体以深邃的光学工作室石墨色（`#0C0E13`）为框架，搭配石板色节点卡片（`#151922`）、按类型着色的端口（Float 青色、Vec2 翡翠绿、Vec3 琥珀色、Color 品红色）以及细微的网格点阵，将可交互的无限平移/缩放贝塞尔节点图画布与实时 Three.js WebGL 3D 材质预览舞台及实时 GLSL 编译器配对。每一次节点编辑、滑块拖动、色带停靠点微调或连线操作，都会触发真实的拓扑 DAG 遍历，编译出真实、有效的 GLSL 片元代码，并以 60fps 无闪烁地热更新 Three.js `ShaderMaterial`。包含 20+ 种功能节点类型，涵盖输入（`UV`、`Time`、`WorldNormal`、`ViewDir`、`Fresnel`）、程序化（`SimplexNoise2D`、`VoronoiCells`、`FBM`、`DomainWarp`、`Checker`、`Stripes`、`RadialGradient`）、颜色（`ColorRamp` 含多停靠点交互式渐变编辑器、`MixRGB`、`HSVShift`、`PaletteCosine`）、数学（`Add/Mul/Sin/Pow/Smoothstep/Clamp`、`VecCompose`）以及输出（`MaterialOutput` 含 BaseColor、Emission、Roughness、BumpHeight、Displacement）。预加载 6 个博物馆级程序化材质图（Iridescent Domain Warp、Bioluminescent Voronoi Reef、Anodized Brushed Titanium、Topographic Magma Vein、Dichroic Frosted Glass、Sculpted Carrara Marble）、5 个可切换的 3D 预览网格（Torus Knot、Sphere、Animated Cloth Wave、Rounded Cube、Flat 2D Seamless Tile）并支持轨道/线框/自动旋转/时间暂停、实时语法高亮的 Generated GLSL 抽屉，以及真正的离线导出（`.glsl` 片元着色器、可直接放入的 Three.js `ShaderMaterial` `.ts`、离屏渲染的 **2K 无缝 `.png` 纹理烘焙**，以及 `.json` 图保存/加载）。

- 受众：创意编程者、WebGL/Three.js 开发者、技术美术、游戏工作室和交互设计机构。
- 目标：交付一个真正的、视觉上令人着迷的浏览器着色器图编译器，其中连线节点确实能编译并实时渲染 3D 程序化着色器，达到 60fps。
- 基调：光学暗房般的精准、技术工艺、光芒四射的程序化 3D 展示、零废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 14+ 个模块化 TypeScript 文件（nodeRegistry.ts 定义 20+ 个带端口类型和 GLSL 模板的类型化着色器节点，glslLibrary.ts 包含干净可复用的 GLSL Simplex/Voronoi/FBM/HSV/Fresnel 函数，glslCompiler.ts 拓扑 DAG 编译器，支持 float<->vec3 类型自动转换、循环拒绝和 uniform 提取，preview3d.ts Three.js WebGL 渲染器，带工作室轮廓光和离屏 2048x2048 纹理烘焙器）、src/presets/（shaderGraphs.ts 包含 6 个丰富的互连多节点图）、src/store/（graphStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、NodePalette.tsx、GraphCanvas.tsx、PreviewViewport.tsx、NodeInspector.tsx、GlslCodeDrawer.tsx）和 src/exporters/（exportShader.ts）。
  - 在 src/components/GraphCanvas.tsx 中，支持平滑节点拖拽、带类型兼容颜色辉光的端口到端口贝塞尔连线拖拽、点击连线删除/断开、画布平移/缩放 + Fit-to-View 按钮，以及关键节点上的内联实时迷你滑块。
  - 保证所有 6 个预设和所有节点组合的 GLSL 编译 100% 有效：通过 WebGL 错误检查验证着色器编译，并在编译器状态胶囊中优雅地显示任何警告，同时保持最后一个有效着色器渲染。
  - 在 src/engine/preview3d.ts 中，以高视觉保真度渲染 3D 预览网格（Blinn-Phong 平滑光照 + Fresnel 轮廓 + 来自 BumpHeight 的程序化凹凸扰动 + 来自 Displacement! 的顶点位移），使第一帧看起来惊艳。
  - 实现真正的离线导出：原始 `.glsl`、可复制/下载的 Three.js `ShaderMaterial` `.ts`、通过 WebGL 离屏渲染目标烘焙的真实 2048×2048 无缝 `.png`，以及 `.json` 图保存/加载。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对所有 6 个预设、网格切换、节点参数调整、实时 GLSL 抽屉和导出进行彻底验证，确保零 WebGL/控制台错误。

## 变量
- [BRAND] — 着色器工作室名称（默认："PrismGraph"）。虚构的着色器图 IDE 名称
- [SHADER_NAME] — 默认着色器图标题（默认："Iridescent Domain Warp"）。初始加载的程序化着色器预设
- [TARGET_API] — 着色器目标标签（默认："GLSL ES 3.0 / Three.js"）。目标图形 API 徽章
- [EXPORT_RES] — 纹理烘焙分辨率标签（默认："2048×2048 Seamless"）。烘焙纹理导出分辨率徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/node-based-webgl-shader-graph-lab（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/node-based-webgl-shader-graph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
