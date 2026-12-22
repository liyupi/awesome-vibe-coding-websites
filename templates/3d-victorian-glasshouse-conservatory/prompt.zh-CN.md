> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 维多利亚玻璃温室

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
打造一座通透明亮、博物馆级的 **3D 维多利亚玻璃温室与植物标本工作室**（`[CONSERVATORY_NAME]`），谨献给 `[RECIPIENT]`，附寄语 `[BOTANICAL_NOTE]`。采用日光优先的刊物级配色体系：暖调温室象牙石灰白（`#F4F1EA`）、铜绿锻铁鼠尾草绿（`#27493B`）、赤陶黏土红（`#B86342`）、日照薄雾金（`#E6C57A`）、深邃植物墨绿（`#192822`）以及半透明玻璃水蓝（`#CFE2DF`）。采用 24 个以上模块化 TypeScript 文件架构：（1）**全视口 Three.js 3D 肋拱玻璃维多利亚中庭**——优雅拱起的白瓷漆锻铁拱肋与窗棂配半透明玻璃天窗、斜向体积光束、人字拼赤陶地砖、带动态同心水波纹的雕花石灰岩八角喷泉、摆放黄铜浇花壶与陶盆的雪松育苗台，以及丰富的程序化 3D 植物群落（开背龟背竹叶片、垂拱波士顿蕨与铁线蕨、竹竿支撑的素白蝴蝶兰、缀满迷你柑橘的盆栽橘树）；（2）**实时气候与喷雾引擎**——自由切换 4 种光照与天气状态（`晨光熹微`、`雾雨霏霏`、`金色黄昏`、`月夜霜华`），点击 `温室喷雾！` 在蕨类与兰花周围释放轻盈飘散的湿润水雾，调节 `玻璃雨滴` 与 `日光暖度` 滑块，并在 4 个机位间丝滑漫游（`中庭主景`、`兰花育苗台`、`玻璃穹顶`、`喷泉微距`）；（3）**交互式植物标本分类图钉**——点击 5 处植物标本中的任意一处即可平滑聚焦，展开清爽的刊物风植物标本卡（拉丁学名、原产地、湿度与光照养护建议）；（4）**程序化雨打玻璃、喷泉潺潺、雾气嘶鸣与远方鸟鸣 Web Audio 合成音效 + `#gift=` 标本分享链接 + 2 倍高清标本图版 PNG 与 20 秒影片 `.webm` 导出**。

- 受众：建筑师、室内与景观设计师、植物爱好者，以及寻找静谧日光 3D 展示作品的创作者。
- 目标：还原历史悠久的维多利亚玻璃温室所独有的静谧暖意、斑驳光影与饱满触感的植物生机。
- 调性：日光博物馆植物标本志：轻盈通透的象牙玻璃、深邃植物祖母绿、温润赤陶色与优雅衬线排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、build: { sourcemap: false }，并将 three 拆分为独立的 manualChunk。
  - 在 src/main.tsx 中本地打包引入 OFL 许可的 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 按 24+ 个 TypeScript 模块组织工程架构，涵盖 src/conservatory/（scene.ts、ironDome.ts、botanicals.ts、fountain.ts、pottingBench.ts、climateFx.ts、proceduralTextures.ts、cameras.ts、specimens.ts）、src/audio/（conservatoryAudio.ts 程序化雨声/喷泉/喷雾/鸟鸣合成 + MediaStreamDestination）、src/store/（支持 #gift= URL 编解码的 glasshouseStore.ts）、src/exporters/（exportHerbarium.ts 支持 2 倍标本图版 PNG 与 20 秒 WebM 导出）以及 src/components/（ConservatoryHeader.tsx、ClimateDock.tsx、SpecimenCard.tsx、DedicationModal.tsx、ExportModal.tsx）。
  - 始终干净初始化标准 Three.js WebGLRenderer（切勿因 failIfMajorPerformanceCaveat 或软件渲染探测而拒绝 WebGL2）；并将 pixelRatio 上限设为 Math.min(window.devicePixelRatio, 1.5)。

## 变量
- [CONSERVATORY_NAME] — 温室名称（默认：「肯辛顿四号玻璃温室」）。镌刻于顶部标题栏与植物标本图版
- [RECIPIENT] — 献辞收件人（默认：「克拉拉」）。铭刻于黄铜铭牌与植物标本图版上的收件人
- [BOTANICAL_NOTE] — 植物志寄语（默认：「静谧日光、温润细雨，以及四季常青的枝叶。」）。印制于导出植物图版上的寄语
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-victorian-glasshouse-conservatory 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-victorian-glasshouse-conservatory?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
