> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 迪拜天际线激光跨年大秀

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、架构与交互细节保持不变。

## 简介
一套电影级的全屏 Three.js 3D 沙漠都会超高层玻璃尖塔跨年 LED 幕墙、体积天际激光、多层环塔径向烟花与编排音乐喷泉盛宴。核心地标「子午沙洲尖塔（Meridian Desert Spire）」包裹高分辨率交互式 LED 像素幕墙，可在直插云霄的阶梯塔身上实时呈现访客祝福语与动态倒计时编排；多层径向烟花从退台露台向四周凌空齐放，16 束扫射天际体积激光与数千道金色音乐喷泉水柱交织，在自定义 GLSL 弯月泻湖镜面上实时倒映。内置 4 个导演机位、基于本地时钟的动态午夜倒计时与一键 10 秒午夜彩排、支持 `#wish=` 链接分享的幕墙祝福工坊、程序化 Web Audio 史诗低音合成器与激光烟花声景，以及浏览器离线 60fps WebM 视频录制与 2x PNG 纪念海报导出。

- 目标受众：轻奢文旅目的地、旗舰活动制作团队、未来感品牌工作室，以及希望分享个性化 3D 摩天楼 LED 幕墙祝福链接或呈现超宽幅跨年倒计时大屏的个人创作者。
- 核心目标：从第一帧即步入令人屏息的沙漠都会午夜奇观——超高层玻璃尖塔 LED 幕墙流光奔涌、天际体积激光横扫星海、金色音乐喷泉水柱腾空而起、环塔径向烟花绚丽绽放、泻湖镜面实时倒映光影——让访客零后端即可将定制祝福投上 3D 塔身幕墙、自由切换编导套系与机位、一键复制 `#wish=` 分享链接、开启程序化低音与激光音效，并离线导出 60fps WebM 短片或 2x PNG 纪念海报。
- 品牌气质：恢宏未来奢华电影感、精密建筑秩序、暖金与黑曜夜幕的宏阔气势——绝不杂乱、不卡通化、不刺眼廉价霓虹感。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk，保障静态部署轻盈整洁。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：Cormorant Garamond (500, 600, 700)、Plus Jakarta Sans (400, 500, 600, 700) 与 JetBrains Mono (400, 500, 600)；严禁引用任何外部字体 CDN。
  - 将 WebGL 影院拆分为清晰的模块化 TypeScript 文件置于 `src/scene/` 下（`SpireCinemaEngine.ts`、`DesertSpireTower.ts`、`VolumetricLaserArray.ts`、`DancingFountainLake.ts`、`RadialSpirePyrotechnics.ts`、`CameraDirector.ts`），程序化 Web Audio 置于 `src/audio/SpireAudio.ts`，URL Hash 持久化置于 `src/utils/wishUrl.ts`，离线 WebM/PNG 导出置于 `src/utils/exporter.ts`，全部可编辑文案、大秀套系、机位预设与祝福模板集中维护于单一文件 `src/content.ts`。
  - 初始化 `WebGLRenderer`：`antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（确保 2x PNG 海报生成与 60fps `MediaRecorder` 录制帧不黑屏）、`ACESFilmicToneMapping`（`toneMappingExposure: 1.18`），并将 `pixelRatio` 上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 通过 Three.js `EffectComposer` 组合 `RenderPass` 与电影级 `UnrealBloomPass`（strength 约 0.85、radius 约 0.62、threshold 约 0.34），令高分辨率 LED 幕墙像素、扫射天际激光、金色喷泉水弧与环塔径向烟花散发摄影级层次辉光而不冲淡暗色玻璃轮廓。
  - 实时午夜倒计时必须严格通过 JavaScript `Date` 动态锁定 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)`，代码、塔身 LED 幕墙、预设、界面与导出海报中严禁出现任何写死的公历年份或具体月日日期字样。

## 变量
- [BRAND] — 天际线盛典或滨湖展馆名称（默认：「子午尖塔」）。清晰克制地呈现于顶部 HUD 建筑徽标、静谧落款与 2x PNG 纪念海报底部。
- [EDITION_LABEL] — 长青仪式版次标签（默认：「新年激光盛典」）。不含任何公历年份的长青庆典标签。
- [WISH_HEADLINE] — 默认塔身 LED 幕墙主标题（默认：「新年快乐」）。高对比度发光主标题，直接映现于 3D 玻璃尖塔 LED 像素幕墙及导出 2x PNG 海报之上。
- [WISH_MESSAGE] — 默认天际线祝福寄语（默认：「愿每一道地平线都闪耀远见、暖意与璀璨光芒。」）。滚动或叠排于塔身 LED 幕墙且可在祝福工坊实时编辑的寄语。
- [WISH_SENDER] — 默认落款或主办方署名（默认：「子午展馆 敬呈」）。呈现于幕墙显示页脚与导出 2x PNG 纪念海报底部的署名。
- [CREDIT] — 在页脚保留低调的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-dubai-burj-skyline-laser-new-year（默认：开启；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请保持同等长度、语气与信息结构改写全部标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，确保日后替换内容无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-dubai-burj-skyline-laser-new-year?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
