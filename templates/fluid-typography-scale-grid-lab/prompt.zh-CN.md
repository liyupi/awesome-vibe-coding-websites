> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 流体排版比例与网格实验室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（“[SYSTEM_TAG]”，默认比例“[DEFAULT_RATIO]”，默认样张标题“[SPECIMEN_TITLE]”）打造的瑞士明朗日光风格排版比例与光学网格工作台。支持计算生产级 CSS `clamp()` 流体字号令牌、在拖拽视口宽度时实时叠加基线网格与 12 列瑞士网格、校验 WCAG 对比度，并导出可直接复制的 CSS / Tailwind / JSON 代码。

- 受众：设计工程师、设计系统架构师、出版物网页设计师，以及打造精致响应式排版的前端开发者。
- 目标：用和谐且符合数学规律的流体响应式排版取代凭感觉设置的像素断点，支持可视化拖拽预览、在真实基线网格下检视，并直接粘贴到 CSS 或 Tailwind 项目中使用。
- 调性：国际主义平面风格（瑞士包豪斯）——温润档案纸底色、醒目的朱红制图强调色、利落的网格几何感，以及零阻力的代码复制体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 @fontsource/instrument-serif (400)、@fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 以及 @fontsource/jetbrains-mono (400, 500, 600)。
  - 使用纯 TypeScript 实现精确的 CSS 线性插值 `clamp(minRem, interceptRem + slopeVw, maxRem)` 生成算法、WCAG 2.1 相对亮度对比度计算，以及实时 CSS / Tailwind / W3C JSON 令牌导出器。

## 变量
- [BRAND] — 排版实验室品牌名（默认：“格律排印室”）。虚构的瑞士风格排版工具名称
- [SYSTEM_TAG] — 顶栏技术规格徽章（默认：“瑞士流体排版 · CSS CLAMP 引擎”）。顶栏中克制的等宽字体徽章
- [DEFAULT_RATIO] — 默认桌面端模数比例标签（默认：“1.333 纯四度”）。初始模数音阶比例
- [SPECIMEN_TITLE] — 默认实时编排样张大标题（默认：“于比例与韵律之间见澄明”）。在实时样张舞台中呈现的示例标题
- [CREDIT] — 在页脚保留一个低调的“Template by VibeFather”链接指向 https://vibefather.ai/t/fluid-typography-scale-grid-lab（默认：保留；删除本行即可移除）

“页面与区块”下的文案均按默认值编写。如果你的变量值不同，请围绕你的设定重写每一处标题、段落、标签与配图——保持相近篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键名索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
