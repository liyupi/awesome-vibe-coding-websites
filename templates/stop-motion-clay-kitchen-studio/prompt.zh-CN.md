> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定格动画黏土厨房工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个令人无法抗拒的迷人、博物馆微缩风格的 Three.js 定格动画黏土厨房工作室，正在拍摄 '[SHORT_TITLE]'（'[CADENCE_LABEL]'、'[AUDIO_LABEL]'）。搭建一个温馨暖光下的桌面微缩定格动画片场（`#1D1815` 暖色工作室深色背景，框住一个阳光洒落的赤陶与雪松微缩拉面厨房立体模型，置于深色胡桃木动画舞台上）：(1) **手工雕塑的程序化哑光黏土立体模型** —— 生成程序化指纹与细微黏土颗粒凹凸/粗糙度 `CanvasTexture`，应用于精心构图的 Three.js 黏土造型之上：温暖的手工模制雪松台面、发光余烬炉上带斑点的陶瓷拉面锅、盘旋的金色黏土面条、切半的溏心蛋配明亮蛋黄、切碎的青葱圈、叠放的竹制蒸笼（盖子微微晃动）、小巧的瓷制清酒瓶与辣椒瓶、悬挂的温暖半透明纸灯笼轻轻摇曳、瓷砖小酒馆防溅墙，以及一个表情丰富、关节可动的微缩黏土厨师（圆润厨师帽、红润脸颊、搅拌与在黏土砧板上切菜的打蛋器/汤勺手臂！）；(2) **真实的 `12fps Stepped Stop-Motion` 节奏切换** —— 在 `12fps Claymation`（量化动画时钟，并对黏土雕塑蒸汽团做微抖动与轻微有机的手动摆姿不完美感！）、`24fps Cinema` 和 `60fps Silky Smooth` 之间实时切换，让访客立刻感受到真正逐帧定格动画的魔力；(3) **迷人的黏土团蒸汽与炖煮物理** —— 在咕嘟冒泡的汤锅与竹蒸笼上方，升起的哑光米白色雕塑黏土云团缓缓膨胀、上下浮动并轻轻爆开；(4) **3 套温馨烹饪场景配色**（`Warm Terracotta Bistro`、`Matcha Tea House`、`Midnight Lantern Izakaya`），变换灯笼光晕、黏土釉色、瓷砖背景与工作室主光；(5) **自动化 18s 短片导演时间线与自由环绕** —— 在 4 个迷人的微缩镜头之间平滑拖动（`00:00 Tabletop Set Establish`、`00:05 Chef Prep & Chop Close-Up`、`00:10 Simmering Pot & Clay Steam Macro`、`00:14 Lantern Warm-Up Orbit`），暂停时还可使用 OrbitControls；(6) **温馨的程序化马林巴 + 厨房拟音（Web Audio）** —— 奇趣的木制马林巴旋律、轻柔的炖汤气泡声，以及与厨师手臂动作同步的俏皮节奏木鱼切菜拟音；以及 (7) **真实的离线 WebM 短片与 2x 工作室静帧 PNG 导出** —— `MediaRecorder` `.webm` 短片（画面 + 马林巴拟音！）外加 2x 微缩场景 `.png` 导出！

- 受众：创意总监、3D/动态艺术家、美食与酒店业叙事者、独立游戏美术师，以及设计爱好者。
- 目标：用一个极具触感、温暖的 3D 定格黏土动画场景取悦访客，切换 12fps 阶梯式黏土动画并导出温馨的 WebM 短片，让人感觉真正充满魔力。
- 基调：手工质感的温馨微缩电影：温暖的赤陶光、可触摸的拇指印黏土、俏皮的手工匠人魅力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/clay/ 下架构 14+ 个模块化 TypeScript 文件（clayMaterials.ts 程序化指纹 bumpMap 与哑光黏土粗糙度纹理，kitchenSet.ts 微缩木制台面、陶瓷锅、面条、鸡蛋、竹蒸笼、瓷砖墙与悬挂发光灯笼，clayChef.ts 带厨师帽的关节式微缩厨师角色、汤勺搅拌与筷子运动学，claySteam.ts 上升的阶梯状黏土团蒸汽球与余烬辉光，stopMotionEngine.ts 量化的 12fps/24fps/60fps 动画时钟、18s 导演相机样条与 OrbitControls），src/audio/（foleyMarimba.ts Web Audio 温馨马林巴 + 炖煮气泡声 + 木筷拟音，使用 MediaStreamDestination），src/presets/（sets.ts 3 种烹饪灯光与釉色调色板），src/exporters/（webmExporter.ts），以及 src/components/（TopBar.tsx、ClayStage.tsx、SetInspector.tsx、FilmTimeline.tsx、ExportModal.tsx）。
  - 打开时预置为温暖、光照丰富的 3/4 微缩英雄视角（t=5.2s），黏土厨师正积极照看炖煮中的陶瓷拉面锅，蓬松的黏土团蒸汽升入温暖的灯笼光中，并激活清晰的 12fps Claymation 徽章，让第一张 QA 截图散发手工艺魅力！
  - 在 Playwright 中于 1440x900、1920x1080 和 390x844 移动端验证 12fps/24fps/60fps 节奏切换、全部 3 种场景氛围、Steam & Lantern 滑块、Orbit 与 Director 模式、Export 弹窗，以及零控制台错误。

## 变量
- [STUDIO_NAME] — 黏土工作室名称（默认：“ClayFrame”）。虚构的定格动画工作室名称
- [SHORT_TITLE] — 默认微缩场景影片（默认：“Terracotta Ramen · Miniature Set 04”）。初始微缩场景标题
- [CADENCE_LABEL] — 帧率节奏徽章（默认：“12fps Claymation · 24fps · 60fps”）。定格动画 FPS 模式
- [AUDIO_LABEL] — 音景徽章（默认：“Cozy Marimba + Simmer Foley”）。程序化拟音标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/stop-motion-clay-kitchen-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/stop-motion-clay-kitchen-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
