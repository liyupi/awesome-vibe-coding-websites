> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 新加坡滨海湾跨年光影影院

严格按照下方规范构建本网站。将所有 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
打造一款电影级、未来奢华质感的全视口 Three.js 3D 滨海湾跨年水畔激光喷泉与烟火盛典，将六大标志性夜色奇观融为一体：由三座宏伟高塔与悬挑空中花园平台构成的临海天际线、雕塑感莲花滨水展馆、发光双螺旋人行长桥、28 颗漂浮在自定义 GLSL 镜面海湾波光上的半透明发光许愿球、编排精密的体积感激光光锥、自海湾喷泉腾起的动态全息水幕午夜倒计时，以及同步齐射的空中花园楼顶烟花。基于清晰模块化的 Vite + React + TypeScript + Tailwind CSS + Three.js 架构，全部可编辑文案集中于单一文件 `src/content.ts`，内置 4 种导演镜头模式（滨海步道、许愿球漂流、空中花园平台、海湾航拍）、基于本地时钟动态推算的无年份跨年倒计时与一键「排练午夜」激光水幕高潮、可互动释放定制许愿球、`#wish=` 哈希链接分享、纯程序化 Web Audio 氛围合成器与庆典渐强配乐、真实 60fps `MediaRecorder` WebM 视频录制、高清 2x PNG 纪念海报导出，以及清爽的 `390px` 移动端底部抽屉控制台。

- 目标受众：未来感高端酒店与滨海度假地标、奢华活动制作团队、创意工作室、企业主办方，以及希望发送定制滨海湾漂浮许愿球跨年祝福链接或展示全屏午夜倒计时影院的个人用户。
- 核心目标：首帧零遮罩直接步入璀璨的滨海湾夜景——三塔悬挑空中花园正喷射金色楼顶烟花、体积感激光光扇掠过夜空、动态海湾喷泉上方亮起全息水幕倒计时、28 颗半透明发光许愿球漂浮在粼粼海湾倒影之间、高空礼花正值盛放；访客可释放专属定制许愿球、排练午夜激光喷泉大典、切换 4 种导演机位、分享 `#wish=` 链接、开关 Web Audio 合成音效，并在完全离线的浏览器中导出 60fps WebM 视频或 2x PNG 纪念海报。
- 氛围基调：未来热带海湾电影美学，暖黑曜石与香槟金交织的暗夜奢华，辅以澄澈冰青全息激光点缀——建筑感十足、诗意而璀璨，拒绝廉价卡通或视觉杂乱。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无任何外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build: { sourcemap: false, target: 'es2020' }`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk，确保静态交付精简高效。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体字重：`Cormorant Garamond`（500、600、700）、`Plus Jakarta Sans`（400、500、600、700）与 `JetBrains Mono`（400、500、600）；严禁请求外部字体 CDN。
  - 将 Three.js 海湾影院拆分为聚焦清晰的 TypeScript 模块置于 `src/scene/` 下（`MarinaEngine.ts`、`SkyGardenSkyline.ts`、`FloatingWishSpheres.ts`、`HolographicWaterCurtain.ts`、`LaserFountainShow.ts`、`RooftopFireworks.ts`、`BayMirrorWater.ts`、`CameraDirector.ts`），程序化 Web Audio 氛围合成器与庆典渐强音效置于 `src/audio/MarinaAudio.ts`，URL 哈希状态编码置于 `src/utils/wishUrl.ts`，动态倒计时逻辑置于 `src/utils/countdown.ts`，离线 60fps WebM 与 2x PNG 海报导出置于 `src/utils/exporter.ts`，全部可编辑文案、光影套曲、镜头预设与社区许愿球祝福集中于单一文件 `src/content.ts`。
  - 初始化 `WebGLRenderer` 时配置 `{ antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true }`（严禁设置 `failIfMajorPerformanceCaveat: true`，确保无头软件 WebGL 始终清晰渲染），启用 `ACESFilmicToneMapping`（`toneMappingExposure: 1.18`），并将像素比上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 使用 Three.js `EffectComposer` 串联 `RenderPass` 与精细调校的 `UnrealBloomPass`（`strength ~0.78`、`radius ~0.56`、`threshold ~0.34`），并内置安全直接渲染兜底，令发光半透明漂浮许愿球、全息水幕投影、空中花园体积激光与楼顶礼花绽放电影级光晕，同时不损 HUD 清晰度或造成黑屏。
  - 实时午夜倒计时必须严格通过 JavaScript `Date` 动态计算，目标固定指向 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)`；严禁在代码、全息水幕、漂浮许愿球、预设文案、界面控件或导出 2x PNG 海报中硬编码任何公历四位年份或具体月日日期。

## 变量
- [BRAND] — 滨海庆典展馆或主办机构名称（默认值：「星湾镜阁」）。展示于顶部 HUD 徽标、低调底栏落款及导出 2x PNG 纪念海报（原创虚构名称，零真实品牌）。
- [EDITION_LABEL] — 不含年份的常青节庆影院副标（默认值：「跨年光影交响」）。不含任何公历年份或日期的常青庆典副题。
- [WISH_HEADLINE] — 默认全息水幕与核心许愿球主标题（默认值：「新年快乐 · 璀璨新章」）。投映于发光全息水幕与前景核心漂浮许愿球，并同步呈现在 2x PNG 海报上。
- [WISH_MESSAGE] — 默认漂浮许愿球祝福正文（默认值：「愿璀璨地平线、无畏好奇心与宁静海潮，点亮前行的每一段崭新篇章。」）。可在许愿球工坊实时编辑，展示于前景核心许愿球与全息水幕，并编码进 `#wish=` 分享链接。
- [WISH_SENDER] — 默认献礼署名或致意落款（默认值：「海湾光影艺舍敬贺」）。展示于全息水幕祝福下方及 2x PNG 纪念海报落款区。
- [CREDIT] — 在页脚保留一枚低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-singapore-marina-bay-new-year-cinema（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若替换了变量值，请同步改写每一处标题、段落、标签与画面文案，保持相近篇幅、优雅语气与信息结构；版式、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中在单一内容文件（如 `src/content.ts`）中并按区块分键管理，方便日后无需修改组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-singapore-marina-bay-new-year-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
