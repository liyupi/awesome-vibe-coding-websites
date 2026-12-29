> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 定制雕塑陶瓷台灯照明工坊

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND]（虚构品牌「泥光工坊 / Lumiere Terre」）打造的侘寂风暖纸编辑美学奢华 Three.js 3D 雕塑陶瓷与磨砂玻璃台灯定制商城及光影画廊。首屏嵌入实时交互式 3D 陶瓷台灯，支持无级调节暖光至日光色温（Kelvin）与亮度调光滑块，真实投射柔和的室内曲面石灰墙光晕与阴影明暗变化，并可实时切换窑烧程序化釉面（原石洞石 Raw Travertine、烟熏赤陶 Smoked Terracotta、哑光骨白 Matte Bone）、多款雕塑灯罩廓形、实心黄铜/古铜/拉丝锡镴旋钮五金、光学色温氛围预设以及滑出式藏家购物袋抽屉。

- 目标受众：精品建筑照明品牌、手工陶瓷灯具主理人、室内建筑师与高质感可定制家居器物 DTC 工作室。
- 核心目标：交付富有触感与画廊质感的零后端 Three.js 3D 雕塑台灯商城，使暖冷色温调光以 60fps 物理级实时驱动 3D 灯罩通透光晕与周边石灰墙反射光效，搭配逼真的程序化手拉坯陶釉质感与顺畅结账体验，在 1440x900 桌面端与 390x844 移动端均优雅从容。
- 语气风格：静谧侘寂温润质感、手拉坯原生炻陶诚实肌理、克制法式与日式编辑衬线排印、温柔烛光呼吸感与画廊专刊格调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对静态路径解析稳定且不输出 source maps。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/cormorant-garamond`（字重 400、500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500）。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[MODEL_NAME]、[TAGLINE]、[ATELIER_ADDRESS]、[WARRANTY_TERM]、[ACCENT_COLOR]）、窑釉配方、灯罩廓形、调光旋钮五金、器型尺寸、Kelvin 转 RGB 光学换算算法、照明预设、工程结构图、室内事务所案例与 FAQ 条目。
  - 在 `src/three/materials.ts` 中纯通过 HTML5 Canvas 程序化生成高分辨率 PBR 炻陶釉面漫反射、凹凸与粗糙度贴图（原石洞石多孔矿砂斑点、烟熏赤陶还原窑灰暖意、哑光骨白拉坯胎土颗粒）、磨砂/竖棱玻璃凹凸贴图、拉丝黄铜/古铜/锡镴金属贴图以及石灰刷痕墙面纹理——零外部贴图或 HDRI 链接。
  - 在 `src/three/LampViewport.tsx` 中构建模块化 Three.js 雕塑台灯画廊 3D 场景，采用 `PMREMGenerator` 与 `RoomEnvironment` 反射、`PCFSoftShadowMap` 柔和阴影、真实承接色温反射光晕的弧形石灰洗墙画廊背景与磨光洞石基座、带阻尼惯性与 4 组平滑机位预设的 `OrbitControls`、定制 `LatheGeometry` 手拉坯收腰雕塑陶瓶底座、可互换 3D 灯罩（磨砂乳白穹罩、百褶雪花石铃罩、竖棱烟熏玻璃罩）、滚花实心旋钮调光器与编织电源线，以及物理插值驱动的 Kelvin（2200K–4000K）与 Dimmer（0%–100%）`PointLight`、向下投射 `SpotLight` 及半透柔光灯罩自发光着色。
  - 在 `src/audio/sound.ts` 中通过 Web Audio API 合成可选的克制触感拟音（滑动色温/调光时的精密滚花黄铜旋钮微刻度声与切换釉面时的柔和陶韵轻叩），严格在用户首次交互后解锁，并在顶栏提供明显静音开关。

## 变量
- [BRAND] — 雕塑照明工坊名称（默认：「泥光工坊」）。展示于编辑顶栏、首屏与页脚的虚构陶瓷灯具工作室名。
- [MODEL_NAME] — 标志性陶瓷台灯版号（默认：「大地器型 01」）。展示于 3D 雕塑台灯定制面板上方的作品版号。
- [TAGLINE] — 首屏编辑副标题（默认：「手拉坯高温炻陶配手工吹制磨砂玻璃，从 2200K 烛火微光渐入静谧日光。」）。置于首屏主标题下方的一句克制画廊风宣言。
- [ATELIER_ADDRESS] — 虚构陶窑与画廊地址（默认：「法国马赛 · 陶土廊道 42 号」）。低调置于编辑风页脚的虚构工坊地址。
- [WARRANTY_TERM] — 工艺与电气质保徽章（默认：「10 年黄铜五金与光学组件质保」）。纯年限工坊工艺承诺（不含公历年份）。
- [ACCENT_COLOR] — 窑烧赤陶大地色 HEX（默认：「#A65B3E」）。用于色温标记激活态、赤陶釉色指示与画廊点缀的暖烟熏赤陶色。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-bespoke-ceramic-lamp-lighting-store（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-bespoke-ceramic-lamp-lighting-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
