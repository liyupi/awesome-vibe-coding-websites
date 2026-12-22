> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 影棚灯光模拟器

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（[STUDIO_NAME]，[CITY]）打造一款精密的三维 Three.js 摄影与电影级灯光模拟器。置于由钨丝主光琥珀、冰青轮廓光与电影品红色片照亮的黑曜石暗房无缝影棚中，用户可环绕浏览实时 3D 影棚舞台，切换 4 款雕塑感拍摄主体（默认：[DEFAULT_SUBJECT]），自由拖拽或旋钮微调 4 盏独立影棚灯具（主光、辅光、轮廓光、顶部柔光箱），调节开尔文色温（2700K-7500K）、色片滤光、亮度、光束角与相机焦距（24mm-135mm），一键切换 5 种经典布光预设，实时查看 RGB 曝光直方图与同步 2D 俯视布光图，开启克制的可选 Web Audio 快门/旋钮机械阻尼声效，并支持离线导出高清影棚布光方案 PNG 图纸。

- 受众：摄影师、影视创作者、灯光师、灯光指导、静物拍摄工作室，以及规划拍摄或教授布光工艺的 3D 艺术家。
- 目标：提供一款具触感、物理关系清晰的 3D 布光工作台，首帧即呈现旗舰级电影器材仪器的质感，并能导出真正可供片场使用的布光图纸。
- 语调：技术化、电影感、具触感、精密校准，摒弃一切杂乱元素。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保打包后的所有资源在任意子目录中正常运行。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 初始化 WebGLRenderer 时开启 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap 与 ACESFilmicToneMapping，并在 WebGL 不可用时提供整洁的 Canvas2D 降级方案——确保零控制台报错。
  - 将品牌变量、布光预设（伦勃朗光、蝴蝶光、暗黑分割光、霓虹轮廓光、商业高调光）、拍摄主体定义、色片色板与相机规格集中存放在 src/content.ts 中。
  - 在 src/audio.ts 中纯通过 Web Audio API 实现克制的可选机械旋钮滴答声与相机快门音效（在首次用户手势后初始化，并由顶栏显眼的音效开关控制）。
  - 直接从实际渲染画布实时计算 RGB 曝光直方图（干净节流至约 ~8fps 或仅在参数变更时刷新），并实现真正的离线 2x PNG 导出，将 3D 渲染画面 + 带标注的 2D 俯视布光图 + 色温/距离/光比参数表合成为一体。

## 变量
- [BRAND] — 影棚软件品牌（默认：「流明灯控」）。虚构的电影级布光软件名称
- [STUDIO_NAME] — 摄影棚编号（默认：「04 号棚」）。顶部遥测栏中的摄影棚徽章
- [DEFAULT_SUBJECT] — 默认主打拍摄主体（默认：「雕塑人像胸像」）。初始置于展台上的 3D 主体
- [CITY] — 影棚城市标识（默认：「洛杉矶」）。导出布光图纸上的城市署名
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-studio-lighting-simulator 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-studio-lighting-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
