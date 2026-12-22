> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 喷气发动机剖视涡轮物理

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [LAB_NAME] 构建一座工程典范级 3D 喷气发动机剖视涡轮物理实验室，深度解剖「[ENGINE_MODEL]」（「[THERMO_SPEC]」、「[THRUST_BADGE]」）。整体风格仿若暗房航空推进试车台（`#080B10` 精密试车台黑曜石底色、`#111620` ECAM 仪表控制台、钛合金银 `#CBD5E1`、进气冷青 `#06B6D4`、燃烧室炽热琥珀 `#F97316`、加力燃烧品紫 `#E879F9`）：(1) **高精度程序化双转子涡扇发动机剖视模型（Three.js）** — 精雕碳钛声学进气整流罩配 120° 利落剖切窗口，清晰展现：带整流锥白色动平衡螺旋线的旋转后掠宽弦钛合金风扇叶片、外涵道冷气旁通流道、同心核心机内部含 4 级低压压气机（N1 轴 `LPC`）+ 6 级高压压气机（更高转速对转 N2 轴 `HPC`！）+ 18 喷嘴环形燃烧室并运行**定制 GLSL 炽热等离子火焰着色器** + 2 级高压涡轮与 4 级低压涡轮（金属自发光随实时排气温度 EGT °C 细腻升温变红！）+ 可变 16 瓣式尾喷口 + 推至 TOGA/加力档位时喷涌而出的 **GLSL 尾焰与马赫激波菱形（Mach Shock Diamonds）**！支持顺滑的 **`轴向爆炸视图（0%–100%）`**，将全部推进段沿中心轴平稳拉开并附引线标注（`01 风扇`、`02 低压压气机 LPC`、`03 高压压气机 HPC`、`04 燃烧室`、`05 高压涡轮 HPT`、`06 低压涡轮 LPT`、`07 尾喷管`）；(2) **动态 3D 气流流线与热力剖面** — 可开关的发光 3D 粒子流带同时贯穿外涵道冷青旁通流（约 88% 质量流量）与压缩蓝 → 炽热橙 → 绯红排气的核心机流道，随油门实时加速！；(3) **真实布雷顿循环热力学与驾驶舱飞行包线求解器** — 极具手感的油门台（`慢车 22%`、`进近 45%`、`巡航 85%`、`TOGA 100%`、`试车加力 115%`）+ 高度（`0–42,000 ft`）+ 马赫数（`0.00–0.92`）滑块，实时解算推力（kN）、N1% / N2% 转速、EGT（°C）、总压比 OPR（`46:1`）、燃油流量（`kg/s`）与耗油率 SFC，并在推进控制台内实时绘制 **发动机截面 1→9 压力与温度曲线 SVG 图表**！；(4) **5 个航空电影视角与分段独显** — `剖视主视图`、`进气风扇正视`、`燃烧室微距`、`尾焰马赫激波`、`轴向爆炸蓝图`，点击任意推进段即可独显高亮并展示工程冶金材料说明（`Ti-6Al-4V`、`单晶镍基高温合金`、`CMC 陶瓷基复合材料护环`）；(5) **真实程序化双转子涡轮 Web Audio** — 多谐波风扇叶尖通过嗡鸣 + 高频 N2 压气机啸叫 + 滤波宽带喷流轰鸣，随 N1/N2 转子惯性加减速连续平滑追踪（配静音开关）；(6) **纯离线专业导出** — 20 秒推进试车台影院级 `.webm` 视频（自动完成慢车 → TOGA 加速试车 + 剖视环绕运镜 + 涡轮声效！）、2x 工程海报 `.png`、3D `.obj` 发动机网格模型以及截面遥测 `.json` 导出。

- 目标受众：航空航天工程师、STEM 教育者、航空发烧友、3D 技术插画师与工科院校学生。
- 核心目标：在浏览器中构建令人震撼的交互式 3D 涡扇推进剖视实验室，还原价值数百万美元的航空试车台体验——包含双转子同步旋转叶片、GLSL 等离子燃烧、布雷顿热力曲线与真实涡轮声场。
- 风格基调：航空试车台权威质感：精密机加工钛金属光泽、发光热力仪表语言、零视觉冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/chakra-petch (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包 `@fontsource/chakra-petch`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 设计 28–36+ 个职责清晰的 TypeScript 模块，分布于 `src/propulsion/`（`braytonSolver.ts` 真实 ISA 标准大气密度与 1–9 号截面温度/压力/推力/N1/N2/EGT/SFC 求解器及真实转子加速惯性；`stages.ts` 全部 7 个发动机分段的元数据与冶金参数；`flightPresets.ts` 海平面起飞 / 爬升 / FL350 巡航 / 高马赫测试预设）、`src/scene/`（`nacelleAndCutaway.ts` 120° 剖切外涵道机匣、吊架与锯齿喷口瓣片；`rotorsBuilder.ts` 带整流锥螺旋线的后掠钛合金风扇、4 级 LPC、6 级 HPC、HPT 与 LPT 叶盘，分别挂载于独立同轴 N1/N2 转轴；`combustorShader.ts` 定制 GLSL 环形等离子火焰与带马赫激波菱形的尾喷焰；`airflowStreamlines.ts` 分色动态 3D 旁通与核心气流粒子管；`turbineEngine.ts` Three.js 金属 PBR 照明、0–100% 轴向爆炸、20 秒试车台导演样条运镜、OrbitControls 与 `preserveDrawingBuffer`）、`src/audio/`（`jetAudio.ts` Web Audio N1 风扇嗡鸣 + N2 压气机涡轮啸叫 + 宽带喷流轰鸣，接驳 `MediaStreamDestination`）、`src/exporters/`（`objExporter.ts`、`webmPropulsionFilm.ts`、`telemetryJson.ts`）以及 `src/components/`（`TopBar.tsx`、`EngineViewport.tsx`、`EcamPanel.tsx`、`StationGraph.tsx`、`ThrottleTimeline.tsx`、`ExportModal.tsx`）。
  - 首屏以标志性 3/4 剖视主视角预构图呈现，初始处于巡航/爬升推力（88% 油门），清晰展现闪亮后掠钛合金风扇叶片、同轴多级压气机与涡轮转子、环形燃烧室内炽热橙金 GLSL 等离子火焰、青蓝→琥珀渐变 3D 气流流线，以及实时 ECAM 截面压力/温度曲线！
  - 在 Playwright 中针对 1440x900、1920x1080 与 390x844 移动端开展全面验证，测试油门从慢车推至加力（校验 EGT/推力/RPM 与激波菱形！）、高度/马赫预设、0–100% 轴向爆炸、气流流线开关、全部 5 个机位视角、点击分段检视，以及 OBJ/PNG/WebM 导出弹窗，确保零控制台或 WebGL 报错。

## 变量
- [LAB_NAME] — 航空实验室名称（默认值：「矢量航推」）。虚构的航空推进实验室名称
- [ENGINE_MODEL] — 发动机型号（默认值：「VX-900 · 大涵道比涡扇」）。涡扇发动机型号代码
- [THERMO_SPEC] — 架构规格标签（默认值：「双转子 N1/N2 · 布雷顿循环」）。工程架构标签
- [THRUST_BADGE] — 性能推力徽章（默认值：「最大 385 kN · 9.6:1 涵道比」）。峰值推力标称
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/3d-jet-engine-cutaway-turbine-physics（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-jet-engine-cutaway-turbine-physics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
