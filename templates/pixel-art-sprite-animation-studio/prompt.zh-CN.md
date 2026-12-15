> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 像素艺术精灵动画工作室（Pixel Art Sprite Animation Studio）

请完全按照以下描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的一间质感丰富、深炭灰色的 Pixel Art & Sprite Sheet Animation Studio（像素艺术与精灵表动画工作室）（以 '[SPRITE_NAME]'、'[CANVAS_DIM]'、调色板 '[PALETTE_NAME]' 开场）。风格仿照一款备受喜爱的复古现代游戏开发工作室工具（温暖的深浓缩咖啡-石板色 UI、清晰锐利的像素级最近邻渲染、金琥珀色的激活工具高亮、薄荷色的洋葱皮指示器），它提供：(1) 顶部工作室栏（品牌、4 个预加载动画精灵切换器、画布尺寸 16×16 / 32×32 / 48×48、水平/垂直镜像对称开关、像素网格开关、洋葱皮开关、撤销/重做、导出弹窗），(2) 左侧质感工具与复古调色板栏（10 个真实像素工具及快捷键提示 + 笔刷大小 1–3px + 前景/背景色板 + 5 套精选 16 色复古调色板 + 自定义十六进制取色器），(3) 占据主导的中央可缩放最近邻像素画布，显示当前帧，带有清晰的透明棋盘格、可选的像素网格、对称轴参考线，以及半透明着色的洋葱皮上一帧/下一帧，(4) 右侧实时动画预览与多图层堆栈（上方：在深色/浅色/平铺背景上以 1x/2x/4x 实时播放的动画精灵预览，带 1–24 FPS 的 FPS 滑块和播放/暂停；下方：多图层面板，支持添加/删除/重排/合并/可见性/不透明度），以及 (5) 停靠在底部的多帧动画时间轴（可点击的帧缩略图、添加/复制/删除/重排帧、帧数徽章），外加真正的离线导出（水平精灵表 `.png`、8x/16x 最近邻 `.png`、可复制的 CSS `@keyframes` 精灵代码，以及 JSON Atlas）。

- 受众：独立游戏开发者、像素艺术家、复古爱好者、网页动画构建者，以及 game-jam 团队。
- 目标：交付一个真正有趣、超清晰的浏览器像素艺术与精灵动画工作站，打开第 1 帧即可立即使用，并能离线导出可直接用于生产的游戏资产。
- 基调：质感十足的独立游戏开发工艺、清晰的像素完美、温暖的复古现代清晰感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个快速的纯 TypeScript 像素帧缓冲引擎（src/engine/pixelEngine.ts），支持每帧的 Uint32/hex RGBA 图层网格、Bresenham 直线/矩形/椭圆光栅化、基于栈的洪水填充、2x2 Bayer 抖动笔刷、颜色变亮/变暗色调工具、水平/垂直镜像对称盖章、带不透明度的图层合成，以及 50 步撤销/重做 + localStorage 持久化。
  - 在 src/content.ts 中手工制作 4 个真正迷人、细节丰富、可识别的多帧 32×32 动画精灵（使用紧凑的调色板索引字符串网格，使其看起来像真正的独立游戏像素艺术——而不是随机色块！）：(1) Cyber Runner（6 帧充满活力的霓虹护目镜奔跑循环，带围巾和阴影图层——加载时默认显示！），(2) Cozy Campfire（4 帧闪烁火焰和余烬循环，带木柴和光晕图层），(3) Retro Mecha Walker（6 帧装甲机甲行走循环），(4) Arcane Potion Vial（4 帧冒泡水晶瓶）。
  - 在所有画布（编辑器画布、实时预览框、时间轴帧缩略图，以及导出的 8x/16x PNG 和精灵表）上强制使用 `image-rendering: pixelated` 和 `ctx.imageSmoothingEnabled = false`，使像素在每个缩放级别都锐利无比。
  - 在一个干净的 Export Studio 模态框中实现真正的离线导出：(1) 水平精灵表 `.png` 下载（宽度 = N * W，高度 = H），支持 1x/4x/8x，(2) 当前帧清晰的 8x/16x `.png`，(3) 可复制的 CSS `@keyframes` 精灵动画片段，带实时迷你 CSS 预览，以及 (4) JSON Sprite Atlas 元数据。
  - 尊重 prefers-reduced-motion（允许干净地切换播放），并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 像素工作室品牌名（默认："SpriteForge"）。虚构的像素艺术工具名称
- [SPRITE_NAME] — 默认精灵项目名（默认："Cyber Runner (6f)"）。初始动画精灵预设标题
- [CANVAS_DIM] — 默认像素网格尺寸（默认："32×32 px"）。当前画布分辨率徽章
- [PALETTE_NAME] — 默认复古调色板名称（默认："Neon Arcade 16"）。初始激活的 16 色色板集
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/pixel-art-sprite-animation-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/pixel-art-sprite-animation-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
