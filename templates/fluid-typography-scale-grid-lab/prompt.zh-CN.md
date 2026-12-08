> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 流体排版比例与网格实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND]（'[SYSTEM_TAG]'，默认 '[DEFAULT_RATIO]'，样张 '[SPECIMEN_TITLE]'）的瑞士日光排版比例与光学网格工作台。计算生产用 CSS `clamp()` 流体令牌，在拖动视口宽度时叠加实时基线与 12 列瑞士网格，检查 WCAG 对比度，并导出可直接复制的 CSS/Tailwind/JSON。

- 受众：设计工程师、设计系统架构师、编辑型网页设计师，以及构建精致响应式排版的前端开发者。
- 目标：用和谐、数学上流畅的响应式排版取代靠猜测的像素断点——你可以直观地拖动查看、对照真实基线网格检查，并直接粘贴到 CSS 或 Tailwind 中。
- 语调：国际主义排版风格（瑞士包豪斯）——温暖的档案纸张质感、醒目的朱红色制图点缀、利落的网格几何，以及毫不费力的复制代码实用性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif (400)、@fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)。
  - 用纯 TypeScript 实现精确的 CSS 线性插值 `clamp(minRem, interceptRem + slopeVw, maxRem)` 生成、WCAG 2.1 相对亮度对比度计算，以及实时的 CSS/Tailwind/W3C JSON token 导出器。

## 变量
- [BRAND] — 字体实验室品牌名称（默认：“GridType Lab”）。虚构的瑞士排版工具名称
- [SYSTEM_TAG] — 页眉技术规格徽章（默认：“SWISS FLUID TYPE · CSS CLAMP ENGINE”）。顶栏中微妙的等宽字体徽章
- [DEFAULT_RATIO] — 默认桌面模块化比例标签（默认：“1.333 Perfect Fourth”）。初始模块化比例
- [SPECIMEN_TITLE] — 默认实时编辑样本标题（默认：“Clarity Through Proportion & Rhythm”）。在实时样本舞台中渲染的起始标题
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接指向 https://vibefather.ai/t/fluid-typography-scale-grid-lab（默认：是；删除此行以移除它）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块键控，以便之后可以在不触及组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/fluid-typography-scale-grid-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
