> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 台北天际线高塔跨年烟花大秀

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、架构与交互细节保持不变。

## 简介
一套电影级的全屏 Three.js 3D 东亚夜间建筑烟花跨年盛宴，核心矗立一座原创八层逐级外倾宝塔风超高层玻璃地标。同步 360 度四立面羽翼齐射烟花系统从全部八层建筑结构逐级绽放层叠香槟金、庆典朱红与玉珀流光羽簇，照亮下方流淌车流光轨的都市大道与群山环抱的夜色天际线。内置交互式 3D 塔冠发光 LED 祝福跑马屏、4 个震撼导演机位、基于本地时钟动态计算的实时午夜倒计时与一键 10 秒午夜彩排终章、支持 `#wish=` 的分享链接、程序化 Web Audio 庆典鼓乐打击与烟花爆裂声景、浏览器离线 60fps WebM 视频录制、高清 2x PNG 纪念海报导出，以及清爽的 `390px` 移动端抽屉控制体验。

- 目标受众：文旅目的地、建筑地标运营团队、大型活动制作人、创意设计工作室，以及希望分享个性化 3D 天际线烟花祝福链接或呈现宽屏午夜倒计时大屏的个人创作者。
- 核心目标：从第一帧即步入令人震撼的盆地都市午夜盛景——八层天穹宝塔尖塔（Celestial Pagoda Spire）华灯璀璨、四立面 360 度同步羽翼烟花以香槟金与朱红倾泻绽放、下方湿润都市大道车流光轨川流不息——让访客零后端即可将定制祝福投上 3D 塔冠 LED 跑马屏、自由编导大秀套系与 4 路导演机位、一键复制 `#wish=` 分享链接、开启程序化太鼓与烟花声景，并离线导出 60fps WebM 短片或 2x PNG 纪念海报。
- 品牌气质：恢宏新中式建筑电影感、克制黑曜与青瓷夜幕质感映衬暖香槟金与庆典漆朱红——大气、精微、庄重，绝不卡通化或流于刺眼廉价霓虹。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `build.rollupOptions.output.manualChunks` 将 `three` 拆分为独立 vendor chunk，保障静态构建产物轻量且确定。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：Cormorant Garamond (500, 600, 700)、Plus Jakarta Sans (400, 500, 600, 700) 与 JetBrains Mono (400, 500, 600)；严禁引用任何外部字体 CDN。
  - 将 Three.js WebGL 影院拆分为清晰的模块化 TypeScript 文件置于 `src/scene/` 下（`PagodaSkylineEngine.ts`、`PagodaSpireTower.ts`、`WingBurstPyrotechnics.ts`、`UrbanBoulevardScene.ts`、`CameraDirector.ts`），程序化 Web Audio 合成置于 `src/audio/PagodaAudio.ts`，URL Hash 状态持久化置于 `src/utils/wishUrl.ts`，离线 60fps WebM 与 2x PNG 纪念海报导出置于 `src/utils/exporter.ts`，全部可编辑界面文案、大秀套系、机位预设、祝福模板与默认值集中维护于单一文件 `src/content.ts`。
  - 初始化 `WebGLRenderer`：`antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（确保 2x PNG 海报抓取不黑屏且 60fps `MediaRecorder` WebM 视频流稳定）、`ACESFilmicToneMapping`（`toneMappingExposure: 1.18`），并将 `pixelRatio` 上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 使用 Three.js `EffectComposer` 组合 `RenderPass` 与电影级 `UnrealBloomPass`（strength 约 0.82、radius 约 0.60、threshold 约 0.34），令 360 度羽翼烟花流光、塔冠发光 LED 跑马屏、飞檐暖琥珀泛光与大道车流光轨呈现丰润摄影辉光，同时保持建筑硬朗轮廓清晰锐利。
  - 实时午夜倒计时必须严格通过 JavaScript `Date` 动态指向 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)`，代码、塔冠 LED 跑马屏、预设文案、界面装饰与导出海报中严禁出现任何写死的四位公历年份或具体公历月日字样。

## 变量
- [BRAND] — 地标高塔或庆典主办名称（默认：「天穹宝塔」）。呈现于顶部 HUD 建筑徽标、静谧底部落款与导出 2x PNG 纪念海报之上。
- [EDITION_LABEL] — 长青节日大秀版次标签（默认：「新年烟花盛典」）。不含任何公历年份或日期的长青副标。
- [WISH_HEADLINE] — 默认塔冠 LED 跑马屏主标题（默认：「新年快乐」）。高对比度发光祝福主标题，实时环绕映现于 3D 塔冠 LED 跑马屏及 2x PNG 纪念海报。
- [WISH_MESSAGE] — 默认天际线祝福寄语（默认：「愿漫天流金辉耀前路，为每一程新篇注入勇气、暖意与璀璨光芒。」）。在塔冠 LED 跑马灯带滚动呈现、可在塔冠祝福工坊实时编辑并编码进 `#wish=` 分享链接。
- [WISH_SENDER] — 默认主办方或寄语落款（默认：「天穹盆地展馆 敬呈」）。显示于塔冠跑马屏署名带与导出 2x PNG 纪念海报底部落款。
- [CREDIT] — 在页脚保留低调的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-taipei-skyline-tower-fireworks-show（默认：开启；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请保持同等长度、语气与信息结构改写全部标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，确保日后替换内容无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-taipei-skyline-tower-new-year-fireworks?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
