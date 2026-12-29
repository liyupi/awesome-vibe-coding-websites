> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 35mm 胶片接触印相片头动效

请严格按照下方规范构建本站点。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
一套纯粹舞台呈现的 60fps 触感模拟 35mm 胶片接触印相片头动效工作室：带齿孔的赛璐珞胶片条支持横排与竖排方向，伴随细腻机械片门微颤、琥珀色边码数字、六幅纯程序化黑白矢量构图、充满表现力的红蜡笔核心画格圈选、丝滑镜头推进标题揭幕、Web Audio 合成放映机咔嗒音效、透明/实色画布切换、本地无水印 60fps WebM 与 2x PNG 导出，以及参数同步的 Web / HyperFrames / Remotion 代码片段。

- 目标受众：追求高审美片头开场的纪录片剪辑师、纪实摄影师、建筑专刊团队、时尚画册视觉团队与独立电影导演。
- 核心目标：以占据 85%+ 视口面积、极具胶片触感的 60fps 35mm 接触印相动效为核心舞台，支持实时杂志风排版自定义、横竖方向切换、确定性时间轴拖动、真透明 WebM/PNG 本地导出，且零外部图片或音频。
- 语气与气质：克制考究的暗房单色编辑工艺——丝绒般银盐影调反差、暖琥珀赛璐珞边码压印、率性蜡笔手工圈选与博物馆级衬线排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源相对路径解析且不输出 Source Map。
  - 在 `src/main.tsx` 本地引入 `@fontsource/cormorant-garamond`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 500、600），并在首次 Canvas 绘制前等待 `document.fonts.ready`。
  - 将默认工作室名称、片头主标题、副标题、虚构胶片边码、蜡笔标记色板、胶片方向选项与背景主题集中维护在单一 `src/content.ts` 文件中。
  - 在 `src/engine/renderContactReelFx.ts` 中实现纯确定性 HTML5 Canvas 2D 渲染器，暴露 `renderAt(ctx, width, height, tSeconds, config)`——涵盖全部 6 格程序化黑白建筑摄影插画、精细齿孔打孔、琥珀色边码数字、多笔触蜡笔圈选动画与 24fps 步进银盐颗粒，确保实时播放、拖动、2x PNG 快照与 60fps WebM 导出 100% 帧级一致。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成机械放映机过片咔嗒声、细腻蜡笔摩擦划擦声与光学快门锁定轻响，严格仅在用户交互后解锁。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion (TSX) 代码片段生成器。

## 变量
- [BRAND] — 工作室或档案室名称（默认：「银盐档案室」）。印刻在核心编辑标题锁版上的虚构摄影工作室、出版机构或影像团体名称。
- [REEL_TITLE] — 片头核心主标题（默认：「静谧巨构」）。镜头推入被圈选胶片画格后浮现的粗体展示衬线标题。
- [SUBTITLE] — 宽字距副标题（默认：「建筑单色影像志 · REEL 04」）。位于主标题下方的简短等宽或宽字距说明语（严禁公历年份）。
- [FILM_STOCK] — 虚构胶片边码型号（默认：「SILVER-400 SAFETY」）。以琥珀色印制在齿孔边缘的虚构黑白胶片规格标识（严禁使用真实胶片商标）。
- [MARKER_COLOR] — 蜡笔圈选高亮 HEX（默认：`#E11D48`）。用于在接触印相表上圈选核心画格的明快暗房标记蜡笔色。
- [CREDIT] — 在展开抽屉底部保留小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/film-strip-contact-sheet-reel-fx（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请按相同长度、语气和结构重写全部标题、段落、标签与说明文案，同时保持布局、色彩、排版与动效规范不变。
将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/film-strip-contact-sheet-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
