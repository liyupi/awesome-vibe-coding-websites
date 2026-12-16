> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 程序化盆景禅意花园模拟器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 构建一个极其宁静、深度交互的 3D 程序化盆景禅意花园模拟器，开场呈现 '[GARDEN_TITLE]'（'[BOTANY_SPEC]'，'[CYCLE_LABEL]'）。搭建一座手工质感的日式雪松缘侧（engawa）外廊，俯瞰一片耙纹白花岗岩枯山水（karesansui）庭院，配有障子屏风透光、覆苔的巨石、踏脚石，以及竹制添水（shishi-odoshi）水钵：(1) **真正的 L-System 程序化 3D 盆景引擎**——构建有机的多级渐细 Catmull-Rom 样条树干、紧抓天鹅绒般绿色苔丘的外扩露根（nebari）、树皮凹凸/粗糙度程序化纹理，以及数千个 `InstancedMesh` 叶簇（针叶扇、掌状枫叶、五瓣樱花），覆盖 **4 个树种**（`Autumn Crimson Maple`、`Ancient Black Pine`、`Spring Blossom Cherry`、`Wind-Swept Cliff Juniper`），栽种于 5 种可定制炻器陶瓷盆中（`Indigo Oribe`、`Unglazed Terracotta`、`Celadon Crackle`、`Charcoal Slate`、`Ivory Shino`），并支持生长树龄拖动调节（`5 yrs → 120 yrs`，枝条平滑舒展、树干逐渐增粗！）；(2) **实时交互式 3D 修剪、蟠扎塑形与禅意耙沙工具**——可在 `Orbit & Admire`、`Prune Shears`（悬停时以暖色高亮照亮单根 3D 枝条；点击即可干净利落地剪断枝条，伴随飘落的离枝叶片，并更新树冠平衡统计 + 50 步撤销/重做！）、`Wire Bend`（塑造树干走势、倾斜角度与风动不对称感）以及 **`Zen Sand Rake`**（直接在 3D 庭院砾石上拖动，使用 3 齿 / 5 齿 / 波纹梳耙，绘制实时动态 GPU 高度图与法线贴图沟槽场，真实捕捉巨石周围午后耙纹阴影！另含预设图案：`Concentric Ripples`、`Parallel Tranquility`、`Flowing Stream`）之间切换；(3) **连续四季与天气编排**——在 `Spring Blossoms`（粉色飘落花瓣）、`Summer Lush Rain`（油亮湿润苔藓、闪烁雨滴、柔和薄雾）、`Autumn Crimson Dusk`（炽烈朱红/金色叶色与飘舞落枫）、`Winter Quiet Snow`（积雪压枝、白顶陶瓷盆沿、飘落雪花、障子灯笼内透出温暖光晕！）之间平滑拖动过渡；(4) **动态竹制添水（Shishi-Odoshi）水景与锦鲤倒影水钵**——一根物理倾斜的竹制水管稳步蓄水，向前倾泻出波光粼粼的水粒子，随后回弹敲击河石，发出清脆共鸣的空心竹敲击声，并与 Web Audio 同步！；(5) **冥想式程序化 Web Audio 音景**——轻柔潺潺溪流、定时竹制添水敲击、精致的五声音阶古筝/竖琴泛音拨奏、柔和风铃，以及清脆的剪刀咔嚓 / 砾石耙动拟音（含静音与各声道音量）；以及 (6) **20 秒四季生长延时导演与真实离线导出**——播放/录制一段自动 20 秒电影环绕镜头，观看盆景历经四季成熟，导出为真实 `.webm` 视频（含环境禅意音频！）、2x 艺术级庭院 `.png`，以及可分享的植物基因组 `.json` 导出。

- 受众：创意编程者、正念与健康内容创作者、数字艺术家、氛围视频频道，以及交互式网页爱好者。
- 目标：打造一个令人屏息、博物馆般宁静的 3D 活体盆景与禅意花园沙盒，让用户忘记时间地修剪枝条、耙动砾石、变换季节，并导出宁静的 WebM 影片。
- 基调：侘寂（wabi-sabi）建筑式宁静：温暖雪松木、可触摸的瓷釉质感、斑驳的金色庭院光影。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。重要：仅使用拉丁子集的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500），以保持 dist/ 紧凑（<3 MB）——不要安装 CJK @fontsource 包！
  - 在 src/botany/ 下架构 28–36+ 个清晰分离的 TypeScript 模块（lsystem.ts 确定性种子 3D 树图生成器，含分支层级、修剪遮罩、年龄插值与风吹曲率；species.ts 4 种真实物种的叶/树皮/季节色彩调色板；treeBuilder.ts 锥形样条树皮 TubeGeometry + InstancedMesh 叶簇，带分支 ID 射线检测用于修剪；potBuilder.ts 5 种 LatheGeometry/挤出上釉陶瓷花盆，带程序化冰裂纹/陶土纹理）、src/courtyard/（sandRakeField.ts 交互式 512x512 动态高度场 -> 实时 normalMap CanvasTexture 与预设枯山水图案印章；bouldersAndVeranda.ts 苔藓岩石、雪松缘侧平台、发光障子屏风与踏脚石；shishiOdoshi.ts 动画水倾竹制添水 + 锦鲤池盆；seasonParticles.ts GPU 花瓣/雨/秋叶/雪花）、src/scene/（gardenEngine.ts Three.js 日光至黄昏光照、阴影贴图、20s 四季导演相机样条、工具射线检测器与 preserveDrawingBuffer）、src/audio/（zenAudio.ts 程序化水滴、竹筒敲击、古筝拨弦、剪刀剪切与砾石耙动拟音，带 MediaStreamDestination）、src/exporters/（webmTimelapse.ts + genomeJson.ts）以及 src/components/（TopBar.tsx、GardenViewport.tsx、ToolRail.tsx、BotanyInspector.tsx、SeasonTimeline.tsx、ExportModal.tsx）。
  - 以明亮金色秋日午后的构图预先合成打开，展示一株雕塑般的 85 年绯红枫盆景，置于靛蓝织部陶瓷盆中，位于雪松缘侧平台上，俯瞰清晰耙制的同心白砾石波浪、苔藓岩石、飘落的枫叶与柔和障子阳光！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，检查全部 4 个物种、全部 4 个季节、Age 生长滑块、Prune 工具点击与 Undo、Zen Sand Rake 拖拽与预设图案、20s Timelapse 播放以及 Export 模态框，且控制台或 WebGL 错误为零。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：“Kareniwa”）。虚构的禅意庭院工作室名称
- [GARDEN_TITLE] — 默认盆景研究（默认：“Crimson Maple · Engawa Courtyard”）。初始加载的盆景标本
- [BOTANY_SPEC] — 交互工具徽章（默认：“L-System Growth · Interactive Rake”）。核心模拟描述符
- [CYCLE_LABEL] — 季节循环徽章（默认：“4 Seasons · 20s Timelapse”）。延时摄影时长徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-procedural-bonsai-zen-garden-sim（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-procedural-bonsai-zen-garden-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
