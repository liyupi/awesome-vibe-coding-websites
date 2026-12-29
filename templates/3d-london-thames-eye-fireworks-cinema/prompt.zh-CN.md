> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 伦敦泰晤士摩天轮烟花盛典

严格按照下方规范构建本网站。将所有 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
打造一款电影级、全视口 Three.js 3D 伦敦泰晤士河畔跨年午夜烟花交响盛典，将四大地标奇观融为一体：装有环轮径向烟花发射架的巨型悬臂发光摩天轮、带有四面背光罗马数字钟盘与联动指针的哥特式河岸钟楼、倾泻金色瀑布烟花的拱形发光石桥，以及实时倒映每一簇礼花与灯火的自定义 GLSL 粼粼泰晤士河水面。内置 12 响威斯敏斯特风古铜报时大钟（同步触发直接从巨型发光摩天轮轮缘与辐条向外放射的环形礼花烟火）、4 种导演镜头视角（南岸水畔、游船视界、钟楼航拍、摩天轮特写）、基于本地时钟动态推算的跨年倒计时（附一键「排练午夜」12 响终场演练）、支持 `#wish=` 哈希链接分享的夜空悬浮投影祝福、纯代码程序化 Web Audio 钟声与烟花交响配乐、离线 60fps WebM 视频录制、高清 2x PNG 纪念海报导出，以及 390px 移动端底部抽屉控制台。

- 目标受众：活动制作方、高端酒店与文旅集团、创意工作室，以及希望发送定制伦敦河畔跨年祝福链接或搭建现场午夜倒计时大屏的个人与品牌。
- 核心目标：首帧零遮罩直接呈现璀璨的伦敦河畔夜景——发光摩天轮正迸射金色径向礼花、哥特钟楼四面钟盘散发琥珀暖光、石桥金色瀑布倾泻在粼粼泰晤士河倒影之上，夜空已有高空礼花盛放；访客可编排烟花套曲、敲响 12 响钟声、定制夜空投影祝福、复制 `#wish=` 分享链接、开关程序化 Web Audio 音效，并在完全离线的浏览器中导出 60fps WebM 视频或 2x PNG 纪念海报。
- 氛围基调：宏伟的伦敦泰晤士河畔电影美学，温润暗夜奢华与交响乐般的午夜礼赞——建筑感十足、克制华贵，拒绝廉价卡通与视觉杂乱。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无任何外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk，确保静态部署精简高效。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体字重：`Cormorant Garamond`（500、600、700）、`Plus Jakarta Sans`（400、500、600、700）与 `JetBrains Mono`（400、500、600）；严禁加载任何外部字体 CDN。
  - 将 Three.js 场景以模块化 TypeScript 文件组织于 `src/scene/` 下（`ThamesEngine.ts`、`ObservationWheel.ts`、`GothicClocktower.ts`、`ThamesRiverWater.ts`、`WheelFireworksCinema.ts`、`SkyProjectionBanner.ts`、`CameraDirector.ts`），程序化 Web Audio 威斯敏斯特钟声与烟花配乐放在 `src/audio/ThamesAudio.ts`，URL 哈希持久化放在 `src/utils/wishUrl.ts`，离线 WebM 与 2x PNG 海报导出放在 `src/utils/exporter.ts`，全部可编辑文案、烟花套曲、镜头预设与祝福模板集中存放在单一文件 `src/content.ts`。
  - 初始化 `WebGLRenderer` 时开启 `antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（确保 2x PNG 海报导出与 60fps `MediaRecorder` WebM 录屏始终捕获清晰帧），启用 `ACESFilmicToneMapping`（`toneMappingExposure: 1.18`），像素比上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 使用 Three.js `EffectComposer` 串联 `RenderPass` 与精细调校的 `UnrealBloomPass`（`strength ~0.80`、`radius ~0.58`、`threshold ~0.35`），令摩天轮环形焰火、河面金色瀑布、背光哥特钟盘与垂柳烟花拖尾呈现浓郁电影级辉光，同时保证文字清晰不发糊。
  - 实时午夜倒计时必须严格通过 JavaScript `new Date()` 动态计算，目标固定指向 `new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0)`；严禁在代码、夜空投影、祝福预设、界面文案或导出海报中硬编码任何公历四位年份或具体月日日期。

## 变量
- [BRAND] — 河畔盛典或主办机构名称（默认值：「英伦夜冕」）。展示于顶部 HUD 徽标、河岸底栏落款及导出 2x PNG 纪念海报。
- [EDITION_LABEL] — 不含年份的常青节庆版本标签（默认值：「新年典藏版」）。不含任何公历年份的常青节庆徽标。
- [WISH_HEADLINE] — 默认夜空投影祝福主标题（默认值：「新年快乐 · 礼赞新程」）。点亮于哥特钟楼与巨型摩天轮之间的伦敦夜空，并同步呈现在 2x PNG 纪念海报上。
- [WISH_MESSAGE] — 默认泰晤士河畔祝福正文（默认值：「愿每一记午夜钟鸣，都为你点亮奇遇、温情与璀璨新程。」）。可在祝福工坊中实时编辑，并编码进可分享的 `#wish=` URL 链接。
- [WISH_SENDER] — 默认献礼落款或署名人（默认值：「南岸艺舍敬贺」）。展示于悬浮夜空投影下方及 2x PNG 纪念海报落款区。
- [CREDIT] — 在页脚保留一枚低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-london-thames-eye-fireworks-cinema（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若替换了变量值，请同步改写每一处标题、段落、标签与画面文案，保持相近篇幅、优雅语气与信息结构；版式、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中在单一内容文件（如 `src/content.ts`）中并按区块分键管理，方便日后无需修改组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-london-thames-eye-fireworks-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
