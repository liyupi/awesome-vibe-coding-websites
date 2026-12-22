> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Parisian Patisserie Holiday Window

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个迷人的、博物馆级的 **3D 巴黎甜点店节日橱窗与定制礼盒工作室**（`[PATISSERIE_NAME]`），以致敬 `[RECIPIENT]`，来自 `[SENDER]`，献词为 `[GREETING]`。配色方案：深圣日耳曼翡翠松木木作（`#0F2922`）、温暖的巴黎暮色海军蓝（`#0B1220`）、做旧香槟金箔（`#DFB466`）、象牙大理石展示台座（`#F4ECE0`）、甘纳许浓缩咖啡色（`#2D1B14`），以及覆盆子绯红天鹅绒缎带（`#A92638`）。架构 24+ 个模块化 TypeScript 文件：(1) **全视口 Three.js 3D 镀金节日橱窗**——雕刻凹槽壁柱、镀金的 `[PATISSERIE_NAME]` 横楣招牌、带微妙霜花晕影的斜边玻璃店面橱窗、卡拉拉大理石台座，其上陈列精细的 3D 巧克力圣诞树干蛋糕（树皮纹理、蛋白霜蘑菇、撒糖粉、冬青枝）、旋转的分层柔和色马卡龙金字塔（开心果、玫瑰、香槟、可可、浆果、柠檬）、拉糖泡芙塔、微型黄铜发条旋转木马、带闪烁烛光光晕的温暖发光壁灯，以及 800 片轻柔飘移的室外雪花；(2) **4 个电影摄像机与 3 种氛围情绪**（`Vitrine Hero`、`Bûche Macro`、`Macaron Spire`、`Snowy Street`；`Twilight Gold`、`Midnight Snow`、`Candlelit Eve`），具备平滑阻尼摄像机过渡与 OrbitControls；(3) **交互式 6 件缎带礼盒编排器**——优雅的滑出式抽屉让访客将 6 款节日甜点精心装入缎面礼盒，挑选缎带颜色（Crimson Velvet / Pine Silk / Champagne Gold）与火漆印章，并看到所选礼盒在中央大理石台座上熠熠生辉；(4) **程序化法国钢片琴与缪塞特手风琴 Web Audio + `#gift=` 可分享链接 + 2x 纪念明信片 PNG 与 20s 橱窗影片 `.webm` 导出**。

- 受众：节日送礼者、创意工作室、酒店/烘焙品牌，以及 3D 网页设计爱好者。
- 目标：捕捉在雪夜将鼻尖贴在发光的巴黎糕点店橱窗上时那份怀旧的惊奇感。
- 基调：温暖的巴黎传统奢华：镀金翡翠木作、烛光下的糕点工艺、触感十足的缎带细节，以及宁静的字体排印。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './'、build: { sourcemap: false }，并将 three 拆分为独立的 manualChunk。
  - 在 src/main.tsx 中打包本地 OFL @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/vitrine/（scene.ts、storefrontMesh.ts、bucheDeNoel.ts、macaronTower.ts、croquembouche.ts、giftBoxMesh.ts、snowfall.ts、proceduralMaterials.ts、cameras.ts）、src/audio/（parisianAudio.ts 程序化钢片琴/手风琴 + 风铃 + MediaStreamDestination）、src/store/（patisserieStore.ts 含 #gift= URL 编解码器）、src/exporters/（exportPostcard.ts 2x PNG + 20s WebM）和 src/components/（VitrineHeader.tsx、CameraMoodBar.tsx、GiftBoxDrawer.tsx、DedicationModal.tsx、ExportModal.tsx）中架构 24+ 个 TypeScript 模块。
  - 始终干净地初始化标准 Three.js WebGLRenderer（绝不在 failIfMajorPerformanceCaveat 或软件渲染器探测失败时拒绝 WebGL2）；将 pixelRatio 上限设为 Math.min(window.devicePixelRatio, 1.5)。

## 变量
- [PATISSERIE_NAME] — 甜品店名称（默认："Maison Étoile"）。镀金店面横窗上的店名
- [RECIPIENT] — 收礼人（默认："Camille"）。显示在镀金丝带与礼品卡上
- [SENDER] — 寄件人署名（默认："Henri"）。署名于问候语下方
- [GREETING] — 节日献词（默认："Sweetest winter evenings and warm lights from Saint-Germain."）。礼盒卡片内的留言
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-parisian-patisserie-holiday-window（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接集中放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-parisian-patisserie-holiday-window?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
