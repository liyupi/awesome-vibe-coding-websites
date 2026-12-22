> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 互动字体工作室样本网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（位于 [FOUNDRY_CITY] 的虚构精品独立瑞士字体工作室）打造一座收藏级独立瑞士字体工作室与交互式字体样本网站，发布四款开源许可的自托管字体家族（品牌命名为 [FAMILY_ONE]、[FAMILY_TWO]、Syne Display 与 JetBrains Mono）。视觉体系植根于档案打样米白（#F5F3EE）、铸字油墨黑（#111111）、校对朱砂红（#D9381E）、暗色打样板岩（#141517）以及利落的 1px 网格线（#DCD9D0）。在 1440x900 首屏立即展开五大核心体验：(1) 60px 吸顶瑞士字体工作室顶栏，含几何「Aa」网格标志与 [BRAND] 字标、清晰区块锚点（#tester 字体测试器、#families 字体目录、#glyphs 字形解剖、#licensing 商业授权）、明/暗校样纸切换、「打印样本」触发按钮，以及通过 localStorage 持久化计数的授权购物袋抽屉；(2) 首屏巨幅实时交互字体测试器——可在 4 款内置字体家族间切换，直接点击或输入全宽编辑画布，实时拖动字号（24px–156px）、字重（400–700）、字距（-0.06em 至 +0.12em）、行高（0.88–1.60）、对齐方式、大小写与 OpenType 特性胶囊（等宽数字 `tnum`、连字 `liga`、大写字距），并附一键预设样句（编辑头条、财务账簿、粗野主义海报、代码块）；(3) 四大字体家族目录与排版配对展示，对比每款发布的光学角色、字符集数量、字重阶梯，支持一键「载入测试器」与「加入授权袋」；(4) 交互式字形表与光学解剖检视器——点击 A–Z / a–z / 0–9 / 标点网格中的任意字形，即可在 260px 实时 SVG 度量制图框内检视升部线、大写字母高度、x 高度、基线、降部线以及合成字干/比例参数；(5) 商业字体授权计算器与样本购物袋抽屉（选择使用范围：桌面端 + 网页端 + 应用端，团队规模：独立 1–5 人 / 工作室 6–25 人 / 企业 26–100 人，透明计算一次性永久授权价格，支持加入购物袋与试用包下载摘要并持久化至 localStorage），并配备整洁的 @media print A4 字体样本海报排版与极简工作室页脚（[FOUNDRY_EMAIL]，不含任何日期或年份）。

- 受众：品牌设计师、独立字体工作室、编辑艺术总监、创意工作室及设计系统团队。
- 目标：打造令人惊艳、零图库摄影的纯字体排印展厅，让字体本身成为主角，使每一次滑块拖动都宛如操作瑞士活版校样机。
- 气质：锋利精准、具建筑秩序感、对排印精益求精、收藏级质感——瑞士排印专著与交互式数字样本的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/syne (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces（400、500、600、700）、@fontsource/space-grotesk（400、500、600、700）、@fontsource/syne（500、600、700、800）以及 @fontsource/jetbrains-mono（400、500、700）。
  - 将全部 4 款字体发布定义、测试预设样句、字形解剖度量数据与授权档位表集中存放在 src/content.ts；通过 localStorage 持久化授权购物袋。
  - 包含整洁的 @media print 样本海报样式表，将当前激活的字体展示精准排入 A4 纸面。

## 变量
- [BRAND] — 字体工作室名称（默认值：「核印铸字社」）。虚构的欧洲独立字体工作室名称
- [FOUNDRY_CITY] — 工作室所在城市（默认值：「巴塞尔 · 安特卫普」）。虚构的字体工作室所在地
- [FAMILY_ONE] — 旗舰衬线字体发布名称（默认值：「晨曦光学衬线」）。由自托管 Fraunces 驱动的虚构发布名称
- [FAMILY_TWO] — 旗舰无衬线字体发布名称（默认值：「格律无衬线」）。由自托管 Space Grotesk 驱动的虚构发布名称
- [FOUNDRY_EMAIL] — 授权咨询邮箱（默认值：「licensing@kernefoundry.example」）。虚构的工作室授权联系邮箱
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接，指向 https://vibefather.ai/t/interactive-type-foundry-specimen-site（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和图像描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-type-foundry-specimen-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
