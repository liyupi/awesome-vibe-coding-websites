> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 编辑杂志排版工作室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（刊期主题「[ISSUE_TITLE]」，期号「[ISSUE_NUM]」，出版城市：[CITY]）打造一款博物馆级别的瑞士平面编辑杂志与排版工作台。整体风格灵感源自建筑装帧师的看片灯箱台（温润画廊亚麻桌面背景、锐利 1px 裁切套准标记、典藏棉质纸对页、深邃炭黑油墨与朱砂红编辑点缀），核心为一个可交互的双页摊开杂志跨页画布，内置 6 个完整可编辑跨页（01 封面与书脊、02 目录与版权页眉、03 首字下沉与引文专题长文、04 满版程序化半调/几何艺术图版与评述跨页、05 数据与索引台账、06 版权页与印制规格）。用户可直接点击标题、导语、图注与引文实时编辑；自由切换基线网格、分栏参考线（6/8/12 栏）、页边距/成品裁切线/出血裁切标记与中缝书脊阴影；为每个跨页切换不同版式构图（非对称分割、满版图版、瑞士三栏长文、引文视觉中心）；调节模块化字体比例、行距、字距以及 4 套典藏纸张与油墨版本（瑞士画廊白、温润新闻纸米白、典藏炭黑、陶土专刊）；实时查看排版遥测数据（每行字符数栏宽检测、油墨覆盖率 %、字数统计、预计阅读时长）；并支持导出高清多跨页 `@media print` PDF 册子、2x 高 DPI 跨页 PNG 或 JSON 版式配置文件。

- 目标受众：编辑设计师、独立杂志出版人、创意总监、制作画册的品牌团队以及字体排版爱好者。
- 核心目标：在展现博物馆级瑞士排版纪律与触感印刷工艺的同时，提供一款真正实用的交互式跨页编辑器与印前导出工具。
- 视觉调性：巴塞尔/苏黎世印刷专刊的典雅质感、外科手术般的排版精度、克制而富有触感的纸墨美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond (400, 500, 600, 700, 400-italic)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/content.ts 中围绕建筑光影、材料声学与工业设计工艺主题，精心撰写 6 个连贯且内容丰富的编辑跨页（严禁出现 lorem ipsum 占位文本，严禁出现任何日历日期——仅使用类似「[ISSUE_NUM]」的期号与「01–12」页码）。
  - 使用清晰的 Canvas2D/SVG 构图在跨页内渲染程序化印刷级编辑艺术图版（包豪斯建筑几何、双色调点刻/半调建筑阴影研究、声学波形网格以及植物学字体雕版画），并随所选典藏纸张与油墨配色自动适配着色。
  - 实现实时交互式跨页控制功能：在检查器中（或页面内联）点击编辑文案字段、按跨页切换版式变体（每个跨页提供 3 种不同编辑网格）、排版韵律滑块（展示字号比例、正文大小 pt、行距比例、栏间距 mm、首字下沉开关）、网格叠加开关（8pt 基线、6/8/12 分栏、裁切与出血标记、书脊阴影）、撤销/重做（Undo/Redo）以及 localStorage 本地持久化。
  - 实现真正的离线导出功能：(1) 高 DPI 2x Canvas2D 跨页渲染器，导出当前双页跨页的高清 .png 图片；(2) 专用 @media print 样式表，隐藏工作台界面 chrome，按每页横向一跨页的格式清晰渲染全部 6 个跨页，支持直接另存为 PDF；(3) JSON 刊期保存与载入。
  - 尊重 prefers-reduced-motion 偏好，并确保在 1440x900 与 390x844 分辨率下零控制台报错、零水平溢出。

## 变量
- [BRAND] — 刊物名称（默认值：「折页印社」）。虚构的独立杂志或出版机构名称
- [ISSUE_TITLE] — 本期主题标题（默认值：「空间器作」）。当前载入刊期的编辑专题名称
- [ISSUE_NUM] — 刊期编号标签（默认值：「NO. 09」）。非日期类刊期标识（不含日历日期）
- [CITY] — 出版城市（默认值：「苏黎世」）。印制于刊头与版权页的城市名称
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/editorial-magazine-layout-studio 的小字「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案按上述默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片；布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/editorial-magazine-layout-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
