> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 库存管理仪表盘（Inventory Management Dashboard）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个清晰、可操作的多仓库 SKU 库存管理控制台，具备实时设施切换、库存调整、仓库间调拨、自动低库存补货采购单创建与收货、SVG 仓库容量图表、CSV 导出，以及持久化在 localStorage 中的不可变库存变动审计台账。

- 受众：运营经理、硬件与 D2C 创始人，以及构建内部仓库和采购单工具的供应链开发者。
- 目标：交付一个触感真实、真正可用的库存控制工作区，其中每一次库存调整、调拨和已收货采购单都会以数学方式实时更新各枢纽的 SKU 余额。
- 语气：清晰、实用、利落、可靠——表格化等宽 SKU 编码、可快速浏览的状态指示器，零冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist`。无后端、无服务端代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 运营品牌名称（默认："CrateLine Ops"）。虚构的库存/供应链公司名称
- [PRIMARY_HUB] — 主仓库枢纽（默认："Newark East Hub"）。第一个履约中心位置
- [SECONDARY_HUB] — 次仓库枢纽（默认："Reno West Hub"）。第二个履约中心位置
- [PRODUCT_CATEGORY] — 核心 SKU 领域（默认："Precision Audio & Desk Gear"）。库存中追踪的实物商品
- [CURRENCY_SYMBOL] — 估值货币（默认："$"）。用于单位成本和估值的货币符号
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/inventory-management-dashboard（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/inventory-management-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
