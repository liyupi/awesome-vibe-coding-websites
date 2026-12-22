> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 可变字体铸造厂字体实验室

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
为 [BRAND] 打造一座博物馆级瑞士可变字体铸造厂与参数化贝塞尔字形解剖实验室，核心展示字体「[TYPEFACE_NAME]」（「[SPECIMEN_WORD]」，「[EDITION_TAG]」）。以苏黎世档案棉纸（`#F4F1EA`）、铸字碳墨（`#141413`）与瑞士朱砂红（`#D9381E`）定调，并支持一键切换深色反白墨印模式。工作台集成了四项深度字体工具：（1）贝塞尔字形解剖实验室（基于真实数学 SVG 三次贝塞尔参数化轮廓引擎，覆盖 16+ 经典主字形——`A, B, E, G, H, K, M, O, Q, R, S, a, e, g, n, &`——可在字重 100–900、字宽 75–125、视觉字号 8–144、倾斜 -14°–0° 与笔画对比度 0–100 间平滑插值，实时呈现曲线上/离曲线锚点、切线手柄、大写高/x 高/升部/降部/基线参考线、视错觉溢出弧线、以 UPM 为单位的竖笔干宽度卡尺、左右字怀框，以及可变轴波浪编排播放器！），（2）杂志样张海报编排器（5 套可编辑瑞士海报网格，支持点击编辑主标题/副题/版权注记、可变轴、字距、行距、行长，以及 OpenType `liga`/`tnum`/`smcp`/`zero` 特性开关），（3）光学瀑布流与微字号可读性测试仪（96pt -> 10pt 阶梯展示，配每行字符数 CPL 遥测与对比度/墨井预览），以及（4）交互式光学字偶距工作台（检视并使用键盘方向键微调 12 组经典字偶对如 `AV`、`To`、`Wa`、`LT`、`ry`、`Qu`，带实时 em 差值读数与字偶距表导出）。支持完整离线导出：2x PNG 样张海报、矢量字形蓝图 `.svg`、CSS `font-variation-settings` 与字偶距 JSON，以及 `@media print` A4 字体铸造厂样张手册。

- 目标受众：品牌设计师、字体设计师、艺术总监、设计教育者，以及打造杂志质感数字产品的前端工程师。
- 目标：交付一款令人惊叹的苏黎世专著级字体工作台，让几何贝塞尔工艺、真实参数化变形与瑞士排版克制之美在首帧即熠熠生辉。
- 语调：博物馆级瑞士现代主义铸字专著：建筑般的精密秩序、温润纸感与锋利细线。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (300, 400, 500, 600, 700)、@fontsource/instrument-serif (400)、@fontsource/inter (300, 400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录中构建 13+ 个模块化 TypeScript 文件：src/engine/（bezierGlyphs.ts 实现覆盖 16+ 字符的真实多母版参数化 SVG 路径与控制点插值；axisAnimator.ts 实现尊重 prefers-reduced-motion 的 60fps 可变轴呼吸编排动画；kerningEngine.ts 字偶距计算引擎）、src/presets/（specimens.ts 含 5 套精选瑞士杂志海报与 6 个命名轴实例，如超细宽体、展示粗体、微字号光学体、杂志斜体）、src/store/（foundryStore.ts 支持 50 步撤销/重做与 localStorage）、src/components/（TopBar.tsx、AxisControlRail.tsx、GlyphAnatomyCanvas.tsx、PosterComposerView.tsx、WaterfallView.tsx、KerningWorkbenchView.tsx、TelemetryFooter.tsx），以及 src/exporters/（exportSpecimen.ts）。
  - 在 src/engine/bezierGlyphs.ts 中为每个字符计算真实的参数化三次贝塞尔轮廓（`M/L/C/Z`），包含精确的 `(x, y)` 曲线上锚点与 `(cx1, cy1, cx2, cy2)` 离曲线切线手柄，使得切换「锚点与手柄」「线框轮廓」「度量参考线」「笔干卡尺」和「字怀边距」时呈现地道字体编辑器级制图精度与实时 UPM（1000 units-per-em）读数。
  - 页面开启即直入招牌的「贝塞尔字形解剖实验室」，展示纪念碑式的双字形剖析（如巨幅 `Rg` 或 `Aa` 样张），配朱砂红度量细线、实时钴蓝/朱砂红贝塞尔切线手柄、笔干宽度卡尺读数（`118 UPM`）以及紧邻的利落实时样张词条，令首帧宛若瑞士设计博物馆展陈。
  - 在 src/exporters/exportSpecimen.ts 中实现完整离线导出：基于洁净 Canvas2D 渲染的 2x 高 DPI PNG 海报/解剖图、独立矢量字形蓝图 `.svg`、CSS `font-variation-settings` 与字偶距 JSON，以及利落的 `@media print` A4 字体样张手册。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证全部 4 个工作室视图、可变轴拖动、反白暗色模式、字偶距键盘微调与导出功能，全程零控制台报错。

## 变量
- [BRAND] — 字体铸造厂名称（默认：「赫尔维蒂铸字厂」）。虚构的瑞士字体铸造厂名
- [TYPEFACE_NAME] — 主推可变字体名称（默认：「新无衬线可变体」）。可变字体展示标题
- [SPECIMEN_WORD] — 默认样张词组（默认：「动态形构」）。样张海报中的可编辑主标题
- [EDITION_TAG] — 档案期号标牌（默认：「样张第 04 号 · 苏黎世」）。专著顶栏标识（不含公历年份）
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/variable-font-foundry-type-lab（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/variable-font-foundry-type-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
