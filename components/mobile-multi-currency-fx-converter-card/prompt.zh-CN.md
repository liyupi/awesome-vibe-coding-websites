> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端多币种实时汇率换算卡片

请严格按照以下规范构建该网站组件。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与动效全部保持一致。

## 简介
一款陈列于纯净浅色磨砂日光展示画布（#F5F7FA）上的移动端即时多币种外汇（FX）换算卡片独立 UI 组件。面向 [BRAND] 打造的瓷白通透卡片将双币种输入槽与一枚 180 度弹簧旋转互换圆球巧妙衔接，提供双向实时等宽数字输入、可展开触感数字键盘、实时中间汇率与手续费省钱对比胶囊，以及支持手指滑动探查的 7 点 SVG 趋势迷你折线图。

- 目标用户：打磨透明多币种换算器、跨境汇款卡片与资金计算器的金融科技产品设计师、移动端界面工程师与前端团队。
- 核心目标：交付一款零外部网络请求的高触感 React + TypeScript 外汇换算原语，内置丝滑币种切换、弹簧互换动效、实时费率省钱计算、交互式 SVG 趋势图探针以及右下角 Controls 与 Code 检视面板。
- 整体调性：清澈、透明、明亮日光感十足的现代金融科技极简主义，兼顾冷静精准。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保所有资源在静态托管环境下使用相对路径且不输出 Source Map。
  - 在 src/main.tsx 中直接引入 '@fontsource-variable/plus-jakarta-sans' 与 '@fontsource-variable/jetbrains-mono'，并在 tailwind.config.ts 中映射为 sans 与 mono 字体族。
  - 将 6 种内置主流币种（USD、EUR、GBP、JPY、CHF、SGD）、确定性本地中间汇率表、7 点相对趋势序列、费率档位配置及默认文案集中存放在 src/content.ts 中，实现零外部汇率 API 请求。
  - 在 src/components/CurrencyBadges.tsx 中使用精细几何图形与独特宝石色调绘制圆形极简 SVG 币种徽章（严禁使用外部国旗 CDN）。
  - 所有互换旋转、键盘滑出展开与数值高光脉冲均通过 @media (prefers-reduced-motion: reduce) 提供无障碍降级保护。

## 变量
- [BRAND] — 虚构金融科技或换汇品牌名（默认：「翠岭汇兑」）。简短原创的多币种品牌名，严禁使用真实汇款或银行品牌。
- [DEFAULT_FROM] — 初始源币种代码（默认：「USD」）。从 USD、EUR、GBP、JPY、CHF、SGD 中选择。
- [DEFAULT_TO] — 初始目标币种代码（默认：「EUR」）。从 USD、EUR、GBP、JPY、CHF、SGD 中选择（与 DEFAULT_FROM 不同）。
- [DEFAULT_AMOUNT] — 初始汇出金额数值（默认：「1000」）。不含币种符号的纯数字字符串，例如 '1000'。
- [CTA_LABEL] — 主操作按钮文案（默认：「锁定当前汇率」）。简明有力的 2 至 6 字换汇操作按钮标签。
- [CREDIT] — 在 Controls 抽屉底部保留一条轻量的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/mobile-multi-currency-fx-converter-card（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按同等字数、语气和结构改写所有标题、标签与说明，同时严格保持布局、配色、字体与动效不变。
请将所有文案、资源路径与链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块分键，方便后续在不改组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-multi-currency-fx-converter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
