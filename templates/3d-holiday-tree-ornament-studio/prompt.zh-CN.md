> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 节日树与装饰品工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
由 [ATELIER_NAME] 打造终极、值得画廊收藏的 **Three.js 3D 互动圣诞树装饰与礼物拆封工坊**，为 [RECIPIENT_NAME] 精心装饰，来自 [SENDER_NAME]（'[TREE_DEDICATION]'）。风格仿若精致的巴黎假日工坊（`#09120E` 深天鹅绒常青沙龙、`#111E18` 深松木 UI 玻璃、`#E6C478` 香槟箔金、`#C42B37` 猩红漆器彩球、`#FAF6EE` 暖奶油象牙墨、`#9CD8FF` 霜晶微光），打造一场格外繁茂、欢欣的 20+ 模块 Three.js 体验：(1) **体积感繁茂 3D 云杉树与沙龙布景** — 丰富层叠的有机松枝（数百个带角度的实例化枝条/针叶簇，配有细微雪霜撒粉滑块，绝非扁平光滑的圆锥体！）、螺旋缎面香槟丝带花环、180+ 暖光闪烁小灯，由自定义柔和散景叠加辉光着色器驱动，含 4 种实时闪烁模式（`Candlelight Breathe`、`Spiral Cascade`、`Starlight Twinkle`、`Steady Warmth`）、一盏点亮的多点 **水晶星树顶**、编织象牙树裙铺于温暖人字拼花地板上、柔和漂浮的金色散景尘埃，以及 4 个精美包装的 3D 礼盒依偎在下层枝条下；(2) **直接射线投射点击悬挂 3D 装饰品放置** — 初始加载时预装饰 28 个精选装饰品，让主视觉镜头如编辑杂志般惊艳！访客从 6 种程序化 PBR 装饰品类型中选择（`Hand-Blown Glass Bauble` 含 5 种漆色、`Faceted Crystal Snowflake`、`Burnished Brass Bell`、`Vintage Candy Cane`、`Velvet Ribbon Bow`、`Golden Wish Medallion` 承载简短自定义心愿词！），并点击 3D 树冠的任意位置，在该精确 3D 点悬挂新装饰品，带逼真的轻柔钟摆摆动、闪光迸发，以及细腻的 Web Audio 玻璃叮当声 + 竖琴泛音；还支持 `Undo`、`Clear Extras` 和 `Auto-Trim Signature` 预设；(3) **树下 4 个可点击拆封礼物** — 点击树下任意 3D 礼盒，其盒盖在金色纸屑雨中升起，并打开一张由 [SENDER_NAME] 撰写的温暖纪念卡/礼券（可在 Gift Customizer 中编辑！）；(4) **5 种精选灯光主题与程序化竖琴/铃声音轨** — 即时全场景氛围变换（`Warm Candlelight Gold`、`Nordic Frosted White`、`Royal Emerald & Ruby`、`Sugarplum Vintage`、`Midnight Aurora`），搭配轻柔的程序化 Web Audio 假日竖琴/钢片琴环境音、彩球叮当声、丝带沙沙声和风铃闪光声；以及 (5) **可分享的 `#gift=` 装饰树 URL + 360° 转台 WebM 与 2x 贺卡 PNG 导出** — 将精确的自定义装饰品位置、灯光氛围、树献词和 4 个礼盒备注序列化为可分享的 `#gift=` 链接，并导出带音乐的 15 秒丝滑 **360° 转台树 `.webm` 视频**和 **2x 高 DPI 假日贺卡 PNG**！

- 受众：所有庆祝圣诞节的人——情侣、家庭、远程团队，以及想要装饰并发送个性化 3D 圣诞树礼物的设计爱好者。
- 目标：带来即时的“我必须把这个发给朋友”的反应：第一帧即杂志封面级的 3D 树之美、令人上瘾的点击悬挂装饰品物理效果，以及轻松自如的礼物分享。
- 基调：编辑式奢华温暖：天鹅绒常青阴影、香槟金光、闪耀的手吹玻璃，以及轻柔的竖琴闪光。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/playfair-display（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/playfair-display（500、600、700、600-italic）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/tree/ 下架构 20+ 个模块化 TypeScript 文件（pineTreeBuilder.ts 多层有机实例化云杉枝条，带可调节雪霜撒粉 + 树干 + 编织树裙 + 人字纹沙龙地板，garlandsAndLights.ts 螺旋香槟缎带几何 + 180 灯泡自定义 GLSL 柔和散景仙女灯着色器，带 4 种闪烁模式 + 发光水晶星星树顶，ornamentFactory.ts 6 个清晰 PBR Three.js 装饰品几何体，带金属清漆/透射和轻柔钟摆摇摆动画，presentsUnderTree.ts 4 个可点击的 3D 缎带包装礼盒，带开盖和金色纸屑动画，treeStudioController.ts Three.js PMREM 环境光照、OrbitControls、射线投射表面法线点击悬挂放置、悬停放置幽灵环、5 种光照氛围装置和流畅 360° 转台相机），src/audio/（treeAudio.ts 程序化 Web Audio 玻璃球碰撞声、竖琴闪光、礼盒缎带拆封和舒缓节日竖琴/钢片琴配乐 + MediaStreamDestination），src/store/（treeStore.ts 带入门精选装饰品、50 步撤销/重做和 #gift= URL 编码/解码），src/exporters/（exportTree.ts 360° WebM 影片 + 2x 贺卡 PNG），以及 src/components/（SalonHeader.tsx、TreeStage.tsx、OrnamentTray.tsx、LightingBar.tsx、GiftCardModal.tsx、GiftCustomizerDrawer.tsx、ExportModal.tsx）。
  - 立即以 'Warm Candlelight Gold' 打开，28 个品味精选的深红、香槟、水晶和铃铛装饰品已在茂密云杉上闪烁，4 个礼盒依偎在树下，微妙的漂浮散景尘埃，以及干净极简的构图，让桌面和移动端主视觉图看起来标志性十足。
  - 如果 WebGL2 不可用，包含优雅的 Canvas2D 插画回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证，包括将每种装饰品类型悬挂到 3D 树上、切换全部 5 种光照主题和 4 种闪烁模式、调整雪霜、打开树下礼物、复制 #gift= URL 以及导出模态框。

## 变量
- [ATELIER_NAME] — 假日工坊名称（默认：“Atelier Sapin”）。虚构的奢华假日装饰工作室
- [RECIPIENT_NAME] — 圣诞树接收者（默认：“Audrey”）。这棵装饰树所献给的人
- [SENDER_NAME] — 圣诞树赠送者（默认：“Julien”）。修剪圣诞树并写下礼物的人
- [TREE_DEDICATION] — 献词副标题（默认：“Trimmed With Warmth & Wonder”）。接收者姓名下方的简短诗意句子
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-holiday-tree-ornament-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-holiday-tree-ornament-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
