> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电影级变形镜头炫光扫掠特效

请严格按照以下规范构建此网站。仅将 [VARIABLES] 替换为你自己的值，其余设计与实现细节保持不变。

## 简介
为 [BRAND] 打造的纯 100vw x 100vh 确定性 60fps 光学动效工作室，实时渲染电影级水平钴蓝与琥珀金变形镜头拉丝炫光、多边形六角散景光斑、同心光学色散鬼影环与自然光晕漏光扫掠转场，支持纯黑滤色叠加（Screen-blend）导出模式、浏览器本地离线 60fps WebM 与 2x PNG 下载、可选 Web Audio 泛音微光音效合成，以及可直接复制的 Web、HyperFrames 与 Remotion 代码。

- 目标受众：寻求逼真可直出变形镜头炫光转场与高端光学标题片头的视频剪辑师、美妆与奢品动态设计师及产品发布片导演。
- 核心目标：提供一套锐利且极具物理说服力的变形炫光扫掠特效，开屏即定格于耀眼的高光光学构图，在桌面端与移动端自适应居中排布，支持本地导出可直接滤色叠加的 WebM/PNG，并附带即拷即用的 Web、HyperFrames 与 Remotion 代码。
- 视觉基调：雪花石奢美影院感——通透克制的光学质感、温润矿物珠光优雅、凌厉变形镜头戏剧张力与考究编辑留白。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/playfair-display (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 可部署至任意静态子路径且不产出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/playfair-display`（400、500、600、500-italic）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），并在 `document.fonts.ready` 解析后立即触发高清重绘。
  - 将所有可编辑文案、光学配色预设、散景光斑随机种子与代码生成模板集中保存在 `src/content.ts`。
  - 在挂载时暴露 `window.__vfRenderAt = (t: number) => void`，确保任意时间戳 `t`（秒）都能在单次同步 Canvas 2D 渲染通道中确定性输出。
  - 配置 Tailwind 字体家族：`display`（`'Playfair Display', serif`）、`sans`（`'Plus Jakarta Sans', sans-serif`）、`mono`（`'JetBrains Mono', monospace`）。

## 变量
- [BRAND] — 编辑品牌名称（默认：「奥瑞雅工坊」）。呈现在画册预览主标题锁版中的虚构高奢美妆或产品品牌名。
- [HEADLINE_A] — 初始主视觉标题（默认：「雪石凝光」）。在漏光转场扫掠前呈现的简短优雅展示标题。
- [HEADLINE_B] — 转场后主视觉标题（默认：「纯粹焕采」）。经由金蓝漏光转场扫掠后显现的第二段展示标题。
- [STREAK_COLOR] — 变形炫光拉丝主色 HEX（默认：`#2B7FFF`）。标志性水平变形镜头光学衍射拉丝的深邃钴蓝色。
- [LEAK_COLOR] — 暖调漏光辅色 HEX（默认：`#FF9F38`）。用于边缘有机漏光晕染与暖色散景光斑高光的熔金琥珀色。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/anamorphic-lens-flare-sweep-fx（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与画面文案，保持布局、配色、排版与动效规范不变。
请将所有文案、素材路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/anamorphic-lens-flare-sweep-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
