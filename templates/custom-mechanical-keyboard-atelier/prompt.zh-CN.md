> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制机械键盘工坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
为 [BRAND] 打造的精品 CNC 铣削机械键盘工坊旗舰网站，揭幕 [MODEL_NAME]（[CITY_STUDIO]），以从 https://media.vibefather.ai/assets/32f98950-18fb-4e52-8b67-53d669c12f72/ 下载的 4 张原创 Nano Banana 工作室摄影作品为核心锚点。精密工业硬件配色：黑曜石阳极氧化石板色（obsidian anodized slate， #111317）、铣削石墨表面（milled graphite surface， #1B1E24）、温暖 PBT 象牙白（warm PBT ivory， #F2EDE2）、喷砂黄铜（bead-blasted brass， #C4A46C）、陶土色 Esc 点缀（terracotta Esc accent， #C85032）。区块：（1）精密粘性顶栏，含几何 65% 布局徽标 + [BRAND]、跳转链接（#acoustic-lab、#engineering、#configurator、#foundry）、Web Audio 声音静音/取消静音指示器，以及实时 Build Bag 按钮；（2）首屏全出血工作室桌面 Hero，在 1440x900 下使用 kb-hero-anodized-desk.webp（CNC 键盘 + 盘绕线缆置于右侧胡桃木桌面，左侧深色灰泥负空间承载清晰的 Space Grotesk 展示标题 '[MODEL_NAME] — [HERO_TAGLINE]'、机加工规格胶囊标签 '6063 CNC · 1.84kg · 6.5deg'、'Configure Your Build' 陶土色 CTA，以及 'Test Switch Acoustics' 幽灵 CTA）；（3）交互式 Web Audio 声学轴体声音实验室（#acoustic-lab）：搭配 kb-switches-tray-macro.webp —— 交互式 15 键触感迷你键盘，同时支持鼠标点击和真实打字，让访客在 3 种合成声学配置之间切换（Cream Linear 45g · Crisp Clack、Smoky Tactile 62g · Rounded Bump、Obsidian POM 55g · Deep Thock）+ 轴板（Brass / Polycarbonate / FR4）实时改变 Web Audio 谐振滤波器频率与衰减（零外部音频文件，音频严格在用户手势后启动，并配有清晰的 Mute 按钮）+ 实时 SVG 声学频谱条；（4）声学配重与爆炸垫片架构（#engineering）：非对称编辑式画廊，展示 kb-brass-weight-bottom.webp 和 kb-gasket-exploded-flatlay.webp，配可点击层规格（CNC Top Case、Poron Gasket Strip、Sandblasted Brass Plate、1.6mm Hot-Swap PCB、620g Internal Brass Weight）；（5）实时自定义构建配置器（#configurator）：选择外壳阳极氧化（Case Anodization：Slate Silver / Obsidian Black / Warm Champagne）、轴板材质（Plate Material：Brushed Brass / Matte FR4 / Frosted Polycarb）、轴体套装（Switch Pack：70x Linear / Tactile / Silent）和空白 PBT 键帽套件（Blank PBT Keycap Kit）—— 实时更新构建重量（g）、声学硬度评级、价格（$），以及一键 'Add Custom Kit to Bag'，持久化于 localStorage；（6）批次铸造状态追踪器与滑出式 Build Bag 抽屉（#foundry）：透明的 4 阶段批次进度条（CNC Milling -> Bead Blast & Anodize -> QC Inspection -> Worldwide Dispatch，零日历年份）+ 可用的 Build Bag 购物车抽屉 + 极简页脚（[CONTACT_EMAIL]）。

- 受众：机械键盘爱好者、工业硬件制造商、开发者工具制作者，以及精品 CNC 配件品牌。
- 目标：交付一个标志性的、富有触感的硬件旗舰网站，让工作室 CNC 摄影与可玩的 Web Audio 轴体声音测试器和实时自定义构建配置器无缝融合。
- 基调：机加工感、触感、发烧友本真、低调精密 —— 定制声学工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 从 https://media.vibefather.ai/assets/32f98950-18fb-4e52-8b67-53d669c12f72/ 下载全部 4 张工作室照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链接。
  - 实现 src/lib/switchSynth.ts，通过原生 Web Audio API 合成逼真的机械轴体触底和回弹声音（滤波噪声脉冲 + 根据轴体和定位板变化的木质共振带通滤波器），仅在用户手势时启动，并带有可见的 Mute 开关。
  - 在 src/content.ts 中集中管理轴体配置、爆炸垫片层、配置器选项和批次铸造指标；将 Build Bag 持久化到 localStorage。

## 变量
- [BRAND] — 键盘工坊名称（默认："Taktil Works"）。虚构的 CNC 机械键盘工作室名称
- [MODEL_NAME] — 旗舰 65% 配列键盘名称（默认："Kerno-65"）。虚构的旗舰键盘型号
- [HERO_TAGLINE] — 主视觉简洁标语（默认："Acoustic brass weight, zero-flex isolation."）。5-7 个词的硬件定位语
- [CITY_STUDIO] — 机加工工作室所在城市（默认："Stuttgart · Small-Batch Foundry"）。工作室来源标签
- [CONTACT_EMAIL] — 工坊支持邮箱（默认："foundry@taktilworks.example"）。虚构的工作室邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/custom-mechanical-keyboard-atelier（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/custom-mechanical-keyboard-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
