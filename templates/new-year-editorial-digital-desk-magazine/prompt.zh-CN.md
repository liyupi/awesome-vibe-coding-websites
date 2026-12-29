> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年典藏数字案头杂志

请严格按照以下规范完整构建该网站。仅将所有 [VARIABLES] 替换为你自己的内容，其余布局、色彩、字体与交互细节保持不变。

## 简介
为 [BRAND]（[ISSUE_LABEL]）打造的博物馆级创刊新年数字编辑杂志与年度长文特辑。整体呈现如同搬入浏览器的典藏级精装案头年鉴：开篇为香槟金烫压衬线刊头封面与原创天文植物铜版风格 SVG 封面版画，继以主编卷首语与四篇排版考究的深度长文（配可点击的交互式旁注、独立拉引语及四幅定制 SVG 章节版画），收尾以交互式读者新年手账单页与典藏版权页。站点内置吸顶纤细阅读进度条、侧滑建筑感目录抽屉、支持 localStorage 持久化的象牙纸/复古棕/曜石夜三态阅读主题切换、正文字号缩放、干净的 @media print 专著打印样式表，以及集中管理全部文案的单一内容文件 src/content.ts。

- 目标受众：发布新年特刊、年度专著、思想宣言或典藏数字杂志的创始人、设计工作室、文学编辑、专栏作者与独立创作者。
- 核心目标：在桌面端与移动端营造宛若精装独立刊物的沉静、触感阅读体验，同时支持通过 src/content.ts 快速替换整期内容并一键打印为整洁的 PDF 专著册。
- 语气风格：克制、雅致、精准且饱含温润的辞旧迎新仪式感——接近国际典藏季刊与凸版印刷专著，绝无浮夸营销口号或硬编码公历年份日期。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/newsreader (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保静态构建产物在任意子路径下直接运行且不生成 source map。
  - 在 src/main.tsx 中自托管引入 Fontsource 字体：Cormorant Garamond（400、500、600、700、400-italic、600-italic）、Newsreader（400、500、600、400-italic）、DM Sans（400、500、600）以及 JetBrains Mono（400、500）。
  - 在 src/index.css 的 :root / [data-theme='ivory' | 'sepia' | 'night'] 上定义三套语义化 CSS 变量主题（--paper、--surface、--ink、--ink-muted、--gold、--gold-bright、--vermilion、--rule、--plate-bg），配合 240ms 平滑色值过渡以及 3% 不透明度的内联 SVG feTurbulence 棉纸肌理叠加层。
  - 将全部编辑文案、刊头字段、封面导览、卷首信、章节段落、行内注释锚点、旁注条目、拉引语、章节元数据、手账默认值与版权页名单统一收纳在一个强类型模块 src/content.ts 中。
  - 在 src/index.css 中编写专用 @media print 样式表：隐藏交互控件（顶部阅读栏、目录抽屉、主题切换与进度条），强制白纸炭黑高对比排版，将交互式旁注转为清晰可见的编号编辑注释，并对 SVG 版画、拉引语与章节标题施加 break-inside: avoid。

## 变量
- [BRAND] — 刊物刊头名称（默认值：「晨曦年鉴」）。展示于烫金封面刊头、吸顶导航栏与版权页的虚构编辑杂志或工作室出版物名称。
- [ISSUE_LABEL] — 常青刊号与版本副题（默认值：「年鉴第壹辑 · 新年特刊」）。采用刊号或节令标识的常青版本行，严禁包含硬编码公历年份。
- [COVER_HEADLINE] — 封面主打专题标题（默认值：「新序之构：在静谧处重启日常」）。位于创刊封面烫金刊头下方的主视觉展示标题。
- [EDITOR_NAME] — 主编署名（默认值：「沈清和」）。用于卷首信手写签名与印刷版权页的虚构主编姓名。
- [CITY_EDITION] — 编辑部驻地印记（默认值：「日内瓦与京都案头」）。呈现于封面书眉栏与典藏版权页的出版地标识。
- [CREDIT] — 在页脚保留一行克制的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-editorial-digital-desk-magazine（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。当你替换变量值时，请同步改写每一处标题、段落、标签与配图说明——保持同等篇幅、语气与结构；布局、配色、字体与动效严格按规范保留。
所有文案、图片路径与链接均集中存放于单一内容文件（例如 `src/content.ts`），按区块键值组织，便于日后不改组件即可整期换稿。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-editorial-digital-desk-magazine?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
