> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 极简瑞士风格排版简历

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[ROLE_TITLE]）打造一座博物馆级瑞士国际排印风格的双模式在线简历与可打印 ATS 简历，所有个人资料整洁集中于 src/content.ts，让任何求职者都能在两分钟内完成履历替换。版面严格遵循 12 列瑞士模块化网格，外露发丝级边框线（1px #141414 / #D6D3CB）、充沛的瑞士排印层级，以及单一高饱和信号红（#E11D2E）结构强调色（支持实时切换国际群青蓝 #1D4ED8、森林铬绿 #047857 或纯粹单色 #111111）：(1) 精密吸顶工具栏（在 @media print 中隐藏）：瑞士花押字索引标志 + [BRAND]、密度切换器（「紧凑一页版」vs「详尽两页版」——动态整洁地展开或收拢项目要点与演讲/出版条目）、4 枚瑞士强调色色块、暗色/纸面对比模式切换，以及醒目的「打印 / 另存 PDF」主操作按钮（`window.print()`）；(2) 瑞士刊头与概要网格（12 列）：左 8 列排布巨幅无衬线姓名（[BRAND]）+ 利落的 [ROLE_TITLE] + 两句高管级个人简介；右 4 列呈现表格式联络坐标（[LOCATION]、带一键复制反馈的 [CONTACT_EMAIL]、作品集/GitHub 链接、求职状态圆点，以及 3 项大号等宽数字职业核心业绩）；(3) 履历编年表（12 列拆分：左 3 列任期与城市，右 9 列职位、虚构公司、精炼职责与可展开的影响力指标——采用「4 年 · 在职」/「3 年」等任期时长，而非写死公历年份）；(4) 精选作品与系统索引：支持按专业领域胶囊筛选（全部 / 设计系统 / 编辑排印 / 前端工程），附利落的建筑感 SVG 指标图与成果数据；(5) 能力矩阵、教育背景与荣誉网格：利落的 3 列排印账簿；(6) 严格 ATS 友好的 @media print CSS：自动隐藏顶部工具栏与筛选胶囊，切换为纯白 A4/US Letter 页边距上的纯黑墨水（`@page { size: A4; margin: 12mm; }`），杜绝尴尬的跨页截断（`break-inside: avoid`），在紧凑模式下整洁输出 1 页，在详尽模式下均衡输出 2 页。

- 受众：追求历久弥新瑞士排印风格在线简历并能一键导出清晰 ATS PDF 的设计总监、资深工程师、产品架构师、品牌策略师与创意从业者。
- 目标：交付一份极具权威感的瑞士国际风格在线简历，既能在浏览器审阅中脱颖而出，也能一键打印出博物馆级 A4/Letter ATS PDF。
- 气质：克制严谨、具建筑秩序、极高易读性、历久弥新——苏黎世/巴塞尔现代主义网格的严密法度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/inter（400、500、600、700、800）与 @fontsource/ibm-plex-mono（400、500）。
  - 将全部个人履历数据（姓名、职位、坐标、经历、精选项目、能力矩阵、教育背景、演讲出版）集中在 src/content.ts，便于用户两分钟完成自定义编辑。
  - 在 src/index.css 中编写专用 @media print CSS，将页面规范排入纯白底黑墨 A4/US Letter 纸张（紧凑模式 1 页，详尽模式 2 页），确保 break-inside: avoid 并隐藏所有界面控件。

## 变量
- [BRAND] — 候选人全名（默认值：「周砚白」）。虚构候选人全名
- [ROLE_TITLE] — 候选人专业头衔（默认值：「首席设计系统与编辑排印设计师」）。资深专业头衔
- [LOCATION] — 所在城市与时区（默认值：「苏黎世 · CET（全球远程）」）。候选人常驻地点
- [CONTACT_EMAIL] — 直达联系邮箱（默认值：「lukas@weber-grid.example」）。虚构联系邮箱
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接，指向 https://vibefather.ai/t/minimalist-swiss-typography-cv（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和图像描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/minimalist-swiss-typography-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
