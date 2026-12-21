> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 阳光陶艺拉坯实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个富有触感、阳光洒落的 Kinfolk 杂志风格 **Three.js 3D 交互式陶瓷陶轮与窑炉釉料工作室**（'[STUDIO_NAME]'），拉制一件定制器皿，其上印有 '[MAKER_MARK]'，为 [RECIPIENT_NAME] 而作，并附收藏卡备注 '[VESSEL_NOTE]'。风格采用温暖阳光下的石膏、原始炻器陶土、斑点燕麦色与窑炉炭黑（`#F4EFE7` 阳光石膏工作室背景，`#EAE1D3` 亚麻工作台抽屉，`#2B2520` 窑炉炭黑墨色，`#B8613E` 湿润原始陶土，`#4D7B6A` 青瓷开片釉，`#9E2F2B` 铜红窑变釉，`#D49B4B` 温暖窑炉烧制辉光），架构 24+ 模块化 TypeScript 文件：(1) **阳光陶瓷工坊与实时旋转 3D 黏土拉坯器皿** —— 斜射阳光窗影落在温暖石膏墙上，木质工作室搁架摆放极简素坯剪影，沉重的旋转拉丝金属轮盘带动一个光滑高分辨率可变形 3D `LatheGeometry` 器皿（内壁、圆润唇口、外壁拉坯纹与圈足！）；(2) **丝滑直接指针/触摸拉坯雕塑器** —— 直接在旋转的 3D 黏土器皿上拖动，平滑地向内推（收窄颈部/腰部）、向外拉（扩宽腹部/外翻口沿），或垂直拖动（拉高！），使用高斯平滑的垂直样条权重，让每一次手势都形成真正优雅、博物馆级的陶器（绝无尖刺瑕疵！），搭配 `Brush Width`、`Smooth Rib`、`Undo`、`Wheel Speed`，以及 5 个即时大师剪影（`Tea Bowl`、`Amphora Vase`、`Bottle Carafe`、`Fluted Planter`、`Wide Platter`）；(3) **窑炉烧制过渡与 6 种真实反应性工作室釉料** —— 在 **`Throw Wet Clay`** 模式与 **`Fire & Glaze Showcase`** 模式之间无缝切换（动画般的温暖琥珀色窑炉辉光将原始黏土转化为光泽玻化炻器，覆盖 6 种丰富的程序化 Canvas2D 反应性釉料：`Celadon Crackle`、`Tenmoku Iron`、`Speckled Oat`、`Cobalt Ash`、`Copper Oxblood` 和 `Matte Terracotta`，每种都带有逼真的口沿流釉渐变与清漆光泽！）；(4) **定制陶瓷圈足制作者印章与共鸣陶瓷敲击音频** —— 检查底部圈足上压印的 `[MAKER_MARK]` + `FOR [RECIPIENT_NAME]`，敲击烧制后的器皿以听到逼真的**音量反应式 Web Audio 炻器鸣响**，外加拉坯时舒缓的湿轮电机嗡鸣与泥浆嘶声！；以及 (5) **可分享的定制器皿 `#gift=` URL（保留精确的雕塑轮廓 + 釉料！！）、2x 工作室肖像 PNG 与 360° 转台 `.webm` 导出**！

- 受众：设计师、手工艺爱好者、触感玩具粉丝，以及喜爱温暖阳光工作室艺术与亲手制作的送礼者。
- 目标：传递用光标塑造旋转湿黏土的深度疗愈之乐，看它从窑炉中以光泽反应性釉料现身，并赠出你精确雕塑的轮廓。
- 基调：阳光工匠的宁静：温暖石膏日光、潮湿炻器的触感、光泽的反应性釉料、轻柔的轮盘嗡鸣，以及永恒的工作室工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/pottery/ 下架构 24+ 个模块化 TypeScript 文件（vesselProfile.ts：32 控制点平滑样条轮廓，含高斯雕刻数学、壁厚、5 个经典预设与紧凑 URL 序列化；clayLatheBuilder.ts：实时 3D 拉坯容器网格，含外部拉坯纹、圆润口沿、内部中空与雕刻圈足 Canvas 印章；reactiveGlazes.ts：程序化 Canvas2D 纹理与清漆材质，用于生黏土 + 6 种正宗活性釉，含口沿滴釉与开片贴图；sunlitStudioStage.ts：暖色石膏墙与窗户阳光光束、木架容器、拉丝铝轮头与窑炉烧成辉光；potteryEngine.ts：Three.js 控制器，pixelRatio <= 1.5，智能 Drag-to-Sculpt 与 Orbit 切换，窑炉辉光动画与 360 度展示相机）、src/audio/（potteryAudio.ts：Web Audio 低速轮盘电机嗡鸣、速度敏感的湿黏土泥浆摩擦、温暖窑炉呼啸与容器体积响应的烧成陶瓷钟声 + MediaStreamDestination）、src/store/（potteryStore.ts，含 #gift= 精确 profile+glaze 编解码器）、src/exporters/（exportVessel.ts：360 度转盘 WebM + 2x Studio Vessel Portrait PNG）以及 src/components/（AtelierHeader.tsx、WheelViewport.tsx、SculptAndGlazeRail.tsx、StampGiftDrawer.tsx、ExportModal.tsx）。
  - 打开后立即呈现阳光工作室日光下的优雅旋转 'Amphora Vase'，可直接用光标拖拽雕刻（含清晰的 'Drag Clay to Shape · Fire in Kiln' 提示与即时 6-Glaze 预览）。
  - 当 WebGL2 不可用时，包含丰富的交互式 Canvas2D 陶轮轮廓雕刻器回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。

## 变量
- [STUDIO_NAME] — 陶艺工作室标题（默认："Atelier Kiln"）。虚构的阳光陶艺工作室
- [RECIPIENT_NAME] — 礼品卡收件人（默认："Clara"）。印在工作室器皿礼品卡和底座印章上
- [MAKER_MARK] — 圈足制作者印章（默认："A. KOVA · POTTERY"）。盖在陶瓷器皿底部
- [VESSEL_NOTE] — 收藏卡留言（默认："Thrown on the wheel and kiln-glazed uniquely for your home."）。印在 2x Studio Vessel Portrait 卡片上的留言
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-sunlit-ceramic-pottery-wheel-lab（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-sunlit-ceramic-pottery-wheel-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
