> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 滚动联动文字渐显高亮组件

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你的目标内容，其余结构、视觉与交互保持原样。

## 简介
为 [BRAND]（[PASSAGE_LABEL]）打造的展馆级零外框独立滚动联动文字渐显高亮 UI 组件，居中置于曜石黑精密网格展台（#090A0D）之上，大号展示级宣言文本随进度从 18% 低调灰墨平滑点亮至 100% 亮白，并在核心短语上触发渐变高亮强调；交互上集成鼠标滚轮驱动、点击任意词条跳转、内置触感进度滑轨以及平滑自动巡航切换。

- 目标受众：打造滚动驱动叙事排版与细腻微交互体验的前端开发者、设计工程师与暗黑精密风格 SaaS 产品团队。
- 核心目标：以辨识度极高的中段点亮态（约 56%）直接呈现一套零外框滚动文字渐显组件，内置滚轮微调、可拖拽滑轨、实时参数面板以及可直接嵌入项目的 TSX 源码。
- 整体气质：精密暗黑编辑工程感——冷峻克制、静谧通透、富有光感与韵律节奏。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 产出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态子路径部署正常且不生成 source map。
  - 在 src/main.tsx 中直接引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500），严禁任何外部 CDN 字体链接。
  - 在 src/hooks/useScrollHighlight.ts 中基于 requestAnimationFrame 实现临界阻尼进度平滑插值与可选自动巡航播放，并完整响应 prefers-reduced-motion。
  - 将 3 段原创宣言文本（含结构化强调短语分段）、渐变色预设、变量默认值与可复制 TSX 代码片段集中维护在 src/content.ts 中。
  - 在 src/utils/sound.ts 中纯通过 Web Audio API 合成可选的微弱刻度音效，当离散词条点亮阈值越过 0.85 时触发，且严格在首次用户交互后初始化 AudioContext。
  - 在固定于右下角（fixed bottom-4 right-4）的 Controls/Code/Credit 浮层外层容器上添加精确 HTML 属性 data-vf-stage-chrome，以便自动封面截屏与演示录屏时干净隐藏外围控制条。

## 变量
- [BRAND] — 产品或工作室名称（默认：「矢核引擎」）。用于页面标题与顶部紧凑段落状态眉标。
- [PASSAGE_LABEL] — 宣言章节标签（默认：「架构手记」）。显示在顶部精密网格细线单元格内的简短技术标签。
- [ACCENT_START] — 强调渐变起始十六进制色值（默认：「#38BDF8」）。用于宣言核心短语高亮与触感进度条起点。
- [ACCENT_END] — 强调渐变终止十六进制色值（默认：「#A78BFA」）。用于宣言核心短语渐变收尾与滑轨微光。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/scroll-linked-text-opacity-highlighter（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面内容，同时保持布局、色彩、字体与动效不变。
请将所有文案、图片路径与链接集中维护在一个内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
