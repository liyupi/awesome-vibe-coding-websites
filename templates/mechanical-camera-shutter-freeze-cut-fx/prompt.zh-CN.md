> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机械相机快门定格硬切特效

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你的自定义内容，其余视觉、架构与交互细节保持不变。

## 简介
一款旗舰级纯全屏 100vw x 100vh 高定秀场画册动效模块，为 [BRAND] 深度融合多叶片机械虹膜光圈闭合快门、钨丝频闪曝光光晕、精密光学取景器 HUD 与银盐接触印相定格停留，搭载确定性 60fps `renderAt(t)` 渲染引擎、可选两段式 Web Audio 机械镜间快门音效、实时参数自定义、浏览器本地离线 60fps WebM 与 2x PNG 导出，以及 Web / HyperFrames / Remotion 三端代码面板。

- 目标受众：为秀场画册、工作室作品集与高端产品发布影片打造具机械触感定格转场的时尚影像导演、创意总监、奢品视觉设计师与视频剪辑师。
- 核心目标：呈现博物馆级时尚画册快门转场，在 1440x900 桌面端与 390x844 移动端于 `t=0` 瞬间即展现标志性光学取景构图，并支持纯净离线视频与静帧导出。
- 整体调性：高定暗房杂志级精密美学——触感十足的阳极氧化金属、温暖钨丝强光、银盐明暗反差与克制优雅的秀场气度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/bodoni-moda (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态 CDN 托管下相对路径解析无误。
  - 在 `src/main.tsx` 中引入 `@fontsource/bodoni-moda/600.css`、`@fontsource/bodoni-moda/700.css`、`@fontsource/inter/400.css`、`@fontsource/inter/500.css`、`@fontsource/inter/600.css`、`@fontsource/jetbrains-mono/400.css`、`@fontsource/jetbrains-mono/500.css` 与 `@fontsource/jetbrains-mono/600.css`，并在首次绘制前等待 `document.fonts.ready`。
  - 在 `src/content.ts` 中集中维护可编辑默认值（[BRAND]、[SCENE_A_TITLE]、[SCENE_B_TITLE]、[TELEMETRY_TAG]、[ACCENT_COLOR]）与 3 套秀场胶片调色预设。
  - 在 `src/engine/shutterCutEngine.ts` 中实现确定性多叶片机械虹膜几何、程序化秀场画册版面、光学取景器 HUD、曝光闪光与银盐接触印相定格渲染器，导出 `renderAt(ctx, width, height, tSeconds, config)` 并绑定至 `window.__vfRenderAt(t)`。
  - 在 `src/engine/audioEngine.ts` 中实现可选两段式 Web Audio 机械镜间快门脆响与阻尼过片齿轮音效合成，在用户主动点击前严格保持静音。

## 变量
- [BRAND] — 时装屋或视觉工作室名称（默认：「镜界工坊」）。蚀刻在取景器边缘与接触印相底片上的高定品牌标识。
- [SCENE_A_TITLE] — 实时版面 A 主标题（默认：「夜幕廓形」）。在 `t=0` 光学取景器内居中框定的高对比度衬线主标题。
- [SCENE_B_TITLE] — 定格版面 B 主标题（默认：「银盐典藏」）。快门闭合闪光后在锐利银盐定格画面中揭示的画册衬线标题。
- [TELEMETRY_TAG] — 取景器曝光遥测读数（默认：`f/1.8 · 1/2000 · ISO 400 · PLATE 24A`）。沿取景器底轨排列的技术光学曝光参数条（严禁包含公历日期）。
- [ACCENT_COLOR] — 提示灯与合焦强调色 HEX（默认：`#D92B2B`）。锐利的光学录制提示红点、合焦确认菱形标与接触印相核样印章强调色。
- [CREDIT] — 在页脚保留一个低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mechanical-camera-shutter-freeze-cut-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请保持相同长度、语气与结构改写所有标题、文案、标签与画面文字；布局、配色、字体与动效规范保持不变。
将全部文案、资源路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mechanical-camera-shutter-freeze-cut-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
