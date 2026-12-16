> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 珊瑚礁海洋生态系统水族箱

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个明亮、深邃宁静的 3D 珊瑚礁海洋生态系统水族箱，呈现 '[TANK_TITLE]'（'[ECOSYSTEM_TAG]'、'[SPECTRUM_SPEC]'）。搭建一个建筑感深板岩博物馆画廊房间（`#060B14` 深海画廊环绕色），由一台巨大的悬挂式无边框超白玻璃礁岩水族箱璀璨照亮，宛如活着的绿松石珠宝盒影院：(1) **建筑感无边框礁岩水族箱与动态焦散光柱** —— 斜切超白玻璃壁面呈现清晰的绿松石边缘折射，头顶悬挂的流线型铝制 LED 灯条投射出**动态体积感水下神圣光柱**和**实时程序化 GLSL 水焦散波纹网络**，在起伏的白色文石砂与多孔活石拱门上舞动，另有动态起伏的水面弯月面与上升的虹彩气石气泡羽流！；(2) **繁茂的程序化摇曳 GLSL 礁岩植物与蓝紫光珊瑚荧光** —— 分枝鹿角珊瑚、层叠蔷薇珊瑚板、发光霓虹尖端的海葵、摇曳的海扇与海带缎带，由 GPU 顶点波浪水流着色器平滑驱动！切换到 **`20,000K Actinic Royal-Blue`** 或 **`Midnight Bioluminescence`** 会戏剧性地照亮鲜艳的荧光霓虹翡翠、电光珊瑚色与紫外金色珊瑚色素！；(3) **64 个自主 3D Boids 群游海洋生物 + 交互式点击投喂** —— 4 种各具特色的程序化雕塑动画尾部物种（`Blue-Gold Reef Tangs`、`Orange-White Clownfish`、`Shimmering Magenta-Gold Anthias`，以及优雅俯冲的 `Spotted Eagle Ray`），通过真实 3D Boids 群集行为游动（分离、对齐、聚合、玻璃壁与岩石拱门避障、波浪水流涌动）！**点击水族箱内任意位置**（或按 `Drop Reef Feed`）释放漂浮的金色营养颗粒——立即吸引附近鱼群俯冲抢食，并伴有细微的水波纹反馈！；(4) **实时礁岩照明、造浪机与水化学控制器** —— 调节 `Kelvin Spectrum (6,500K → 20,000K Actinic → Moonlight)`、`Wave-Maker Surge Current`、`Caustic Intensity`、`Bubble Stream Rate`、`Fish School Count (20–100)`，并监控实时礁岩遥测（`25.4°C`、`35.0 ppt`、`pH 8.21`、`PAR µmol/m²/s`、`Dissolved O₂`）；(5) **宁静水下听诊器声景（Web Audio）** —— 温暖低沉的水下洋流冲刷声、上升的气泡咕嘟声、轻柔的水面拍打声，以及细腻的环境海洋玻璃竖琴泛音（带静音开关）；以及 (6) **20 秒水族箱影院循环导演与真实离线导出** —— 播放/录制一段催眠般的 20 秒无缝循环（`Wide Gallery Establish → Clownfish Anemone Macro → Actinic Fluorescence Glow Sweep → Overhead Surface Caustic Pan`），导出为真正的离线 `.webm` 视频（画面 + 听诊器音频！）和 2x 高清水族箱壁纸 `.png` 导出。

- 受众：自然与海洋爱好者、氛围/lo-fi 创作者、创意编程者、室内可视化爱好者，以及正念寻求者。
- 目标：打造有史以来最令人惊叹、最有生命力的 3D 浏览器珊瑚礁水族箱——点击投喂 60+ 群游鱼类、切换 20,000K 蓝紫荧光，仿佛置身世界级海洋博物馆。
- 基调：明亮的大洋般宁静：水晶超白玻璃、舞动的绿松石焦散、令人着迷的发光礁岩生命。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/reef/ 下架构 28–36+ 个模块化 TypeScript 文件（boidsEngine.ts 3D 群集分离/对齐/凝聚、tank/rock 边界转向与动态食物颗粒吸引物理、species.ts 为 Tangs、Clownfish、Anthias 和 Eagle Ray 提供程序化轮廓与颜色、chemistry.ts 实时 Kelvin/PAR/temp/salinity/pH 遥测模型）、src/scene/（tankGlass.ts 斜面边缘无框低铁玻璃墙、顶部 LED 灯具与动态涟漪水面、aquascape.ts 雕塑活石拱门、带有自定义动画 GLSL Voronoi 水下焦散着色器和体积阳光柱平面的文石砂床、coralGarden.ts 程序化分枝鹿角珊瑚、montipora 板、脉动海葵与摇曳海带，带有 actinic 荧光自发光 uniform、faunaMeshes.ts 实例化/动画摆尾游动 3D 鱼群、滑翔鹰鳐、气泡流与下沉食物颗粒、reefEngine.ts Three.js 60fps 循环、点击喂食 raycaster、4 个相机、20s 电影导演与 preserveDrawingBuffer）、src/audio/（hydrophoneAudio.ts 水下水流冲刷、有机气泡爆裂声与宁静海洋氛围钟声床，使用 MediaStreamDestination）、src/exporters/（webmReefLoop.ts）和 src/components/（TopBar.tsx、ReefViewport.tsx、EcosystemInspector.tsx、ReefTimeline.tsx、ExportModal.tsx）。
  - 以明亮、晶莹剔透的 10,000K–14,000K 阳光博物馆画廊构图打开预合成画面，展示发光的无框水族箱，其中有对角线水下阳光柱、舞动的砂面焦散、鲜艳摇曳的珊瑚、上升的气泡，以及数十条色彩斑斓的群游 tangs、clownfish 和一条滑翔的鳐鱼！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试全部 4 种 Lighting Spectrums（包括 20,000K Actinic Fluorescence！）、点击水族箱投放食物颗粒、调整 Wave Current 与 Fish Count、切换 4 个 Cameras、20s Calm-Loop Director，以及 Export 模态框，且控制台或 WebGL 错误为零。

## 变量
- [STUDIO_NAME] — 水族工作室品牌（默认：“PelagicGlass”）。虚构的海洋工作室名称
- [TANK_TITLE] — 默认珊瑚礁展缸（默认：“Indo-Pacific Reef · 2,400L Rimless”）。展缸铭牌
- [ECOSYSTEM_TAG] — 生物规格徽章（默认：“64 Boids Fish · Live Coral Fluorescence”）。生态系统亮点标签
- [SPECTRUM_SPEC] — 光照范围标签（默认：“10,000K Daylight → 20,000K Actinic”）。光谱范围徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-coral-reef-marine-ecosystem-tank（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-coral-reef-marine-ecosystem-tank?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
