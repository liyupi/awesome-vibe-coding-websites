> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 巴黎铁塔香槟星闪跨年影院

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、架构与交互细节保持不变。

## 简介
一套电影级的全屏 Three.js 3D 巴黎铸铁桁架塔香槟星闪与塞纳河午夜烟花交响盛典体验：数千枚高频闪烁的暖金香槟灯珠沿铁塔桁架编排律动，塔顶双束体积光探照灯交错扫过夜空，沿岸同步烟花齐射在自定义 GLSL 塞纳河波光水面上实时倒映，配以泛光石拱桥、游弋玻璃游船、4 个导演机位、基于本地时钟的动态午夜倒计时与一键 10 秒午夜彩排终章、支持 `#wish=` 链接分享的悬浮夜空祝福字幕、分层程序化 Web Audio 管弦钟声与香槟气泡星闪音效，以及浏览器离线 60fps WebM 视频录制与 2x PNG 纪念海报导出能力。

- 目标受众：轻奢酒店集团、活动导演团队、创意工作室，以及希望发送巴黎午夜香槟星闪互动祝福链接或布置氛围感跨年倒计时大屏的个人创作者。
- 核心目标：从第一帧即置身灯火璀璨的巴黎午夜塞纳河岸——金色铸铁桁架塔满身香槟星闪、塔顶双探照灯扫过星穹、高空烟花正在盛放、塞纳河面波光实时倒映——让访客零后端即可指挥铁塔星闪编排、点击夜空发射专属礼花、定制可生成 `#wish=` 分享链接的悬浮夜空祝福、开启管弦钟声与星闪音效，并离线导出 60fps WebM 短片或 2x PNG 纪念海报。
- 品牌气质：巴黎午夜高级电影感、温润香槟雅致格调、璀璨建筑宏伟气度——绝不俗艳、不卡通化、不堆砌杂乱。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk，确保静态部署结构清晰模块化。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：Cormorant Garamond (500, 600, 700)、Plus Jakarta Sans (400, 500, 600, 700) 与 JetBrains Mono (400, 500, 600)；严禁引用任何外部字体 CDN。
  - 将 WebGL 影院拆分为清晰的模块化 TypeScript 文件置于 `src/scene/` 下（`ParisCinemaEngine.ts`、`IronLatticeTower.ts`、`ApexSearchlights.ts`、`SeineRiverfront.ts`、`FireworksSymphony.ts`、`SkyGreetingBanner.ts`、`CameraDirector.ts`），程序化 Web Audio 置于 `src/audio/ParisAudio.ts`，URL Hash 状态置于 `src/utils/wishUrl.ts`，离线 WebM/PNG 导出置于 `src/utils/exporter.ts`，全部可编辑文案、预设、套系与机位定义集中维护在单一文件 `src/content.ts` 中。
  - 初始化 `WebGLRenderer`：`antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（保证 2x PNG 海报生成与 60fps `MediaRecorder` 录制流稳定不黑屏）、`ACESFilmicToneMapping`（`toneMappingExposure: 1.15`），并将 `pixelRatio` 上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 使用 Three.js `EffectComposer` 组合 `RenderPass` 与电影级 `UnrealBloomPass`（strength 约 0.82、radius 约 0.64、threshold 约 0.34），令数千枚闪烁香槟灯珠、塔顶双束体积探照灯与高空垂柳烟花尾迹呈现真实摄影级光晕而不压毁暗部层次。
  - 实时午夜倒计时必须严格通过 JavaScript `Date` 动态指向 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)`，代码、夜空投影、预设、界面与导出海报中严禁出现任何写死的公历年份或具体月日日期字样。

## 变量
- [BRAND] — 巴黎盛典或主办工坊名称（默认：「塞纳流光」）。精致呈现于顶部影院顶栏徽标、左下角静谧落款与 2x PNG 纪念海报底部。
- [EDITION_LABEL] — 长青仪式版次标签（默认：「新年星耀夜宴」）。不含任何公历年份的长青庆典标签。
- [WISH_HEADLINE] — 默认夜空祝福主标题（默认：「新年快乐」）。柔和投影于巴黎星空下及 2x PNG 导出海报上的发光主标题。
- [WISH_MESSAGE] — 默认巴黎跨年祝福寄语（默认：「愿每一个午夜都绽放温暖、优雅与难忘星辉。」）。呈现于夜空主标题下方且可在祝福工坊实时编辑的个人或企业寄语。
- [WISH_SENDER] — 默认落款或主办方署名（默认：「流光工坊 敬呈」）。显示于夜空投影落款及导出纪念海报底部的署名。
- [CREDIT] — 在页脚保留低调的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-paris-eiffel-sparkle-new-year-cinema（默认：开启；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请保持同等长度、语气与信息结构改写全部标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，确保日后替换内容无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-paris-eiffel-sparkle-new-year-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
