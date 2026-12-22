> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 等距地铁公交模拟器

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [STUDIO_NAME] 打造一款制作极其精良、令人欲罢不能的 3D 等距地铁公交模拟器，首发城市为「[CITY_NAME]」（特性徽章「[SIM_BADGE]」，导出标识「[EXPORT_TAG]」）。视觉融合瑞士轨道交通导视清晰度与触感微缩建筑模型之美（`#10131A` 深板岩灰调度控台边框映衬鲜明如宝石般的 Three.js 等距城市：温润雪花石膏色建筑塔楼、鼠尾草绿公园、碧蓝蜿蜒河流以及经典地铁线路色：朱砂红 `#EF4444`、钴蓝 `#2563EB`、祖母绿 `#10B981`、琥珀金 `#F59E0B`）：（1）**3 座丰富的程序化等距 3D 城市**（`双河都会`、`海港群岛`、`阿尔卑斯环盆`）——包含体量分明的建筑群（市中心 CBD 玻璃摩天楼、中层住宅街区、滨水交通枢纽、低多边形绿树公园与跨河大桥），分布 14–18 座形态清晰的可点击 3D 轨道车站（每座均带鲜明几何分区图标：圆形住宅区、方形市中心、三角形港口/校区、菱形换乘枢纽），并预接一套自第 0 帧起即繁忙顺畅运行的 4 线初始地铁网络，开屏即鲜活！（2）**直觉式交互布线、列车发车与快车控制**——任选 4 条彩色线路（`L1–L4`），直接在 3D 场景中点击车站即可延伸、插入或移除停靠站（自动重建平滑的高架混凝土桥墩与跨河大桥跨度！），点击 `+ 加开列车`（每条线路最多投放 4 列发光三节铰接编组列车！），切换 `快车模式`（跳过普通小站直达枢纽），或触发 `早晚高峰客流激增`（3 倍通勤客流浪潮！），内置 50 步撤销/重做；（3）**真实多线通勤寻路与实时拥堵热力光环**——微缩发光通勤小点在站台上井然排队，真实登乘到站的三节铰接列车，依托多线最短跳数网络寻路算法完成下车或换乘；一旦候车时间攀升，过度拥挤的车站周围将亮起柔和的琥珀→绯红脉冲拥堵预警光环！（4）**实时线网运营仪表盘与 1:1 瑞士拓扑微缩图**——实时显示客流量（`人次/小时`）、在线列车数、平均候车时长（`秒`）、全网准点率（`%`）、各线满载率进度条，以及与 3D 城市 1:1 同步联动的清晰 2D 瑞士风格拓扑地铁图！（5）**日光 / 金色晚高峰 / 璀璨夜景光影 + 轨道声景（Web Audio）**——黄昏与夜晚亮起温暖建筑窗灯、扫射的列车前大灯与明亮相映的站台，辅以悦耳轻柔的双音到站提示音、平顺的电驱牵引低鸣与轻巧的乘客登车提示音（配备静音开关）；以及（6）**20 秒城市空中巡航导演机位与真正离线导出**——播放/录制电影级 20 秒等距空中巡航与列车跟随镜头成片为真实 `.webm` 视频（含轨道音效！），直接根据用户当前实时线网生成**可打印的瑞士维涅利风格拓扑地铁图 `.svg`**，并支持 2x 等距城市 `.png` 与线网 JSON 存档/载入！

- 目标受众：模拟经营游戏玩家、城市规划师、轨道交通爱好者、数据可视化粉丝以及交互式网页创作者。
- 核心目标：呈现一款打开即令人着迷的 3D 等距城市地铁模拟器，兼具获奖独立交通游戏般的手感，同时能导出真实 WebM 巡航影片与出版级瑞士拓扑 SVG 地铁图。
- 语气风格：瑞士轨道导视设计与触感建筑微缩沙盘交融：一目了然的线路色码、川流不息的微缩都市生机、毫不费力的爽快操控。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 架构 28–36 个以上职责清晰的 TypeScript 模块，分布于 src/transit/（cities.ts 3 座完整程序化 3D 城市，含城市分区、河流样条、桥梁与初始 4 线网络；pathfinder.ts 多线 BFS 最短跳数通勤寻路与换乘求解器；simEngine.ts 离散通勤乘客生成、站台队列、铰接列车样条物理、快车跳站、高峰客流激增与实时 KPI 遥测；store.ts 交互式线路编辑与 50 步撤销/重做）、src/scene/（cityBuilder.ts 实例化建筑街区、夜光窗格、河水着色器、桥梁与公园树木；viaductBuilder.ts 平滑 Catmull-Rom 高架轨道、支撑立柱与带可点击射线检测及发光拥堵光环的车站广场；trainBuilder.ts 带车头大灯与线路色带的发光三节铰接列车；commuterPips.ts 实例化排队站台乘客粒子；transitEngine.ts Three.js 等距/透视相机、列车跟随模式、20 秒空中巡航导演样条与 preserveDrawingBuffer）、src/audio/（stationAudio.ts 悦耳双音到站铃、细腻牵引低鸣与登车提示音 + MediaStreamDestination）、src/exporters/（svgMetroMap.ts 真正的 45° 八方向瑞士拓扑 SVG 地铁图生成器！、webmFlyover.ts、cityJson.ts）与 src/components/（TopBar.tsx、CityViewport.tsx、LineControlDeck.tsx、TransitTelemetry.tsx、SchematicPreview.tsx、ExportModal.tsx）。
  - 打开页面即呈现宝石般绚丽的「双河都会」金色晚高峰等距全景：4 条鲜明色码地铁线跨越波光粼粼的河流，发光铰接列车在建筑高楼间轻盈滑行，站台乘客点整齐排队，客流与准点率 KPI 实时跳动！
  - 在 Playwright 中针对 1440x900、1920x1080 与 390x844 移动端全面测试 3 座城市切换、点击车站延伸/编辑线路、加开新列车、切换快车模式与高峰激增、日间/金色黄昏/夜景光照、列车跟随视角、20 秒巡航以及 SVG 地铁图 / WebM 导出弹窗，确保零控制台与 WebGL 报错。

## 变量
- [STUDIO_NAME] — 交通模拟品牌名（默认：「轨网都市 3D」）。虚构轨道交通模拟器名称
- [CITY_NAME] — 默认城市地图（默认：「双河都会 · 4 条线路」）。初始加载城市
- [SIM_BADGE] — 模拟特性徽章（默认：「实时通勤客流 · 快车调度」）。引擎能力标识
- [EXPORT_TAG] — 导出能力标签（默认：「20s 巡航 WebM + SVG 线网图」）。导出格式标识
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-isometric-subway-metro-transit-sim 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-isometric-subway-metro-transit-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
