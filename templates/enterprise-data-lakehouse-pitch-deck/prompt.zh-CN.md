> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 企业数据湖仓（Enterprise Data Lakehouse）推介演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份为 [BRAND] 打造的 10 页 16:9 交互式 B 轮投资者演示文稿，展示 [ENGINE_NAME] 实现“[HERO_METRIC]”。将高对比度的数据工程架构清晰度与三个实时交互模块（查询延迟与扫描成本模拟器、可点击的解耦湖仓架构图、仓库迁移 TCO 计算器）相结合，并提供完整的键盘/PDF 演示人体工学。

- 受众：评估开放表湖仓经济性的企业基础设施风投、首席数据官和平台工程高管。
- 目标：证明为何解耦的零拷贝开放表计算能打破云仓库锁定，并将分析支出削减 60% 以上。
- 基调：系统工程的权威感——清晰的表格化基准、严谨的碳黑与橘橙对比、零废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 将所有 10 张幻灯片、10TB/100TB/500TB 查询基准、4 层架构详情、TCO 计算器默认值和演讲者备注集中放在 src/content.ts 中，并以 [BRAND]、[BRAND_SLUG]、[ENGINE_NAME]、[ROUND_LABEL] 和 [HERO_METRIC] 为键
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 UI 栏/模态框/备注，并以精确的 16:9 横向尺寸渲染所有 10 张幻灯片，使用 break-after: page

## 变量
- [BRAND] — 数据平台公司名称（默认："StrataLake"）。虚构的数据湖仓品牌
- [BRAND_SLUG] — 小写域名标识（默认："stratalake"）。用于联系邮箱和 SQL CLI 片段
- [ENGINE_NAME] — 查询引擎核心名称（默认："StrataVec Rust Execution Engine"）。旗舰执行引擎名称
- [ROUND_LABEL] — 融资阶段眉标（默认："Series B · Open-Table Data Infrastructure"）。机密演示文稿徽章
- [HERO_METRIC] — 主视觉基准证明（默认："5.8x Faster BI Queries · 64% Lower TCO"）。封面幻灯片上的锚点指标
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/enterprise-data-lakehouse-pitch-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/enterprise-data-lakehouse-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
