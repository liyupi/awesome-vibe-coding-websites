> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SaaS 版本更新日志发布卡片动效

请严格按照下方规范构建本站点。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
一套纯粹舞台呈现的 60fps 暗黑精密 SaaS 产品更新日志与版本发布卡片动效工作室，包含机械翻滚版本号里程表、沿卡片轮廓巡航的发光边框光束、3 条带祖母绿勾选与代码微演示的错峰发布行、Web Audio 清脆和弦音效、透明/纯色背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及参数同步的 Web / HyperFrames / Remotion 代码导出。

- 目标受众：发布高频版本迭代的 SaaS 创始人、独立开发者、开发者关系团队与产品工程师。
- 核心目标：以占据 85%+ 视口空间的单一高辨识度暗黑工程风版本发布卡片动效为核心舞台，提供实时文案自定义、确定性时间轴拖动，以及无水印 WebM/PNG 与代码一键导出。
- 语气与气质：利落锋锐、高水准暗黑 SaaS 工程精密感，融合流光金融级网格微光与祖母绿验证清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源相对路径解析且不输出 Source Map。
  - 在 `src/main.tsx` 本地引入 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 500、600），并在首次 Canvas 绘制前等待 `document.fonts.ready`。
  - 将默认发布文案、版本字符、3 条功能特性、主题模式与强调色样本统一维护在单一 `src/content.ts` 文件中。
  - 在 `src/engine/renderChangelogFx.ts` 中实现纯确定性 Canvas 渲染器，暴露 `renderAt(ctx, width, height, tSeconds, config)`，使 60fps 实时播放、时间轴拖动、2x PNG 快照与 60fps WebM `MediaRecorder` 导出共用同一套渲染管线。
  - 在 `src/engine/sound.ts` 中基于 Web Audio API 合成克制通透的发布提示和弦与轻柔机械里程表拨动声，且严格仅在用户点击交互后解锁音频上下文。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion 代码片段生成器。

## 变量
- [BRAND] — SaaS 产品名称（默认：「脉格云引擎」）。显示在程序化产品几何徽标旁的虚构软件或 SaaS 平台名称。
- [HEADLINE] — 发布卡片标题（默认：「核心引擎更新」）。简短凝练的 2–6 字版本发布标题（严禁包含公历日期或年份）。
- [VERSION] — 语义化版本号（默认：「v2.4.0」）。在机械里程表胶囊中滚动定格的版本号字符串（例如 v2.4.0）。
- [FEATURE_1] — 第一条发布特性（默认：「12ms 边缘查询缓存」）。首条更新日志，右侧配动态延迟折线微演示。
- [FEATURE_2] — 第二条发布特性（默认：「零停机结构在线迁移」）。第二条更新日志，右侧配双节点同步进度微演示。
- [FEATURE_3] — 第三条发布特性（默认：「Webhook 即时回放检视器」）。第三条更新日志，右侧配实时数据包 200 OK 状态脉冲微演示。
- [CREDIT] — 在展开的抽屉底部保留小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/saas-changelog-release-card-motion-fx（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请按相同长度、语气和结构重写全部标题、特性列表与标签，同时保持布局、色彩、排版与动效规范不变。
将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/saas-changelog-release-card-motion-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
