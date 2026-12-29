> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 甩镜变速转场动效工作室

请严格按照以下规范构建此网站。仅将 [VARIABLES] 替换为你自己的值，其余设计与实现细节保持不变。

## 简介
为 [BRAND] 打造的纯全视口 60fps 动效舞台与浏览器端导出工具，用于在三组高对比度秀场画册视觉场景之间演示并导出电影级方向性甩镜变速（Whip-Pan Speed Ramp）转场动效，内置真实方向性快门动态模糊拖影、自定义变速曲线、程序化 Web Audio 呼啸风声合成、离线 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web、HyperFrames 与 Remotion 代码。

- 目标受众：制作产品发布片、秀场画册短片与短视频快剪的动态设计师、视频剪辑师、创意总监与创业者。
- 核心目标：交付一套开屏即震撼、可直接用于生产的甩镜变速转场资产，在桌面端与移动端稳定以 60fps 预览，支持实时自定义文案与配色、本地离线导出无水印视频与静帧，并无缝接入 Web、HyperFrames 或 Remotion 工作流。
- 视觉基调：高定秀场画册编辑感——锐利黑白对比、建筑几何秩序、凌厉动势张力与细腻光学质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL)、@fontsource/space-grotesk (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 可作为纯静态资源部署到任意子路径。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/cormorant-garamond`（600、700、600-italic）、`@fontsource/space-grotesk`（500、700）与 `@fontsource/jetbrains-mono`（400、500），并在 `document.fonts.ready` 完成后触发画布首帧重绘。
  - 将所有默认编辑文案、场景配置、配色预设与代码片段生成器集中维护在 `src/content.ts`，修改变量即可同步更新整套工作室。
  - 在挂载时暴露 `window.__vfRenderAt = (t: number) => void`，同步精确渲染任意时间戳 `t`（秒）对应的确定性 60fps Canvas 2D 画面，零异步帧延迟。
  - 配置 Tailwind 主题字体家族：`display`（`'Cormorant Garamond', serif`）、`sans`（`'Space Grotesk', sans-serif`）、`mono`（`'JetBrains Mono', monospace`）。

## 变量
- [BRAND] — 品牌或创意工作室名称（默认：「曦廓工坊」）。显示在画册场景角标中的虚构高定品牌、创意工作室或产品厂牌。
- [SCENE_ONE_TITLE] — 场景一展示标题（默认：「轮廓美学」）。用于开场雪花石骨白画册场景的简短高张力大标题。
- [SCENE_TWO_TITLE] — 场景二展示标题（默认：「墨石独柱」）。用于深邃曜石黑夜秀场景的简短大标题。
- [SCENE_THREE_TITLE] — 场景三展示标题（默认：「朱砂锋裁」）。用于高饱和朱红艺廊场景的简短大标题。
- [ACCENT_COLOR] — 核心视觉强调色 HEX（默认：`#E63928`）。用于秀场构图细线、场景三底色与动态边缘闪光的鲜明朱红色。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/whip-pan-speed-ramp-transition-fx（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与画面文案，保持布局、配色、排版与动效规范不变。
请将所有文案、素材路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
