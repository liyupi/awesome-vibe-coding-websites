> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 高定意式拉杆咖啡机配置器

请严格按照下方规范完整构建本网站。只需将 [VARIABLES] 替换为你自己的内容，其余视觉风格、交互结构与工程约束均保持一致。

## 简介
为 [BRAND] 打造一座博物馆级交互式 Three.js 3D 高定双锅炉拉杆意式咖啡机配置器与实时萃取物理工坊，展示在 [ATELIER_CITY] 手工打造的 [MODEL_NAME]。访客可环绕审视全程序化构建的 3D 咖啡机并实时切换定制材质，开启内部双锅炉 X-Ray 透视剖面查看动态热循环管路与可点击工程标注点，拉动可交互 3D 萃取拉杆运行实时 9-bar 变压萃取仿真——欣赏浓缩油脂注入双层玻璃杯的动态流体与同步偏转的双黄铜压力表指针，聆听 Web Audio 合成的旋转泵低鸣与蒸汽泄压音效，并离线导出高清 PNG 定制规格海报或可打印 PDF 工坊报价单。

- 目标受众：资深家用浓缩咖啡发烧友、精品咖啡馆主理人、工业设计藏家与选购按单手工打造设备的高定买家。
- 核心目标：让访客在细腻的触感 3D 场景中深入探索每一处外观材质与内部热工学总成，直接在机身上体验真实萃取物理反馈，并离线导出完整的含价定制档案。
- 语气风格：克制典雅的米兰工业工坊美学——温润、具象、富有机械权威感、精准且克制。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './'、build.sourcemap: false 与干净的生产压缩，确保站点可在任意静态子路径下运行且不输出任何 source map。
  - 在 src/main.tsx 中引入本地自托管 Fontsource 字体：@fontsource/cormorant-garamond（字重 500、600、700）、@fontsource/plus-jakarta-sans（字重 400、500、600）与 @fontsource/jetbrains-mono（字重 400、500）；并在 tailwind.config.ts 的 fontFamily 下注册为 display、sans 与 mono。
  - 将全部品牌变量、材质饰面目录、定价档位、萃取曲线预设、工程标注说明与界面文案统一收敛到单个 src/content.ts 模块中，修改 [BRAND]、[MODEL_NAME]、[ATELIER_CITY]、[ENGRAVING_DEFAULT] 与 [BASE_PRICE_USD] 即可全站联动更新。
  - 使用 { antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true } 初始化 Three.js 渲染器，启用 THREE.ACESFilmicToneMapping（exposure 1.12）、THREE.SRGBColorSpace 与 THREE.PCFSoftShadowMap；pixelRatio 限制为 Math.min(window.devicePixelRatio, 2)。
  - 在内存中通过 1024x512 CanvasTexture 程序化生成安全的影棚等距圆柱环境反射贴图（包含暖色顶置柔光箱、建筑天窗光带、暖洞石台面漫反射与深色金属高光条），设置 mapping = THREE.EquirectangularReflectionMapping、colorSpace = THREE.SRGBColorSpace 并直接赋给 scene.environment——严禁使用在无头软件 WebGL 下易崩溃或黑屏的 HalfFloatType 或 PMREMGenerator 管线。
  - 在 src/three/textures.ts 中通过 HTML5 Canvas 程序化生成全部材质微纹理贴图：车削木纹漫反射与凹凸贴图（胡桃木、橄榄木、烟熏乌木、烤枫木）、拉丝金属粗糙度/凹凸贴图、高清晰度双模拟压力表盘（0-14 bar 萃取压力表与 0-2.5 bar 蒸汽压力表）、手工锤纹铜凹凸贴图，以及随用户输入实时重绘的激光蚀刻黄铜铭牌 CanvasTexture。
  - 将 Web Audio API 声音合成严格封装在 src/audio/espressoAudio.ts 中且零外部音频文件；仅在用户首次手势后懒初始化 AudioContext，主增益保持柔和（<= 0.18），并在顶部栏提供醒目的静音/开启切换按钮。
  - 在 src/index.css 中编写专用 @media print 打印样式表，打印时自动隐藏交互 3D 控制条，将高定工坊报价与规格档案排版为简洁优雅的单页印刷规格书。

## 变量
- [BRAND] — 工坊品牌名（默认值："慕铜工坊"）。显示于顶栏、机身蚀刻铭牌及导出报价单的虚构高定咖啡机品牌名。
- [MODEL_NAME] — 机型系列名（默认值："Veloce IX 双锅炉拉杆版"）。定制拉杆意式咖啡机的系列型号标识。
- [ATELIER_CITY] — 工坊所在地（默认值："布雷拉手作工坊 · 米兰"）。印制于工程档案与报价规格书上的虚构城市与工坊街区。
- [ENGRAVING_DEFAULT] — 默认铭牌刻字（默认值："OFFICINA CREMA · NO. 042"）。初始蚀刻在 3D 机身正面黄铜铭牌上的定制文字（不含公历年份）。
- [BASE_PRICE_USD] — 基础整机起售价（USD）（默认值："4850"）。不含高定材质升级项的美元基准数值。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-bespoke-espresso-machine-configurator（默认值：yes；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写全部标题、段落、标签与铭牌文案，同时完整保留布局、配色、字体与动效规范。
请将全部页面文案、配置项与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块分键管理，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-bespoke-espresso-machine-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
