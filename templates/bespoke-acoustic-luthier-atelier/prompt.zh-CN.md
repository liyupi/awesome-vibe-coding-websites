> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 高级声学制琴工坊

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与规范保持不变。

## 简介
为位于 [ATELIER_CITY] 的虚构手工音乐会弦乐器大师制琴工坊 [BRAND] 打造的博物馆级编辑风格网站。首屏以极具明暗对比张力的全幅微距摄影展开——一具手工雕刻并施以琥珀油漆的小提琴琴头卷饰（./images/hero-violin-scroll.webp）跃然眼前，左侧留出沉静克制的烟熏胡桃木暗调空间，承托 Fraunces 展示字体、音木产地标识，以及直通「音木声学共鸣对比器」与「私人定制排期登记」的核心入口。整站顺畅流转于以下核心章节：标志性的「交互式音木声学共鸣对比器」（点击切换 4 种陈化音木——菲耶梅山谷阿尔卑斯云杉、波斯尼亚虎纹枫木、北美红雪松、马达加斯加玫瑰木——实时观看 5 频段 SVG 谐波共鸣曲线在基频温润度、泛音光泽感、音乐厅投射力、延音衰减与运弓/拨弦瞬态之间顺滑变形，并同步呈现密度 kg/m³、声速 m/s 与推荐乐器配对）、精选「工作台乐器典藏馆」（可按小提琴、古典吉他、大提琴、中提琴筛选，展示漆层配方、琴身长度，并配有交互式「加入定制清单」按钮，联动持久化至 localStorage 的滑入式定制排期抽屉）、三章节「工坊制琴工艺图文志」（手工削板与厚薄调校、天然树脂油漆、私密声学室调音）、「自然风干音木窖藏账本」（列明劈裂毛坯料、风干季数与预留状态，绝不出现具体日历年份），以及「私密试音室预约」板块。

- 目标受众：独立制琴大师、精品原声吉他与小提琴制作师、手工乐器工坊及高端传世工艺工作室。
- 核心目标：传递沉静的大师造诣、严谨的声学科学与博物馆级木工之美，将职业演奏家转化为私密试音室预约与高级手工乐器定制客户。
- 语气风格：明暗对照、虔敬、富有触感、声学精准——克雷莫纳制琴工作台与精致室内乐厅的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600, 700)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、4 组音木声学数据集（含谐波响应曲线、密度、声速）、4 款定制乐器型号、3 个工作台制琴工序以及 5 条音木窖藏毛坯记录统一存放在 src/content.ts 中。
  - 将全部 6 张生成的摄影图下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 制琴工坊名称（默认：「贝利尼制琴坊」）。虚构的声学制琴工坊名称
- [ATELIER_CITY] — 工坊所在城市（默认：「意大利北部 · 布雷西亚」）。虚构的欧洲或手工艺名城
- [HERO_HEADLINE] — 首屏标题（默认：「取三十年阿尔卑斯云杉，循声手作。」）。6-10 字诗意工艺展示标题
- [COMMISSION_BASE] — 定制起步价（默认：「€14,500」）。手工乐器定制起步价格
- [ATELIER_EMAIL] — 工坊咨询邮箱（默认：「bench@bottegabellini.example」）。虚构的工坊联络邮箱
- [CREDIT] — 在页脚保留一处小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/bespoke-acoustic-luthier-atelier（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。若你使用了不同的变量值，请同步重写所有标题、段落、标签与配图描述，并保持同等篇幅、语气与结构；布局、配色、字体与动效须严格遵循下文规范。
将全部文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键值组织，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-acoustic-luthier-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
