> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 植物温室提案演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个 10 页 16:9 的交互式建筑与植物温室提案演示文稿，以四幅照片级写实的建筑图版为核心，支持键盘/触摸/网格导航、可折叠的演讲者备注、一个交互式生物群落微气候区探索页、一个交互式 SVG 季节性日照与结构桁架页，以及全演示文稿 PDF 打印模式。

- 受众：评估可持续植物温室提案的市政文化委员会、慈善信托人、博物馆馆长和建筑竞赛评审团。
- 目标：直接在浏览器中呈现一个气势恢宏、富有质感、可交互的 16:9 演示体验，采用博物馆级摄影，零静态 PowerPoint 杂乱元素。
- 基调：建筑感、从容克制、富有诗意又结构严谨——扎根于木结构工程、被动式采光和活态生态。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist`。无后端、无服务端代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 建筑事务所名称（默认：“Solstice & Timber”）。虚构的建筑与景观设计工作室
- [PROJECT_TITLE] — 温室项目名称（默认：“Verdant Hall Civic Conservatory”）。拟建植物玻璃温室的名称
- [CITY] — 市政场地位置（默认：“Vancouver, British Columbia”）。植物园场地的城市与地区
- [LEAD_ARCHITECT] — 首席建筑师（默认：“Claire Vance, Principal Architect”）。虚构的首席建筑师姓名与头衔
- [TOTAL_BUDGET] — 资本预算标题（默认：“$38.4M”）。拟议的分阶段建设预算
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/botanical-conservatory-proposal-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/botanical-conservatory-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
