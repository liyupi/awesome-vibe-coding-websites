> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 青绿山水长卷影院

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互细节全部保持一致。

## 简介
打造一座令人屏息的博物馆级 **Three.js 3D 古典青绿矿物山水长卷影院**（'[SCROLL_TITLE]'），钤盖朱砂印章 '[SCROLL_SEAL]'，题以诗句 '[POEM_LINE]' 与跋尾落款 '[COLLECTOR_MARK]'。配色严格致敬传统绢本重彩矿物颜料（`#EFE4C8` 仿古素绫天色、`#1F6B5C` 石绿青峦坡面、`#1C4E73` 石青深邃山脊、`#C59B5F` 暖调赭石崖麓、`#B33A2E` 朱砂篆印与导出成片按钮、`#181F26` 端砚半透明 HUD 浮层）。代码架构拆分 24+ 个模块化 TypeScript 文件：（1）**定制矿物颜料 3D 群峰长卷**——精雕多层叠嶂山脉，通过定制顶点/片元着色器将暖调赭石山脚自然过渡至石绿山腰与石青峰顶，并勾勒细腻皴法轮廓高光，四周饰以克制的金绢画框边线；（2）**生机盎然的溪谷世界**——蜿蜒穿谷的动态反光碧玉江水、依崖错落的飞檐木亭、拱形木质步桥、水雾氤氲的动态绸带飞瀑、200+ 株实例化苍劲古松、缓缓飘移的体积云海、成群翱翔的白鹤以及轻舟缓行的木质扁舟；（3）**交互式横向展卷（`0%–100%`）与 5 组诗意机位**——`千里全景`、`碧江扁舟`、`飞瀑亭台`、`云海峰脊` 与 `凌空长卷`，搭配 4 种氛围迥异的时令意境（`晨雾微明`、`金绢暮霭`、`寒江墨雪`、`萤火微暝`）与可开关的诗意书法批注；（4）**程序化五声音阶古筝与竹箫 Web Audio 音效**，支持实时调节 `雾气浓度`、`风声水韵` 与 `展卷速度`；（5）**20s 60fps 绢卷影院 `.webm` 视频导出与 2x 全景明信片 PNG 导出**。

- 受众：艺术爱好者、文化影像创作者、东方美学藏家与追求极致东方 3D WebGL 视觉工艺的设计师。
- 目标：在首帧即呈现令人震撼的视觉奇观，宛如一幅鲜活立体的青绿矿物绢本长卷在眼前徐徐铺展。
- 语气：清雅沉静的中国古典山水诗韵：莹润石绿与石青、温润古绢底色、流动云岚与空灵古筝泛音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 组织 24+ 个模块化文件，划分如下：src/scroll/（mineralTerrain.ts 基于定制石绿/石青/赭石矿物着色器的程序化多重山脊、riverAndFalls.ts 反光碧江 + 动态绸带飞瀑 + 漂行扁舟、pavilionsAndPines.ts 崖边木亭 + 拱桥 + 实例化古松 + 白鹤群、mistAndAtmosphere.ts 体积谷雾 + 4 种光影意境 + 飘雪/流萤粒子、scrollEngine.ts 负责 pixelRatio <= 1.5 的 Three.js 主控器、OrbitControls、0-100% 展卷轨道运镜与 20s 导演运镜卷轴）、src/audio/（guzhengAudio.ts 五声音阶拨弦古筝 + 空灵竹箫 Web Audio 合成与 MediaStreamDestination 录音节点）、src/exporters/（exportScrollFilm.ts 20s 60fps WebM 成片与 2x 绢卷全景 PNG 导出）以及 src/components/（ScrollHeader.tsx、ScrollViewport.tsx、UnfurlDock.tsx、InscriptionModal.tsx）。
  - 打开页面即进入「晨雾微明」意境下的「千里全景」机位，在 1440x900 首屏内完整构图展现标志性层叠石绿石青峰峦、金色流云、山间飞瀑、悬崖木亭与朱砂印章。
  - 在不支持 WebGL2 的环境下提供精绘 Canvas2D 降级画卷；全程零控制台报错、零公历年份、零 <a href='./'> 链接。

## 变量
- [SCROLL_TITLE] — 山水长卷题名（默认：「青峰烟雨卷」）。3D 全景山水长卷的诗意卷首题名
- [SCROLL_SEAL] — 朱砂印章文字（默认：「青绿」）。钤盖于朱砂红印中的 2 字篆文
- [POEM_LINE] — 长卷题跋诗句（默认：「叠翠层峦隐烟渚，轻舟一叶入青岚。」）。点缀于画卷上的雅致书法题跋
- [COLLECTOR_MARK] — 画坊跋尾落款（默认：「山河画馆」）。虚构的艺术工作室印记与落款
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-green-landscape-scroll-cinema（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。如果你替换了变量值，请同步改写所有标题、段落、标签与画面文案，并保持相近字数、语气与结构；布局、色彩、字体与动效规范保持不变。
请将所有页面文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-green-landscape-scroll-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
