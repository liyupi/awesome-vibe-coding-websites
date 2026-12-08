> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 博客 CMS 管理面板

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个精致的编辑型无头博客 CMS 管理控制台，包含可筛选的文章库（Post Library）、带格式工具栏和实时阅读预览的分栏式 Markdown 创作工作室（Split-Pane Markdown Authoring Studio）、实时 SEO 与 OpenGraph 卡片检查器（SEO & OpenGraph Card Inspector）、定时队列（Scheduled Queue）、标签/作者目录（Tag/Author directory），以及持久化在 localStorage 中的 YAML-frontmatter Markdown 导出。

- 受众：管理多作者 Markdown 博客的技术编辑、创始人写作者、开发者关系团队和独立数字出版物。
- 目标：提供一个即刻令人愉悦、平静的写作与发布控制室，让创建、排版、优化 SEO 和发布文章都感觉毫不费力。
- 基调：平静的文学编辑式精准——温暖的纸张质感表面、克制的墨色层级，以及零臃肿的企业级 CMS 杂乱感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — CMS / 出版物名称（默认："FolioPress"）。虚构的编辑类博客 CMS 品牌
- [PUBLICATION_DOMAIN] — 线上博客域名（默认："foliopress.journal"）。在 SEO SERP 与 slug 检查器中预览的域名
- [CHIEF_EDITOR] — 默认编辑姓名（默认："Clara Novak"）。虚构的主编账号
- [PRIMARY_TOPIC] — 编辑焦点（默认："Product Design & Architecture"）。起始博客文章的核心主题焦点
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/blog-cms-admin-panel（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/blog-cms-admin-panel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
