> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 珊瑚礁海洋生态水族箱

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
为 [STUDIO_NAME] 打造一座澄澈通透、静谧迷人的 3D 珊瑚礁海洋生态水族箱，呈现展缸「[TANK_TITLE]」（「[ECOSYSTEM_TAG]」，「[SPECTRUM_SPEC]」）。以深岩灰建筑级海洋博物馆展厅为空间背景（`#060B14` 深海画廊环绕暗色），由一座硕大的悬吊式无边框超白玻璃珊瑚礁水族箱照亮全场，如同一枚鲜活的碧蓝宝石影院：（1）**建筑级无边框礁缸与动态焦散光柱** — 倒角超白玻璃缸壁带有清冽的青绿边缘折射，上方悬吊纤细铝合金 LED 灯盘，向下投射出 **动态体积水下丁达尔光束** 与 **实时程序化 GLSL 水波焦散光网**，在波纹状白色霰石细沙与多孔活石拱门间轻盈跃动，并配备起伏荡漾的水面弯液面与袅袅上升的虹彩气石气泡柱！；（2）**繁茂的程序化 GLSL 摇曳礁石生态与光化荧光珊瑚** — 分枝鹿角珊瑚、层叠瓦片珊瑚、荧光霓虹尖端海葵、随波轻摆的海扇与海带丝带均由 GPU 顶点波流着色器流畅驱动！切换至 **`20,000K 光化皇家蓝`** 或 **`午夜生物荧光`** 模式后，荧光霓虹翡翠绿、电光珊瑚粉与紫金珊瑚色素将瞬间绽放出震撼的荧光光泽！；（3）**64 尾自主 3D Boids 群游海洋生物 + 点击投喂交互** — 4 类程序化精雕且尾鳍摆动生动的海洋物种（`蓝金倒吊鱼`、`橙白小丑鱼`、`璀璨紫金花鲈` 以及优雅滑翔的 `斑点鹰鲼`），通过真实 3D Boids 集群算法（分离、对齐、凝聚、玻璃壁与活石拱门避障、浪涌水流漂移）自然巡游！**点击水缸内任意位置**（或按下 `投放珊瑚鱼粮`）即可撒下缓缓沉降的金色营养颗粒——瞬间吸引附近鱼群俯冲争食，并触发细腻水波反馈！；（4）**实时礁缸光谱、造浪泵与水质化学控制器** — 自由调节 `色温光谱（6,500K → 20,000K 光化蓝 → 月光）`、`造浪涌流强度`、`焦散亮度`、`气泡流速`、`鱼群数量（20–100）`，并实时监测生态遥测数据（`25.4°C`、`35.0 ppt`、`pH 8.21`、`PAR µmol/m²/s`、`溶解氧 O₂`）；（5）**宁静水下水听器声景（Web Audio）** — 温润柔和的水下暗流白噪、上升气泡轻响、舒缓水面轻拍，以及空灵的海洋玻璃竖琴泛音（配静音开关）；以及（6）**20 秒水族影院循环导演与真实离线导出** — 播放/录制一段令人沉醉的 20 秒无缝循环影片（`展厅全景建立 → 小丑鱼海葵微距 → 光化荧光扫光 → 俯瞰水面焦散摇镜`），支持导出真正的离线 `.webm` 视频（画面 + 水听器音轨！）与 2x 高清水族壁纸 `.png`。

- 目标受众：自然与海洋爱好者、氛围/Lo-Fi 创作者、创意程序员、室内可视化设计师以及正念冥想人群。
- 目标：打造浏览器中迄今最令人屏息、生机勃勃的 3D 珊瑚礁水族箱——点击投喂 60+ 尾群游鱼类与切换 20,000K 光化荧光的瞬间，宛如置身世界级海洋博物馆。
- 语调：澄澈莹亮的海洋静谧感：水晶般通透的超白玻璃、跃动的青绿水波焦散、如梦似幻的发光礁石生命。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中构建 28–36+ 个模块化 TypeScript 文件：src/reef/（boidsEngine.ts 3D 集群分离/对齐/凝聚、缸壁与活石避障及动态鱼粮吸引物理；species.ts 倒吊、小丑鱼、花鲈与鹰鲼的程序化轮廓与配色；chemistry.ts 实时色温/PAR/水温/盐度/pH 水质遥测模型）、src/scene/（tankGlass.ts 倒角无边框超白玻璃缸壁、悬吊 LED 灯盘与动态波纹水面；aquascape.ts 精雕活石拱门、带自定义动态 GLSL Voronoi 水下焦散着色器的霰石沙床与体积光束平面；coralGarden.ts 程序化分枝鹿角珊瑚、瓦片珊瑚、脉动海葵与摇曳海带，含光化荧光自发光 Uniform；faunaMeshes.ts 实例化/摆尾游动 3D 鱼群、滑翔鹰鲼、气泡流与下沉鱼粮颗粒；reefEngine.ts Three.js 60fps 主循环、点击投喂射线检测、4 组机位、20 秒影院导演与 preserveDrawingBuffer）、src/audio/（hydrophoneAudio.ts 水下洋流底噪、自然气泡轻响与空灵海洋钟琴氛围铺底 + MediaStreamDestination）、src/exporters/（webmReefLoop.ts），以及 src/components/（TopBar.tsx、ReefViewport.tsx、EcosystemInspector.tsx、ReefTimeline.tsx、ExportModal.tsx）。
  - 页面开启即以澄澈明媚的 10,000K–14,000K 日光博物馆画廊视角定格，完整呈现发光无边框礁缸内斜射的水下阳光束、跃动的沙面焦散、摇曳绚丽的珊瑚、升腾气泡以及数十尾绚彩群游倒吊、小丑鱼与滑翔鹰鲼！
  - 在 Playwright 中针对 1440x900、1920x1080 与 390x844 移动端执行全面验证：测试全部 4 种照明光谱（含 20,000K 光化荧光！）、点击水缸投放鱼粮、调节造浪水流与鱼群数量、切换 4 组机位、20 秒静谧循环导演及导出弹窗，全程零控制台或 WebGL 报错。

## 变量
- [STUDIO_NAME] — 水族馆工作室品牌（默认：「蔚海晶境」）。虚构的海洋生态工作室名称
- [TANK_TITLE] — 默认珊瑚礁展缸标题（默认：「印太珊瑚礁 · 2,400L 无边框展缸」）。展缸铭牌标题
- [ECOSYSTEM_TAG] — 生物生态规格徽章（默认：「64 尾 Boids 群游鱼 · 实时珊瑚荧光」）。生态亮点标签
- [SPECTRUM_SPEC] — 光谱范围标签（默认：「10,000K 日光 → 20,000K 光化蓝」）。色温光谱范围徽章
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-coral-reef-marine-ecosystem-tank（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-coral-reef-marine-ecosystem-tank?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
