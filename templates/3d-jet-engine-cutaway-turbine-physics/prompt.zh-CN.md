> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Jet Engine Cutaway Turbine Physics

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [LAB_NAME] 构建一个工程杰作级的 3D 喷气发动机剖视涡轮物理实验室，剖析 '[ENGINE_MODEL]'（'[THERMO_SPEC]'、'[THRUST_BADGE]'）。风格仿照一间 sleek 的暗室航空航天推进试验舱（`#080B10` 精密试车台黑曜石色、`#111620` ECAM 仪表控制台、钛银色 `#CBD5E1`、进气道青色 `#06B6D4`、燃烧室炽热琥珀色 `#F97316`、加力燃烧室品红紫色 `#E879F9`）：(1) **精细程序化双转子涡扇剖视图（Three.js）**——雕塑感碳钛声学进气整流罩，带干净的 120° 剖切截面，展示：旋转的后掠宽弦钛合金风扇叶片，整流锥上有白色平衡螺旋线，外部冷涵道气流通道，同心内核机匣，内含 4 级低压压气机（`LPC`，位于 N1 轴上）+ 6 级高压压气机（`HPC`，位于转速更快、反向旋转的 N2 轴上！）+ 18 个喷嘴的环形燃烧室，运行**自定义 GLSL 炽热等离子火焰着色器** + 2 级高压涡轮与 4 级低压涡轮（其金属自发光辉光随真实 EGT °C 微妙升温！）+ 铰接式 16 瓣可变排气喷管 + 当推入 TOGA/加力燃烧室时发光的 **GLSL 排气尾焰，带马赫激波钻石**！包含平滑的 **`Axial Exploded View (0%–100%)`**，沿中心线将每个推进段干净地滑动分离，并带引线标注（`01 Fan`、`02 LPC`、`03 HPC`、`04 Combustor`、`05 HPT`、`06 LPT`、`07 Nozzle`）；(2) **动画 3D 气流流线与热截面**——可切换的发光 3D 粒子带，持续流经外部冷青色涵道（约 88% 质量流量）和压缩蓝 → 炽橙 → 深红排气的核心路径，并随油门动态加速！；(3) **真实布雷顿循环热力学与驾驶舱飞行包线求解器**——触感式油门象限（`Idle 22%`、`Approach 45%`、`Cruise 85%`、`TOGA 100%`、`Test Afterburner 115%`）+ 高度（`0–42,000 ft`）+ 马赫数（`0.00–0.92`）滑块，实时计算推力（kN）、N1% / N2% RPM、EGT（°C）、OPR（`46:1`）、燃油流量（`kg/s`）、SFC，并在推进控制台内实时绘制**发动机站位 1→9 压力与温度剖面 SVG 图**！；(4) **5 个航空航天相机视角与分段独显**——`Cutaway Hero`、`Intake Fan Head-On`、`Combustor Macro`、`Exhaust Shock Diamonds`、`Axial Exploded Blueprint`，外加点击任意推进级即可独显/高亮该级，并显示工程冶金学注释（`Ti-6Al-4V`、`Single-Crystal Nickel Superalloy`、`CMC Shrouds`）；(5) **真实程序化双转子涡轮 Web Audio**——多谐波风扇叶片通过频率嗡鸣 + 高频 N2 压气机啸叫 + 滤波宽带喷流排气轰鸣，持续跟踪 N1/N2 转子加速惯性（带静音开关）；以及 (6) **真实离线导出**——20 秒推进试验舱电影 `.webm` 影片（自动油门从 Idle → TOGA 加速 + 剖视相机环绕 + 喷气涡轮音频！）、2x 工程海报 `.png`、3D `.obj` 发动机网格，以及站位遥测 `.json` 导出。

- 受众：航空航天工程师、STEM 教育工作者、航空爱好者、3D 技术插画师和工程专业学生。
- 目标：构建一个令人瞠目结舌的交互式 3D 涡扇推进剖视图，在浏览器中呈现价值数百万美元的航空航天试验舱体验——包含旋转双转子叶片、GLSL 等离子燃烧、布雷顿曲线和涡轮音频。
- 基调：航空航天试验舱的权威感：机加工钛合金般的精密、发光的 thermodynamic 仪表、零视觉杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/chakra-petch（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/chakra-petch（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/propulsion/（braytonSolver.ts 真实 ISA 大气密度 + 站位 1–9 温度/压力/推力/N1/N2/EGT/SFC 求解器，含真实转子加速惯性；stages.ts 全部 7 个发动机段的元数据与冶金规格；flightPresets.ts 海平面起飞 / 爬升 / FL350 巡航 / 高马赫测试）、src/scene/（nacelleAndCutaway.ts 120° 剖切外罩、挂架安装与 chevron 喷口花瓣；rotorsBuilder.ts 后掠钛合金风扇叶片与整流锥螺旋、4 级 LPC、6 级 HPC、独立同轴 N1/N2 轴上的 HPT 与 LPT 叶片盘；combustorShader.ts 自定义 GLSL 环形等离子火焰 + 带马赫激波钻石的排气羽流；airflowStreamlines.ts 动画 3D 颜色编码的涵道与核心气流粒子管；turbineEngine.ts Three.js 金属 PBR 光照、0–100% 轴向爆炸、20s 试车台导演样条、OrbitControls 与 preserveDrawingBuffer）、src/audio/（jetAudio.ts Web Audio N1 风扇嗡鸣 + N2 压气机涡轮啸叫 + 宽带喷气排气轰鸣，含 MediaStreamDestination）、src/exporters/（objExporter.ts、webmPropulsionFilm.ts、telemetryJson.ts）和 src/components/（TopBar.tsx、EngineViewport.tsx、EcamPanel.tsx、StationGraph.tsx、ThrottleTimeline.tsx、ExportModal.tsx）中架构 28–36+ 个清晰分离的 TypeScript 模块。
  - 以标志性的 3/4 剖切主视觉构图预合成打开，处于巡航/爬升推力（88% 油门），展示闪亮的后掠钛合金风扇叶片、同轴多级压气机与涡轮转子、环形燃烧室内炽热的橙金色 GLSL 等离子体、发光的青色→琥珀色 3D 气流流线，以及实时 ECAM 站位压力/温度曲线！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试油门 怠速→加力（验证 EGT/推力/RPM 与激波钻石！）、高度/马赫预设、0–100% 轴向爆炸、气流流线开关、全部 5 个相机视角、级点击查看，以及 OBJ/PNG/WebM 导出模态框，且控制台或 WebGL 零错误。

## 变量
- [LAB_NAME] — 航空航天实验室名称（默认："Vektor Aero"）。虚构的推进实验室名称
- [ENGINE_MODEL] — 发动机型号（默认："VX-900 · High-Bypass Turbofan"）。涡扇发动机型号代码
- [THERMO_SPEC] — 架构标签（默认："Dual-Spool N1/N2 · Brayton Cycle"）。工程规格标签
- [THRUST_BADGE] — 性能徽章（默认："385 kN Max · 9.6:1 Bypass"）。峰值推力额定值
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-jet-engine-cutaway-turbine-physics（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-jet-engine-cutaway-turbine-physics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
