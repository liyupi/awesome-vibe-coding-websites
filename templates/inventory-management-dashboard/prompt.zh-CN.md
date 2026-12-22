> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 库存管理仪表盘

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款利落实用的多仓库 SKU 库存管理控制台，支持实时仓网切换、库存调整、跨仓调拨、低库存自动补货采购单（PO）创建与收货入库、SVG 仓库库容图表、CSV 导出，以及全部持久化于 `localStorage` 的不可篡改库存流水审计台账。

- 受众：运营经理、硬件与 D2C 品牌创始人，以及构建内部仓储与采购单工具的供应链开发者。
- 目标：打造富有操作手感的真实库存控制工作台，让每一次库存盘点调整、跨仓调拨与采购单收货都在数学上实时更新各仓网 SKU 结余。
- 调性：清晰、实用、利落、可靠——等宽表格化 SKU 编码、一目了然的状态指示，零冗余装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - npm install

## 变量
- [BRAND] — 运营品牌名称（默认：「箱线运营 CrateLine Ops」）。虚构的库存/供应链公司名称
- [PRIMARY_HUB] — 主仓库枢纽（默认：「华东昆山主仓」）。第一履约中心位置
- [SECONDARY_HUB] — 次级仓库枢纽（默认：「华南东莞分仓」）。第二履约中心位置
- [PRODUCT_CATEGORY] — 核心 SKU 品类（默认：「精密音频与桌面外设」）。库存追踪的实体商品领域
- [CURRENCY_SYMBOL] — 估值货币符号（默认：「¥」）。用于单价与库存估值的货币符号
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/inventory-management-dashboard 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签和图像说明——保持相同篇幅、调性与结构。布局、配色、字体与动效保持原样。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/inventory-management-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
