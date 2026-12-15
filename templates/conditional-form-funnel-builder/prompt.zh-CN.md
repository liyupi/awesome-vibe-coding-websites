> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 条件表单与漏斗构建器（Conditional Form & Funnel Builder）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个为 [BRAND] 打造的精致轻编辑风格条件表单与分支逻辑漏斗工作室（默认漏斗 '[FUNNEL_NAME]'，主题 '[THEME_NAME]'，基准 '[COMPLETION_KPI]'）。采用清爽的瓷白色、暖雾面板、深黑曜石字体、钴蓝逻辑边缘和祖母绿转化徽章，将实时交互式多步骤表单舞台置于画面 1 的正中央，同时让构建者在 4 个同步标签页中拥有完整控制权：(1) 'Build' — 左侧步骤大纲（拖拽/重排，从 12 种区块类型中添加/复制/删除步骤），中间是由当前主题（Editorial Ivory、Obsidian Dark、Forest Studio、Warm Sand、Cobalt Crisp）设计的实时交互式 WYSIWYG 步骤卡片，右侧是步骤属性、选项权重/分数与主题定制器；(2) 'Logic Graph' — 可交互缩放/拖拽的 SVG 节点流程图，可视化每个步骤和条件分支箭头（例如 `Role == VP/Founder` → 祖母绿 VIP 分支，`Score < 30` → Self-Serve 路径），并支持内联规则创建/编辑，直接控制运行时执行；(3) 'Play Preview' — 完整的交互式桌面/移动端受访者运行器，支持真实键盘导航（`A/B/C`、`Enter`）、动画进度条、实时计算的线索分数/报价价格、真实条件跳转和本地响应捕获；以及 (4) 'Insights' — 按步骤的转化漏斗流失条形图、分支拆分明细和可搜索的响应台账（当你在 Preview 中完成测试运行时立即更新！）。包含 4 个预加载的旗舰漏斗、撤销/重做 + localStorage，以及真正的离线导出（独立单文件 `.html` 可工作表单、React `.tsx` 组件、JSON Schema 和 `.csv` 响应）。

- 受众：构建交互式线索漏斗的 SaaS 创始人、增长营销人员、代理机构、产品研究人员和独立开发者。
- 目标：交付一个干净、真正可用的可视化表单 + 分支逻辑构建器，在画面 1 上感觉毫不费力，并可离线导出可直接部署的 HTML/React 代码。
- 基调：干净的现代 SaaS 编辑工艺、锐利的交互清晰度、零杂乱表单构建器臃肿。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/plus-jakarta-sans（400、500、600、700）、@fontsource/cormorant-garamond（500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个真正的条件分支与评分运行时引擎（src/engine/funnelEngine.ts），评估有序逻辑规则（equals、includes、gte、lte、always）以计算下一步 ID 并运行数值分数/报价总计——由 Logic Graph 可视化器、实时 Play Preview 运行器和导出的独立 HTML 生成器完全相同地使用。
  - 在 src/content.ts 中编写 4 个完整的、高工艺的多步骤漏斗模板（每个 7–9 步，具有真实分支路径、评分权重和 12 个种子模拟响应——零日历日期，使用相对响应标签如 `R-1042` 和持续时间如 `48s`！）：(1) Enterprise Demo Qualifier（加载时默认），(2) Product-Market Fit Survey，(3) Custom Agency Quote Calculator，(4) Conference Speaker Application。
  - 构建一个交互式可拖拽 SVG 逻辑流程图（src/components/LogicGraph.tsx），渲染带有类别徽章的步骤节点、标注条件谓词（`if score >= 60`）的弯曲彩色贝塞尔边、点击编辑规则弹出框、自动布局按钮和循环保护。
  - 实现真正的离线 Export Studio 模态框，生成：(1) 一个自包含的单文件 `.html` 交互式表单，内嵌 CSS/JS 分支逻辑，(2) 一个干净的 React + Tailwind `.tsx` 组件，(3) JSON Schema 定义，以及 (4) `.csv` 响应表下载。
  - 尊重 prefers-reduced-motion，并确保在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 表单工作室品牌名称（默认："FlowForm"）。虚构的表单与漏斗工作室名称
- [FUNNEL_NAME] — 默认漏斗模板名称（默认："Enterprise Demo Qualifier"）。初始激活的多步骤表单标题
- [THEME_NAME] — 默认视觉主题标签（默认："Editorial Ivory"）。初始受访者主题预设
- [COMPLETION_KPI] — 摘要转化率胶囊标签（默认："74.2% Completion"）。漏斗完成率指示器
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/conditional-form-funnel-builder（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/conditional-form-funnel-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
