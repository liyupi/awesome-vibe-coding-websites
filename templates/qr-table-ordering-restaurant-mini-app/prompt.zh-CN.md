> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 扫码点餐餐厅小程序

请严格按照下方规范构建本应用。将 [VARIABLES] 替换为你自己的内容，其余所有布局、视觉与交互细节保持不变。

## 简介
一款面向 [BRAND]（[CUISINE_SUBTITLE]）的移动优先扫码点餐与多人拼桌小程序，门店位于 [LOCATION]。食客扫描餐桌二维码后直接进入 [TABLE_CODE] 点餐会话，浏览搭配原创 SVG 美食插画的分类菜单，在底部抽屉中自定义辣度、分量与加料，与同桌好友协作使用多人共享购物车，实时追踪后厨出餐进度，并在餐后通过明细账单完成 AA 均摊或按人分账结账。

- 目标受众：使用智能手机单人就餐或 2 至 6 人聚餐的堂食顾客，以及在桌面端体验完整扫码点餐闭环的餐饮创业者与产品团队。
- 核心目标：借助确定性的本地状态管理，打造从菜单浏览、多人拼单、后厨实时进度追踪到分账结账的零摩擦触感餐饮体验。
- 整体基调：温暖、诱人、从容且富有待客温度——如同精致印刷的小酒馆纸质菜单与利落现代餐饮伴侣的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保在任意子路径下静态托管均可正常运行且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/index.css` 中定义自定义 CSS 变量、弹簧缓动曲线（`--ease-spring: cubic-bezier(0.22, 1, 0.36, 1)`）以及 `prefers-reduced-motion` 降级规则。
  - 将所有餐厅品牌信息、菜单分类、14 道菜品、规格加料项、同桌食客角色、初始共享购物车、初始后厨批次及演示场景预设集中存放在 `src/content.ts` 中，替换变量即可整站同步更新。
  - 将共享购物车条目、当前点餐食客、后厨出餐批次、小费比例、分账模式及每位食客的付款状态持久化到以品牌名派生的 `localStorage` 键中，并提供一键「重置餐桌」功能。
  - 采用与 React 状态同步的哈希路由（`#/`、`#/kitchen`、`#/bill`），使每个内部标签页与场景切换按钮都能同步更新 URL 哈希并支持直接访问打开。

## 变量
- [BRAND] — 餐厅名称（默认值：「藏红花窑炉小馆」）。显示在顶部栏、桌码凭证与结账小票中的虚构餐厅名称。
- [CUISINE_SUBTITLE] — 菜系副标题（默认值：「木火地中海与香料厨房」）。位于餐厅名称下方的简短餐饮标语。
- [LOCATION] — 门店地址（默认值：「梧桐庭院 214 号」）。显示在门店信息抽屉与结账小票上的虚构街道地址。
- [TABLE_CODE] — 默认桌号（默认值：「08 号桌 · 庭院卡座」）。显示在当前就餐会话顶部的餐桌标识。
- [CURRENCY] — 货币符号（默认值：「¥」）。配合等宽数字（`tabular-nums`）格式用于菜单价格、购物车与分账小票的价格前缀。
- [CREDIT] — 在页脚保留低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/qr-table-ordering-restaurant-mini-app（默认值：yes；删除此行可移除署名）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请同步重写对应的标题、文案、标签与插画说明——保持相近长度、语气与结构；布局、配色、字体与动效严格沿用下文规范。
将全部文案、素材路径与链接集中放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/qr-table-ordering-restaurant-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
