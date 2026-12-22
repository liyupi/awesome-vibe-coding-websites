> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 股票交易仪表盘

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
构建 [BRAND]，一款真正可运行的本地模拟盘交易终端。首屏渲染时，[PRIMARY_ISSUER]（[PRIMARY_SYMBOL]）已处于行情活跃的模拟市场中，账户初始即持有三笔仓位。若未传入自定义值，请严格沿用默认变量。全部面板共享同一套模拟行情数据源。务必在工作区显著保留提示语「模拟交易，不构成投资建议」。

- 目标受众：正在演练各类委托订单机制的学生，以及基于本地行情流构建交易工作台的开发者。
- 核心目标：访客可以观察价格走势、提交与撤销委托订单，并在行情推进时实时看到账户权益变化。
- 视觉调性：精炼克制的专业交易台标签、带正负号的精确报价，以及直白清晰的操作结果反馈。

## 技术栈
- 框架：Vite + React + TypeScript
- 样式：原生 CSS（Vanilla CSS）
- 依赖库：React 与 React DOM (MIT)、Vite (MIT)、TypeScript (Apache-2.0)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中设置 base 为 './'，生产环境 sourcemap 设为 false。所有图形均以本地 SVG 或 CSS 绘制。
  - 将变量默认值与文案集中维护于单一内容模块中；将种子数据生成、行情跳动与模拟撮合执行封装在可独立替换的 marketAdapter.ts 文件中。
  - 在 localStorage 中持久化带版本号的账户与行情快照（含挂单、成交记录、当前选中标的与图表设置）。仅在首次访问时写入初始种子数据，并对损坏的存储内容具备容错恢复能力。

## 变量
- [BRAND] — 交易台名称（默认值：「铆线交易台」）
- [PRIMARY_ISSUER] — 主展示发行公司（默认值：「维兰铸造科技」）
- [PRIMARY_SYMBOL] — 主展示合成股票代码（默认值：「VYL.X7」）
- [OPENING_CASH] — 初始美元现金（默认值：「24500」）
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接并指向 https://vibefather.ai/t/stock-trading-dashboard（默认值：yes；删除此行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请按相同篇幅、语气与结构重写每一处标题、段落、标签与视觉内容；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/stock-trading-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
