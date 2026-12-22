> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态歌词金句短视频工作室

请严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余部分保持不变。

## 简介
为 [STUDIO_NAME] 打造一座极富表现力、美术馆级的动态歌词金句短视频工作室，默认载入「[SCRIPT_TITLE]」（「[CHOREO_LABEL]」、「[FORMAT_BADGE]」）。整体采用考究的瑞士排版工坊美学（以 `#101115` 沉静影棚黑曜石框起高度艺术指导的编辑画布，呈现凌厉的衬线/无衬线字号反差）：(1) **60fps Canvas2D 上的 6 套独立逐词动态排版引擎** — `3D 透视翻转入场`（词组沿水平基线利落翻转并伴随微景深缩放）、`弹性弹簧堆叠`（词行以沉实弹簧过冲落位，柔和推升上一行金句）、`分割遮罩幕布`（每个词语自隐形水平锐利遮罩中干脆切出）、`电影级虚焦聚实`（诗意柔焦渐锐的氛围显现，伴随字距舒展）、`轨道弧线漂移`（诗句沿优雅的微弧排版基线滑行），以及 `节拍缩放重击`（核心强调词在音乐重拍瞬间以 2.2x 斜体超大展示比例震撼放大！）；(2) **5 套原创内置脚本（100% 原创文案、零版权歌词、零公历日期！）** — `极简匠艺宣言`（「剥离一切喧嚣 / 直至唯有*信号*留存 / 匠艺是看得见的*静默*…」）、`午夜合成器诗篇`、`独立创造者战歌`、`雨窗微光诗行` 与 `高能电子副歌`——任意词组只要用 `*星号*` 包裹，即可瞬间转化为风格化的斜体/强调色动态主角词！；(3) **6 套编辑级视觉美学主题**（`暖调档案胶片纸`、`瑞士粗野墨印`、`液态镀铬暗夜`、`酸性海报青柠`、`丝绒靛蓝颗粒`、`赤陶编辑志`），均配程序化细腻胶片颗粒、环境几何画框线与精选衬线+无衬线字体搭配；(4) **实时程序化 Web Audio BPM 律动伴奏** — 3 套可选背景氛围（`Lo-Fi 电钢琴和弦`、`午夜合成波脉动`、`极简节拍器敲击`），与 BPM（`84–136 BPM`）及时间轴视觉节拍刻度精准锁定；(5) **时间轴脚本编辑器 + 瞬时 `9:16 / 1:1 / 16:9` 画幅重构** — 自由编辑任意词行、切换 `*强调词*`、增删句段、调节单行拍数，并在 18 秒短片中丝滑拖拽预览；(6) **真实离线导出** — 支持真实 `MediaRecorder` `.webm` 视频导出（画面 + 律动伴奏同步封装！）、2x 动态排版海报 `.png` 导出，以及 JSON 脚本导出。

- 受众：独立音乐人、内容创作者、专栏作者、设计工作室与社交媒体叙事者。
- 目标：让动态排版短视频创作既毫不费力又拥有画廊海报级审美——输入金句、用 `*星号*` 标记关键词、挑选编排引擎即可导出真实 WebM 短片。
- 调性：高度艺术指导的排版电影感：戏剧化的衬线/无衬线反差、会呼吸的纸张颗粒与富有节奏的编辑气度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/instrument-serif (400, 400 italic)、@fontsource/space-grotesk (500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)，并等待 document.fonts.ready。
  - 规划 14+ 个模块化 TypeScript 文件，分布于 src/kinetic/（scriptTypes.ts `*强调词*` 解析器与节拍计时引擎、aesthetics.ts 6 套含程序化胶片颗粒与装饰画框标记的完整编辑主题、choreographies.ts 全部 6 套数学化逐词入场 Canvas2D 渲染器、lyricEngine.ts 带微妙镜头呼吸感的 60fps 多画幅画布舞台）、src/audio/（beatGroove.ts 基于 MediaStreamDestination 的 3 套程序化 BPM 伴奏合成器）、src/presets/（scripts.ts 5 套原创脚本）、src/exporters/（webmExporter.ts），以及 src/components/（TopBar.tsx、LyricStage.tsx、ScriptEditor.tsx、StyleInspector.tsx、BeatTimeline.tsx、ExportModal.tsx）。
  - 打开页面即预定位至宣言中段令人屏息的高潮句帧（例如 t=5.4s 的「匠艺是看得见的 *静默*」，呈现强烈的斜体强调词对比、细腻胶片颗粒与节拍指示），让首屏截图宛如美术馆级动态海报！
  - 在 Playwright 的 1440x900、1920x1080 与 390x844 移动端视口下验证全部 6 套动态引擎、6 套视觉美学、5 套脚本、`*强调词*` 实时编辑、9:16/1:1/16:9 画幅重构、音频节拍播放及导出弹窗。

## 变量
- [STUDIO_NAME] — 工作室品牌名（默认：「字脉工坊」）。虚构动态歌词工作室名称
- [SCRIPT_TITLE] — 默认脚本预设（默认：「极简匠艺 · 独白宣言」）。初始载入的金句/歌词短片标题
- [CHOREO_LABEL] — 动效编排徽章（默认：「6 套动态引擎 · BPM 同步」）。动态排版能力标签
- [FORMAT_BADGE] — 画幅比例徽章（默认：「9:16 · 1:1 · 16:9 WebM」）。视频画幅格式标签
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/kinetic-lyric-quote-reel-studio 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同字数、调性与结构改写每一处标题、段落、标签与图像。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kinetic-lyric-quote-reel-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
