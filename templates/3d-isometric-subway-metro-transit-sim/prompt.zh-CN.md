> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 等距地铁公交模拟

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一款极其精致、令人上瘾的 3D 等距地铁公交模拟游戏，发布城市为 '[CITY_NAME]'（'[SIM_BADGE]'、'[EXPORT_TAG]'）。风格上，以清晰的瑞士交通设计感融合可触的微缩建筑之美（`#10131A` 深石板色交通控制界面框架，衬托出鲜活、宝石般的 Three.js 等距城市——暖色建筑雪花石膏塔楼、鼠尾草绿公园、绿松石色蜿蜒河流，以及标志性地铁线路配色：朱红 `#EF4444`、钴蓝 `#2563EB`、祖母绿 `#10B981`、琥珀 `#F59E0B`）：(1) **3 座丰富的程序化等距 3D 城市**（`Twin-River Metropolis`、`Harbor Archipelago`、`Alpine Ring Basin`）——建筑体量塔楼（高耸的市中心 CBD 玻璃塔、中层住宅街区、滨水航站楼、带低多边形树木的公园、跨河桥梁），分布着 14–18 个各具特色、可点击的 3D 交通站点（每个站点标有简洁的几何区域图标：圆形=住宅区、方形=市中心、三角形=港口/园区、菱形=枢纽），并预先接入一个已经繁忙运转、运行顺畅的 4 线初始地铁网络，让画面在第 0 帧就充满活力！；(2) **直接交互式线路规划、列车调度与快车控制**——选择 4 条彩色线路中的任意一条（`L1–L4`），直接在 3D 中点击站点以延长/插入/移除停靠站（自动重建平滑的高架混凝土桥墩与跨河桥梁！），点击 `+ Dispatch Train`（每条线最多 4 列铰接式 3 节编组发光列车！），切换 `Express Mode`（跳过次要本地站点），或触发 `Rush-Hour Surge`（3 倍通勤需求波！），支持 50 步撤销/重做；(3) **真实的多线路通勤寻路与实时拥堵热力图**——离散的微缩发光通勤小人（pips）在站台上可见地排队，物理登上到站的铰接式 3 节编组列车，在多线路换乘枢纽使用真实的最短跳数网络寻路下车或换乘，若等待时间攀升，则在过度拥挤的车站周围脉动柔和的琥珀→深红拥堵警告光环！；(4) **实时交通运营仪表盘与示意图小地图**——显示实时客流量（`pax/hr`）、活跃列车数、平均等待时间（`sec`）、网络准点率评分（`%`）、各线路负载条，以及一张清晰、实时、可交互的 2D 瑞士示意图地铁图，与 3D 城市 1:1 同步！；(5) **白天 / 黄金高峰时段 / 灯火通明的夜晚光照 + 交通音景（Web Audio）**——温暖发光的建筑窗户、扫过的列车前灯、黄昏/夜晚灯火通明的站台，搭配悦耳的微妙双音到站提示音、平滑的电力牵引电机嗡鸣，以及柔和的通勤登车提示音（带静音开关）；以及 (6) **20 秒空中城市飞越导演与真实离线导出**——播放/录制一段电影感的 20 秒等距飞越与列车跟随镜头胶片，导出为真正的 `.webm` 视频（带交通提示音！），导出**可直接打印的瑞士 Vignelli 风格示意图地铁图 `.svg`**（直接根据用户的实时网络生成），外加 2 倍等距城市 `.png` 与网络 JSON 保存/加载！

- 受众：模拟游戏爱好者、城市规划师、交通迷、数据可视化粉丝和互动网页创作者。
- 目标：交付一款即刻引人入胜的 3D 等距城市地铁模拟器，玩起来像一款获奖的独立交通游戏，同时能导出真实的 WebM 飞越视频和可打印的瑞士示意图 SVG 地铁图。
- 基调：瑞士交通设计遇上可触的建筑立体模型：水晶般清晰的颜色编码、熙熙攘攘的微缩生活、轻松流畅的可玩性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/transit/ 中架构 28–36+ 个清晰分离的 TypeScript 模块（cities.ts 3 个完整的程序化 3D 城市，包含街区、河流样条、桥梁和初始 4 线网络；pathfinder.ts 多线路 BFS 最短跳数通勤路由和换乘求解器；simEngine.ts 离散通勤者生成、站台队列、铰接列车样条物理、Express 跳站、Rush-Hour 高峰激增和实时 KPI 遥测；store.ts 交互式线路编辑和 50 步撤销/重做）、src/scene/（cityBuilder.ts 实例化建筑街区、发光夜间窗户、河水着色器、桥梁和公园树木；viaductBuilder.ts 平滑 Catmull-Rom 高架地铁轨道、支撑柱和车站广场，带可点击的射线检测目标和发光拥堵光环；trainBuilder.ts 铰接式 3 节发光地铁列车，带头灯和目的地色带；commuterPips.ts 实例化排队站台乘客；transitEngine.ts Three.js 等距/透视相机、Follow-Train 模式、20s Flyover 导演样条和 preserveDrawingBuffer）、src/audio/（stationAudio.ts 悦耳的双音到站提示音、细微牵引嗡鸣和登车提示音，带 MediaStreamDestination）、src/exporters/（svgMetroMap.ts 真正的简洁 45°-八向瑞士风格示意图 SVG 交通地图生成器！、webmFlyover.ts、cityJson.ts）和 src/components/（TopBar.tsx、CityViewport.tsx、LineControlDeck.tsx、TransitTelemetry.tsx、SchematicPreview.tsx、ExportModal.tsx）。
  - 打开时预先合成一个宝石般的 Golden Rush-Hour 等距概览，展示 Twin-River Metropolis，所有 4 条鲜艳的彩色编码地铁线路横跨波光粼粼的河流，铰接式发光列车在建筑塔楼之间滑行，站台乘客 pips 整齐排队，实时客流量/准点率 KPI 持续跳动！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试所有 3 个城市，点击车站以延长/编辑线路，调度新列车，切换 Express Mode 和 Rush-Hour Surge、Day/Golden/Night 照明、Follow-Train 相机、20s Flyover，以及 SVG Metro Map / WebM Export 模态框，且控制台或 WebGL 错误为零。

## 变量
- [STUDIO_NAME] — 交通模拟品牌（默认："MetroGrid 3D"）。虚构的交通模拟器名称
- [CITY_NAME] — 默认城市地图（默认："Twin-River Metropolis · 4 Lines"）。初始加载的城市
- [SIM_BADGE] — 模拟功能（默认："Live Commuters · Express Routing"）。引擎能力徽章
- [EXPORT_TAG] — 导出能力（默认："20s Flyover WebM + SVG Metro Map"）。导出格式徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-isometric-subway-metro-transit-sim（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-isometric-subway-metro-transit-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
