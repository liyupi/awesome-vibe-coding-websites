> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Explorer Superyacht Naval CAD

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [YARD_NAME] 打造一款惊艳夺目、船厂旗舰级的 3D 探索超级游艇海军 CAD，展示 '[VESSEL_NAME]'（'[NAVAL_SPEC]'、'[OCEAN_TAG]'）。将这艘 48m 长的游艇置于一片明亮、自定义着色的深海海域中巡航（`#0B121E` 海事海军蓝控制台外观，温暖拉丝柚木/香槟色 `#D4B483` 点缀，利落的瑞士航海遥测风格）：(1) **精细的程序化 48m 探险超级游艇几何体** —— 高工艺多分段放样钢制排水型船体，带外飘冰级船艏、球鼻艏、舷窗玻璃、内凹锚穴、阶梯式柚木甲板艉部海滩俱乐部（带**动画折叠式液压海上阳台**）、全高着色沙龙玻璃、带倾斜驾驶室窗户的悬挑探险驾驶甲板、带旋转 X 波段扫描仪的雷达/卫星通信桅杆、水下艉部发光 LED，以及可自定义的艉部模块（`Explorer Helipad + Craft`、`Aft Infinity Glass Pool` 或 `Dual Expedition Tender Bay`）；(2) **流畅的多层右舷剖切与带家具内饰** —— 切换 `Full Hull`、`Starboard Cutaway` 或 `Exploded Deck Stack`，以检视内部全部 3 层带照明的甲板：下层甲板（双混合柴油-电力发动机舱 + 4 间客舱套房）、主甲板（全景餐厅沙龙、休闲沙发、厨房与艉部海滩俱乐部）以及上层甲板（探险驾驶台舵控台 + 船东全景套房，配温暖橡木细木工与暖色凹槽照明）；(3) **实时自定义 GLSL Gerstner 海洋着色器与物理浮力耦合** —— 真实的多方向 Gerstner 波浪顶点 + Fresnel 高光片元着色器，带动态艉部尾流带与艏波泡沫粒子，驱动 48m 船体在 **4 种海况**（`Beaufort 1 Calm Bay`、`Beaufort 3 Coastal Cruise`、`Beaufort 5 Tradewind Swell`、`Beaufort 7 North Atlantic Gale`）下实现逼真的水动力纵摇、横摇与垂荡 + `Cruising Speed (0–16 knots)` 油门滑块！另有 4 种大气天空（`Mediterranean Golden Hour`、`Arctic Fjord Mist`、`High-Noon Azure`、`Starlit Deck Illumination`）；(4) **5 种船厂版预设**（`Arctic Ice-Blue Explorer`、`Obsidian Stealth Expedition`、`Riviera Pearl & Teak`、`Glacier Silver Hybrid`、`Midnight Cobalt Classic`）+ 实时船体涂装、水线饰条、柚木饰面与液压海上露台展开开关；(5) **真实静水力学与海军工程仪表盘** —— 实时计算排水量（吨）、船体速度与 Froude 数、燃油消耗（L/hr）、跨洋航程曲线（8–16 kn 的 SVG 图表，单位 nm）、稳心稳定性高度（`GM m`）、混合动力电池静音锚泊小时数，以及预估建造成本明细；(6) **海事音景（Web Audio）** —— 逼真的艏波拍岸冲刷声、轻柔海风、随航速节数变化的细微低频混合涡轮嗡鸣，以及清脆的黄铜舵钟（带 Mute 开关）；以及 (7) **真正的离线多格式导出** —— 20s 航拍海上试航商业影片 `.webm`（4 镜头无人机环绕 + 剖切飞越 + 海事音频！）、2x 豪华船厂宣传册 `.png`、3D `.obj` 船体网格，以及海军规格表 JSON 导出。

- 受众：船舶建筑师、豪华游艇经纪人、海事设计师、工业 3D 工作室与工程爱好者。
- 目标：交付一款令人惊叹、照片级逼真的 3D 海事 CAD 与海洋物理配置器，展示巅峰 WebGL 着色器水体、铰接式多层内饰建筑与实时海军计算。
- 基调：北欧超级游艇船厂奢华风：利落的海事精度、闪亮钢材与温暖柚木、恢弘的海洋尺度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/naval/（vesselTypes.ts、editions.ts 5 个船厂颜色/甲板预设、hydrostatics.ts 精确 Froude 速度、功率曲线、燃油 L/hr、航程 nm、排水量与 GM 稳性数学、store.ts 50 步撤销/重做状态）、src/scene/（gerstnerOcean.ts 自定义 GLSL 多波海洋着色器 + 用于同步船体浮力的 JS 波高求值器 + 船尾尾流泡沫与船首浪花粒子、hullBuilder.ts 放样 48m 探险船体、球鼻艏、可折叠船尾海上露台、扶手与旋转雷达桅杆、interiorDecks.ts 布置好的 3 层甲板右舷剖切与爆炸甲板几何体及温暖客舱照明、aftModules.ts 可替换的 Helipad/Pool/Tender 甲板配置、teakTextures.ts 程序化板条柚木嵌缝与拉丝船用漆 PBR 贴图、marineSky.ts 4 个大气天空穹顶、yachtEngine.ts Three.js 60fps 浮力循环、20s 海试摄像机样条、OrbitControls 与 preserveDrawingBuffer）、src/audio/（oceanAudio.ts 程序化船首破浪、微风与速度映射的混合引擎嗡鸣及 MediaStreamDestination）、src/exporters/（objExporter.ts、webmSeaTrial.ts、specExporter.ts）和 src/components/（TopBar.tsx、OceanViewport.tsx、NavalInspector.tsx、HydrostaticChart.tsx、SeaTrialTimeline.tsx、ExportModal.tsx）中架构 28–36+ 个清晰分离的 TypeScript 模块。
  - 以令人惊叹的 3/4 直升机海试英雄视角、地中海黄金时刻光照预合成打开，48m Ice-Blue/Pearl Explorer 超级游艇切开闪耀的 GLSL Gerstner 涌浪，拖出清晰的白色船尾尾流泡沫、旋转雷达扫描器、温暖金色沙龙辉光，以及干净的海军 HUD 遥测！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，检查所有 5 个船厂版本、Full Hull / Starboard Cutaway / Exploded Decks、所有 3 个 Aft Modules、Hydraulic Sea-Terrace 折叠、Sea State Beaufort 1→7、Speed 0→16kn、4 个 Sky moods、20s Sea-Trial Film 播放，以及 OBJ/PNG/WebM Export 模态框，且控制台或 WebGL 错误为零。

## 变量
- [YARD_NAME] — 船厂品牌名称（默认："NordKiel Marine"）。虚构的豪华游艇船厂名称
- [VESSEL_NAME] — 默认游艇型号（默认："M/Y Borealis 48 · Explorer Class"）。初始超级游艇项目名称
- [NAVAL_SPEC] — 主要尺寸（默认："48.0m LOA · 498 GT · 5,200 nm"）。关键船舶规格徽章
- [OCEAN_TAG] — 模拟能力（默认："Gerstner Waves · Multi-Deck Cutaway"）。技术亮点徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-explorer-superyacht-naval-cad（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-explorer-superyacht-naval-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
