> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端悬浮变形购物车栏

请严格按照下方规范构建本页面。将所有 `[VARIABLES]` 替换为你自己的内容，其余设计、布局、动效与约束均保持不变。

## 简介
面向 `[BRAND]`（「`[CART_LABEL]`」，货币符号「`[CURRENCY_SYMBOL]`」，满 `[CURRENCY_SYMBOL][FREE_SHIP_THRESHOLD]` 享免费特快配送，主按钮「`[CHECKOUT_CTA]`」）的零杂讯纯白极简工作室舞台独立移动端悬浮结算购物车变形栏组件，居中呈现于纯净白色画布（`#FFFFFF`）。组件以顺滑弹簧布局编排在紧凑悬浮胶囊购物车栏与可展开明细订单抽屉之间流畅变形，内置实时 `+/-` 数量步进器、纵向滚轮里程表价格计数器、加购抛物线飞入微徽章弹跳、免运费进度条与动态极速结账确认态——仅在视口右下角 `fixed bottom-4 right-4` 收纳一枚默认折叠的紧凑 Controls & Code 悬浮胶囊，并标记 `data-vf-stage-chrome`。

- 目标受众：使用 React、TypeScript 与 Tailwind CSS 构建变形移动结算底栏、滚轮数字价格计数器与触感购物车微交互的设计工程师、奢品电商交互设计师与前端开发者。
- 核心目标：以真实移动端比例交付一件展馆级的极简奢品触感悬浮购物车变形栏，做到零外部页面杂讯、精准实时算术、丝滑里程表数字滚动、抛物线飞入徽章微弹跳，以及可直接复制的 React/Tailwind/shadcn TSX 代码。
- 视觉气质：极简奢品工坊工艺——纯净画廊白衬托雕塑感哑光黑曜石漆面、缎面香槟黄铜点缀、衬线体与等宽数字的精致反差、清晰机械卡点触感与零视觉杂讯。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 产出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保静态构建产物在任意子路径下均可稳定加载且不生成 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（字重 500、600）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600、700），并在 `tailwind.config.ts` 中映射 `serif`、`sans` 与 `mono` 字体家族。
  - 将全部默认变量（`[BRAND]`、`[CART_LABEL]`、`[CURRENCY_SYMBOL]`、`[FREE_SHIP_THRESHOLD]`、`[CHECKOUT_CTA]`）、三件初始精选奢品器物（桧木玻璃器皿 96、拉丝黄铜托盘 68、佛手柑固体香膏 54 → 初始小计精准为 218.00 + 运费 14.00 = 总计 232.00，距 250 免运费仅差 32.00）、一件随手加购伴侣单品（亚麻旅行收纳袋 42）、表面材质令牌（黑曜石漆面 `Obsidian Lacquer` 与雪花瓷白 `Alabaster Porcelain`）、弹簧节奏预设以及整洁可复制的 React/Tailwind/shadcn `FloatingCartMorphBar` TSX 与 CSS 代码片段集中存放于 `src/content.ts`。
  - 在 `src/components/PriceOdometer.tsx` 中实现纵向滚轮等宽数字里程表组件：每当数量或运费合计变动时，仅平滑滚动发生变化的数字列（0-9 纵向字轮搭配 `tabular-nums` 与干净裁切遮罩），零闪烁且算术完全精准。
  - 在 `src/components/FloatingCartMorphBar.tsx` 中实现独立变形购物车组件：支持紧凑悬浮胶囊（最大宽 348px、高 64px、`rounded-full`）与展开明细摘要抽屉（最大宽 404px、`rounded-[30px]`）之间的顺滑弹簧容器变形；点击任意 `+` 或加购按钮时通过 `requestAnimationFrame` / WAAPI 发射抛物线飞入微徽章直抵购物袋角标并触发撞击弹跳；支持实时 `+/-` 步进（减至 0 时平滑折叠移除，全空时提供行内恢复精选单品按钮）；内置极速结账状态机（空闲 → 授权流光 → 奢品确认勾选回执 → 重置购物袋）。
  - 在 `src/lib/cartAudio.ts` 中实现零外部依赖的 Web Audio API 触感音效引擎（默认严格静音，仅在用户点击开启后发声）：`+/-` 步进时发出精密表冠机械滴答声，胶囊与抽屉变形时伴随轻柔丝绒滤波扫频，飞入徽章命中或解锁免运费时奏响清脆泛音，下单确认时响起温润三和弦。全局遵循 `@media (prefers-reduced-motion: reduce)`。

## 变量
- `[BRAND]` — 虚构奢品工坊或器物品牌名（默认：「维芙工坊」）。以克制方式呈现于购物袋抽屉顶部的虚构奢品工作室品牌名。
- `[CART_LABEL]` — 购物袋标题文案（默认：「工坊购物袋」）。可展开订单摘要抽屉的精炼标题。
- `[CURRENCY_SYMBOL]` — 单字符货币符号（默认：`$`）。显示在所有里程表价格之前的货币前缀（如 `$`、`€`、`£`）。
- `[FREE_SHIP_THRESHOLD]` — 免特快配送门槛金额（整数）（默认：`250`）。解锁免费特快专递所需的小计目标数值。
- `[CHECKOUT_CTA]` — 主结账按钮文案（默认：「极速结账」）。紧凑悬浮胶囊与展开抽屉共用的精炼主操作按钮文案。
- `[CREDIT]` — 保留指向 https://vibefather.ai/t/mobile-floating-cart-morph-bar 的精巧署名链接「Template by VibeFather」（默认：保留；删除本行即可移除）。

下方「页面与区块」中的示例文案按默认值编写。如你修改了变量值，请同步改写所有标题、文案、标签与视觉内容，保持相近长度、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、路径与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-floating-cart-morph-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
