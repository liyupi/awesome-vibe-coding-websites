> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 自主无人机集群灯光秀模拟器

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [STUDIO_NAME] 打造一款令人震撼的体育场级 3D 自主无人机集群灯光秀模拟器，执导「[SHOW_TITLE]」（「[ENGINE_TAG]」，「[TIMELINE_SPEC]」）。构建极具氛围感的暮色海港与建筑天际线舞台（`#05070E` 深邃星夜天顶渐变为柔和的城市地平线薄雾、前景码头上点亮的体育场级起飞阵列网格、远方带有零星灯火窗户的剪影天际线高楼，以及实时倒映空中璀璨彩色无人机集群的暗色微澜海港水面）：(1) **500 架实例化发光 RGB 四旋翼无人机，带光晕与飞行尾迹** —— 500 架无人机均渲染真实微型四旋翼机身 + 明亮的叠加式发光 RGB LED 信标精灵 + 阵型变换时可选的渐隐光带飞行轨迹；(2) **6 种立体 3D 阵型 + 实时自定义文字转 3D 无人机阵型变换** —— `01：炽光涅槃凤凰`（可优雅舒展拍翼的曲面 3D 铰接双翼，呈现烈焰金红渐变！）、`02：倾角土星与冰环`（旋转的青琥珀双色星环行星）、`03：炫彩 DNA 双螺旋`（旋转交织的青色/品红碱基对双链）、`04：星象地球仪与轨道卫星`、`05：建筑感星爆传送门`，以及 **`06：自定义实时夜空文字阵型`**（可编辑文本输入框，如 `启航` / `未来` / 任意最多 10 个字符的自定义文字，通过离屏 Canvas 字形光栅实时采样为 500 个立体 3D 坐标，并叠加流光溢彩的波浪扫色效果！）；(3) **真实自主集群速度控制与避障物理引擎** —— 计算平滑目标分配 + 类 Boids 排斥最小间距避障力（`>= 1.8m` 安全气泡）、真实的最大爬升/下降速度限制、可实时调节的**阵风湍流强度**，以及实时飞行遥测数据（`在线无人机：500/500`、`最小间距 m`、`峰值速度 m/s`、`机队电量 SoC %`、`安全违规：0`）；(4) **4 种电影级转播机位模式**（`海港倒影广角`、`滨水观众低机位`、`集群内部穿梭跟拍`、`高空飞控雷达俯视`）+ 自由 OrbitControls；(5) **交互式 24 秒 6 场次演出时间轴与 LED 灯光色彩编排** —— 可在全部 6 个阵型间自由拖拽时间轴（`00:00 → 00:24`）、重排/切换场次提示点、选择 LED 色彩波浪模式（`阵型原生配色`、`极光渐变扫光`、`节拍脉冲频闪`、`鎏金香槟终章`），并调节尾迹长度与辉光强度；(6) **程序化电子交响演出配乐（Web Audio）** —— 宏大温暖的电影感合成器铺底、阵型锁定瞬间席卷而来的次低音推进、璀璨分解和弦钟声，以及隐约的海港人群环境声（带静音开关）；以及 (7) **真正的离线导出功能** —— 24 秒夜空大秀电影 `.webm` 视频（含画面与电子交响配乐！）、2 倍超清夜空海报 `.png`，以及飞行场次航点 `.json` / `.csv` 导出。

- 目标受众：大型活动导演、体验营销策划师、创意编程开发者、机器人与集群算法爱好者，以及追求高传播视觉作品的创作者。
- 核心目标：打造一座令人屏息的 500 架无人机空中灯光秀工作室，让访客亲手在夜空输入自己的品牌或名字，观赏 500 架发光无人机丝滑飞入 3D 阵型并倒映在海港水面，同时一键导出可播放的 WebM 演出成片。
- 整体调性：史诗级夜空视觉奇观：幽暗倒映的海港水面、锐利精准的飞控遥测、流光溢彩的空中光影雕塑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 架构 28–36+ 个职责清晰分离的 TypeScript 模块，分布在 src/swarm/（formations.ts 负责全部 5 个立体动态雕塑的数学 3D 点云生成器——拍翼凤凰、倾角土星、旋转 DNA 螺旋、轨道地球仪、星爆传送门；textToDrones.ts 离屏 Canvas 实时字形转 500 点 3D 坐标采样器；boidsPhysics.ts 平滑目标分配、排斥防碰撞避障、速度钳制、阵风湍流与实时安全/电量遥测；showTimeline.ts 24 秒 6 场次编排与 LED 色波状态管理）、src/scene/（harborEnvironment.ts 星夜穹顶、带零星亮窗的远景建筑天际线剪影、发光起飞码头平台，以及可动态倒映 500 架无人机色彩的自定义微澜暗色水面；droneMesh.ts 500 架 InstancedMesh 无人机机身 + 叠加式径向辉光公告牌光晕 + 可选动态轨迹光带；cameraRig.ts 4 种转播机位 + 24 秒导演运镜样条 + OrbitControls；swarmEngine.ts Three.js 60fps 主循环与 preserveDrawingBuffer）、src/audio/（showScore.ts 程序化电子交响铺底、低音推进与闪烁琶音 Web Audio 合成器，接通 MediaStreamDestination）、src/exporters/（webmShowExporter.ts + waypointExporter.ts）以及 src/components/（TopBar.tsx、SkyViewport.tsx、TelemetryHud.tsx、ChoreographyInspector.tsx、ShowTimeline.tsx、ExportModal.tsx）。
  - 首屏默认定格在极具感染力的黄金瞬间（t=3.5s）：500 架烈焰金与绯红 LED 无人机高悬于暗色海港天际线之上，凝聚成展翅腾飞的 3D 炽光凤凰，在下方微澜水面上洒下粼粼金琥珀倒影！
  - 在 1440x900、1920x1080 与 390x844 移动端下运行完备的 Playwright 验证，覆盖全部 6 个阵型切换、夜空文字阵型自定义输入、全部 4 个机位视角、阵风湍流与尾迹长度滑块、LED 色彩模式、24 秒时间轴播放/拖拽及导出弹窗，确保零控制台错误与零 WebGL 报错。

## 变量
- [STUDIO_NAME] — 无人机集群工作室品牌（默认：「穹光集群」）。虚构的无人机灯光秀工作室名称
- [SHOW_TITLE] — 默认灯光秀名称（默认：「海港夜曲 · 500 架 LED 无人机」）。初始加载的演出标题
- [ENGINE_TAG] — 物理引擎徽章（默认：「Boids 智能避障 · 60fps」）。飞控能力标签
- [TIMELINE_SPEC] — 演出时长徽章（默认：「24秒 6场次夜空编排」）。编排序列徽章
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-autonomous-drone-swarm-show-sim（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-autonomous-drone-swarm-show-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
