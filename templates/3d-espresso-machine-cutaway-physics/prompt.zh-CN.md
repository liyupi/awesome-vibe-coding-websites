> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 浓缩咖啡机剖面物理演示

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND_NAME] 构建一个极具触感、工业设计风格的 Three.js 3D 意式浓缩咖啡机剖切物理工作室，展示“[MACHINE_MODEL]”（“[PHYSICS_BADGE]”、“[FOLEY_TAG]”）。将雕塑感十足的意式浓缩咖啡机置于温暖的胡桃木与水磨石精品咖啡吧台上，由清晰的方向性建筑工作室灯光照亮（`#14110F` 浓缩咖啡烘焙深色工作室铬色、拉丝铜 `#C87A4B`、克丽玛金 `#E3A857`、暖雪花石膏 `#F5EFE6` 字体排版）：(1) **手工双锅炉机器 + 平滑 `0%–100%` 透明剖切滑块** — 雕塑感外观，可选饰面（`Brushed Stainless & Walnut`、`Matte Obsidian & Brass`、`Tuscan Sage & Oak`、`Heritage Cream & Copper`），双机械模拟压力表盘（锅炉巴 + 冲煮头巴，带真实动画指针！），铰接式胡桃木冲煮桨，滚花蒸汽旋钮，不锈钢滴水盘格栅，带瓷质小咖啡杯的温杯架，以及锁定在铬色冲煮头中的无底裸粉碗。拖动 `Cutaway X-Ray` 可平滑地将外部面板淡化为幽灵般的建筑玻璃，以揭示：双 gleaming **铜制冲煮与蒸汽锅炉**，带发光热 PID 加热元件、保温水箱、振动旋转叶片泵、铜制热虹吸路由管道，带动态发光蓝→琥珀→深红温度编码加压水粒子，以及粉碗内加压咖啡饼的横截面！；(2) **真实达西定律浓缩咖啡萃取物理与实时压力曲线分析** — 调整研磨细度（`180–420 µm`）、咖啡粉量（`16.0–22.0g`）、冲煮温度（`88.0–96.0°C`），并在 **4 种压力曲线**（`Classic 9-Bar Flat`、`Spring-Lever Declining 9→4 Bar`、`Low-Pressure Blooming`、`Turbo 6-Bar High Flow`）中选择 — 另外点击 `Pull Shot`（或拖动 32 秒萃取时间线！）以物理方式驱动胡桃木冲煮杠杆，逐步提升泵压，动画呈现粘稠的**蜜金色虎纹浓缩咖啡流**从无底粉碗流入透明玻璃容器，深色浓缩咖啡与金色克丽玛液位真实上升，同时在研磨堵塞（`>11 Bar, <0.4 ml/s`）或通道效应（`too coarse, pale fast gush`）时发出警告！；(3) **交互式铰接蒸汽棒与微泡** — 切换 `Purge Steam` 从不锈钢蒸汽棒尖端喷出体积感旋转蒸汽粒子，并带有真实的 Web Audio 压力嘶嘶声；(4) **实时双轴萃取遥测与感官罗盘** — 实时 SVG 曲线绘制 32 秒内的压力（Bar）、流速（ml/s）和液重（g），同时计算萃取率（`% EY`）、总溶解固体（`% TDS`）、冲煮比例（`1:2.1`）和风味平衡判定（`Sweet & Syrupy / Under-Extracted Sour / Over-Extracted Bitter`）；(5) **真实程序化 Web Audio 咖啡吧拟音** — 随巴压力缩放的低频旋转泵振动、轻柔的热锅炉微沸声、湿润克丽玛倾倒的滴流声、铬色杠杆咔嗒声和蒸汽棒嘶嘶声（带静音切换）；以及 (6) **真实离线导出** — 20 秒剖切萃取电影 `.webm` 影片（平滑相机环绕从外部 → 铜制剖切 → 无底倾倒微距 + 完整咖啡师拟音！）、2x 工作室渲染 `.png`，以及可打印的调试配方卡 `.png` / JSON 导出。

- 受众：精品咖啡爱好者、咖啡师、工业设计师、机械教育工作者和硬件产品营销人员。
- 目标：交付一个博物馆级的 3D 机械剖切与真实萃取物理工作室，调整研磨尺寸和压力可明显改变内部锅炉流动、蜜金色克丽玛倾倒、遥测图表和声学拟音。
- 基调：米兰手工工程：闪亮的铜制锅炉、温暖的车削胡桃木、精密钟表般的压力表。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/fraunces（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/espresso/（physicsModel.ts Darcy-flow puck hydraulic resistance、预浸泡饱和、流量 ml/s、产出 g、%EY、%TDS 与感官品鉴平衡求解器，profiles.ts 4 条标志性压力曲线与 4 种机器底盘饰面，store.ts 实时调参与萃取时间线状态）、src/scene/（machineExterior.ts 雕塑感不锈钢/黑曜石底盘、胡桃木拨杆、双 CanvasTexture 动画模拟压力表、杯架与滴水格栅，internalCutaway.ts 闪亮铜制冲泡与蒸汽锅炉、PID 热辉线圈、旋转泵、热虹吸铜管与温度编码加压水粒子，portafilterPour.ts 无底粉碗、动画粘稠蜜金色浓缩咖啡液流、透明双层玻璃杯与上升分层 crema，steamJet.ts 关节式蒸汽棒与体积微泡沫蒸汽粒子发射器，espressoEngine.ts Three.js 影棚灯光、20s 剖切镜头编排、OrbitControls 与 preserveDrawingBuffer）、src/audio/（baristaAudio.ts 程序化旋转泵嗡鸣、锅炉微沸、拨杆咔嗒、浓缩咖啡滴落与蒸汽棒轰鸣，使用 MediaStreamDestination）、src/exporters/（webmBaristaFilm.ts + recipeCardPng.ts）和 src/components/（TopBar.tsx、EspressoViewport.tsx、ExtractionGraph.tsx、BaristaInspector.tsx、ShotTimeline.tsx、ExportModal.tsx）中架构 28–36+ 个清晰分离的 TypeScript 模块。
  - 以令人难忘的剖切微距英雄视角预合成打开（Cutaway 65%，Shot t=14.2s 萃取中！），展现闪亮铜制内部锅炉及内部发光热流，以及浓郁蜜金色浓缩咖啡液流从无底手柄注入半满、带有厚 crema 的玻璃杯，同时实时 9.0 Bar 压力表指针与萃取曲线清晰发光！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试 Cutaway 0%→100%、全部 4 种机器饰面、全部 4 条压力曲线、Grind/Dose/Temp 调参物理影响、Pull Shot 动画、Steam Purge 蒸汽喷射、20s Cinema Film 模式以及 Export 模态框，且控制台或 WebGL 错误为零。

## 变量
- [BRAND_NAME] — 浓缩咖啡工坊名称（默认：“Officina Crema”）。虚构的意大利硬件品牌
- [MACHINE_MODEL] — 默认机器型号（默认：“Modello IX · Dual-Boiler Cutaway”）。初始机器规格
- [PHYSICS_BADGE] — 物理引擎徽章（默认：“Darcy Flow · 9-Bar Profiling · TDS”）。萃取模拟徽章
- [FOLEY_TAG] — 音频徽章（默认：“Rotary Pump + Steam Foley”）。音景标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-espresso-machine-cutaway-physics（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-espresso-machine-cutaway-physics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
