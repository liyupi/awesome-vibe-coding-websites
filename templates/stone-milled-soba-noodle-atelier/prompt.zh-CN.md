> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 石磨荞麦面工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [CITY] 的 [BRAND] 打造一个宁静的实景照片风格手作日本荞麦面工坊网站（'[HARVEST_NOTE]'、'[SEATING_BADGE]'）。将 4 张真实的侘寂（wabi-sabi）烹饪与石磨摄影作品，与一个交互式荞麦比例与水分工艺实验室、一份精心策划的时令品鉴吧台菜单，以及一个基于 localStorage 的吧台座位预订抽屉相结合。

- 受众：美食旅行者、对米其林感兴趣的食客、日本手工艺爱好者，以及特色餐饮经营者。
- 目标：传达 18-RPM 花岗岩石磨与手切十割荞麦面的静谧精准，同时让食客探索面粉比例、高汤熟成，并预订 8 个桧木吧台座位之一。
- 基调：静谧的京都手工艺克制感——未漂白和纸的温暖、花岗岩粉尘的触感，以及利落的编辑式极简主义。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/786eec94-681b-4260-970b-96ae343dde64/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将每一项品鉴选择、饮食备注和吧台座位预订都干净地持久化到 localStorage，并提供即时交互反馈。

## 变量
- [BRAND] — 手作荞麦面工坊名称（默认：“Kiri & Ishi”）。虚构的石磨荞麦面工艺吧台
- [BRAND_SLUG] — 小写域名标识（默认：“kiriandishi”）。用于工坊电子邮件地址
- [CITY] — 工坊所在城市与都道府县（默认：“Nagano & Tokyo”）。荞麦面磨坊所在地
- [HARVEST_NOTE] — 荞麦收获与石磨规格（默认：“Highland Shin-Soba · Hand-Milled Daily at 16 RPM”）。主视觉工艺副标题
- [SEATING_BADGE] — 吧台座位容量胶囊标签（默认：“8 Hinoki Counter Seats · 40 Bowls Daily”）。不含年份的稀缺性徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接至 https://vibefather.ai/t/stone-milled-soba-noodle-atelier（默认：是；删除此行即可移除）

页面与区块下的文案按默认值撰写。若你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/stone-milled-soba-noodle-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
