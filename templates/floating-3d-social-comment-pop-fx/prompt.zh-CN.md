> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 悬浮 3D 社交评论弹入动效

请严格按照以下规范构建此网站。将 [VARIABLES] 替换为你自己的内容，其余设计、布局与动效保持不变。

## 简介
一个纯舞台式的 60fps 3D 透视悬浮磨砂亚克力评论与回复串弹入动效工作室，融合弹性过冲物理、关键词马克笔动态扫光高亮、实时互动点赞数字跳动、16:9 与 9:16 双画幅构图、浅色/深色/透明三态背景、Web Audio 合成气泡音效、本地 60fps WebM 与 2x PNG 透明导出，以及可一键复制的 Web、HyperFrames 和 Remotion 代码片段。

- 目标受众：需要干净、去平台化、可直接叠加在画面上的动态评论卡片而不想折腾桌面剪辑插件的短视频剪辑师、播客制片人、创始人故事作者与 SaaS 营销团队。
- 核心目标：打造占据视口 90% 以上、清晰度极高的 3D 悬浮玻璃评论堆叠动效，支持实时修改正文/高亮词/互动数、浅色/深色/透明 Alpha 舞台切换、16:9 与 9:16 比例预设、透明通道导出与多框架代码交付。
- 风格语气：清透柔和的晨光磨砂玻璃编辑质感遇上轻快有触感的工作室动效——通透、锐利、富有光学层次且零平台杂音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保编译后的静态产物可通过相对路径稳定加载且不输出 source maps。
  - 在 `src/main.tsx` 中导入 `@fontsource/plus-jakarta-sans` (500, 600, 700)、`@fontsource/inter` (400, 500, 600) 和 `@fontsource/jetbrains-mono` (500, 700)，并在首次 Canvas 文本折行测量前等待 `document.fonts.ready`，确保导出帧精确保持排版与高亮对齐。
  - 将全部默认评论内容、回复串与色彩主题预设集中存放在 `src/content.ts` 中，修改 [BRAND]、[AUTHOR_NAME]、[AUTHOR_HANDLE]、[COMMENT_TEXT]、[HIGHLIGHT_PHRASE] 与 [REACTION_COUNT] 时同步刷新实时 60fps 动效与三个代码标签页。
  - 在 `src/engine/renderComments.ts` 中将整套 60fps 3D 磨砂评论堆叠引擎实现为纯确定性函数 `renderAt(t, config, ctx, width, height)`，覆盖 6.0 秒（360 帧）循环，同时支持 1920x1080（16:9）与 1080x1920（9:16）逻辑尺寸、细腻 3D 仿射倾角视差、智能文本折行并精准计算 [HIGHLIGHT_PHRASE] 的多行高亮包围盒，以及浅色/深色/透明三态背景。
  - 在 `src/audio/synthEngine.ts` 中实现零外部依赖的 Web Audio 音效合成（卡片弹入时的柔和弯音正弦气泡声、马克笔高亮时的轻柔滤波扫纸声以及点赞递增时的清脆晶体滴答声），严格在用户首次交互后启用。
  - 在 `src/export/exporter.ts` 中实现真实客户端本地导出：通过离屏 Canvas `toBlob('image/png')` 导出 2x PNG（16:9 为 3840x2160，9:16 为 2160x3840，透明模式下保留真实 Alpha 通道），并通过 `MediaRecorder` 结合 `captureStream(60)` 步进驱动 `renderAt(t)` 完成全部 360 帧 60fps WebM 录制与实时进度显示。

## 变量
- [BRAND] — 克制的工作室或话题预设标签（默认：「流光热评工作室」）。虚构的工作室或社区预设标识（严禁使用任何真实社交平台名称）。
- [AUTHOR_NAME] — 主评论作者显示名称（默认：「林未央」）。展示在前景主磨砂玻璃卡片上的虚构评论者姓名。
- [AUTHOR_HANDLE] — 主评论作者账号标识（默认：「@mira_builds」）。以等宽字体显示在作者姓名旁的虚构 `@handle`。
- [COMMENT_TEXT] — 主评论正文内容（默认：「切换到确定性 60fps Canvas 渲染后，我们整条成片的制作耗时直接减半——每一帧导出都锐利无比。」）。自动在主卡片内清晰折行的 2–3 行精选评价或讨论文案。
- [HIGHLIGHT_PHRASE] — 马克笔动态高亮片段（默认：「整条成片的制作耗时直接减半」）。必须属于 COMMENT_TEXT 中的精确子串，由动态扫过的荧光马克笔逐帧点亮。
- [REACTION_COUNT] — 点赞互动目标数值（默认：「1842」）。在互动爆发阶段动态向上跳动定格的纯数字目标。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/floating-3d-social-comment-pop-fx 的小号 "Template by VibeFather" 署名链接（默认：是；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签与画面文案；布局、配色、字体和动效规范保持不变。
请将所有文案、资源路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/floating-3d-social-comment-pop-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
