> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 年度报告数据故事

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为经营 [BUSINESS] 的「[BRAND]」打造的单页年度报告，以滚动数据故事的形式展开七个章节：封面、年度关键数字、七年增长、营收结构、全球据点、来自 [LEADER] 的一封信，以及 PDF 下载。每一章只讲清一个核心事实。报告中的每一项数字、人物与地点均为虚构，并明确标注为示例数据。

- 目标受众：愿意在电脑或手机上花三分钟翻阅年度报告、但并非专业财务分析师的客户、合作伙伴、员工与捐赠人。
- 目标：让读者读完后牢牢记住本年度的四项核心指标及其变化原因，并顺畅下载 PDF 简版报告。
- 语气风格：平实、精准、略带克制的冷峻感，宛如资深商业编辑的手笔。短句行文、采用真实计量单位、剔除公关套话，读来绝不似监管合规申报文件。

## 技术栈
- 框架：Vite 5 + TypeScript（不使用 UI 框架）
- 样式：Tailwind CSS 3.4
- 依赖库：gsap 3 搭配 ScrollTrigger（GSAP Standard，免费且允许商用）、pdf-lib（devDependency，仅用于构建脚本）(MIT)、vite 5 (MIT)、typescript 5 (Apache-2.0)、tailwindcss 3.4、postcss、autoprefixer (MIT)、@fontsource-variable/bodoni-moda (OFL-1.1)、@fontsource-variable/newsreader (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 文件结构：index.html、src/main.ts、src/style.css、src/content.json、src/charts/line.ts、src/charts/bars.ts、src/charts/donut.ts、src/charts/map.ts、src/countup.ts、src/rail.ts、scripts/make-pdf.mjs、public/favicon.svg、public/images/、ASSETS.md。
  - package.json 脚本：dev 为 'vite'；build 为 'node scripts/make-pdf.mjs && tsc --noEmit && vite build'。设置 'type': 'module'。
  - vite.config.ts：base 设为 './'，build.sourcemap 设为 false，build.outDir 设为 'dist'。tsconfig.json：strict 设为 true，resolveJsonModule 设为 true。
  - tailwind.config.js：content 设为 ['./index.html', './src/**/*.ts']；theme.extend.colors 扩展 paper、paper-deep、ink、slate、stone、hairline、accent，对应「设计规范」中的十六进制色值；theme.extend.fontFamily 配置 display 'Bodoni Moda Variable'、read 'Newsreader Variable'、sans 'IBM Plex Sans'，各自补充对应的 serif 或 sans-serif 回退字体。
  - src/main.ts 按顺序导入：@fontsource-variable/bodoni-moda/opsz.css、@fontsource-variable/newsreader/opsz.css、@fontsource-variable/newsreader/opsz-italic.css、@fontsource/ibm-plex-sans/400.css、/500.css、/600.css，最后导入 ./style.css。在 html 上设置 font-optical-sizing: auto。
  - 所有文案与全部数据均集中存放于 src/content.json，顶层键包括 meta、cover、numbers、growth、quarters、mix、offices、letter、download、footer。main.ts 从中填充 DOM，所有图表也直接从中读取数据。改写数据时，各章节数字之间必须保持口径一致。
  - TypeScript 中引用图片须使用 import.meta.env.BASE_URL + 'images/hero.webp'。PDF 下载链接为 ./annual-report.pdf。
  - scripts/make-pdf.mjs 读取 src/content.json 并使用 pdf-lib 生成 public/annual-report.pdf：共 3 页美标信纸尺寸（US Letter），采用 StandardFonts.TimesRoman 与 Helvetica。第 1 页：纸白底色，底部绘制 612×180 pt 钴蓝矩形，排布 [BRAND]、「[REPORT_YEAR] 年度报告」与「示例数据」。第 2 页：四项核心年度数字及以矩形绘制的 8 根季度柱状图。第 3 页：致信正文，使用 widthOfTextAtSize 手动按宽折行。由于标准字体仅支持 WinAnsi 编码，绘制前需将数学减号 U+2212 替换为普通连字符（若含中文字符，请确保 PDF 文本适配对应编码或采用英文版摘要以保证构建无报错）。最终 PDF 体积控制在 100 KB 以内。
  - 全局仅调用一次 gsap.registerPlugin(ScrollTrigger)。将全部动画置于 gsap.matchMedia() 的 '(prefers-reduced-motion: no-preference)' 条件内。初始隐藏状态仅由该代码块内的 JavaScript 设置，从而保证 HTML 与 CSS 默认即呈现完整的最终态。在 document.fonts.ready 与 window load 之后调用 ScrollTrigger.refresh()。
  - 脉冲关键帧与滚动提示关键帧写在 src/style.css 的 @media (prefers-reduced-motion: no-preference) 内部；html 的 scroll-behavior: smooth 亦置于该查询中。视口宽小于 1024px 时，每个章节设置 scroll-margin-top: 56px。

## 变量
- [BRAND] — 公司或机构名称（默认值：「芬马克」）。虚构的公司、非营利组织或基金名称。
- [BUSINESS] — 主营业务简述（默认值：「面向生鲜食品与医药的冷链货运与低温仓储」）。用于重写各章节论点、营收分部、里程碑事件及致信正文。
- [REPORT_YEAR] — 报告年份（默认值：「2025」）。四位数字，以超大号数字排布在封面，并作为图表时间轴的最后一年。
- [LEADER] — 致信人姓名与头衔（默认值：「玛伦·阿尔杜斯，首席执行官」）。虚构人物，可按配图选定姓名或替换为自有肖像。
- [HERO_IMAGE] — 封面摄影文件名（默认值：「hero-cold-yard.webp」）。从素材列表中选择 hero-cold-yard.webp 或 hero-water-tower.webp，或使用自备的下三分之一偏暗的黎明/黄昏宽幅照片，保存至 public/images/hero.webp。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/annual-report-data-story 的小号「Template by VibeFather」署名链接（默认值：yes；删除此行可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签和图片描述，保持相同的篇幅、语气和结构。布局、配色、字体和动效保持不变。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/annual-report-data-story?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
