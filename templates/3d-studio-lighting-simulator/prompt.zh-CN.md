> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 工作室灯光模拟器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个为 [BRAND]（[STUDIO_NAME]，[CITY]）打造的精准 Three.js 3D 摄影与电影摄影灯光模拟器。场景设于黑曜石暗房天幕舞台（cyclorama stage）内，由钨丝主光琥珀（Tungsten Key Amber）、冰青轮廓光（Ice Cyan Rim）和电影洋红滤色片（Cinema Magenta gels）照亮；用户可环绕一个实时 3D 舞台，舞台上有 4 个可选雕塑感主体（默认 [DEFAULT_SUBJECT]），可拖动或通过旋钮调节 4 盏独立影棚灯（主光 Key、补光 Fill、轮廓光 Rim、顶部柔光箱 Overhead Softbox），调节开尔文色温（2700K-7500K）、滤色片、强度、光束角和相机焦距（24mm-135mm），切换 5 种经典灯光预设，读取实时 RGB 曝光直方图 + 同步的 2D 俯视灯光示意图，触发细微的可选启用 Web Audio 快门/档位咔哒声，并离线导出清晰的高 DPI 影棚灯光布光图 PNG。

- 受众：摄影师、电影制作人、灯光师（gaffer）、灯光指导、产品影棚，以及规划拍摄或教授灯光技艺的 3D 艺术家。
- 目标：提供一个触感真实、物理上清晰可读的 3D 灯光工作台，首帧即呈现旗舰级电影器材的观感，并能导出真正可用的灯光布光图。
- 基调：技术性、电影感、触感、精准校准、零杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，使所有打包资源可从任意子目录正常工作。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 使用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping 初始化 WebGLRenderer，并在 WebGL 不可用时提供干净的 Canvas2D 回退方案——控制台零错误。
  - 在 src/content.ts 中集中管理品牌变量、灯光预设（伦勃朗光（Rembrandt）、蝴蝶光（Butterfly）、分裂暗调（Split Noir）、霓虹轮廓光（Neon Rim）、高调商业光（High-Key Commercial））、拍摄对象定义、色纸色板（gel swatches）和相机规格。
  - 在 src/audio.ts 中纯粹通过 Web Audio API 实现细微的可选机械拨盘咔嗒声和相机快门声（在首次手势后初始化，由可见的顶栏 Sound 开关控制）。
  - 从实际渲染的画布计算实时 RGB 曝光直方图（干净地节流至约 8fps 或在控件变化时更新），并实现真正的离线 2x PNG 导出，组合 3D 渲染帧 + 带标注的 2D 俯视灯光布局图 + Kelvin/距离/光比规格表。

## 变量
- [BRAND] — 工作室软件品牌（默认："LumenRig"）。虚构的电影灯光软件名称
- [STUDIO_NAME] — 摄影棚标识（默认："Stage 04"）。顶部遥测栏中的摄影棚徽章
- [DEFAULT_SUBJECT] — 默认主视觉工作室主体（默认："Sculpted Bust"）。初始加载到基座上的 3D 主体
- [CITY] — 工作室城市标记（默认："Los Angeles"）。导出灯光布置图上的城市署名
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-studio-lighting-simulator（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-studio-lighting-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
