> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 博客 CMS 管理面板

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款雅致的编辑级无头博客 CMS 管理控制台，内置可筛选的文章库、配备格式工具栏与实时阅读器预览的双栏 Markdown 写作工作室、实时 SEO 与 OpenGraph 卡片检查器、定时发布队列、标签与作者名录，以及支持 YAML Frontmatter 导出的本地持久化（localStorage）Markdown 管理能力。

- 目标受众：技术编辑、创始人写作者、开发者关系团队，以及运营多作者 Markdown 博客的独立数字出版物。
- 核心目标：提供一个即刻令人愉悦、沉静专注的写作与发布中控台，让文章创作、排版、SEO 优化与发布全流程顺滑无阻。
- 视觉基调：沉静的文学出版级精准美学——暖调纸面层次、克制的墨色层级，彻底摒弃臃肿的企业级 CMS 杂讯。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - `npm install`

## 变量
- [BRAND] — CMS / 出版物名称（默认：「素笺出版」）。原创编辑类博客 CMS 品牌名
- [PUBLICATION_DOMAIN] — 线上博客域名（默认：「sujian.journal」）。用于 SEO 搜索结果预览与 Slug 检查器的展示域名
- [CHIEF_EDITOR] — 默认主编姓名（默认：「林清岚」）。原创执行主编账号
- [PRIMARY_TOPIC] — 编辑内容主题（默认：「产品设计与系统架构」）。默认示例文章的核心选题方向
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/blog-cms-admin-panel（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/blog-cms-admin-panel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
