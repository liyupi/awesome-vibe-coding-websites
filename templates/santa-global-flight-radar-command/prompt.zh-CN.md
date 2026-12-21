> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Santa Global Flight Radar Command

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个非凡的复古航天风格 **Three.js 3D 圣诞老人全球飞行雷达与北极任务控制中心**（'[COMMAND_NAME]'），其中为 [RECIPIENT_NAME] 在 [CUSTOM_CITY] 安排了一个预定的黄金优先停靠站，携带清单物品 '[GIFT_MANIFEST]'。风格如同一个利落的 NASA 遇上北欧假日追踪中心（`#040A12` 深空轨道虚空、`#0B1826` 战术雷达控制台玻璃、`#34F5A4` 雷达扫描磷光翡翠绿、`#F43F5E` 雪橇应答器绯红、`#FBBF24` 优先黄金城市信标与星光尾迹、`#93C5FD` 大气菲涅尔边缘蓝、`#EDF6FF` 简洁仪表排版），架构 22+ 个模块化 TypeScript 文件：(1) **3D 发光夜地球与大气边缘** — 程序化高分辨率 Canvas2D 等距圆柱夜地球纹理，包含可辨认的大陆陆地、发光的金色城市灯光簇、闪烁的北极雪冠、微妙的经纬网格、自定义 GLSL 大气菲涅尔光晕、北极上空的极地极光环，以及 20 个可交互发光城市信标 + 收件人的脉动 **黄金优先停靠站信标（`[CUSTOM_CITY] · FOR [RECIPIENT_NAME]`）**；(2) **动画 3D 超音速雪橇、驯鹿尾迹与礼物投放** — 雕刻的微型发光雪橇 + 发光的鲁道夫绯红鼻子信标，沿所有 20 个城市之间的高架大圆样条曲线巡航，拖曳闪烁星光粒子，在城市飞越时发出脉动投递冲击波环，以及 4 个丝滑摄像机（`Global Orbit`、`Sleigh Chase Cam`、`Polar Command`、`Focus Priority Stop`）；(3) **战术任务控制 HUD 与实时 CRT 雷达示波器** — 实时 Canvas2D 扫描翡翠绿雷达示波器，绘制附近空域光点、实时滚动 `Gifts Delivered` 计数器（`2,418,920,410+`）、`Sleigh Velocity (Mach)`、`Altitude (ft)`、`Next Waypoint ETA`、`Reindeer Carrot Reserve`，以及可点击的飞行清单日志；(4) **病毒式传播的“安排我的城市 / 优先停靠站”定制器（`#gift=`）** — 输入任意收件人姓名，从 30+ 个全球城市中选择（或自定义城市名称 + 纬度/经度），输入他们的秘密礼物清单与圣诞老人派送备注，点击 `Lock Priority Waypoint` 立即在 3D 地球上重新规划路线/高亮他们脉动的黄金信标，并复制一个可分享的 `#gift=` 任务链接！；以及 (5) **程序化航天无线电提示音与雪橇铃音频 + 官方飞行证书 PNG 与 20 秒雪橇拦截 `.webm` 导出** — 清脆的 Web Audio 雷达 ping、柔和的 VHF 提示音遥测、雪橇铃飞越闪烁，外加 2x 官方北极飞行许可证书 PNG 与 20 秒 60fps 雪橇拦截视频！

- 受众：家庭、儿童、假日派对主办者、远程全球团队，以及交互式 3D 地球与触感航天遥测 UI 的爱好者。
- 目标：带来即时的“任务控制”愉悦感——观看圣诞老人的雪橇划过发光的 3D 夜地球，并看到你爱的人所在的城市作为优先黄金停靠站亮起。
- 基调：利落的航天精度融入温暖的圣诞魔法：磷光雷达翡翠绿、金色城市灯光、绯红鲁道夫应答器，以及欢乐的惊奇感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/data/（worldCities.ts 20 个路线航点 + 30+ 个可选收件城市，含精确经纬度、当地节日问候与天气）、src/globe/（earthTextureGen.ts 高细节程序化 Canvas2D 大陆、城市灯光簇与极地冰盖图，atmosphereShader.ts GLSL 菲涅尔边缘辉光与极地极光冠，flightArcs.ts 大圆 3D 样条路径、城市信标与礼物投放涟漪环，sleighBuilder.ts 发光微型雪橇 + Rudolph 深红信标 + 发光粒子尾迹，radarGlobeEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、射线检测城市信标选择与 4 种相机模式）、src/audio/（radarAudio.ts Web Audio 声呐脉冲、VHF 无线电提示音、优先停靠号角与雪橇铃扫频 + MediaStreamDestination）、src/store/（flightStore.ts 含 #gift= 编码/解码）、src/exporters/（exportRadar.ts 20s Sleigh Intercept WebM + 2x Official Flight Certificate PNG）和 src/components/（CommandHeader.tsx、GlobeCanvas.tsx、TelemetrySidebar.tsx、CrtRadarScope.tsx、PriorityStopModal.tsx、ExportModal.tsx）中架构 22+ 个模块化 TypeScript 文件。
  - 立即以 'Global Orbit' 打开，框住发光的 Night-Earth 地球，带有活跃的翡翠绿/金色飞行弧线，圣诞老人的雪橇正在飞行并带有闪烁尾迹，实时遥测计数器跳动，以及脉动的 Golden Priority Stop 信标可见。
  - 当 WebGL2 不可用时，包含丰富的 Canvas2D 极地投影地球回退方案，零控制台错误，零日历年/日期戳，零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨所有 4 种相机、点击城市信标、安排自定义收件城市停靠、#gift= 分享状态以及 PNG/WebM 导出模态框进行全面验证。

## 变量
- [COMMAND_NAME] — 飞行指令呼号（默认：“Northstar Flight Command”）。虚构的极地任务控制中心名称
- [RECIPIENT_NAME] — 优先停靠收件人（默认：“Leo”）。列在圣诞老人优先信标上的孩子或朋友
- [CUSTOM_CITY] — 优先停靠城市（默认：“Toronto”）。以脉动金色信标高亮显示的城市
- [GIFT_MANIFEST] — 货物清单项目（默认：“Wooden Astronomy Telescope & Cocoa Kit”）。列在飞行许可证书上的特别礼物
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/santa-global-flight-radar-command（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/santa-global-flight-radar-command?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
