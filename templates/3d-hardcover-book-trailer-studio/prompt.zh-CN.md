> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 精装书预告片工作室

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一座触感非凡、日光充盈的 Three.js 3D 精装书预告片工作室，默认预载旗舰建筑专著「[BOOK_TITLE]」，作者为「[BOOK_AUTHOR]」（「[EDITION_SPEC]」）。将书本置景于静谧的日光画廊摄影棚中（`#EFECE6` 温润画廊石灰岩日光，或可切换深色编排曜石布光，书册优雅静置于倒角洞石基座之上，建筑窗光投下锐利而柔和的阴影）：（1）**照片级程序化 3D 精装书** — 织物书布亚麻凹凸/粗糙度 `CanvasTexture`、厚实倒角前后硬壳封板、带微凸竹节脊线与书脊烫印标题的弧形书脊、细腻层纹米白书芯切口、机织布艺堵头布、自底边自然垂落的缎面书签带，以及高分辨率动态 **`CanvasTexture` 封面与金属烫印贴图**（`烫金`、`拉丝银`、`暖铜烫印`、`无色压凹`），在相机环绕运镜时真实捕捉方向性镜面高光扫光！（2）**真实顶点弯曲 3D 翻页跨页** — 点击播放（或拖动「开合 / 翻页」时间轴）即可平滑抬起铰链式精装前封，并让 4 张高细分柔性 3D 书页沿优雅弧线自然卷曲翻动，依次展现 4 套排版考究的程序化内页跨页（扉页与题词跨页、建筑网格随笔跨页、满版几何彩图插页跨页、索引与版权页跨页），以高 DPI 动态贴图锐利呈现；（3）**5 套完整精装版本预设（零真实作者/出版社/年份！）** — 《巨石与光》（森林绿亚麻 + 烫金建筑专著）、《盐与炉火》（陶土布面 + 奶油烫印料理随笔）、《网格与韵律》（瑞士象牙白 + 朱砂油墨设计手册）、《轨道子午线》（午夜深蓝 + 烫银文学流科幻）与《静谧地平线》（暖砂布面 + 铜箔烫印海岸摄影年鉴）；（4）**实时封面与影棚定制器** — 在线编辑书名、副标题、作者名、布面装帧色、烫印工艺、影棚布光氛围（`画廊日光`、`金色窗光`、`曜石奢华`）以及书脊厚度（`240–480 页`）；（5）**18 秒商业预告片自动运镜编排与自由环绕** — 平滑导演样条时间轴（`00:00 基座主视觉高光 → 00:05 封面烫印微距 → 00:08 丝滑掀开封面 → 00:11 弧形跨页翻动 → 00:15 收尾悬浮定格`），暂停时支持完整 OrbitControls 自由观察及手动「书本开合 %」滑块；（6）**触感纸张翻页拟音与温暖钢琴（Web Audio）** — 精准同步每次 3D 弧形翻页的滤波噪声清脆翻纸沙沙声，叠合轻柔温暖的钢琴和弦；（7）**真实离线导出** — 支持真正的 `MediaRecorder` `.webm` 商业书讯预告片（画面 + 音频同步导出！）与 2x 影棚精装书样机 `.png`（含纯净透明背景样机选项！）。

- 受众：图书作者、设计工作室、独立出版商、数字产品/电子书创作者及创意营销人员。
- 目标：交付一套画廊级奢华 3D 精装书预告片与样机引擎，让访客输入自己的书名即可观赏金属烫印随光闪烁、弧形 3D 书页徐徐翻开，并一键导出真实 WebM 预告片或 2x 样机 PNG。
- 调性：触感十足的瑞士装帧奢华美学：温润日光石灰岩、细腻机织亚麻纹理、熠熠金属烫印、从容优雅的编排气度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中架构 14 个以上模块化 TypeScript 文件：src/book/（linenTexture.ts 程序化机织书布凹凸/粗糙度与洞石贴图；coverCanvas.ts 高 DPI 动态封面/书脊/封底及金属镜面烫印贴图生成器；spreadCanvas.ts 4 套风格鲜明的高精度内页跨页排版；pageTurner.ts 高细分 Three.js BufferGeometry 顶点弯曲翻页形变求解器；bookMesh.ts 铰链硬壳封板、弧形书脊、书芯页块、丝带书签与洞石基座；bookEngine.ts Three.js 影棚布光、柔和阴影、18 秒预告片运镜编排与 OrbitControls）、src/audio/（paperPianoAudio.ts Web Audio 清脆翻纸拟音与温暖钢琴和弦，含 MediaStreamDestination）、src/presets/（editions.ts 5 套完整精装版本）、src/exporters/（webmExporter.ts）以及 src/components/（TopBar.tsx、BookStage.tsx、EditionInspector.tsx、TrailerTimeline.tsx、ExportModal.tsx）。
  - 首次打开即停留在通透华丽的画廊主视觉机位（t=2.4s 或 t=9.8s 半开/基座主视觉角度，令森林绿亚麻封面、熠熠烫金「巨石与光」字体以及雕塑感洞石基座在温暖建筑窗光下极具戏剧张力），确保首帧截图宛如真实纸品摄影棚成片！
  - 在 Playwright 中于 1440x900、1920x1080 与 390x844 移动端全面验证全部 5 套精装预设、实时书名/作者/布面/烫印编辑、跨页 3D 弧形翻页动画、3 种影棚布光氛围、自由环绕与预告片模式切换及导出弹窗。

## 变量
- [STUDIO_NAME] — 图书工作室名称（默认值：「册影工坊」）。虚构的 3D 图书预告片工作室名称
- [BOOK_TITLE] — 默认书名（默认值：「巨石与光」）。封面烫印主展示标题
- [BOOK_AUTHOR] — 默认作者署名（默认值：「林清岚 · 建筑空间随笔」）。封面作者与体裁行
- [EDITION_SPEC] — 装帧工艺标签（默认值：「亚麻精装 · 3D 弧形翻页」）。图书装帧规格徽章
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-hardcover-book-trailer-studio 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-hardcover-book-trailer-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
