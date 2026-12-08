> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 建筑书籍出版商演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份 10 页、16:9 的暖色博物馆亚麻风独立建筑图书出版商目录与编辑提案演示文稿，面向 [BRAND]（'[SEASON_LIST]'、'[PRINT_CRAFT]'、'[DIST_BADGE]'）。包含一个交互式瑞士平摊装订与纸张克重书脊宽度可视化 SVG、精选专著聚焦卡片，以及一个实时胶印印量与赞助人预购利润建模器。

- 受众：博物馆书店采购、委托制作专著的建筑工作室、艺术图书分销商，以及印刷版赞助人。
- 目标：以苏黎世建筑出版社目录般的触感克制，展示实体印刷工艺与透明的图书出版单位经济模型。
- 基调：博物馆专著般的静谧——暖色未涂布棉纸、清晰衬线书籍制作字体排印、朱红色布面书脊点缀，以及触感工艺的诚实。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口严格锁定为无溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），以及在 390x844 移动端上的响应式垂直幻灯片堆叠。

## 变量
- [BRAND] — 建筑类图书出版商名称（默认："Quarto & Spine"）。虚构的独立建筑出版社
- [BRAND_SLUG] — 小写域名标识（默认："quartospine"）。用于行业目录联系邮箱
- [SEASON_LIST] — 目录季节标题（默认："Autumn Edition · Architectural Monographs"）。不含年份的季节标签
- [PRINT_CRAFT] — 核心书籍制作印刷规格（默认："Tritone Offset · Exposed Linen Spine · 150 gsm"）。封面工艺副标题
- [DIST_BADGE] — 书店发行资质（默认："58 Museum Bookshops · Editions of 2,500"）。不含年份的覆盖范围胶囊标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/architecture-book-publisher-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/architecture-book-publisher-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
