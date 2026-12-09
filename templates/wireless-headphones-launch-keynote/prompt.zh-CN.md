> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 无线耳机发布主题演讲

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的一场旗舰级 12 页 16:9 交互式发布主题演讲，揭晓 [MODEL_NAME]——一款在 [HQ_CITY] 工程打造、售价 [PRICE_USD] 的发烧级无线录音室耳机。整体风格仿若阳极氧化黑曜石硬件发布舞台，点缀以声学信号朱红色与暖琥珀色轮廓光；演示文稿包含实时 Three.js 旋转精密加工耳机与声波波前主视觉、可交互的 0-100% 五层驱动单元爆炸视图检视器、实时 ANC 与频率响应曲线实验室、实时零售/毛利单位经济计算器、可选的细微 Web Audio 舞台音效、键盘/滑动/G 网格/N 备注计时器/F 全屏控制，以及每页一页的干净横向 PDF 打印输出。

- 受众：消费科技创始人、硬件产品设计师、媒体简报会、零售买手，以及种子轮/A 轮硬件投资人。
- 目标：交付一场令人难忘、电影级节奏的浏览器主题演讲，以交互方式证明声学工艺，同时兼作清晰可打印的 PDF 留存资料。
- 基调：精密工程感、建筑感、克制、自信且富有触感——零营销浮夸，每一项主张都以声学测量为依据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便所有资源都能从任意子目录干净地解析。
  - 直接在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）——绝不加载远程 Google Fonts 或 CDN 脚本。
  - 将所有 12 张幻灯片的标题、遥测数据、驱动层细节、ANC 模式配置、单位经济默认值、演讲者备注和变量值集中在一个 src/content.ts 模块中。
  - 纯粹通过 Web Audio API 在 src/audio.ts 中合成微妙的、可选择启用的机械式幻灯片前进咔嗒声和定位刻度声（严格在首次用户手势之后初始化，通过右上角可见的声音开关静音/取消静音）。
  - 包含一个专用的 @media print 样式表，其中 @page { size: 16in 9in landscape; margin: 0; }、print-color-adjust: exact，隐藏交互式界面元素/备注，并将所有 12 张幻灯片每张精确渲染为一个清晰的 16:9 页面。
  - 为 Three.js WebGL 主视觉画布提供优雅的尺寸调整处理、卸载时的干净释放、指针视差倾斜，以及如果 WebGL 初始化失败时的清晰高水准 Canvas2D/SVG 声学雕塑回退方案，确保零控制台错误。

## 变量
- [BRAND] — 音频品牌名称（默认："Solis Audio"）。虚构的消费硬件品牌名称
- [MODEL_NAME] — 旗舰耳机型号（默认："Reference One"）。主打产品型号名称
- [TAGLINE] — 发布会主题标语（默认："Silence, machined to the micron."）。简短的舞台揭晓点睛之语
- [PRICE_USD] — 零售首发价格（默认："$549"）。定价页和结尾页展示的首发建议零售价
- [HQ_CITY] — 设计与工程所在城市（默认："Copenhagen"）。封面页和结尾页上的声学实验室所在地
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/wireless-headphones-launch-keynote（默认：是；删除此行即可移除）

"Pages & Sections"（页面与区块）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/wireless-headphones-launch-keynote?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
