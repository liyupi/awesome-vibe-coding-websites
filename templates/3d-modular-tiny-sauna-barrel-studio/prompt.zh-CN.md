> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化户外雪松桑拿桶定制官网

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND]（虚构品牌「暖木桑拿 / HearthWood Sauna」）打造的高转化 Three.js 3D 北欧后院雪松桶式与全景方舱桑拿房定制电商官网。访客可实时切换两种真实建筑造型（经典圆桶 Classic Barrel 与全景方舱 Panoramic Cube），自由定制程序化雪松木饰面、全景茶色玻璃后墙、电热塔炉与燃木铸铁炉火光及隔热烟囱、冬日雪地与松林苔藓庭院氛围、多人尺寸进深、实时升温热力学曲线、建筑卯榫工程剖面图以及交钥匙配送报价抽屉。

- 目标受众：销售可定制模块化桑拿房的户外疗愈 DTC 品牌创始人、北欧木结构工坊、庭院建筑事务所与精品野奢度假运营方。
- 核心目标：交付加载迅捷、零后端的 Three.js 3D 户外雪松桑拿电商官网，具备逼真的程序化 PBR 木板肌理、温暖流动的室内炉火光影、实时雪地/森林地景切换、交互式升温遥测实验室与持久化交钥匙报价抽屉，在 1440x900 桌面端与 390x844 移动端均清爽流畅。
- 语气风格：静谧北欧疗愈暖纸编辑质感与精工黑化钢构件建筑美学交融：温润亚麻石纸、润泽红雪松木纹、炭火暖光与利落毫米级工程严谨度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对静态路径解析稳定且不输出 source maps。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、600）。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[MODEL_NAME]、[TAGLINE]、[SHOWROOM_ADDRESS]、[WARRANTY_TERM]、[ACCENT_COLOR]）、建筑造型参数、雪松木色饰面、玻璃后墙选项、加热炉配置、庭院氛围预设、价格规则、升温热力学公式、工程标签页、用户案例与 FAQ 条目。
  - 在 `src/three/materials.ts` 中纯通过 HTML5 Canvas 程序化生成高分辨率 PBR 木板纹理（西部红雪松、窑烤炭化热处理木、烧杉炭黑云杉）、拉丝黑化钢箍肌理、深色火山橄榄石凹凸贴图及自然雪地/林间砾石地面纹理——零外部贴图或 HDRI 链接。
  - 在 `src/three/SaunaViewport.tsx` 中构建模块化 Three.js 户外桑拿 3D 场景，借助 `PMREMGenerator` 与 `RoomEnvironment` 环境反射、`PCFSoftShadowMap` 柔和阴影、带阻尼惯性与 4 组平滑机位预设的 `OrbitControls`，实现实时造型几何切换（经典圆桶：独立弧形企口木板桶身、紧固钢箍、木质托座、门廊檐口与双外凳；全景方舱：竖向木格栅立面、黑钢挑檐与转角全景玻璃）、动态茶色全景玻璃后墙切换、室内发光电热塔炉与燃木炉（带动态暖橙余烬点光源与隔热屋顶烟囱）以及雪地空地与松林苔藓地景氛围切换。
  - 在 `src/audio/sound.ts` 中通过 Web Audio API 合成可选的细腻触感拟音（轻柔柴火微爆 / 舒缓桑拿泼水蒸汽嘶鸣与清脆木质按键轻响），严格在用户首次交互后解锁，并在顶栏提供清晰静音切换开关。

## 变量
- [BRAND] — 北欧桑拿品牌名称（默认：「暖木桑拿工坊」）。展示于导航栏、首屏与建筑风页脚的虚构户外雪松桑拿品牌名。
- [MODEL_NAME] — 旗舰模块化桑拿系列名（默认：「暖木 06 系列」）。显示于 3D 定制面板上方的旗舰产品系列代号。
- [TAGLINE] — 首屏编辑副标题（默认：「精选窑干无节雪松木，在严寒与林间轻松升至 90°C 疗愈热域。」）。位于首屏主标题下方的一句凝练北欧建筑宣言。
- [SHOWROOM_ADDRESS] — 虚构木材工坊与展厅地址（默认：「华盛顿州贝灵厄姆 · 桤木溪码头 740 号」）。低调置于页脚的虚构展厅街道地址。
- [WARRANTY_TERM] — 结构木材保修承诺徽章（默认：「12 年雪松与钢箍结构质保」）。展示在定制保障条与 FAQ 中的纯年限质保文案（不含公历年份）。
- [ACCENT_COLOR] — 炉火余烬强调色 HEX（默认：「#C2582C」）。用于炉体遥测激活态、选中硬件胶囊与升温曲线高亮的暖陶红炉火色。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-modular-tiny-sauna-barrel-studio（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-tiny-sauna-barrel-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
