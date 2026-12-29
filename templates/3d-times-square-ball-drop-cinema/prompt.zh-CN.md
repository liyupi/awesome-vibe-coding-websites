> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 时代广场水晶球跨年倒计时影院

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、架构与交互细节保持不变。

## 简介
一套电影级的全屏 Three.js 3D 都会摩天峡谷水晶球跨年倒计时交互体验。场景以一座矗立于灯火摩天楼群中央的发光广播尖塔与多面体测地线水晶球为视觉核心，四周环绕可实时定制个人表白或企业贺词的巨型高层 LED 巨幕广告牌、3D 空气动力学彩纸飘雪、体积探照光束与屋顶烟花；内置 4 个平滑运镜导演机位、基于 URL Hash 的 `#wish=` 专属祝福分享链接、零外部音频文件的 Web Audio 程序化音效引擎，以及浏览器离线 60fps WebM 视频录制与 2x PNG 纪念海报导出能力。

- 目标受众：创意工作室、品牌市场团队、活动制作人，以及希望发送专属 3D 跨年互动祝福链接或布置全屏午夜倒计时大屏的个人创作者。
- 核心目标：从第一帧即呈现令人惊艳的夜间 3D 影院级画面，让访客无需任何后端即可一键彩排 10 秒午夜水晶球降落仪式、在摩天楼巨幕上实时点亮专属祝福语、复制 `#wish=` 永久分享链接、开启程序化音效氛围，并离线导出 60fps WebM 短片或 2x PNG 高清海报。
- 品牌气质：奢华都会电影感、温暖庄重的午夜仪式感与细腻的轻奢款待质感——杜绝廉价卡通感、杂乱堆砌或生硬特效。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cinzel (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk，确保生产产物轻量、整洁、加载迅速。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：Cinzel (500, 600, 700)、Plus Jakarta Sans (400, 500, 600, 700) 与 JetBrains Mono (400, 500, 600)；严禁引用任何外部字体 CDN。
  - 将 Three.js WebGL 场景拆分为职责清晰的 TypeScript 模块并置于 `src/scene/` 下（`CinemaEngine.ts`、`SkyscraperCanyon.ts`、`CrystalBallSpire.ts`、`BillboardWall.ts`、`ConfettiAndFireworks.ts`、`CameraDirector.ts`），程序化音频置于 `src/audio/SoundEngine.ts`，URL Hash 状态置于 `src/utils/wishUrl.ts`，浏览器录屏与海报导出置于 `src/utils/exporter.ts`，全部可编辑文案与预设集中管理于单一文件 `src/content.ts`。
  - 配置 `WebGLRenderer`：`antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（保证 2x PNG 海报抓取与 MediaRecorder 帧捕获可靠无黑屏）、`ACESFilmicToneMapping`（`toneMappingExposure: 1.18`），并将 `pixelRatio` 上限锁定为 `Math.min(window.devicePixelRatio, 2)`。
  - 使用 Three.js `EffectComposer` 组合 `RenderPass` 与克制的 `UnrealBloomPass`（strength 约 0.68、radius 约 0.55、threshold 约 0.42），让测地线水晶球、尖塔光环、LED 巨幕与屋顶烟花散发真实的电影级光晕溢出，同时不糊掉清晰文字。
  - 实时午夜倒计时必须严格基于动态 JavaScript `Date` 逻辑计算，目标锁定为 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)`，代码、界面、巨幕广告牌与导出海报中严禁出现任何写死的公历年份或具体日期字样。

## 变量
- [BRAND] — 广场或庆典主办名称（默认：「星耀广场」）。低调呈现于顶部 HUD 徽章、尖塔顶冠铭牌及导出纪念海报落款中。
- [EDITION_LABEL] — 长青版次徽标（默认：「新年典藏版」）。不含任何公历年份的长青仪式副标题。
- [WISH_HEADLINE] — 默认主巨幕祝福标题（默认：「新年快乐」）。渲染在中央 3D 摩天楼巨幕与纪念海报上的大号展示祝福语。
- [WISH_MESSAGE] — 默认个人或企业寄语正文（默认：「致敬崭新地平线、午夜星辉与奔赴的每一个梦想。」）。渲染于两侧 LED 广告牌并可在祝福工坊实时编辑的定制贺词。
- [WISH_SENDER] — 默认落款或主办方署名（默认：「子午线工作室 敬贺」）。展示于下方跑马灯带及 2x PNG 导出海报底部的署名。
- [CREDIT] — 在页脚保留低调的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-times-square-ball-drop-cinema（默认：开启；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请保持同等长度、语气与信息结构改写全部标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，确保日后替换内容无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-times-square-ball-drop-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
