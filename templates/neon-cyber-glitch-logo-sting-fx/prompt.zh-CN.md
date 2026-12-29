> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 霓虹赛博故障片头标志动效

请严格按照下方规范构建本站点。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
一套纯粹舞台呈现的 60fps 高压动能片头标志动效工作室：同心分段激光环向中心聚拢并引爆锐利的 RGB 色散切片冲击波，瞬间定格可编辑的几何切角徽标单字、粗体频道主标题与宽字距副标，搭配 Web Audio 合成次低音重击、透明/纯黑画布切换、本地无水印 60fps WebM 与 2x PNG 导出，以及参数实时同步的 Web / HyperFrames / Remotion 代码片段。

- 目标受众：需要高频复用高燃片头标志动效的电竞赛事转播团队、游戏视频创作者、创意技术开发者、电子音乐厂牌与暗色产品发布剪辑师。
- 核心目标：呈现占据 85%+ 视口空间、帧级精确的 60fps 确定性片头标志画布，支持实时文案与双霓虹配色自定义、时间轴拖动、真透明 Alpha 视频/PNG 本地导出，且零外部依赖。
- 语气与气质：高压战术电竞精密感——深邃黑曜虚空、电光伏特绿与激光青几何构造、刀锋级色散错切以及干脆利落的机械爆发速度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/chakra-petch (OFL)、@fontsource/space-grotesk (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源相对路径解析且不输出 Source Map。
  - 在 `src/main.tsx` 本地引入 `@fontsource/chakra-petch`（字重 600、700）、`@fontsource/space-grotesk`（字重 500、700）与 `@fontsource/jetbrains-mono`（字重 500、600），并在首次 Canvas 绘制前等待 `document.fonts.ready`。
  - 将默认徽标字母、频道标题、副标文案、双霓虹预设色板、画幅比例与背景模式集中维护在单一 `src/content.ts` 文件中。
  - 在 `src/engine/renderStingFx.ts` 中实现纯确定性 Canvas 2D 渲染器，导出 `renderAt(ctx, width, height, tSeconds, config)`，使 60fps 实时动画、时间轴拖动、透明 2x PNG 快照与 60fps WebM `MediaRecorder` 录制保持完全一致的帧级输出。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成蓄能上升扫频、深沉次低音重击与锐利故障切片瞬态音，严格仅在用户显式交互后初始化并开启。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion (TSX) 代码生成器。

## 变量
- [BRAND] — 频道或品牌主标题（默认：「雷霆核域」）。冲击波爆发后定格呈现的简短粗体频道、战队或工作室名称。
- [MONOGRAM] — 徽标缩写字母（默认：「SK」）。居中显示在几何切角霓虹徽章内部的 1 至 3 位大写字母。
- [TAGLINE] — 宽字距副标题（默认：「战术竞技视觉信号」）。位于主标题与发光脉冲分隔条下方的简短说明语。
- [PRIMARY_COLOR] — 主霓虹强调色 HEX（默认：`#CCFF00`）。用于主激光弧环、徽章核心描边与色散前缘的高压领衔色。
- [SECONDARY_COLOR] — 副霓虹强调色 HEX（默认：`#00F0FF`）。用于反向旋转标线环、青色 RGB 色散错位层与四角准星的互补激光色。
- [CREDIT] — 在展开抽屉底部保留小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/neon-cyber-glitch-logo-sting-fx（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请按相同长度、语气和结构重写全部标题、标签与说明文案，同时保持布局、色彩、排版与动效规范不变。
将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/neon-cyber-glitch-logo-sting-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
