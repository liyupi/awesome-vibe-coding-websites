> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 当代雕塑博物馆

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个可行走、可环绕的 Three.js 3D 当代艺术画廊展亭，为 [BRAND] 呈现由 [CURATOR_NAME] 在 [CITY] 策划的展览“[EXHIBITION_TITLE]”。展亭置于阳光充沛的粗野主义洞石混凝土中庭内，头顶的板条天窗百叶投下戏剧性的温暖光束，洒落在五件原创程序化 3D 雕塑装置上。访客可自由环绕/平移，点击任意雕塑或按数字键 1–5（或使用 Prev/Next 导览箭头），平滑滑入亲密的画廊取景，并伴随滑出的策展说明牌抽屉；可在 Morning Skylight、Noon Zen 和 Evening Gallery Spotlights 之间切换建筑照明；通过交互式 2D Pavilion Minimap 导航；开启微妙的可选 Web Audio 共振画廊谐波；并打开可打印的 Exhibition Catalog 视图。

- 受众：博物馆、当代艺术画廊、建筑工作室、文化基金会，以及展示空间 3D 展览的数字艺术家。
- 目标：在第 1 帧即实现宁静的建筑博物馆氛围——真实的阳光混凝土、温暖的洞石纹理、博物馆级程序化雕塑，以及丝滑的相机编排。
- 基调：建筑般的宁静、策展的智识、温暖的画廊日光、克制的博物馆字体排印。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源可在任意子目录中正常工作。
  - 在 src/main.tsx 中直接导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 WebGLRenderer，启用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 失败时提供清晰的 Canvas2D 建筑立面回退方案——控制台零错误。
  - 为中庭墙面、基座和抛光水磨石地板生成程序化洞石石灰岩和磨光混凝土 CanvasTextures，使画廊具有触感和阳光充盈感，而非扁平无纹理的多边形。
  - 在 src/content.ts 中集中管理品牌变量、全部 5 个雕塑装置（标题、尺寸、材料、策展文章、相机焦点坐标）、灯光氛围和键盘快捷键（1-5、←/→、Esc）。
  - 完全在 src/audio.ts 中通过 Web Audio API 合成微妙的可选共振青铜钟声 / 环境房间和声（在用户手势时初始化，默认静音，配有平静的 Sound 开关），外加一个干净的 @media print 展览图录模态框。

## 变量
- [BRAND] — 博物馆或画廊名称（默认："Fondazione Sol"）。虚构的当代艺术基金会名称
- [EXHIBITION_TITLE] — 展览标题（默认："Gravity & Sunlit Form"）。当前雕塑展标题
- [CURATOR_NAME] — 策展人署名（默认："Elena Marchetti"）。画廊展牌上的虚构策展人姓名
- [CITY] — 博物馆所在城市（默认："Milan"）。页眉和印刷图录中的城市署名
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-contemporary-sculpture-museum（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-contemporary-sculpture-museum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
