> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 阅读记录与书籍高亮应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款零边框暖纸感、移动优先的 PWA 阅读记录与书籍高亮笔记本（[BRAND]，面向 [READER_NAME]，每日目标 '[DAILY_GOAL]'，'[STREAK_LABEL]'）。让读者一键记录每日阅读页数、用彩色页边标签捕捉书中段落、查看 12 周阅读连续热力图、浏览精选书架，并将所有书籍摘录导出为整洁的 Markdown —— 100% 持久化于 localStorage。

- 受众：热衷非虚构与虚构作品的读者、研究人员、读书会成员，以及设计高留存移动消费级 PWA 的独立开发者。
- 目标：交付一款极具触感、沉静的移动阅读应用，打开即直达今日书籍进度与摘录捕捉，没有任何杂乱元素或伪造的 iPhone 外壳。
- 基调：温暖文学亚麻般的沉静 —— 触感纸色调、清晰衬线书籍标题、宽裕的 48px 触控目标，以及零干扰的整洁感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/literata (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/literata（400、500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建为真正的零边框（ZERO-BEZEL）响应式移动端 PWA：在 390x844 移动端尺寸下呈现边到边、原生质感的布局，底部固定 4 标签停靠栏（`Reading`、`Highlights`、`Shelf`、`Stats`），并优雅适配到 1440x900 下干净居中的多栏桌面阅读画布，不包含任何虚假的手机模型边框或黑色边框。
  - 将所有书籍、已记录页面、阅读会话历史和捕获的高亮持久化到 localStorage，并提供真正的一键 Markdown 高亮下载/复制。

## 变量
- [BRAND] — 阅读伴侣 PWA 名称（默认："FolioMark"）。虚构的温暖移动阅读应用
- [BRAND_SLUG] — 小写域名标识（默认："foliomark"）。用于导出的 markdown 文件名
- [DAILY_GOAL] — 每日页数目标文本（默认："30 pages / day"）。显示在每日阅读圆环中
- [READER_NAME] — 读者名字（默认："Clara"）。顶栏中的温暖问候语
- [STREAK_LABEL] — 当前阅读习惯连续天数（默认："14-Day Reading Streak"）。页眉习惯徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/reading-log-book-highlights-app（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
