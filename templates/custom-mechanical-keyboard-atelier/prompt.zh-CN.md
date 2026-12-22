> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制机械键盘工坊

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
为 [BRAND] 打造的精品 CNC 精雕机械键盘工坊旗舰官网，正式发布 [MODEL_NAME]（[CITY_STUDIO]），以从 https://media.vibefather.ai/assets/32f98950-18fb-4e52-8b67-53d669c12f72/ 下载的 4 张原创 Nano Banana 影棚实拍摄影为视觉核心。采用精密工业硬件色系：阳极氧化曜石岩灰（#111317）、铣削石墨表面（#1B1E24）、暖白 PBT 象牙（#F2EDE2）、喷砂黄铜（#C4A46C）与赤陶色 Esc 点缀（#C85032）。页面区块规划如下：（1）精密吸顶顶栏，含 65% 配列几何徽标 + [BRAND]、锚点导航（#acoustic-lab、#engineering、#configurator、#foundry）、Web Audio 静音/开启指示开关以及实时装机袋按钮；（2）1440x900 首屏完整呈现的全幅影棚书桌主视觉，采用 kb-hero-anodized-desk.webp（右侧胡桃木书桌置放 CNC 键盘与螺旋航插线，左侧深灰泥留白区排布锐利的 Space Grotesk 大标题「[MODEL_NAME] — [HERO_TAGLINE]」、机加工规格胶囊「6063 CNC · 1.84kg · 6.5deg」、赤陶色主按钮「定制你的套件」与幽灵按钮「试听轴体声学」）；（3）交互式 Web Audio 轴体声学实验室（#acoustic-lab）：搭配 kb-switches-tray-macro.webp——可交互 15 键触感试轴板，同时支持鼠标点击与真实物理键盘打字，让访客在 3 种程序合成声学特征（奶油线性轴 45g · 清脆麻将音、烟熏段落轴 62g · 圆润提前段落、曜石 POM 55g · 深沉闷响 Thock）+ 定位板材质（黄铜 / PC 聚碳酸酯 / FR4 玻纤）间自由切换，实时改变 Web Audio 共振滤波频率与衰减特性（零外部音频文件，严格由用户交互触发音频并提供醒目静音开关），同步驱动实时 SVG 声学频谱柱图；（4）黄铜声学配重与 Gasket 爆炸结构（#engineering）：非对称编辑画廊并置 kb-brass-weight-bottom.webp 与 kb-gasket-exploded-flatlay.webp，配备可点击 5 层结构拆解检查器（CNC 上盖、Poron 缓冲 Gasket 垫条、喷砂黄铜定位板、1.6mm 热插拔 PCB、620g 内置黄铜配重块）；（5）实时定制装机配置器（#configurator）：自由选择外壳阳极氧化色（岩灰银 / 曜石黑 / 暖香槟金）、定位板材质（拉丝黄铜 / 哑光 FR4 / 磨砂 PC）、轴体包（70 颗线性 / 段落 / 静音）与无刻 PBT 键帽套件——实时计算整机克重（g）、声学软硬评级、总价（$），支持一键「加入装机袋」并持久化至 localStorage；（6）小批次铸造进度追踪与侧滑装机袋抽屉（#foundry）：透明的 4 阶段批次生产进度条（CNC 精密铣削 → 喷砂与阳极氧化 → 品控全检 → 全球发运，不含公历年份）+ 完整可用的装机袋抽屉 + 极简页脚（[CONTACT_EMAIL]）。

- 目标受众：客制化机械键盘发烧友、工业硬件创作者、开发者工具打造者以及精品 CNC 桌面外设品牌。
- 核心目标：呈现一座标志性的触感硬件旗舰站，将影棚级 CNC 摄影、可实时演奏的 Web Audio 试轴器与定制配置器无缝融合。
- 语调风格：精密机加工、富有触感、硬核发烧友认同的克制精准——专属声学工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 4 张影棚摄影作品从 https://media.vibefather.ai/assets/32f98950-18fb-4e52-8b67-53d669c12f72/ 下载至 public/images/，并通过相对路径 ./images/*.webp 引用——严禁盗链。
  - 编写 src/lib/switchSynth.ts，通过原生 Web Audio API 合成逼真的机械轴体触底与回弹声学反馈（按轴体与定位板组合动态调节滤波噪声脉冲与木质/金属共振带通滤波器），严格仅在用户首次手势操作后启动音频，并提供醒目的静音切换按钮。
  - 将轴体声学档案、Gasket 爆炸层级数据、配置器选项与批次工坊指标集中管理于 src/content.ts；装机袋状态持久化至 localStorage。

## 变量
- [BRAND] — 键盘工坊名称（默认：「琢键工坊」）。虚构 CNC 客制化机械键盘工作室名
- [MODEL_NAME] — 旗舰 65% 套件型号（默认：「Kerno-65」）。虚构旗舰机械键盘型号
- [HERO_TAGLINE] — 首屏凝练标语（默认：「声学黄铜配重，零共振悬浮减震。」）。5–14 字的硬件定位短句
- [CITY_STUDIO] — 加工工坊城市标签（默认：「斯图加特 · 小批次精工坊」）。工坊产地标识
- [CONTACT_EMAIL] — 工坊联络邮箱（默认：「foundry@zhuojian.example」）。虚构工坊支持邮箱
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/custom-mechanical-keyboard-atelier（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/custom-mechanical-keyboard-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
