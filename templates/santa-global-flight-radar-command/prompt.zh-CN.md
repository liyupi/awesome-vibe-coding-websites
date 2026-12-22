> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 圣诞老人全球飞行雷达指挥中心

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
构建一座惊艳非凡的复古航天风 **Three.js 3D 圣诞老人全球飞行雷达与北极任务指挥中心**（「[COMMAND_NAME]」），专为 [RECIPIENT_NAME] 在 [CUSTOM_CITY] 安排金色优先停靠站，随船搭载礼品清单「[GIFT_MANIFEST]」。视觉融合利落的航天测控中心与北欧圣诞魔法美学（`#040A12` 深空轨道底色、`#0B1826` 战术雷达控制台玻璃、`#34F5A4` 雷达扫描荧光翡翠绿、`#F43F5E` 雪橇应答器绯红、`#FBBF24` 金色优先城市信标与星光尾迹、`#93C5FD` 大气菲涅尔边缘蓝、`#EDF6FF` 清晰仪表排版文字），划分 22+ 个模块化 TypeScript 文件：(1) **3D 发光夜地球与大气边缘光晕** — 高精度程序化 Canvas2D 等距柱状投影夜地球贴图，含清晰可辨的大陆板块、璀璨金色城市灯火群、微光闪烁的北极冰盖、精致经纬网格、定制 GLSL 大气菲涅尔光环、北极上空极光圆环、20 个可交互发光城市信标，以及收礼人的脉动**金色优先停靠信标（`[CUSTOM_CITY] · 致 [RECIPIENT_NAME]`）**；(2) **动态 3D 超音速雪橇、驯鹿星迹与礼品空投** — 精雕发光迷你雪橇与鲁道夫红鼻应答信标，沿高空大圆样条航线穿梭全部 20 座城市，拖曳璀璨星尘尾迹，飞掠城市时释放脉动派送光波环，配 4 个丝滑机位（`全球轨道`、`雪橇追焦视角`、`北极指挥视角`、`聚焦优先停靠站`）；(3) **战术任务控制 HUD 与实时 CRT 雷达扫描屏** — 实时 Canvas2D 荧光绿扫描雷达屏绘制周边空域回波点，配实时滚动的`已派送礼物`计数器（`2,418,920,410+`）、`雪橇马赫速度（Mach）`、`飞行高度（ft）`、`下一航点预计到达 ETA`、`驯鹿胡萝卜储备量`，以及可点击的飞行清单日志；(4) **爆款「定制我的城市 / 优先停靠站」配置器（`#gift=`）** — 输入任意收礼人姓名，从 30+ 全球城市中选择（或自定义城市名称与经纬度），填写专属秘密礼物清单与圣诞老人调度寄语，点击 `锁定优先航点` 即可立刻在 3D 地球上重绘/高亮其脉动金色信标，并一键复制可分享的 `#gift=` 任务链接！；(5) **程序化航天电台提示音与雪橇铃声音频 + 官方飞行放行证书 PNG 与 20 秒雪橇拦截 `.webm` 视频导出** — 清脆 Web Audio 雷达声呐脉冲、柔和 VHF 电台提示音、雪橇飞掠铃声微光，以及 2x 北极官方飞行放行证书 PNG 与 20 秒 60fps 雪橇拦截影片！

- 目标受众：家庭用户、儿童、节日派对主办方、全球远程团队，以及热爱交互式 3D 地球与硬核航天遥测界面的用户。
- 核心目标：即刻带来「航天任务指挥中心」的惊喜愉悦——注视圣诞老人雪橇划过璀璨 3D 夜地球，并亲眼看见挚爱所在城市点亮金色优先停靠信标。
- 风格基调：利落精准的航天测控质感融入温暖圣诞魔力：荧光绿雷达扫掠、金色城市灯火、绯红鲁道夫应答信标与纯粹童心奇观。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，并将 `three` 拆分为独立的 vendor chunk。
  - 在 `src/main.tsx` 中本地打包纯拉丁字体 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 设计 22+ 个模块化 TypeScript 文件，分布于 `src/data/`（`worldCities.ts` 20 个航线航点 + 30+ 可选收礼人城市及精确经纬度、当地节日问候与天气）、`src/globe/`（`earthTextureGen.ts` 高精度程序化 Canvas2D 大陆、城市灯火群与极地冰盖贴图；`atmosphereShader.ts` GLSL 菲涅尔边缘光晕与北极极光冠；`flightArcs.ts` 大圆 3D 样条航线、城市信标与空投涟漪环；`sleighBuilder.ts` 发光迷你雪橇 + 鲁道夫红鼻信标 + 发光粒子星迹；`radarGlobeEngine.ts` Three.js 控制器，含 `pixelRatio <= 1.5`、OrbitControls、射线拾取城市信标与 4 种机位模式）、`src/audio/`（`radarAudio.ts` Web Audio 声呐脉冲、VHF 电台提示音、优先停靠号角与雪橇铃声扫掠，接驳 `MediaStreamDestination`）、`src/store/`（`flightStore.ts` 支持 `#gift=` 编解码）、`src/exporters/`（`exportRadar.ts` 20 秒雪橇拦截 WebM + 2x 官方飞行证书 PNG）以及 `src/components/`（`CommandHeader.tsx`、`GlobeCanvas.tsx`、`TelemetrySidebar.tsx`、`CrtRadarScope.tsx`、`PriorityStopModal.tsx`、`ExportModal.tsx`）。
  - 打开即处于「全球轨道」视角，清晰构图发光夜地球、翠绿/金色动态航线弧、拖着璀璨星迹疾驰的圣诞雪橇、跳动中的实时遥测计数，以及醒目脉动的金色优先停靠信标。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 极地投影地球降级方案，确保零控制台报错、零日历年份/日期戳与零 `<a href='./'>` 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 `prefers-reduced-motion` 全面测试全部 4 个机位、点击城市信标、定制专属收礼人城市停靠、`#gift=` 分享状态与 PNG/WebM 导出弹窗。

## 变量
- [COMMAND_NAME] — 飞行指挥中心呼号（默认值：「北极星飞行指挥中心」）。虚构的极地任务控制中心名称
- [RECIPIENT_NAME] — 优先停靠收礼人（默认值：「乐乐」）。标注在圣诞老人优先信标上的孩子或好友名字
- [CUSTOM_CITY] — 优先停靠城市（默认值：「多伦多」）。以脉动金色信标高亮显示的城市
- [GIFT_MANIFEST] — 货运礼物清单（默认值：「木质天文望远镜与热可可礼盒」）。印在飞行放行证书上的特别礼物
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/santa-global-flight-radar-command（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/santa-global-flight-radar-command?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
