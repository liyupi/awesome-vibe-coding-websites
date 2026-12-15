> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 可变字体铸造实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个博物馆级瑞士可变字体铸造厂与参数化贝塞尔字形解剖工作室，展示 '[TYPEFACE_NAME]'（'[SPECIMEN_WORD]'、'[EDITION_TAG]'）。采用苏黎世档案棉麻色（`#F4F1EA`）、碳墨铸造厂墨色（`#141413`）和瑞士朱红（`#D9381E`）配色，并配有即时深墨反色切换，该工作台融合四大深度字体排印工具：(1) 贝塞尔字形解剖实验室（一个真正的数学 SVG 三次贝塞尔参数化轮廓引擎，覆盖 16+ 个标志性主字形——`A, B, E, G, H, K, M, O, Q, R, S, a, e, g, n, &`——可在 Weight 100–900、Width 75–125、Optical Size 8–144、Slant -14°–0° 和 Stroke Contrast 0–100 之间干净插值，实时显示曲线上/曲线外锚点节点、切线手柄、大写高度/x 高度/上伸部/下伸部/基线参考线、过冲弧线、以 units-per-em 为单位的垂直竖干宽度卡尺、侧边距框，以及一个动画轴波编排播放器！），(2) 编辑式样张海报排版器（5 个可编辑的瑞士海报网格，点击即可编辑标题/导语/版权页、可变轴、字距、行距、行宽，以及 OpenType `liga`/`tnum`/`smcp`/`zero` 开关），(3) 光学瀑布与微可读性测试器（96pt -> 10pt 阶梯，带 CPL 行宽遥测和对比度/墨陷预览），以及 (4) 交互式光学字距工作台（使用键盘方向键检查和微调 12 组经典字距对，如 `AV`、`To`、`Wa`、`LT`、`ry`、`Qu`，带实时 em 单位差值读数和实时字距表导出）。完全离线导出 2x PNG 样张海报、矢量字形蓝图 `.svg`、CSS `font-variation-settings` + 字距 JSON，以及 `@media print` A4 铸造厂样张表。

- 受众：打造编辑类数字产品的品牌设计师、字体排印师、艺术总监、设计教育工作者和前端工程师。
- 目标：交付一个令人惊叹的苏黎世专著式字体排印工作台，让几何贝塞尔工艺、真正的参数化变形和瑞士编辑式克制在第一帧就大放异彩。
- 基调：博物馆级瑞士现代主义铸造厂专著：建筑般的精确、可触摸的纸张温度、锐利如剃刀的发丝线。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（300、400、500、600、700）、@fontsource/instrument-serif（400）、@fontsource/inter（300、400、500、600、700）以及 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/（bezierGlyphs.ts 包含真正的多轴参数化 SVG 路径与跨 16+ 字符的控制点插值，axisAnimator.ts 用于平滑 60fps 可变轴呼吸/编排并遵循 prefers-reduced-motion，kerningEngine.ts）、src/presets/（specimens.ts 包含 5 张精选瑞士编辑风格海报和 6 个命名轴实例，如 Hairline Extended、Display Heavy、Optical Micro、Italic Editorial）、src/store/（foundryStore.ts 包含 50 步撤销/重做和 localStorage）、src/components/（TopBar.tsx、AxisControlRail.tsx、GlyphAnatomyCanvas.tsx、PosterComposerView.tsx、WaterfallView.tsx、KerningWorkbenchView.tsx、TelemetryFooter.tsx）以及 src/exporters/（exportSpecimen.ts）中架构 13+ 个模块化 TypeScript 文件。
  - 在 src/engine/bezierGlyphs.ts 中，为每个字符计算真正的参数化三次贝塞尔轮廓（`M/L/C/Z`），包含精确的 `(x, y)` 曲线上锚点和 `(cx1, cy1, cx2, cy2)` 曲线外切线手柄，以便切换 'Anchors & Handles'、'Outline Wireframe'、'Metric Guides'、'Stem Calipers' 和 'Sidebearings' 时，能渲染出真实的字体编辑器制图精度，并带有实时 UPM（1000 units-per-em）测量值。
  - 直接打开到标志性的 Bezier Glyph Anatomy Lab，展示一个纪念碑式的分割字形研究（例如巨大的 `Rg` 或 `Aa` 样本），带有朱红色度量细线、实时青色/朱红色贝塞尔切线手柄、竖干卡尺读数（`118 UPM`），以及相邻的清晰实时样本词横幅，使第一帧看起来像瑞士设计博物馆展品。
  - 在 src/exporters/exportSpecimen.ts 中实现完整的离线导出：通过干净的 Canvas2D 渲染进行高 DPI 2x PNG 海报/解剖图捕获、独立矢量 Glyph Blueprint `.svg`、CSS `font-variation-settings` + 字距对 JSON，以及干净的 `@media print` A4 Foundry Specimen Book。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下，对所有 4 个工作室视图、轴拖动、墨色反转深色模式、字距键盘微调以及导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 铸造厂名称（默认：“Helvetia Foundry”）。虚构的瑞士字体铸造厂名称
- [TYPEFACE_NAME] — 精选字体标题（默认：“Neue Grotesk Var”）。可变字体显示名称
- [SPECIMEN_WORD] — 默认样张短语（默认：“KINETIC FORM”）。样张海报中可编辑的标题
- [EDITION_TAG] — 档案版本行（默认：“SPECIMEN NO. 04 · ZURICH”）。专著页眉标签（不含日历年份）
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/variable-font-foundry-type-lab（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/variable-font-foundry-type-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
