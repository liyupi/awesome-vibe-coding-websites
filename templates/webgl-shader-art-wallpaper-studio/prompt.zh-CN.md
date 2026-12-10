> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# WebGL 着色器艺术壁纸工作室

完全按照以下描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND]（[EDITION_TAG]、[STUDIO_HANDLE]）的浏览器原生 Three.js 自定义 GLSL 片元着色器艺术与壁纸生成工作室。整体以极简哑光黑曜石（matte obsidian）为框架，让发光的程序化着色器艺术作品占据约 70% 的视口；用户可在 6 个真正的 GPU 片元着色器引擎之间实时切换（Liquid Chrome Ripples、Chromatic Aurora Silk、Glass Caustics、Kinetic Halftone Matrix、Iridescent Soap Film、Voronoi Crystal Prism），通过光标移动让着色器场平滑泛起涟漪，调节 Turbulence、Chromatic Dispersion、Film Grain、Speed、Zoom Scale，以及 6 套精选的 4 色标（4-stop）调色板（外加单独的十六进制色标选择器），切换输出宽高比画框（16:9 4K Desktop、4:5 Editorial Poster、1:1 Album Cover、9:16 Mobile），在滑出式代码抽屉中查看并复制当前生效的 GLSL 片元着色器代码，并导出真正离线的高分辨率 2x/4K PNG 作品。

- 受众：品牌设计师、独立创作者、创意编程者、音乐人和 Web 开发者，用于制作定制主视觉背景、海报、专辑封面和 4K 壁纸。
- 目标：在第 1 帧就呈现令人着迷、画廊级的实时 GPU 着色器之美，并配以触感十足的参数控制和真正的离线 4K PNG 导出。
- 基调：极简暗色创意编程仪器——利落的单色框架让明亮的程序化色彩独占全部焦点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源在任何子路径下都能正确解析。
  - 在 src/main.tsx 中直接导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 WebGLRenderer，启用 antialias: true、preserveDrawingBuffer: true，并在 WebGL 失败时提供丰富的 Canvas2D 程序化渐变回退方案——验证 6 个 GLSL 片段着色器中的每一个都能干净编译，且零 WebGL 警告或控制台错误。
  - 在 src/shaders.ts 中编写 6 个真正不同、丝滑流畅的 GLSL ES 1.00/3.00 兼容片段着色器，接受 uniform float uTime、vec2 uResolution、vec2 uMouse、float uTurbulence、float uDispersion、float uGrain、float uScale 和 vec3 uColorA/B/C/D。
  - 在 src/content.ts 中集中管理品牌变量、6 个着色器引擎元数据条目、6 套精选 4 色阶调色板（Obsidian Prism、Solar Vermilion、Glacial Mint、Cobalt Ultraviolet、Velvet Amber、Iridescent Pearl）以及宽高比导出预设。
  - 通过将活动着色器渲染到与所选宽高比匹配的离屏/调整尺寸的 WebGL 目标（最高 3840x2160 或 2 倍清晰画布分辨率）并触发即时 PNG 下载，实现真正的离线高分辨率 PNG 导出。

## 变量
- [BRAND] — 着色器工作室名称（默认：“ChromaGL”）。虚构的创意编程艺术工作室名称
- [EDITION_TAG] — 引擎版本胶囊标签（默认：“GLSL STUDIO V2”）。紧邻字标旁的紧凑等宽徽章
- [STUDIO_HANDLE] — 水印／元数据句柄（默认：“@chromagl”）。用于导出作品元数据的可选低调句柄
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/webgl-shader-art-wallpaper-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/webgl-shader-art-wallpaper-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
