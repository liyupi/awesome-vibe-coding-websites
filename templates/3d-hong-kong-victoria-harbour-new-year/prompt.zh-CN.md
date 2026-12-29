> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 香港维多利亚港跨年盛典

严格按照下方规范构建本网站。将所有 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
打造一款电影级、全视口 Three.js 3D 维多利亚港两岸天际线跨年烟火光影交响盛典，将六大标志性夜色奇观融为一体：背倚星光山脊的 32 座临海发光摩天大楼、支持实时显示个人或企业定制祝福的同步巨幅大厦 LED 倒计时幕墙、配备船首甲板第一视角的复古双层渡海小轮、倾泻于自定义 GLSL 粼粼海面波光之上的三层金色瀑布烟花、扫掠夜空的楼顶光束，以及可点击触发的驳船高空礼花。基于模块化 Vite + React + TypeScript + Tailwind CSS + Three.js 架构，全部可编辑文案集中于 `src/content.ts`，内置 4 种导演镜头模式（九龙码头、渡轮船首、山顶俯瞰、维港航拍）、基于本地时钟动态推算的无年份跨年倒计时与一键「排练午夜」10 秒摩天楼幕墙终场大典、`#wish=` 哈希链接分享、零外部音频文件的纯 Web Audio 烟花交响合成与噼啪音效、真实 60fps `MediaRecorder` WebM 视频录制、2x PNG 纪念海报离线导出，以及清爽的 `390px` 移动端底部抽屉控制台。

- 目标受众：高端酒店与滨海会展场馆、跨年活动导演、创意机构、企业团队，以及希望发送定制维港跨年祝福链接或搭建全屏午夜倒计时影院的个人用户。
- 核心目标：首帧零遮罩直接步入璀璨的维多利亚港两岸夜景——摩天楼 LED 倒计时与祝福幕墙同步闪耀、楼顶激光束划过暗夜薄雾、金色瀑布火星倾泻于粼粼海浪之上、经典双层渡轮悠然驶过、高空礼花正值盛放；访客可自由切换导演镜头、排练午夜大厦倒计时、定制摩天楼 LED 祝福文案、复制 `#wish=` 分享链接、开启 Web Audio 烟花音乐音效，并在完全离线的浏览器中导出 60fps WebM 视频或 2x PNG 纪念海报。
- 氛围基调：宏伟的香港维港海滨电影质感，暖黑曜石与香槟金交织的暗夜奢华、精密建筑美学与恢弘烟火交响张力——雅致、璀璨、富有氛围感，拒绝廉价卡通或视觉杂乱。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无任何外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build: { sourcemap: false, target: 'es2020' }`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk，确保静态 CDN 交付精简高效。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体字重：`Cormorant Garamond`（500、600、700）、`Plus Jakarta Sans`（400、500、600、700）与 `JetBrains Mono`（400、500、600）；严禁请求 Google Fonts 或任何外部 CDN。
  - 将 Three.js 维港影院拆分为清晰的 TypeScript 模块并置于 `src/scene/` 下（`HarbourEngine.ts`、`TwinSkylines.ts`、`LedFacadeWalls.ts`、`HeritageFerry.ts`、`HarbourWater.ts`、`PyromusicalFireworks.ts`、`RooftopLasers.ts`、`CameraDirector.ts`），程序化 Web Audio 烟花交响合成与音效置于 `src/audio/HarbourAudio.ts`，URL 哈希状态编解码置于 `src/utils/wishUrl.ts`，动态倒计时逻辑置于 `src/utils/countdown.ts`，离线 60fps WebM 与 2x PNG 海报导出置于 `src/utils/exporter.ts`，全部可编辑文案、烟花套曲、镜头预设与祝福模板集中于单一文件 `src/content.ts`。
  - 初始化 `WebGLRenderer` 时配置 `{ antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true }`（严禁设置 `failIfMajorPerformanceCaveat: true`，确保无头软件 WebGL 始终清晰渲染），启用 `ACESFilmicToneMapping`（`toneMappingExposure: 1.18`），并将像素比上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 使用 Three.js `EffectComposer` 串联 `RenderPass` 与精细调校的 `UnrealBloomPass`（`strength ~0.76`、`radius ~0.55`、`threshold ~0.34`），并内置安全渲染兜底，使大厦 LED 倒计时幕墙、金色瀑布倾泻、楼顶光束与高空菊花礼花呈现浓郁电影辉光，同时绝不裁切文字或黑屏。
  - 实时午夜倒计时必须严格通过 JavaScript `Date` 动态计算，目标固定指向 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)`；严禁在代码、摩天楼 LED 幕墙、祝福预设、界面文字或导出 2x PNG 海报中硬编码任何公历四位年份或具体月日日期。

## 变量
- [BRAND] — 海滨盛典或主办艺阁名称（默认值：「维港经纬」）。展示于顶部 HUD 徽标、低调底栏落款及导出 2x PNG 纪念海报（原创虚构名称，零真实品牌）。
- [EDITION_LABEL] — 不含年份的常青新年版本副标（默认值：「跨年烟花光影盛典」）。不含任何公历年份或日期的常青节庆徽章。
- [WISH_HEADLINE] — 默认摩天楼 LED 幕墙祝福主标题（默认值：「新年快乐 · 闪耀新程」）。实时同步点亮于临海地标摩天大楼 LED 幕墙，并同步呈现在导出 2x PNG 海报上。
- [WISH_MESSAGE] — 默认维港跨年祝福正文（默认值：「愿金色晨光、静谧海潮与璀璨新程，照亮前行的每一个夜晚。」）。可在天际线祝福工坊实时编辑，投映于建筑 LED 光影幕墙并编码进 `#wish=` 分享链接。
- [WISH_SENDER] — 默认献礼署名或致意落款（默认值：「海滨光影艺舍敬贺」）。同步点亮于副塔建筑幕墙，并工整镌刻于 2x PNG 海报落款区。
- [CREDIT] — 在页脚保留一枚低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-hong-kong-victoria-harbour-new-year（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若替换了变量值，请同步改写每一处标题、段落、标签与画面文案，保持相近篇幅、优雅语气与信息结构；版式、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中在单一内容文件（如 `src/content.ts`）中并按区块分键管理，方便日后无需修改组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-hong-kong-victoria-harbour-new-year?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
