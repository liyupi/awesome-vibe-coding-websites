> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 柴烧粗陶窑工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的静谧乡村陶瓷专著旗舰站点，[BRAND] 是一家虚构的山坡柴烧穴窑炻器工坊，位于 [KILN_VALLEY]。页面开场是一个阳光充沛的原始石灰灰泥主视觉区，以浅色木架上三件雕塑感天然灰釉炻器为核心（./images/hero-woodfired-stoneware-shelf.webp），左侧留出整洁温暖的灰泥负空间，用于承载 Cormorant Garamond 展示字体、窑炉烧成遥测数据，以及通往 Interactive Anagama Kiln Studio 和 Allocation Dossier Drawer 的主要操作入口。页面依次流经：Signature Interactive Anagama Kiln Firing & Ash-Glaze Curve Studio（可选择器型 Vessel Form：Chawan Tea Bowl / Tokkuri Pouring Flask / Architectural Storage Jar，胎体 Clay Body：Coarse Feldspar Stoneware / Iron-Rich Dark Stoneware / Pale Semi-Porcelain，以及窑室区域 Kiln Chamber Zone：Front Firebox 1320°C / Mid-Chamber Ash Drift 1280°C / Rear Reduction Shelf 1230°C，同时实时绘制 SVG 110-Hour Thermal Firing & Reduction Soak Curve 与 Ash-Glaze Melt Profile，并显示墙体质量克数、天然灰壳毫米数，以及烧成分配费，这些数据会保存进滑入式 Kiln Allocation Dossier Drawer，并持久化在 localStorage 中）、Three-Plate Fired Vessel Archive（Matte Iron Chawan & Flask on Charred Cedar、Wheel-Thrown Raw Chawan in Process、Natural Pine-Ash Melt Shoulder Macro）、Five-Day Red-Pine Stoking & Cooling Protocol（./images/anagama-red-pine-cordwood.webp 和 ./images/potter-bamboo-tools-bench.webp），以及 Kiln Opening & Collector Viewing Desk。

- 受众：茶道收藏者、室内建筑师、酒店陶瓷策展人，以及工作室陶艺爱好者。
- 目标：致敬缓慢的野泥拉坯、五天红松柴烧，以及不可预测的天然松灰釉玻化，同时将收藏者转化为私人开窑观览预约与器物分配。
- 语调：静默、泥土感、元素性、不慌不忙——山坡柴窑的静谧遇上建筑专著的克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 种器型（含 SVG 110h 热曲线和灰熔横截面）、3 种泥料、3 个窑室温度区、3 块烧成档案板以及 4 个柴烧阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的摄影图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 窑坊名称（默认：“Kama & Pine”）。虚构的柴烧炻器窑工作室名称
- [KILN_VALLEY] — 山坡窑区（默认：“Tambasasayama Ridge”）。虚构的乡村山谷窑址
- [HERO_HEADLINE] — 主视觉标题（默认：“Wild hillside clay vitrified by five days of red pine.”）。8-10 个词的柴烧炻器标题
- [VESSEL_BASE] — 起始 chawan 价格（默认：“$340”）。柴烧炻器茶碗的起始价格
- [KILN_EMAIL] — 开窑咨询台邮箱（默认：“kiln@kamapine.example”）。虚构的陶瓷窑工作室邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/wood-fired-stoneware-kiln-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/wood-fired-stoneware-kiln-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
