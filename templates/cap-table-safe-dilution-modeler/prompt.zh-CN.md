> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创业股权表与 SAFE 稀释模拟工作台

请严格按照下方规范从零构建这个网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与技术细节保持不变。

## 简介
一款瑞士日光金融风格的交互式创业股权表（Cap Table）与 SAFE 稀释模拟工作台（[BRAND]），默认预载 [COMPANY_NAME] 的完整融资架构（联合创始人 [FOUNDER_PAIR]，当前主力定价轮次 [PRIMARY_ROUND]，计价币种 [CURRENCY]）。集成实时 Pre-Money 与 Post-Money SAFE 转换计算器、逐轮稀释推演面板、期权池扩容（Option Pool Shuffle）对比滑块、纯代码绘制的 SVG 股权结构瀑布图与退出清算收益曲线，以及支持离线直接运行的 CSV 股权表导出与 Markdown 投资条款清单（Term Sheet）生成器。

- 目标受众：早期创业公司创始人、种子轮与 A 轮投资人、创业财务负责人以及需要推演融资稀释的独立 SaaS 开发者。
- 核心目标：让创始人在浏览器本地即可即时模拟多层 SAFE 叠投、定价轮融资、期权池刷新与退出清算瀑布分配，获得清晰直观的图表反馈与可导出的报告文件。
- 视觉与文案语气：瑞士日光金融精密感——档案纸 matte 浅底、1px 建筑级细描边、严格等宽对齐数字（tabular numerals），搭配克制而果断的钴蓝 / 财政绿 / 信号朱红数据语义，呈现冷静清晰的编辑级专业质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端服务、无服务端代码、无外部 API 调用。
- 项目配置：
  - 在 `vite.config.ts` 中显式设置 `base: './'` 与 `build: { sourcemap: false }`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式，且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/ibm-plex-sans`（400, 500, 600）与 `@fontsource/ibm-plex-mono`（400, 500, 600），并在 `tailwind.config.ts` 中映射为 `font-display`、`font-sans` 与 `font-mono`。
  - 为所有金额、股数、估值上限、回报倍数与持股比例单元格启用 `font-variant-numeric: tabular-nums`。
  - 将全部受变量驱动的公司文案、创始人持股分配、默认 SAFE 批次、定价轮假设与情景预设统一存放在单一文件 `src/content.ts` 中，修改 BRAND、COMPANY_NAME、FOUNDER_PAIR、PRIMARY_ROUND 或 CURRENCY 时全站自动同步更新。
  - 在纯 TypeScript 计算模块 `src/lib/equityEngine.ts` 中实现确定性股权核算逻辑，覆盖 Pre-Money SAFE 转换、Post-Money SAFE 转换、估值上限与折扣价择优计算、期权池扩容迭代求解（融资前扩容 vs 融资后扩容对比）、A 轮 / B 轮新股发行，以及退出收益清算瀑布求解（支持 1x / 1.5x / 2x 非参与分配与附带上限的参与分配优先股）。
  - 使用基于 [BRAND] 派生的键名将用户编辑的模型状态持久化至 `localStorage`，并提供一键「重置默认」按钮；在纯浏览器端通过 Blob 实现真实可用的 CSV 股权表下载、Markdown 投资条款清单下载及一键复制反馈。
  - 所有视图标签、情景预设与弹窗触发均使用语义化 `<button>` 元素或带 `preventDefault` 的 `href="#"`；严禁输出裸 `href="./"` 目录链接。

## 变量
- [BRAND] — 工作台产品名称（默认：「衡格股权」）。显示在顶部瑞士账本导航栏、页面标题与导出文件页眉中
- [COMPANY_NAME] — 模拟的创业公司名称（默认：「隼翼算力科技」）。作为当前股权表主体及导出 CSV / Markdown 文件抬头
- [FOUNDER_PAIR] — 联合创始人姓名（默认：「林知遥 & 陈砚书」）。自动拆分为创始普通股账本明细行
- [PRIMARY_ROUND] — 当前主力定价轮次（默认：「A 轮」）。在稀释模拟工作台中高亮展示的核心定价轮
- [CURRENCY] — 计价币种代码（默认：「USD」）。用于格式化金额的三位币种代码，如 USD、EUR 或 GBP
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接指向 https://vibefather.ai/t/cap-table-safe-dilution-modeler（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均按默认值编写。如果你替换了变量值，请按同等篇幅、语气与信息结构重写全部标题、说明、标签与示例数据；布局、色彩、字体与动效规范保持不变。
请将全部页面文案、数据配置与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块组织键值，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cap-table-safe-dilution-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
