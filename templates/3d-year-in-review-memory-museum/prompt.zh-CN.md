> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 年度回顾记忆博物馆

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、架构与交互细节保持不变。

## 简介
一座静谧而极具美术馆水准的 Three.js 3D 暖光建筑洞石与玻璃年度回顾记忆博物馆，专为伴侣、家庭或创意团队打造。访客可通过第一人称平滑漫步或开启自动建筑导览，穿梭于 12 间精心策展的月度展厅展位（Month 01 至 Month 12），在月光拱顶玻璃天窗与暖琥珀轨道射灯交织的光影下，品读可定制的装裱程序化矢量艺术画作（亦支持完全留在浏览器本地的私密照片上传）、拉丝黄铜里程碑铭牌与年度感悟随笔。点击任意展位即可实时编辑标题、故事、地点标签、颜料主题色或更换本地照片；全部定制内容均可序列化进可分享的 `#wrapped=` 漫游链接，并配有柔和的程序化 Web Audio 毡音钢琴馆内和弦声景、浏览器离线 60fps 漫游 WebM 视频录制、高清 2x PNG 展览纪念卡片导出，以及利落的 `390px` 移动端底部抽屉。

- 目标受众：纪念共同走过一年的伴侣、珍藏四季点滴的家庭、发布年度作品回顾的创意工作室，以及希望分享交互式 `#wrapped=` 新年纪念链接的设计师与创作者。
- 核心目标：从第一帧即步入令人屏息的暖光罗马洞石建筑展厅中殿——暖琥珀画作射灯光池与银色天窗月光在磨砂石材地面交相倒映——让访客零后端即可流畅漫步 12 间月度记忆展位、点击任一装裱画作细读或定制里程碑故事与画作、私密装裱本地照片、一键切换伴侣/家庭/团队三套展览策展包、复制 `#wrapped=` 导览链接、聆听柔和馆内钢琴和弦，并离线导出 60fps 漫游 WebM 短片或 2x PNG 展览纪念卡片。
- 品牌气质：建筑美术馆级轻奢、温润罗马洞石与典藏暖纸质感配以古韵黄铜与静谧月夜天窗——克制、富触感、具编辑画册格调且饱含私密温情，绝非冷暗游戏房间或杂乱界面。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `build.rollupOptions.output.manualChunks` 将 `three` 拆分为独立 vendor chunk，确保静态构建产物轻盈可靠。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：Cormorant Garamond (500, 600, 700)、Plus Jakarta Sans (400, 500, 600, 700) 与 JetBrains Mono (400, 500, 600)；严禁引用任何外部字体 CDN。
  - 将 Three.js 建筑博物馆拆分为清晰的模块化 TypeScript 文件置于 `src/scene/` 下（`MuseumEngine.ts`、`TravertineArchitecture.ts`、`MonthlyGalleryBays.ts`、`ProceduralArtworkFactory.ts`、`MuseumCameraRig.ts`），柔和毡音钢琴 Web Audio 合成置于 `src/audio/MuseumAudio.ts`，URL Hash 序列化置于 `src/utils/wrappedUrl.ts`，离线 60fps 漫游 WebM 与 2x PNG 展览纪念卡片导出置于 `src/utils/exporter.ts`，全部可编辑界面文案、3 套完整 12 月策展内容包（伴侣、家庭、团队）、机位视角与颜料色板集中维护于单一文件 `src/content.ts`。
  - 初始化 `WebGLRenderer`：`antialias: true`、`powerPreference: 'high-performance'`、`preserveDrawingBuffer: true`（确保 2x PNG 展览纪念卡片抓取不黑屏且 60fps `MediaRecorder` WebM 视频流稳定）、`ACESFilmicToneMapping`（`toneMappingExposure: 1.12`）、`PCFSoftShadowMap` 实现柔和美术馆光影衰减，并将 `pixelRatio` 上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 通过 Three.js `EffectComposer` 组合 `RenderPass` 与克制暖光 `UnrealBloomPass`（strength 约 0.38、radius 约 0.48、threshold 约 0.72），令 2700K 暖色轨道射灯灯头、黄铜铭牌微光、嵌入式地面导引光带与月光玻璃天窗光束散发建筑摄影级柔和辉光，而不冲淡清晰洞石肌理与装裱画作细节。
  - 全部展厅铭牌、展览标语、章节标识、预设故事与导出纪念卡片均须保持 100% 长青——统一使用 `Month 01` 至 `Month 12`（第一月至第十二月）、四季章节、今年与新年快乐，严禁在任何位置写死四位公历年份或具体公历月日日期字样。

## 变量
- [BRAND] — 记忆展馆或艺术空间名称（默认：「曦石记忆美术馆」）。呈现于顶部暖纸建筑感页眉徽标、展馆入口主墙标题及导出 2x PNG 纪念卡片。
- [EDITION_LABEL] — 长青展览章节副标（默认：「此岁 · 十二章」）。不含任何公历年份或日期的长青回顾展标签。
- [EXHIBITION_TITLE] — 年度回顾主展标题（默认：「暖光里的十二章」）。镌刻于博物馆圆形中庭基座、页眉抽屉及 2x PNG 纪念画卡的主展览标题。
- [EXHIBITION_SUBTITLE] — 展览策展导语（默认：「十二段温柔时光，珍藏共度的清晨、晴朗远行与留在心底的瞬间。」）。展示于展览信息面板、中庭致词与导出纪念卡的可编辑寄语。
- [CURATOR_SIGNATURE] — 伴侣、家庭或团队策展署名（默认：「林川与苏禾 联合策展」）。呈现于展馆献词铭牌、静谧落款及导出 2x PNG 展览纪念卡。
- [CREDIT] — 在页脚保留低调的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-year-in-review-memory-museum（默认：开启；删除此行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请保持同等长度、语气与信息结构改写全部标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，确保日后替换内容无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-year-in-review-memory-museum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
