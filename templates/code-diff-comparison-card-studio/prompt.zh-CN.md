> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 代码 Diff 对比卡片工作室

请严格按照以下规范构建本网站。请将所有 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款纯客户端离线的 2x PNG 与矢量 SVG 语法高亮代码前后 Diff 对比卡片工作室（[BRAND]，示例文件「[SAMPLE_FILE]」，标注「[SAMPLE_CAPTION]」）。采用真正的确定性 LCS 差异算法与语法分词器，在 5 套编辑器主题与 3 种画幅比例下驱动完全一致的实时 SVG 校样、`.svg` 下载以及 2x HTML5 Canvas `.png` 导出。

- 受众：在技术分享帖、更新日志和技术大会演讲中展示代码重构前后的软件工程师、开发者布道师、开源维护者及技术文档作者。
- 目标：完全离线、15 秒内将原始 Before/After 代码片段转化为清晰锐利、极易阅读的 2x 视网膜级 Diff 对比卡片。
- 调性：瑞士排版美学与精密 IDE 校样台的结合——沉静的日光石底画布、锐利清晰的等宽 Diff 语法高亮、克制的祖母绿/珊瑚红变更底带，以及丝滑利落的导出体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 使用相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建零依赖的确定性 LCS 按行 Diff 引擎与轻量级关键字/字符串/注释/数字语法分词器（`src/lib/diffRenderer.ts`），同时为分栏（Split）与统一（Unified）视图生成干净的 SVG `<tspan>` 语法片段，确保实时校样、`.svg` 导出与 2x HTML5 Canvas `.png` 下载 100% 像素级一致。
  - 内置 6 套真实的工程重构预设与基于 localStorage 的「已保存 Diff 卡片」书架。

## 变量
- [BRAND] — 代码 Diff 卡片工作室名称（默认：「码差图板」）。虚构的开发者视觉资产工作室品牌
- [BRAND_SLUG] — 小写文件名前缀（默认：「machaban」）。用于导出的 .png 与 .svg 文件名
- [SAMPLE_FILE] — 默认代码窗口文件名（默认：「src/api/queryOrders.ts」）。显示在代码窗口顶栏中
- [SAMPLE_CAPTION] — 默认重构说明徽章（默认：「用单次索引 JOIN 替代 N+1 循环查询（查询耗时降低 82%）」）。清晰显示在卡片顶部/底部
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/code-diff-comparison-card-studio（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你的变量值不同，请按相同的篇幅、调性与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效须严格保持一致。
请将所有文案、图片路径和链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/code-diff-comparison-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
