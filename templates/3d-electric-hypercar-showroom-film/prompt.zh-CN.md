> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 电动超跑展厅影片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为“[MARQUE_NAME] [MODEL_CODE]”打造一个旗舰级、机构水准的 **Three.js 3D 电动超跑发布展厅与商业影片工作室**，突出展示“[HERO_STAT]”和“[OWNER_PLAQUE]”。风格仿照米兰/慕尼黑私人设计中心的揭幕仪式（`#06070A` 工作室黑曜石色、`#12151C` 碳纤维玻璃配置器 HUD、`#E8EDF5` 拉丝钛金属字体、`#E11D48` 脉动后部 LED 尾灯条与卡钳绯红、`#F59E0B` 暖色钨丝柔光箱轮廓光、`#38BDF8` 冰白前部 DRL 签名灯），架构 24+ 个模块化 TypeScript 文件：(1) **雕塑感 3D 电动超跑，带动态双折门与主动空气动力学**——流畅低趴的程序化 3D 超跑车身（`ExtrudeGeometry`/曲线放样翼子板、雕塑感玻璃水滴形座舱罩、内部可见的极简发光座舱转向轭与 HUD、带通风口后扩散器、4 个精细深盘锻造合金轮毂，配打孔刹车盘与彩色卡钳）、平滑的**动态开启双折剪刀门**、**展开式主动后翼**，以及动态扫掠的**前部 DRL 与后部全宽绯红 LED 灯条**；(2) **建筑感线性柔光箱转台工作室**——光泽湿板岩旋转圆形转台，四周环绕戏剧性顶部线性 LED 灯条，程序化工作室 PMREM 环境反射让清漆漆面真实闪耀，以及 3 套灯光装置（`Tungsten Drama`、`Ice Architectural`、`Cyber Sunset`）；(3) **实时定制配置器**——6 种金属清漆车漆（`Liquid Silver`、`Obsidian Carbon`、`Crimson Corsa`、`Glacier White`、`British Emerald`、`Solar Copper`）、3 种锻造轮毂样式、4 种卡钳点缀、`Scissor Doors`、`Active Wing`、`LED Welcome Sweep` 和 `Turntable Spin`；(4) **5 台商业影片摄影机与自动化 20 秒 6 镜头发布导演剪辑**——`Turntable Hero`、`Low Splitter Sweep`、`Cockpit HUD POV`、`Tailbar Macro` 和 `Overhead Silhouette`；以及 (5) **程序化未来感 EV 扭矩扫频与影院级次低音音频 + 可分享的 `#gift=` 规格链接、2 倍收藏级规格海报 PNG 与 20 秒 60fps 商业 `.webm` 导出**！

- 受众：汽车爱好者、3D 产品设计师、创意机构，以及展示旗舰工业硬件的品牌。
- 目标：带来即时的“等等，这是一个实时交互的 Three.js 展厅？！”反应——开启剪刀门、闪耀的清漆反射、扫掠 LED，以及一键导出 20 秒商业影片。
- 基调：锐利的汽车奢华感：整体黑曜石工作室灯光、金属清漆精度、未来感声学扭矩，以及低调的自信。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/showroom/ 下架构 24+ 个模块化 TypeScript 文件（carBodyBuilder.ts 雕塑感空气动力学超跑底盘、曲线翼子板、玻璃座舱盖、可见发光座舱轭式方向盘、动画双面剪刀门与展开式主动后空气动力学尾翼，wheelsAndLights.ts 3 种锻造轮毂样式、刹车盘/卡钳与动画扫掠式 DRL/尾灯条 LED 着色器，studioHall.ts 旋转拉丝石板转台、顶部线性影棚灯条、程序化 PMREM 清漆环境与 3 套灯光装置，showroomEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、5 个商业广告相机与 20s 自动化 6 剪辑电影导演），src/audio/（evShowroomAudio.ts Web Audio 未来感电扭矩扫频、液压剪刀门执行器、LED 迎宾提示音与深沉商业次低音铺底 + MediaStreamDestination），src/store/（carStore.ts 含 #gift= 规格分享编解码器），src/exporters/（exportCommercial.ts 20s 60fps 发布广告 WebM + 2x 规格表海报 PNG），以及 src/components/（ShowroomHeader.tsx、CarViewport.tsx、SpecConfiguratorRail.tsx、FilmDirectorDock.tsx、ExportModal.tsx）。
  - 立即在 'Tungsten Drama' 下的 'Turntable Hero' 中打开，展示闪耀的 'Liquid Silver' 超跑缓慢旋转，带有发光 DRL/尾灯签名与清晰的 `[MARQUE_NAME] [MODEL_CODE]` 和 `[HERO_STAT]` 叠加层。
  - 当 WebGL2 不可用时，包含丰富的插画式 Canvas2D 超跑影棚回退方案，零控制台错误、零日历年、零 <a href='./'> 链接。

## 变量
- [MARQUE_NAME] — 超级跑车品牌名称（默认："Aurelia"）。原创虚构的电动超级跑车品牌
- [MODEL_CODE] — 车型代号（默认："GT-01"）。显示在页眉和规格海报上的车型徽标
- [HERO_STAT] — 头条性能数据（默认："1.9s · 0–100 KM/H"）。以低调方式显示在展厅 HUD 和规格海报上
- [OWNER_PLAQUE] — 定制铭牌文字（默认："Bespoke Atelier · Chassis 01"）。导出规格表上的定制雕刻
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-electric-hypercar-showroom-film（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-electric-hypercar-showroom-film?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
