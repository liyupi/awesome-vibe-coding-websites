> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 提示词冲击波生成 3D 界面动效

请严格按照以下规范构建此网站。仅将 [VARIABLES] 替换为你自己的值，其余设计与实现细节保持不变。

## 简介
为 [BRAND] 打造的纯全视口 60fps AI 产品发布级标志性宣传镜头工作室：锐利矢量光标在悬浮磨砂玻璃命令栏中逐字键入 [PROMPT_TEXT] 并按下回车，瞬间在 3D 透视工作区平面上激发出绚丽的径向发光冲击波，将精密建筑蓝图线框一键结晶为鲜活的全彩交互式 Web 界面；内置实时提示词编辑、可选 Web Audio 敲击与冲击波音效合成、本地离线 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web、HyperFrames 与 Remotion 代码。

- 目标受众：打造旗舰发布预告片、官网首屏动效与社交媒体上线短片的 AI 创业团队、开发者工具团队、产品营销人员与动态设计师。
- 核心目标：交付一套博物馆级、开屏即辨识度拉满的提示词到 3D 界面冲击波显现动效，t=0 瞬间即定格于极具电流张力的半结晶高光时刻，在 390px 移动端清爽自适应不拥挤，支持本地无水印 60fps WebM 与 2x PNG 导出，并输出即拷即用的 Web、HyperFrames 与 Remotion 代码。
- 视觉基调：静雅工作区秩序碰撞发光精密光学——温润瓷雾工程画布、剔透磨砂玻璃命令栏与极具爽感的棱镜冲击波物理质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 可部署于任意静态子路径且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），并在 `document.fonts.ready` 解析完成后立即重绘画布。
  - 将默认提示词文案、工作区示例指标、主题与配色预设以及多框架代码片段模板集中保存在 `src/content.ts`。
  - 在挂载时暴露 `window.__vfRenderAt = (t: number) => void`，同步零延迟绘制任意时间戳 `t`（秒）的 Canvas 2D 画面。
  - 配置 Tailwind 字体家族：`display`（`'Plus Jakarta Sans', sans-serif`）、`sans`（`'Inter', sans-serif`）、`mono`（`'JetBrains Mono', monospace`）。

## 变量
- [BRAND] — 虚构工作区产品名称（默认：「澄域工坊」）。显示在结晶生成的 3D 界面顶栏中的原创 AI 工作区或 SaaS 产品名称。
- [PROMPT_TEXT] — 命令栏内输入的提示词（默认：「设计一个静雅营收工作台，内置实时现金流预测曲线」）。在悬浮磨砂玻璃命令栏中逐字键入的自然语言 AI 提示词。
- [WORKSPACE_TITLE] — 结晶仪表盘主标题（默认：「营收趋势预测」）。呈现在 3D 结晶界面核心面板中的简短标题。
- [PRIMARY_METRIC] — 界面核心 KPI 数值（默认：「¥312.8万」）。清晰展示在结晶工作区主卡片中的具体虚构业务指标。
- [ACCENT_COLOR] — 冲击波与界面主强调色 HEX（默认：`#4F46E5`）。驱动冲击波核心光环、回车键发光与实时曲线主线条的电光靛蓝色。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/prompt-to-ui-shockwave-reveal-fx（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与画面文案，保持布局、配色、排版与动效规范不变。
请将所有文案、素材路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/prompt-to-ui-shockwave-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
