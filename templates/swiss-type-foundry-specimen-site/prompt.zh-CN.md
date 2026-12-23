> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 瑞士字厂字体样本官网

严格按照下方规范构建此网站。请使用你的实际内容替换所有 [VARIABLES]，其余设计与技术细节保持不变。

## 简介
为位于「[CITY_NAME]」的「[FOUNDRY_NAME]」打造一座标志性的 **瑞士国际主义排版风格字厂与交互式字体样本官网**，重点呈现旗舰字族「[FLAGSHIP_FAMILY]」。采用外露黑色细线的严格 12 栏瑞士网格、典藏米白纸底（`#F5F4F0`）、纯粹浓墨黑（`#111111`）与单一瑞士信号朱红强调色（`#E03C28`），并支持一键 **纸白/浓墨反色暗黑模式** 切换。每个区块均具备真实的专业排版实用价值：（1）**纪念碑级可编辑首屏样本**——访客可直接点击 160px 首屏大标题实时键入自定义文案，即时调节字重、字距（`-0.06em` 至 `+0.12em`）、行高与对齐方式；（2）**4 字族交互式排字测试台**——同屏对比内置的 4 套 OFL 开源字族（`Space Grotesk`、`Syne`、`Instrument Serif`、`JetBrains Mono`），支持编辑样本文案、切换多语种试排短句预设（`编辑正文 / 代码片段 / 等宽数字 / 德语 / 法语`）以及实时开关 OpenType 等宽表格数字与大小写变换；（3）**交互式 96 字符字形解剖检查器**——点击任意字符即可将其放大至建筑坐标画布，实时标示大写高度（Cap Height）、X 高度（X-Height）、基线（Baseline）、降部线（Descender）、左右字宽边距（Sidebearings）与 Unicode 十六进制编码；（4）**实时瑞士海报排版工坊**——自定义主标题、网格栏数与朱红/浓墨/纸白配色方案，并一键导出锐利的 2x PNG 海报；（5）**透明席位与网页流量授权计价器**（桌面/网页/App 多选授权 + 团队规模滑块实时算价 + 交互式试用字体包购物车抽屉）；（6）**可直接打印的 `@media print` A4 字体样本单页**。

- 受众：字体设计师、品牌设计工作室、创意机构以及热衷精密排版的编辑设计师。
- 目标：提供刀锋般凌厉的瑞士排版体验，让每一个大标题、字形与样本图表都真正可交互。
- 语气：苏黎世美术馆专著气质：严丝合缝的网格对齐、纪念碑级字号反差、果敢的朱红点缀与零冗余装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/syne (OFL)、@fontsource/instrument-serif (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管所有 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 18+ 个模块化文件，分布于 `src/data/`（`typeFamilies.ts` 4 套内置 OFL 字族元数据、字符集与试排短句预设，`pricingMatrix.ts` 授权计价逻辑）以及 `src/components/`（`SwissHeader.tsx`、`EditableHeroSpecimen.tsx`、`TypeTesterLab.tsx`、`GlyphAnatomyInspector.tsx`、`PosterGenerator.tsx`、`LicenseCalculator.tsx`、`CartDrawer.tsx`）。
  - 确保 `@media print` 样式可输出利落干净的黑白配朱红 A4 字体样本单页。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用规范的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），严禁写入任何外部 CDN URL（源码中不得出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实注册商标名称、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备清晰利落的响应式布局。

## 变量
- [FOUNDRY_NAME] — 字厂名称（默认："格栅字厂"）。虚构独立字体设计厂牌名称
- [FLAGSHIP_FAMILY] — 旗舰字体名（默认："巴塞尔新黑"）。展示在纪念碑级首屏样本中的主推字体名称
- [CITY_NAME] — 所在城市（默认："瑞士·苏黎世"）。展示在版权页与编辑落款中的字厂所在城市
- [CREDIT] — 在页脚保留一处小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/swiss-type-foundry-specimen-site（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构；布局、配色、字体与动效规范维持不变。
请将所有文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/swiss-type-foundry-specimen-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
