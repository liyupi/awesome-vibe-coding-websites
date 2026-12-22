> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 开发者生态报告演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一套 10 页 16:9 瑞士编辑风数据新闻体「开发者生态报告」演示文稿，支持键盘/触控/总览网格导航、可折叠演讲者备注、4 页真正可交互的内联 SVG 数据可视化页面（语言采用率矩阵、AI 工作流提效倍增探索器、全球薪酬对比器、边缘计算冷启动延迟曲线）以及横向 PDF 打印导出。

- 受众：发布年度或季度基准调研洞察的 CTO、开发者工具创始人、风投研究分析师及工程技术组织。
- 目标：打造辨识度极高的瑞士专著级演示美学，用鲜活可交互的实时 SVG 图表取代枯燥静态的常规幻灯片。
- 调性：理性剖析、犀利克制、权威可信且极具编辑感——犹如一本标志性的工程研究专刊。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - `npm install`

## 变量
- [BRAND] — 研究出版机构名称（默认：「铸数研究院」）。虚构的工程研究与开发者工具调研机构
- [REPORT_TITLE] — 报告文稿主标题（默认：「全球开发者生态现状报告」）。16:9 研究演示文稿的封面主标题
- [SAMPLE_SIZE] — 调研样本徽章（默认：「68,400 名工程师 · 覆盖 84 个国家与地区」）。展示于封面与方法论页的基准样本量
- [EDITION_LABEL] — 刊期眉题标签（默认：「第七版 · 开放工程调研报告」）。无具体日历年份的常青版次标签
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/developer-ecosystem-report-deck（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键名索引，方便日后直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/developer-ecosystem-report-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
