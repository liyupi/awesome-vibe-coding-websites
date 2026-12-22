> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 海上风机气动物理模拟

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND_NAME] 打造一款标志性的北欧清洁能源 3D 海上风机气动物理模拟器，深度解析「[TURBINE_MODEL]」（物理规格「[AERO_SPEC]」，视觉亮点「[WAKE_TAG]」）。将巍峨耸立的 15MW 漂浮式海上风力发电机置于动态起伏的北海波涛之中，远方海平面隐约矗立着海上风电场阵列剪影（`#0B131E` 海事 SCADA 控台边框、洁净斯堪的纳维亚冰白复合材料叶片 `#F4F7FA`、海工安全赭黄 `#EAB308` 过渡段平台、气动流场青蓝 `#22D3EE`、发电功率祖母绿 `#10B981`）：（1）**宏伟程序化 15MW 漂浮式海上风机 + 机舱透视剖面**——黄炭配色三立柱半潜式漂浮基础随 GLSL 北海涌浪轻柔升沉与纵摇，配备悬链线海底锚链、运维船靠泊登梯与直升机起降平台、150 米锥形钢塔筒、带红色航空障碍灯的流线型复合材料机舱，以及 **3 支经气动扭角雕琢的 115 米复合翼型叶片**，可绕桨距轴精准顺桨变桨（`0° 最佳攻角 → 90° 风暴顺桨停机`）！拖动 **`机舱剖视（0%–100%）`** 即可令机舱外壳渐变为半透明幽灵玻璃，清晰展露高速旋转的主传动轴、发光径向**永磁直驱铜绕组定子发电机**、电磁通量环、电力电子变流柜、偏航回转齿圈以及轮毂液压变桨油缸！（2）**实时 3D 螺旋叶尖涡尾流带与来流风场**——可开关的青蓝→翠绿发光 **3D 螺旋涡流流线** 自三支叶尖利落剥离，并依据实时叶尖速比（`TSR`）与轴向诱导因子（`a`）向下风向扩散耗散，同时呈现动态大气来流风切变矢量，直观展现高空轮毂高度（`150m`）相对海面的风速梯度！（3）**真实叶素动量（BEM）与贝茨气动求解器**——自由调节 `风速（0–30 m/s）`、`风向（0°–360°）`（观察机舱自动平滑偏航对风！）、`手动 vs 自动变桨` 与 `海况等级`，实时解算**发电功率（`0.0–15.0 MW`）**、叶轮转速（`RPM`）、叶尖线速度（`m/s`）、叶尖速比（`TSR`）、风能利用系数（`Cp` 实时对照 `0.593` 贝茨极限绘制！）、塔筒推力载荷（`MN`）、年发电量（`GWh/年`）、等效供电家庭户数（`约 18,500 户`）及年减排二氧化碳（`吨/年`）——全部汇聚于实时 **SCADA 功率与 Cp 曲线 SVG 图表**，附带动态运行工况十字准星！（4）**4 档风况工况与 5 组航空级机位**——风况预设（`微风 5 m/s`、`额定满发 11.5 m/s`、`大风变桨限功 18 m/s`、`北海风暴切出 27 m/s` 自动将叶片顺桨至 90° 并锁定叶轮！），机位预设（`海上航拍主视角`、`机舱剖视传动链`、`叶尖涡流追踪`、`海平面过渡段视角`、`20s 清洁能源电影环绕`）；（5）**程序化气动与海事 Web Audio 声景**——随 RPM 动态变化的真实低频叶片扫风节律 `呼啸-呼啸` 声、随 MW 功率变化的直驱发电机谐波低鸣，以及北海海浪拍岸白噪（带静音开关）；以及（6）**真正的离线导出能力**——20 秒清洁能源展示 `.webm` 视频（风速爬坡 + 机舱剖视 + 螺旋尾流全景 + 同步音轨！）、3D `.obj` 风机网格模型以及 2x SCADA 工程分析 `.png` 导出。

- 目标受众：可再生能源工程师、航空航天与机械专业学生、气候科技创始人、STEM 教育者及 3D 物理仿真爱好者。
- 核心目标：打造一座极具气势、数学严谨的 3D 海上风电与气动尾流实验室，以博物馆级清晰度诠释巨型清洁能源工程结构。
- 语气风格：北欧清洁能源精密美学：利落的斯堪的纳维亚钢材与复合白、通透发光的气动流线、权威精准的 SCADA 工业仪表。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 架构 28–36 个以上模块化 TypeScript 文件，分布于 src/aero/（bemSolver.ts 精确空气密度扫风面积功率公式、Cp(TSR, pitch) 曲面、0.593 贝茨极限、>11.5m/s 自动变桨限功、>25m/s 风暴切出、推力 MN、GWh/年与二氧化碳减排计算；regimes.ts 4 档气象/风况预设）、src/scene/（northSeaOcean.ts 定制 GLSL 动态海浪涌动 + 远景海上风场剪影与北欧穹顶天空；floatingPlatform.ts 三立柱半潜式黄色过渡段、海底锚链与柔波浮沉姿态；turbineNacelle.ts 塔筒、可偏航复合机舱、0–100% 透明剖视外壳展露旋转主轴、铜绕组永磁直驱线圈、发光磁通环与冷却堆栈；rotorBlades.ts 3 支变弦长扭角翼型雕琢叶片配真实纵向变桨旋转；helicalWake.ts 3D 动态螺旋叶尖涡尾流带与来流风切变矢量；windEngine.ts Three.js 60fps 主循环、5 组机位、20 秒电影导演轨迹与 preserveDrawingBuffer）、src/audio/（aeroAudio.ts RPM 同步低频扫风声、发电机谐波嗡鸣与海浪声 + MediaStreamDestination）、src/exporters/（objExporter.ts + webmAeroFilm.ts）与 src/components/（TopBar.tsx、OceanStage.tsx、ScadaPowerChart.tsx、AeroInspector.tsx、WindTimeline.tsx、ExportModal.tsx）。
  - 开屏预置在北欧清冽蓝金晨光中的宏伟「海上航拍主视角」，默认处于「额定满发 11.5 m/s（15.0 MW！）」工况，开启 50% 机舱剖视清晰显露内部发光铜质直驱发电机，同时发光的青绿 3D 螺旋叶尖涡带在 236 米旋转复合叶片下风向凌空盘旋！
  - 在 Playwright 中针对 1440x900、1920x1080 与 390x844 移动端全面测试全部 4 档风况（包含风暴切出自动 90° 顺桨制动！）、风向偏航追踪、0%→100% 机舱剖视、螺旋涡流开关、5 组机位、SCADA 实时曲线追踪以及 OBJ/PNG/WebM 导出弹窗，确保零控制台与 WebGL 报错。

## 变量
- [BRAND_NAME] — 清洁能源品牌名（默认：「北欧风能」）。虚构海上风电能源品牌
- [TURBINE_MODEL] — 风机型号标识（默认：「NW-15X · 15 MW 漂浮式海上风机」）。海上风电机组等级
- [AERO_SPEC] — 气动物理徽章（默认：「236m 叶轮 · BEM 与贝茨求解器」）。物理求解模型标识
- [WAKE_TAG] — 视觉亮点标识（默认：「3D 螺旋叶尖涡 · 机舱剖视」）。视觉能力徽章
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-offshore-wind-turbine-aero-physics 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-offshore-wind-turbine-aero-physics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
