> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 自主无人机集群表演模拟

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 构建一个令人惊叹的、体育场规模的 3D 自主无人机集群表演模拟器，执导 '[SHOW_TITLE]'（'[ENGINE_TAG]'、'[TIMELINE_SPEC]'）。搭建一个富有氛围感的暗色暮光滨水与建筑港口天际线场景（`#05070E` 星空天顶渐隐至微妙的城市地平线薄雾，前景码头上是亮起的体育场发射网格，远处是剪影般的摩天楼群与点点亮窗，以及一片暗色、微微荡漾、倒映着发光彩色空中集群的港口水面！）：(1) **500 架实例化发光 RGB 四轴无人机，带光晕与飞行轨迹** —— 500 架无人机中的每一架都渲染出真实的微型四轴机身 + 明亮的加色发光 RGB LED 信标精灵 + 编队变形期间可选的渐隐光带轨迹；(2) **6 种体积化 3D 编队 + 实时自定义文本转 3D 无人机变形** —— `01: Luminous Rising Phoenix`（弯曲的 3D 关节翅膀，飞行中轻柔扇动，带火金/绯红渐变！）、`02: Tilted Saturn & Ice Rings`（旋转的青-琥珀色带环球体）、`03: Chromatic DNA Double Helix`（扭转的青色/品红碱基对链）、`04: Celestial Globe & Orbital Satellites`、`05: Architectural Starburst Portal`，以及 **`06: Custom Live Sky-Text Formation`**（一个可编辑的文本输入，例如 `LAUNCH` / `FUTURE` / 任意最多 10 个字符的用户单词，从离屏 Canvas 字体字形栅格实时采样为 500 个体积化 3D 坐标，并带闪烁的波浪色彩扫掠！）；(3) **真实的自主集群速度与避碰物理** —— 计算平滑的目标分配 + Boids 式排斥最小间隔力（`>= 1.8m` 安全气泡）、真实的最大爬升/下降速度钳制、可实时调节的 **Wind Gust Turbulence**，以及实时飞行遥测（`Active Drones: 500/500`、`Min Separation m`、`Peak Velocity m/s`、`Fleet Battery SoC %`、`Safety Violations: 0`）；(4) **4 种戏剧化的转播摄像机模式**（`Harbor Reflection Wide`、`Waterfront Crowd Low-Angle`、`Inside-Swarm Chase Drone`、`Overhead Flight-Control Radar`）+ 自由 OrbitControls；(5) **交互式 24 秒 6 提示点表演时间线与 LED 色彩编排** —— 在全部 6 种编队之间拖动浏览（`00:00 → 00:24`）、重排/切换提示点、选择 LED 色彩波模式（`Formation Native`、`Aurora Gradient Sweep`、`Beat Pulse Strobe`、`Gold Champagne Finale`），并调节 Trail Length 与 Glow Bloom；(6) **程序化电子管弦表演配乐（Web Audio）** —— 丰润的电影感温暖合成器铺底、编队锁定时的扫频次低音涌动、闪烁的琶音钟声，以及远处的观众/港口环境声（带 Mute 开关）；以及 (7) **真实的离线导出** —— 24 秒天空秀影院 `.webm` 视频（画面 + 管弦合成配乐！）、2x 夜空海报 `.png`，以及 Flight-Cue Waypoint `.json` / `.csv` 导出。

- 受众：活动制作人、体验式营销人员、创意编程者、机器人/集群爱好者，以及病毒式视觉创作者。
- 目标：交付一个令人屏息的 500 无人机空中灯光秀工作室，访客可把自己的品牌/名字输入夜空，观看 500 架发光无人机无缝飞入 3D 编队并倒映在港口水面上，并导出一段可播放的 WebM 表演。
- 基调：史诗般的夜间奇观：暗色反光港口水面、锐利清晰的遥测、璀璨的彩色光雕。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/swarm/ 下架构 28–36+ 个清晰分离的 TypeScript 模块（formations.ts 为全部 5 个体积动画雕塑提供数学 3D 点云生成器——振翅凤凰、倾斜土星、旋转 DNA 螺旋、轨道地球、星爆传送门；textToDrones.ts 实时离屏 Canvas 字形到 500 点 3D 坐标采样器；boidsPhysics.ts 平滑目标分配、排斥分离避让、速度钳制、风湍流与实时安全/电池遥测；showTimeline.ts 24s 6 提示编排与 LED 色波状态管理器）、src/scene/（harborEnvironment.ts 星空夜空穹顶、远处带亮窗的建筑剪影天际线、照明发射码头平台与自定义涟漪暗水面平面动态反射 500 架无人机颜色！、droneMesh.ts 500 个 InstancedMesh 无人机机体 + 加法径向辉光广告牌光晕 + 可选动态运动轨迹丝带、cameraRig.ts 4 个广播摄像机 + 24s 导演样条 + OrbitControls、swarmEngine.ts Three.js 60fps 循环与 preserveDrawingBuffer）、src/audio/（showScore.ts 程序化电子管弦垫音、低音上升音与闪烁琶音 Web Audio 合成器，带 MediaStreamDestination）、src/exporters/（webmShowExporter.ts + waypointExporter.ts）以及 src/components/（TopBar.tsx、SkyViewport.tsx、TelemetryHud.tsx、ChoreographyInspector.tsx、ShowTimeline.tsx、ExportModal.tsx）。
  - 在令人着迷的英雄时刻（t=3.5s）打开预合成画面，全部 500 架发光的火金色与深红色 LED 无人机塑造成翱翔的 3D 发光凤凰，高悬于黑暗港口天际线之上，在下方涟漪水面上投射闪烁的金琥珀色倒影！
  - 在 1440x900、1920x1080 和 390x844 移动端运行详尽的 Playwright 验证，测试全部 6 种编队、在 Sky-Text 编队中输入自定义文本、全部 4 个摄像机角度、Wind Gust 与 Trail Length 滑块、LED Color Modes、24s Timeline Play/Scrub 以及 Export 模态框，且控制台或 WebGL 零错误。

## 变量
- [STUDIO_NAME] — Swarm 工作室品牌（默认："AetherSwarm"）。虚构的无人机表演工作室名称
- [SHOW_TITLE] — 默认灯光秀（默认："Harbor Nocturne · 500 LED Drones"）。初始加载的表演标题
- [ENGINE_TAG] — 物理徽章（默认："Boids Collision-Avoidance · 60fps"）。飞行控制能力标签
- [TIMELINE_SPEC] — 表演时长徽章（默认："24s 6-Cue Sky Choreography"）。编舞序列徽章
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-autonomous-drone-swarm-show-sim（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-autonomous-drone-swarm-show-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
