> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 多币种资金管理现金流控制台

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
为 [BRAND] 打造一款清爽的日光编辑风格 CFO 资金管理与多币种跑道控制台，用于管理 [ENTITY_NAME]（[TOTAL_CASH_LABEL]，'[RUNWAY_TARGET]'）。功能包括实时 5 币种合并，配备外汇即期冲击滑块、可交互的 13 周滚动现金流瀑布图 SVG、CFO 情景压力测试、交互式 AP/AR 结算模拟，以及 CSV 导出。

- 受众：初创公司 CFO、财务总监、国际代理机构创始人，以及 B2B 金融科技产品构建者。
- 目标：即时呈现清晰的资产负债表，并提供真正可交互的 13 周流动性建模，摒弃暗色模式加密风格的杂乱感。
- 基调：瑞士企业金融的精准感——宁静的象牙色表面、深森林绿的权威感、锐利如刃的表格化会计列。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真正的客户端 CSV 预测下载（`[BRAND_SLUG]-13wk-treasury.csv`），反映当前基础货币（Base Currency）、外汇即期冲击（FX Spot Shock）百分比、当前压力测试场景（Stress-Test Scenario），以及任何被切换为已结算（Settled）的发票。

## 变量
- [BRAND] — 资金管理平台名称（默认：“Coffre Treasury”）。虚构的 CFO 现金管理品牌
- [BRAND_SLUG] — 导出文件名前缀（默认：“coffre”）。小写 CSV 导出文件名前缀
- [ENTITY_NAME] — 运营公司实体名称（默认：“Vaelor Systems Global Ltd.”）。显示在工作区选择器中
- [TOTAL_CASH_LABEL] — 资金覆盖状态胶囊（默认：“5 Currencies · 4.85% Treasury Yield”）。页眉状态胶囊
- [RUNWAY_TARGET] — 标题级跑道摘要（默认：“22.8 Mo Consolidated Runway”）。基准跑道读数
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/multi-currency-treasury-cashflow-console（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/multi-currency-treasury-cashflow-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
