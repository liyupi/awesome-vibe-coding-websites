> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Victorian Glasshouse Conservatory

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 `[RECIPIENT]` 打造一座明亮、博物馆级的 **3D 维多利亚玻璃温室与植物标本工作室**（`[CONSERVATORY_NAME]`），并附注 `[BOTANICAL_NOTE]`。以日光为先的编辑式配色：温暖的温室象牙石灰水洗色（`#F4F1EA`）、铜绿锻铁鼠尾草绿（`#27493B`）、赤陶土色（`#B86342`）、阳光薄雾金（`#E6C57A`）、深植物墨色（`#192822`）以及半透明玻璃水蓝色（`#CFE2DF`）。构建 24+ 个模块化 TypeScript 文件：(1) **全视口 Three.js 3D 肋状玻璃维多利亚式中庭**——优雅拱形的白色搪瓷铁肋与窗棂，配半透明玻璃天窗板、体积感斜射阳光光束、人字纹赤陶地砖、带动态同心水波纹的雕花石灰岩八角喷泉、带黄铜浇水壶与陶土花盆的雪松木育苗台，以及丰富的程序化 3D 植物（开孔龟背竹叶片、拱形波士顿蕨与铁线蕨、竹架上优雅的白色蝴蝶兰、结着迷你橙子的柑橘树）；(2) **实时气候与雾气引擎**——切换 4 种光照/天气状态（`Sunlit Morning`、`Misty Rain`、`Golden Dusk`、`Moonlit Frost`），按下 `Mist Glasshouse!` 在蕨类与兰花周围喷出细密飘散的湿气羽流，调节 `Glass Rain` 与 `Sunbeam Warmth` 滑块，并在 4 个机位（`Atrium Hero`、`Orchid Bench`、`Glass Vault`、`Fountain Macro`）之间平滑滑动；(3) **交互式标本分类图钉**——点击 5 个植物标本中的任意一个，平滑聚焦并查看一张清晰的编辑式植物标本卡（拉丁名、产地、湿度与光照养护）；(4) **程序化玻璃雨声、喷泉涓流、雾气嘶声与远处鸟鸣 Web Audio + `#gift=` 植物标本链接 + 2x 标本图版 PNG 与 20s 影片 `.webm` 导出**。

- 受众：建筑师、室内与景观设计师、植物爱好者，以及寻找宁静日光 3D 展示作品的创作者。
- 目标：呈现历史悠久的维多利亚温室那种静谧的温暖、斑驳的光影与可触的植物丰饶感。
- 基调：日光博物馆植物标本馆：通透的象牙玻璃、深植物翡翠绿、温暖赤陶色与精致衬线字体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './'、build: { sourcemap: false }，并将 three 拆分为独立的 manualChunk。
  - 在 src/main.tsx 中打包本地 OFL @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/conservatory/（scene.ts、ironDome.ts、botanicals.ts、fountain.ts、pottingBench.ts、climateFx.ts、proceduralTextures.ts、cameras.ts、specimens.ts）、src/audio/（conservatoryAudio.ts 程序化雨声/喷泉声/雾气声/鸟鸣 + MediaStreamDestination）、src/store/（glasshouseStore.ts 含 #gift= URL 编解码器）、src/exporters/（exportHerbarium.ts 2x Specimen Plate PNG + 20s WebM）和 src/components/（ConservatoryHeader.tsx、ClimateDock.tsx、SpecimenCard.tsx、DedicationModal.tsx、ExportModal.tsx）中架构 24+ 个 TypeScript 模块。
  - 始终干净地初始化标准 Three.js WebGLRenderer（绝不在 failIfMajorPerformanceCaveat 或软件渲染器探测失败时拒绝 WebGL2）；将 pixelRatio 限制为 Math.min(window.devicePixelRatio, 1.5)。

## 变量
- [CONSERVATORY_NAME] — 温室名称（默认：“Kensington Glasshouse No. 4”）。刻在页眉和植物标本板上
- [RECIPIENT] — 献词接收人（默认：“Clara”）。接收人姓名出现在黄铜铭牌和植物标本板上
- [BOTANICAL_NOTE] — 植物标本笔记（默认：“Quiet light, warm rain, and green leaves in every season.”）。笔记印在导出的植物标本板上
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-victorian-glasshouse-conservatory（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-victorian-glasshouse-conservatory?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
