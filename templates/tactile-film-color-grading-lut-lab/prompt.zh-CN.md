> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感胶片调色 LUT 实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[CONSOLE_MODEL]、'[PIPELINE_BADGE]'、默认胶片 '[DEFAULT_STOCK]'）打造的真实暗房电影调色与 3D LUT 工作室桌面。执行真正的实时 HTML5 Canvas 像素调色、实时 RGB 分量图/直方图波形监视器、可拖拽的 Before/After 分屏对比，以及真实的 .cube 3D LUT + 2x 调色 PNG 导出。

- 受众：调色师、独立电影人、摄影师、创意技术专家和 UI 工艺爱好者。
- 目标：提供一个明确可触、零延迟的硬件调色界面，让每个色轮、胶片模拟开关和推子都能可见地改变真实 Canvas 像素和实时技术波形监视器。
- 基调：广播级 DI 调色套件——精密阳极氧化铝硬件、荧光波形监视器、沉静的掌控感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/ibm-plex-sans（400、500、600）和 @fontsource/ibm-plex-mono（400、500、600）。
  - 使用 HTML5 Canvas 100% 在客户端实现所有图像调色、程序化电影测试板合成、RGB Parade / Waveform / Luminance Histogram 示波器计算、.cube 3D LUT 文本生成（有效的 17x17x17 Adobe/Iridas .cube 格式）以及 2x 调色 PNG 导出。

## 变量
- [BRAND] — 调色工作室工具名称（默认：“ChromaDeck 35”）。虚构的电影调色控制台名称
- [BRAND_SLUG] — 小写导出文件前缀（默认：“chromadeck”）。用于下载的 .cube 和 .png 文件名
- [CONSOLE_MODEL] — 硬件面板型号标签（默认：“CD-350 Broadcast DI Console”）。顶栏雕刻的型号代码
- [DEFAULT_STOCK] — 默认激活的胶片乳剂（默认：“Amber Daylight 250D”）。初始激活的胶片预设
- [PIPELINE_BADGE] — 色彩管线状态徽章（默认：“Rec.709 / D65 · 17pt .CUBE”）。等宽遥测读数
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/tactile-film-color-grading-lut-lab（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tactile-film-color-grading-lut-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
