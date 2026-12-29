> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端极速三步结账折叠卡片

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯净零多余外壳的独立「移动端极速三步结账折叠卡片」UI 组件，居中呈现于明亮的磨砂日光展台（#F5F7FA）之上，商品为 [PRODUCT_NAME]（[SUBTOTAL]），收件人 [CUSTOMER_NAME]，收货地址 [SHIPPING_CITY]。三步交互式手风琴流程（1. 收货信息 -> 2. 配送时效 -> 3. 支付方式）在首屏即打开于高辨识度进行态（第一步已利落折叠为翡翠绿汇总行，第二步展开展示实时计价的配送档位，第三步在下方待命）。每完成一步即通过弹簧高度插值顺滑折叠为带一键编辑按钮的翡翠绿汇总行并展开下一步，最终以动效下单确认烟花绽放与合成 Web Audio 提示音收尾；右下角 fixed bottom-4 right-4 仅保留单一紧凑的 Controls 与 Code 浮动胶囊。

- 目标受众：前端工程师、移动端产品设计师以及打造克制高转化多步结账手风琴原语的电商创业者。
- 核心目标：交付一款博物馆级、开箱可交互的三步极速结账卡片，具备丝滑弹簧高度过渡、清晰的翡翠绿已完成汇总行、实时订单总额联动计算、触感下单确认绽放动效以及可一键复制的自包含 TSX 源码。
- 语气与风格：静谧、极简、磨砂日光般的通透秩序感，辅以令人安心的翡翠绿确认反馈与细腻弹簧物理手感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保静态资源路径在任意子路径解析正常且不生成 source map。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中映射为 sans 与 mono。
  - 将全部默认变量（[BRAND]、[PRODUCT_NAME]、[SUBTOTAL]、[CUSTOMER_NAME]、[SHIPPING_CITY]）、常用地址预设、3 档虚构配送时效（标准包裹免运费、极速专送 $9.00、同城当日达 $18.00）、3 种通用支付方式（已存卡片 •••• 4821、即时钱包、免息三期）以及优惠码 STUDIO10 集中在 src/content.ts。
  - 在 src/lib/checkoutAudio.ts 中实现纯 Web Audio API 触感音效合成器，仅在用户首次交互后惰性启用，支持显眼静音开关，并在单选切换时播放轻脆按压音、步骤完成时播放柔和上行双音、提交订单时播放温润翡翠和弦提示音。
  - 使用具有弹簧质感的 CSS grid-template-rows (0fr -> 1fr) 过渡平滑插值手风琴高度，并将全部庆祝绽放关键帧置于 @media (prefers-reduced-motion: reduce) 保护之下。

## 变量
- [BRAND] — 虚构品牌商铺名称（默认：「织窑器物」）。显示在紧凑结账卡片顶部的简短虚构生活器物店名。
- [PRODUCT_NAME] — 购物车商品概要标题（默认：「手作陶瓷手冲壶套装」）。展示在顶部紧凑订单胶囊中的精炼商品名称。
- [SUBTOTAL] — 运费前商品基础价格（默认：「$68.00」）。随配送时效与优惠码动态实时重算的基础金额。
- [CUSTOMER_NAME] — 默认收件人姓名（默认：「林予安」）。显示在收货信息步骤及折叠态翡翠绿汇总行中的虚构收件人姓名。
- [SHIPPING_CITY] — 默认街道与城市地址（默认：「栖杉路 214 号 · 杭州市」）。显示在收货汇总行中的虚构街道与城市地址。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-express-checkout-step-card（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-express-checkout-step-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
