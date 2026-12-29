> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 拉丝黄铜跨年倒计时钟楼

严格按照下方规范构建本网站。将其中的 [VARIABLES] 替换为你的专属内容，其余设计与交互细节保持不变。

## 简介
为 [BRAND] 打造的雕塑级建筑感 Three.js 3D 拉丝黄铜跨年钟楼，搭配精密机械翻页屏（Split-Flap）零点倒计时牌。系统严格通过 `new Date()` 动态实时计算至下一个新年零点的倒计时（并内置一键「零点彩排 (10s)」高潮触发器与手动「敲响铜钟」按钮），呈现摆动中的锤纹青铜大钟摆、清晰可见的咬合旋转黄铜擒纵齿轮、背光罗马数字时钟表盘、纯代码合成的真实机械翻页拍击声与共鸣非谐波青铜钟声（零外部音频文件，支持静音开关）、零点飘落的 3D 金箔纸屑雨、可自定义的机械翻页庆典横幅、有状态的 `#wish=` 分享链接、4 套导演机位视角、离线 60fps WebM 影院录屏、高清 2x PNG 纪念海报导出、整洁的 390px 移动端抽屉布局，以及集中管理于 `src/content.ts` 的单文件文案架构。

- 目标受众：活动制片人、奢华酒店酒廊、设计工作室、钟表与建筑美学爱好者，以及举办跨年零点倒计时大屏或发送专属 `#wish=` 倒计时链接的个人用户。
- 核心目标：首帧即刻呈现矗立于暖曜石与香槟金光影中的建筑级拉丝黄铜钟楼——黄铜擒纵齿轮缓缓咬合转动、锤纹青铜钟摆沉稳微晃、背光罗马数字表盘熠熠生辉、精密机械翻页屏每秒清脆跳动倒数、金色微尘缓缓升腾；让访问者可随时触发「零点彩排 (10s)」、敲响青铜大钟、定制黄铜翻页祝福横幅、复制 `#wish=` 链接、开关程序化 Web Audio 音效、切换 4 套机位，并完全离线导出 60fps WebM 视频或 2x PNG 海报。
- 视觉与语气：纪念碑式建筑制表美学、拉丝黄铜工业奢华感、暖曜石大教堂夜色——讲究分量感、机械触感与典礼仪式感，杜绝卡通塑料光泽与俗套霓虹堆砌。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `build.rollupOptions.output.manualChunks` 将 `three` 拆分为独立 vendor chunk。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体包：Cormorant Garamond（500、600、700）、Plus Jakarta Sans（400、500、600、700）与 JetBrains Mono（400、500、600）；严禁引用任何外部字体 CDN。
  - 在 `src/scene/` 下采用清晰模块化 TypeScript 组织 3D 建筑制表场景：`BellTowerEngine.ts`（WebGLRenderer、`PMREMGenerator` 程序化暖调工坊 HDRI 环境贴图以呈现真实各向异性拉丝黄铜与锤纹青铜反光、EffectComposer、RenderPass、UnrealBloomPass、尺寸适配与动画循环）、`BrassTowerArchitecture.ts`（锻铁枪灰底座、凹槽铸铁与倒角拉丝黄铜结构立柱、开放式框架内旋转咬合的黄铜直齿轮与擒纵轮、程序化 `1024x1024` Canvas2D 背光罗马数字表盘与动态鎏金时/分/秒针、建筑钟室拱券与鎏金尖顶皇冠）、`BronzeBellPendulum.ts`（旋压成形锤纹青铜大钟与程序化金属凹凸/粗糙度贴图、木铜复合钟轭、联动内悬锻铁钟锤、物理阻尼钟摆动力学，以及每次敲钟时扩散的金色声波光环）、`GoldLeafConfetti.ts`（600+ 实例化 3D 飘舞拉丝金箔与香槟锡箔纸屑带，具备真实空气动力学翻滚与持续升腾的暖调钟室金尘），以及 `CameraDirector.ts`（阻尼轨道控制 + 4 套带 `1–4` 快捷键的导演机位视角）。
  - 在 `src/components/SplitFlapBoard.tsx` 中构建极具触感的机械翻页倒计时与可定制横幅屏（真正的上下铰链式金属翻页格、清晰中缝折影、3D `rotateX` 上半页坠落与下半页揭示动画、铆钉拉丝黄铜机箱边框，以及级联字母数字翻页横幅条）；在 `src/audio/BellTowerAudio.ts` 实现程序化 Web Audio 机械翻页拍击声与非谐波青铜钟声合成；在 `src/utils/countdown.ts` 实现动态倒计时时钟引擎；在 `src/utils/wishUrl.ts` 实现有状态的 `#wish=` URL 哈希持久化；在 `src/utils/exporter.ts` 实现离线 60fps WebM 录制与 2x PNG 纪念海报 Canvas 合成；将全部可编辑文案、横幅预设、灯光氛围、机位名称与变量默认值统一集中于 `src/content.ts`。
  - 初始化 WebGLRenderer 时启用 `antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（保证 2x PNG 海报与 60fps MediaRecorder WebM 流始终捕获清晰非空白帧）、`ACESFilmicToneMapping`（`toneMappingExposure: 1.16`），并将 `pixelRatio` 上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 严格通过 `new Date()` 动态计算面向 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)` 的新年零点实时倒计时，代码、翻页牌、钟楼铭文、祝福预设、`#wish=` 链接与导出海报中严禁出现任何硬编码四位公历年份或具体公历月日字符串。

## 变量
- [BRAND] — 建筑钟楼铸造工坊或主办机构名称（默认：「金辉铸钟工坊」）。显示在顶部毛玻璃页眉徽标、页脚署名与导出的 2x PNG 纪念海报中。
- [EDITION_LABEL] — 常青节日版本徽标（默认：「跨年青铜钟楼」）。不含任何公历年份的常青季节标识。
- [MARQUEE_HEADLINE] — 默认机械翻页庆典横幅主标（默认：「HAPPY NEW YEAR」）。零点与导出 2x PNG 海报上在黄铜翻页条中级联揭示的大写庆典标题（上限 `24` 字符）。
- [WISH_MESSAGE] — 默认跨年祝愿正文（默认：「愿每一声浑厚青铜钟鸣，都为你开启澄明、温暖与恒久匠心的新篇章。」）。可在横幅与祝福工作室中实时编辑并编码进 `#wish=` 分享链接。
- [WISH_SENDER] — 默认落款或署名人（默认：「金辉钟楼敬呈」）。显示在庆典横幅下方与 2x PNG 纪念海报页脚署名栏。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-brass-new-year-countdown-bell-tower（默认：yes；删除此行即可移除）

「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写每一处标题、段落、标签与画面信息，保持同等篇幅、语气与结构；布局、配色、字体与动效保持原规范不变。
将全部文案、素材路径与链接集中保存在单个内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-brass-new-year-countdown-bell-tower?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
