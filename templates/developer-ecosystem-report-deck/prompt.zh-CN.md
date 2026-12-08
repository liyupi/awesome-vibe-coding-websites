> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 开发者生态系统报告演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一套 10 页、16:9 的瑞士编辑风格数据新闻《开发者生态系统报告》演示文稿，具备键盘/触摸/网格导航、可折叠的演讲者备注、4 个真正可交互的内联 SVG 数据可视化幻灯片（语言采用矩阵、AI 工作流倍增器探索器、全球薪酬比较器、边缘延迟曲线），以及横向 PDF 打印导出。

- 受众：CTO、开发者工具创始人、VC 研究分析师，以及分享年度或季度基准发现结果的工程组织。
- 目标：呈现一种 unmistakable 的瑞士专著式演示美学，让交互式实时 SVG 图表取代无聊的静态幻灯片。
- 基调：分析性、极其锐利、权威且具编辑风格——结构如同标志性的工程研究出版物。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装（Setup）：
  - npm install

## 变量
- [BRAND] — 研究出版方名称（默认："ForgeIndex Research"）。虚构的工程研究与开发工具组织
- [REPORT_TITLE] — 报告演示文稿标题（默认："State of the Developer Ecosystem"）。16:9 研究演示文稿的主封面标题
- [SAMPLE_SIZE] — 调查样本徽章（默认："68,400 Engineers · 84 Countries"）。封面和方法论幻灯片上展示的基准样本规模
- [EDITION_LABEL] — 版次引导语（默认："Edition VII · Open Engineering Report"）。不标注日历年度的版次标签
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/developer-ecosystem-report-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/developer-ecosystem-report-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
