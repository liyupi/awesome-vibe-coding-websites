> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 喷气发动机交互式讲解

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 的 [ENGINE]（[MODEL_ID]）打造一套面向 [AUDIENCE] 的单页交互式工程原理讲解网站。默认原型为完全由 Three.js 基础几何体与自定义叶片网格构建的原创大涵道比涡扇发动机。首屏由一台大尺寸运转中的 3D 发动机领衔，顺畅衔接五个滚动驱动的剖视展开状态，依次解析风扇与外涵道、压气机、燃烧室，以及涡轮与尾喷管。全局同步的油门杆可实时调节双同轴转子组转速与定向气流粒子。当变量值变更时，须同步重构程序化发动机结构、各部件阶段数据、图注、结构指南与知识测验以贴合新的 [ENGINE]，同时保留原有版式架构、交互模型与视觉系统。

- 目标受众：[AUDIENCE]，以及无需 CAD 软件或热力学基础就能直观理解机械原理的教师、博物馆策展人、技术内容创作者与航空爱好者。默认文案对工程专业学生友好，用平实语言讲透专业术语。
- 目标：帮助访客辨识发动机核心工作段、追踪外涵道与核心机双路气流、厘清各级涡轮所驱动的对应转子，并通过测验检验理解。主按钮 [PRIMARY_CTA] 引导进入滚动剖视导览；常驻的油门滑块与动画暂停开关让因果关系变得可随时推敲，而非被动观看一段动画。
- 语气风格：精准、充满求知欲、沉静且富于教学感。使用简短的陈述句解释具体机械关联，并坦诚标注简化示例数据。整站质感应当像一座经过精心策展的工程科普展厅，而非飞机驾驶舱、军用界面、游戏 HUD 或泛用科技落地页。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：原生 Vanilla CSS
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/ibm-plex-mono (OFL)
- 构建：`npm run build` → 在 `dist/` 目录输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite 搭配 React 与 TypeScript。在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false；生产构建仅向 dist/ 输出静态文件。不得替换为其他框架、渲染器、样式系统、物理引擎或状态管理库。
  - 本地安装并导入 three、lucide-react 及上述三个 Fontsource 字体包。从 three/examples/jsm 导入 OrbitControls 与 RoomEnvironment；使用 PMREMGenerator 配合 RoomEnvironment 生成金属环境反射，严禁下载外部 HDRI。
  - 创建 src/content.ts 作为唯一数据源，集中管理解析后的变量值、导航标签、首屏文案、剖视导览状态、几何构型参数、各阶段记录、气流讲解、测验题目与页脚文案。在其中内置默认 [BRAND]、[ENGINE]、[AUDIENCE]、[PRIMARY_CTA] 与 [MODEL_ID] 值，变量变化时重写全部发动机专属内容，渲染后的页面中绝不可残留方括号变量占位符。
  - 沿 X 轴构建默认发动机：采用原创车削短舱与机匣环带、尾锥、两根同轴转轴、22 片宽弦风扇叶片、三级低压与六级高压压气机转子排（级间穿插静止静子排）、带 12 个小型燃油喷嘴标记的环形燃烧室、一级高压涡轮排及三级低压涡轮排。使用自定义的锥形微扭转 BufferGeometry 叶片并通过 InstancedMesh 复用重复叶片。整体外观须具备清晰的涡扇发动机辨识度，但不得抄袭任何真实发动机或商用 CAD 设计。
  - 使用 MeshStandardMaterial 表现钛合金、精钢与深色机匣，搭配中性程序化环境反射、一盏宽范围主光、一盏偏冷轮廓光以及代码生成的接触阴影平面。启用抗锯齿与 alpha 透明通道；桌面端像素比上限设为 1.6，移动端设为 1.35。使用单个 Points 几何体渲染确定性种子路径的气流粒子（桌面端 160 颗、移动端 80 颗），且当场景滚出视口或文档处于隐藏状态时暂停 requestAnimationFrame 循环。
  - 维护一套全局共享的 React 发动机状态：throttle、motionPaused、showCoreFlow、showBypassFlow、scrollProgress、activeStage、selectedStage 与 controlMode。油门为 0 时所有转子与粒子静止；油门为 1 时，N1 风扇、低压压气机与低压涡轮以 4.8 rad/s 旋转，N2 高压压气机与高压涡轮以 12.5 rad/s 旋转。两极值间线性插值，并将该 2.6:1 关系明确标注为教学视觉转速比，而非实测 RPM。粒子流速由同一油门值驱动。
  - 封装可复用的 EngineScene 组件服务于首屏、剖视导览与气流实验室，共享几何定义并确保同一时刻仅渲染视口内可见场景。提供原创内联 SVG 纵向剖面图作为无 WebGL 环境的降级方案，清晰绘制进气道、风扇、压气机、燃烧室、涡轮、外涵道、尾喷管及阶段标签；无 WebGL 时所有交互控件仍须正常更新 HTML 读数。
  - 仅使用以下 Lucide 图标：ArrowDown、Play、Pause、RotateCcw、Gauge、Wind、Layers3、Check、X、ChevronRight、Menu。每个图标按钮均须具备无障碍文本标签及不小于 44px 的触控热区。
  - 将响应式规则与关键帧集中写在 src/styles.css 中。在 1440×900 与 390×844 下做到零横向溢出、零控制台报错、键盘焦点清晰可见；并在 prefers-reduced-motion 下停止连续转子与粒子运动、关闭相机缓动与入场动画，同时完整保留瞬时剖视状态切换、手动控件、测验反馈与全部教学文案。

## 变量
- [BRAND] — 品牌名称（默认值：「航域实验室」）。虚构的教育工作室或工程实验室名称，用于顶栏、课程文案与页脚。
- [ENGINE] — 发动机主题（默认值：「大涵道比涡扇发动机」）。可用代码建模并划分为四个清晰教学阶段的吸气式发动机类型。
- [AUDIENCE] — 目标读者（默认值：「工科学生」）。自然融入首屏介绍语境的受众短语。
- [PRIMARY_CTA] — 主操作文案（默认值：「探索发动机结构」）。平滑滚动至剖视导览的简短按钮文案，须契合所选发动机主题。
- [MODEL_ID] — 模型编号（默认值：「AF-09」）。用于技术标签与课程复盘的简短虚构字母数字编号，严禁使用真实发动机型号。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/jet-engine-interactive-explainer 的小号「Template by VibeFather」署名链接（默认值：yes；删除此行可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签和图片描述，保持相同的篇幅、语气和结构。布局、配色、字体和动效保持不变。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/jet-engine-interactive-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
