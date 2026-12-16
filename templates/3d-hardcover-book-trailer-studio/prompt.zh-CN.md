> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Hardcover Book Trailer Studio

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个极具触感、阳光充沛的 Three.js 3D 精装书预告片工作室，预载由 '[BOOK_AUTHOR]' 所著的旗舰建筑专著 '[BOOK_TITLE]'（'[EDITION_SPEC]'）。将这本书陈列在一个宁静的、阳光充沛的画廊摄影工作室中（`#EFECE6` 温暖的画廊工作室石灰岩光，或可选深色编辑黑曜石（Dark Editorial Obsidian）灯光，优雅地置于带斜面的洞石石质基座上，建筑窗光投下清晰柔和的阴影）：(1) **照片级写实程序化 3D 精装书** —— 编织书布亚麻凹凸/粗糙度 `CanvasTexture`、厚实带斜面的前后书板、带细微凸起书脊棱与书脊烫印的弧形书脊、精细条纹的米白色堆叠书页块、编织布书头带、从底边微微露出的缎面书签丝带，以及高分辨率动态 **`CanvasTexture` 封面与金属箔贴图**（`Gold Foil`、`Brushed Silver`、`Warm Copper`、`Blind Deboss Ink`），在相机环绕时捕捉真实定向高光闪烁！；(2) **真正的顶点弯曲 3D 翻页跨页** —— 点击 Play（或拖动 `Open / Page Turn` 时间轴）可平滑掀起带铰链的前硬封面，并让 4 张细分柔性 3D 纸页沿优雅弧线自然弯曲，展现 4 个排版丰富的程序化内页编辑跨页（标题与题词跨页、建筑网格随笔跨页、全出血几何彩色图版跨页、索引与版权页跨页），清晰渲染到高 DPI 动态纹理上；(3) **5 个完整书籍版本预设（零真实作者/出版社/年份！）** —— `Monolith & Light`（森林亚麻 + 金箔建筑专著）、`Salt & Hearth`（赤陶布 + 奶油箔烹饪随笔）、`Grid & Rhythm`（瑞士象牙白 + 朱红墨设计手册）、`Orbital Meridian`（午夜海军蓝 + 银箔文学科幻），以及 `Quiet Horizons`（暖沙 + 铜箔海岸摄影年鉴）；(4) **实时封面与工作室定制器** —— 编辑 Book Title、Subtitle、Author Name、Cloth Binding Color、Foil Finish、Studio Lighting Mood（`Gallery Daylight`、`Golden Window Beam`、`Obsidian Luxury`）以及 Spine Thickness（`240–480 pages`）；(5) **自动化 18s 商业预告片编排与自由环绕** —— 平滑导演样条时间轴（`00:00 Pedestal Hero Glint → 00:05 Cover Foil Macro → 00:08 Smooth Cover Open → 00:11 Curved Spread Page Turns → 00:15 Closing Hover Lock-Up`），外加完整 OrbitControls + 暂停时手动 `Book Open %` 滑块；(6) **触感翻页拟音与温暖钢琴（Web Audio）** —— 逼真的滤波噪声清脆翻纸沙沙声，精确同步到每次弯曲 3D 翻页，并叠加轻柔温暖钢琴和弦；以及 (7) **真实离线导出** —— 真正的 `MediaRecorder` `.webm` 商业书籍预告片（画面 + 音频！）+ 2x Studio Book Mockup `.png`（包括干净透明背景 Mockup 选项！）。

- 受众：作者、设计工作室、独立出版商、数字产品/电子书创作者以及创意营销人员。
- 目标：交付一个画廊级奢华 3D 书籍预告片与 Mockup 引擎，让访客输入自己的书名，观看金属箔在弯曲 3D 书页翻开时捕捉光线，并导出真实的 WebM 预告片或 2x Mockup PNG。
- 基调：触感瑞士书籍装帧奢华：温暖日光石灰岩、清晰编织亚麻纹理、闪烁金属箔、毫不费力的编辑优雅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/book/ 下架构 14+ 个模块化 TypeScript 文件（linenTexture.ts 程序化编织书布凹凸/粗糙度与洞石纹理、coverCanvas.ts 高 DPI 动态前/书脊/后封面 + 镜面金属度烫金贴图生成器、spreadCanvas.ts 4 个各具特色、排版丰富的内页编辑跨页、pageTurner.ts 细分 Three.js BufferGeometry 顶点弯曲翻页变形求解器、bookMesh.ts 铰链精装书板、弧形书脊、书页块、丝带书签与底座、bookEngine.ts Three.js 影棚灯光、柔和阴影、18s 预告片相机编排与 OrbitControls）、src/audio/（paperPianoAudio.ts Web Audio 清脆翻纸沙沙拟音 + 温暖钢琴和弦，带 MediaStreamDestination）、src/presets/（editions.ts 5 个完整精装版本）、src/exporters/（webmExporter.ts）以及 src/components/（TopBar.tsx、BookStage.tsx、EditionInspector.tsx、TrailerTimeline.tsx、ExportModal.tsx）。
  - 以明亮、超奢华画廊主视觉角度预先构图打开（t=2.4s 或 t=9.8s 半开/主视觉底座角度，此时编织 Forest Linen 封面配以闪耀的 Gold Foil 'MONOLITH & LIGHT' 字体 AND 雕塑感洞石基座在温暖建筑光线下戏剧性闪耀！），使第一张 QA 截图看起来像真实的印刷工作室拍摄！
  - 在 Playwright 中于 1440x900、1920x1080 和 390x844 移动端验证全部 5 个书籍版本、实时标题/作者/书布/烫金编辑、跨页的弧形 3D 翻页动画、全部 3 种影棚灯光氛围、Orbit 与 Trailer 模式，以及 Export 模态框。

## 变量
- [STUDIO_NAME] — 书籍工作室名称（默认：“FolioReel”）。虚构的 3D 书籍预告片工作室名称
- [BOOK_TITLE] — 默认书名（默认：“MONOLITH & LIGHT”）。封面显示标题，以烫金工艺压印
- [BOOK_AUTHOR] — 默认作者署名（默认：“CLARA VANCE · ARCHITECTURAL ESSAYS”）。封面作者与体裁行
- [EDITION_SPEC] — 装订规格标签（默认：“Linen Hardcover · 3D Page Turns”）。书籍格式徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-hardcover-book-trailer-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-hardcover-book-trailer-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
