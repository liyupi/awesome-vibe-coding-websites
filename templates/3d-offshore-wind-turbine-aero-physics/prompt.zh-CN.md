> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 海上风力发电机空气动力学

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND_NAME] 构建一个标志性的北欧清洁技术 3D 海上风力发电机空气动力学模拟器，分析 '[TURBINE_MODEL]'（'[AERO_SPEC]'、'[WAKE_TAG]'）。将高耸的 15MW 漂浮式风力发电机置于生动起伏的北海海浪之中，地平线上是远处海上风电场阵列的剪影（`#0B131E` 海事 SCADA 界面外观、洁净的斯堪的纳维亚冰白色复合材料叶片 `#F4F7FA`、安全赭色 `#EAB308` 海上过渡平台、空气动力学流线青色 `#22D3EE`、发电量翠绿色 `#10B981`）：(1) **宏伟的程序化 15MW 漂浮式海上风力发电机 + 机舱剖切** —— 三柱式半潜式黄灰相间漂浮基础随 GLSL 北海海浪轻柔起伏/俯仰，悬链线海床系泊缆，运维船靠泊平台与直升机甲板，150m 锥形钢塔，流线型复合材料机舱配红色航空警示灯，以及 **3 片雕塑感扭转翼型 115m 复合材料叶片**，围绕其变桨轴干净利落地旋转（`0° Optimal → 90° Storm Feather`）！拖动 **`Nacelle Cutaway (0%–100%)`** 会让复合材料外壳渐变为幽灵玻璃，露出旋转的主转子轴、发光的径向 **永磁直驱铜定子发电机**、电磁通量环、电力电子变流器机架、偏航回转齿轮环，以及轮毂液压变桨油缸！；(2) **实时 3D 螺旋叶尖涡尾流丝带与来流风场** —— 可切换的发光青色→翠绿色 **3D 螺旋涡流流线**从三片叶尖干净剥离，并根据实时叶尖速比（`TSR`）与诱导因子（`a`）向下风向扩展/耗散，另有动态来流大气风切变矢量，显示轮毂高度（`150m`）处风速快于海面！；(3) **真实叶素动量（BEM）与 Betz 空气动力学求解器** —— 调节 `Wind Speed (0–30 m/s)`、`Wind Direction (0°–360°)`（观察机舱平滑偏航迎风！）、`Manual vs Auto Blade Pitch` 和 `Sea State`，实时计算 **功率输出（`0.0–15.0 MW`）**、转子转速（`RPM`）、叶尖速度（`m/s`）、叶尖速比（`TSR`）、功率系数（`Cp` 实时对照 `0.593` Betz 极限绘制！）、塔架推力载荷（`MN`）、年发电量（`GWh/yr`）、等效供电家庭数（`~18,500 homes`）和 CO₂ 减排量（`t/yr`）—— 绘制在实时 **SCADA 功率与 Cp 曲线 SVG 图表**上，带动态工作点十字准星！；(4) **4 种运行工况与 5 个航空航天相机** —— 工况（`Light Breeze 5 m/s`、`Rated Peak 11.5 m/s`、`High Wind Pitch-Regulated 18 m/s`、`North-Sea Storm Cut-Out 27 m/s` 自动将叶片顺桨至 90° 并锁定转子！），相机（`Offshore Aerial Hero`、`Nacelle Cutaway Drivetrain`、`Blade-Tip Vortex Chase`、`Sea-Level Transition Piece`、`20s Clean-Energy Cinema Orbit`）；(5) **程序化空气动力学与海事 Web 音频** —— 真实的低频叶片通过节奏性 `whoosh-whoosh` 随 RPM 缩放，微妙的直驱发电机谐波嗡鸣随 MW 输出缩放，以及北海海浪冲刷声（带静音开关）；以及 (6) **真实离线导出** —— 20s 清洁能源展示 `.webm` 视频（风速爬升 + 机舱剖切 + 螺旋涡流扫掠 + 音频！）、3D `.obj` 风力发电机网格，以及 2x SCADA 工程 `.png` 导出。

- 受众：可再生能源工程师、航空航天/机械专业学生、气候科技创始人、STEM 教育工作者和 3D 模拟爱好者。
- 目标：构建一个气势恢宏、数学上真实的 3D 海上风力发电机与空气动力学尾流实验室，以博物馆级的清晰度可视化清洁能源巨型结构。
- 基调：北欧清洁能源的精准：利落的斯堪的纳维亚钢材与复合材料白、明亮的空气动力学流线、权威的 SCADA 仪表。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/aero/ 下架构 28–36+ 个模块化 TypeScript 文件（bemSolver.ts 精确空气密度扫掠面积功率公式、Cp(TSR, pitch) 曲面、Betz 0.593 极限、>11.5m/s 自动桨距调节、>25m/s 风暴切出、推力 MN、GWh/yr 与 CO2 计算、regimes.ts 4 种天气/风力预设）、src/scene/（northSeaOcean.ts 自定义 GLSL 动画海浪 + 远处海上风电场剪影与北欧天空穹顶、floatingPlatform.ts 三柱半潜式黄色过渡段、系泊链与细微波浪浮力、turbineNacelle.ts 塔筒、偏航复合材料机舱、0–100% 透明剖切外壳露出旋转主轴、铜质永磁直驱线圈、发光磁通环与冷却堆、rotorBlades.ts 3 片雕塑感渐变弦长扭转翼型叶片，带真实纵向桨距旋转、helicalWake.ts 动画 3D 螺旋尖端涡尾流飘带与来流风切变矢量、windEngine.ts Three.js 60fps 循环、5 个相机、20s 电影导演与 preserveDrawingBuffer）、src/audio/（aeroAudio.ts 节奏化 RPM 同步低频叶片通过呼啸声、发电机嗡鸣与海浪声，使用 MediaStreamDestination）、src/exporters/（objExporter.ts + webmAeroFilm.ts）以及 src/components/（TopBar.tsx、OceanStage.tsx、ScadaPowerChart.tsx、AeroInspector.tsx、WindTimeline.tsx、ExportModal.tsx）。
  - 以壮丽的海上空中英雄视角（Offshore Aerial Hero）打开预合成场景，采用清透的北欧金蓝色光线，处于额定峰值 11.5 m/s（15.0 MW！），50% 机舱剖切（Nacelle Cutaway）露出内部发光的铜质直驱发电机，以及旋转的 236m 复合材料叶片后方顺风螺旋向下的明亮青绿色 3D 螺旋尖端涡飘带！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试全部 4 种风况（Wind Regimes）（包括风暴切出（Storm Cut-Out）自动 90° 叶片顺桨！）、风向（Wind Direction）偏航跟踪、剖切（Cutaway）0%→100%、螺旋涡（Helical Vortex）开关、5 个相机、SCADA 实时曲线跟踪，以及 OBJ/PNG/WebM 导出（Export）模态框，且控制台或 WebGL 零错误。

## 变量
- [BRAND_NAME] — 清洁技术品牌（默认值："NordWind Energy"）。虚构的海上能源品牌
- [TURBINE_MODEL] — 风机型号（默认值："NW-15X · 15 MW Floating Offshore"）。海上风机类别
- [AERO_SPEC] — 空气动力学徽章（默认值："236m Rotor · BEM & Betz Solver"）。物理模型徽章
- [WAKE_TAG] — 视觉高亮徽章（默认值："3D Helical Tip Vortices · Cutaway"）。视觉能力徽章
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-offshore-wind-turbine-aero-physics（默认值：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-offshore-wind-turbine-aero-physics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
