> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 悉尼海港跨年烟花盛典影院

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、架构与交互细节保持不变。

## 简介
一套电影级的全屏 Three.js 3D 海港跨年烟花交响盛典体验：夜幕下横跨海湾的发光抛物线钢拱大桥倾泻标志性的金色火花瀑布，右侧岬角矗立温暖泛光的多穹壳雕塑滨水演艺馆，发光观礼游艇随浪轻摇，自定义 GLSL 水面实时倒映每一束礼花与金色火瀑。内置交互式烟花配色与节奏编导台、点击夜空即时发射高空礼花弹、3 个电影级机位、基于本地时钟的动态跨年倒计时与一键 10 秒午夜彩排、支持 `#wish=` 链接分享的悬浮夜空祝福字幕、分层程序化 Web Audio 烟花声景，以及浏览器离线 60fps WebM 视频录制与 2x PNG 纪念海报导出能力。

- 目标受众：活动导演团队、轻奢酒店与文旅品牌、创意代理机构，以及希望分享 3D 跨年海港烟花互动祝福链接或布置全屏跨年倒计时大屏的个人创作者。
- 核心目标：从第一帧即置身灯火璀璨的海港夜景——金色桥面火瀑倾泻不止、高空礼花正在盛放、海面波光实时映射——让访客零后端即可自由编排烟花套系、定制漂浮于夜空的专属祝福语、一键复制 `#wish=` 分享链接、体验多层次程序化礼花音效，并离线导出 60fps WebM 短片或 2x PNG 高清纪念海报。
- 品牌气质：宏阔滨水电影感、温润黑金夜宴奢华与交响级午夜奇观——绝不卡通化、不堆砌杂乱、不刺眼失真。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk，保障静态产物结构整洁。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：Cormorant Garamond (500, 600, 700)、Plus Jakarta Sans (400, 500, 600, 700) 与 JetBrains Mono (400, 500, 600)；严禁引用任何外部字体 CDN。
  - 将 WebGL 影院拆分为清晰的模块化 TypeScript 文件置于 `src/scene/` 下（`HarbourEngine.ts`、`HarbourBridge.ts`、`WaterfrontPavilion.ts`、`HarbourWater.ts`、`FireworksSymphony.ts`、`SkyMessageBanner.ts`、`CameraDirector.ts`），程序化音效置于 `src/audio/FireworksAudio.ts`，URL Hash 持久化置于 `src/utils/wishUrl.ts`，离线导出置于 `src/utils/exporter.ts`，全部可编辑文案、烟花套系与预设集中存放于单一文件 `src/content.ts`。
  - 配置 `WebGLRenderer`：`antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（确保 2x PNG 海报抓取与 60fps MediaRecorder 录屏帧稳定不黑屏）、`ACESFilmicToneMapping`（`toneMappingExposure: 1.16`），并将 `pixelRatio` 上限控制为 `Math.min(window.devicePixelRatio, 2)`。
  - 通过 Three.js `EffectComposer` 组合 `RenderPass` 与电影级 `UnrealBloomPass`（strength 约 0.76、radius 约 0.60、threshold 约 0.38），令倾泻而下的金色火瀑余烬、空中垂柳烟花尾迹与滨水风帆穹壳呈现真实光学辉光而不过曝裁切。
  - 实时午夜倒计时必须严格采用动态 JavaScript `Date` 逻辑计算，目标锁定为 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)`，代码、夜空字幕、界面与导出海报中严禁出现任何写死的公历年份或具体月日日期字样。

## 变量
- [BRAND] — 海港盛典或主办机构名称（默认：「穹湾盛典」）。克制呈现于顶部 HUD 徽标、海港落款与 2x PNG 纪念海报底部。
- [EDITION_LABEL] — 长青仪式版次标签（默认：「新年典藏版」）。不含任何公历年份的长青节日副标题。
- [WISH_HEADLINE] — 默认夜空祝福主标题（默认：「新年快乐」）。纯净投影于钢拱大桥上方夜空及导出海报上的发光主标题。
- [WISH_MESSAGE] — 默认滨水祝福正文（默认：「愿每一道潮汐都带来星辉、暖意与难忘的新地平线。」）。呈现于夜空主标题下方且可实时编辑的个人或企业寄语。
- [WISH_SENDER] — 默认落款或主办方署名（默认：「海港工坊 敬呈」）。显示于夜空投影落款及 2x PNG 导出海报底部的署名。
- [CREDIT] — 在页脚保留低调的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-sydney-harbour-fireworks-cinema（默认：开启；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请保持同等长度、语气与信息结构改写全部标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，确保日后替换内容无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-sydney-harbour-fireworks-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
