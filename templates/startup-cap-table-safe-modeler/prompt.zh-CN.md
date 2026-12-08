> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 创业公司股权结构表与 SAFE 建模器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个清爽日光风格的瑞士 SaaS 股权结构表与 SAFE 稀释建模工作区（[BRAND]，默认示例 '[COMPANY_SAMPLE]'、'[ROUND_NAME]'、'[POOL_RULE]'）。让创始人能够添加/编辑联合创始人、叠加多个带有估值上限/折扣的 post-money SAFE、切换轮次前与轮次后的期权池扩张、查看精确的 Series A 每股价格与稀释百分比，并测试从 $15M 到 $500M 的退出收益。

- 受众：正在谈判种子轮 SAFE 或 Series A 投资条款清单的初创公司创始人、天使联合体、种子轮 VC 分析师，以及初创公司 CFO。
- 目标：通过透明的股份级数学计算、清爽的瑞士式数据可视化以及即时情景快照，揭开隐藏的 post-money SAFE 叠加稀释与期权池腾挪的迷雾。
- 语调：机构化的瑞士日光式清晰——清爽的白色表面、表格化的等宽字体精度、零深色模式炒作、零营销废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在专用的纯模块（`src/lib/capTableMath.ts`）中实现真正的股权级数学计算：post-money SAFE 所有权 % = safeAmount / effectiveCap（取估值上限与 Series A 折后价格中的较小值），期权池扩容规模通过代数方法求解，使最终未分配的期权池等于目标 post-Series-A %，以及在退出瀑布中比较 1x 非参与型清算优先权与按比例转换。
  - 将自定义场景持久化到 localStorage，并提供真正的一键 CSV Cap Table 下载（`Blob`）和复制 Markdown 摘要。

## 变量
- [BRAND] — 股权建模应用名称（默认：“CapLedger”）。虚构的瑞士金融科技控制台品牌
- [BRAND_SLUG] — 小写域名标识（默认：“capledger”）。用于 CSV 文件名前缀
- [COMPANY_SAMPLE] — 预加载的初创公司示例名称（默认：“Helios Robotics Inc.”）。默认可编辑的初创公司名称
- [ROUND_NAME] — 预加载的定价轮次标签（默认：“Series A · $10.0M @ $40.0M Pre”）。当前融资轮次副标题
- [POOL_RULE] — 默认期权池规则徽章（默认：“10% Post-Money ESOP Refresh”）。期权池 shuffle 模式指示器
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/startup-cap-table-safe-modeler（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/startup-cap-table-safe-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
