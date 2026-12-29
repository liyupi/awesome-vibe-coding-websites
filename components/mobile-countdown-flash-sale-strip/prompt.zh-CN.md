> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端限时闪购翻牌倒计时条

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）暗黑移动端限时闪购翻牌倒计时与实时库存紧迫感横条组件，居中陈列于纯净曜石黑画布舞台（`#090A0E`）。具备 3D 机械翻页 `HH:MM:SS` 等宽倒计时数字、带火焰徽标的炽焰琥珀已抢购进度条、实时买家计数、点击即递增实时销量并激发脉冲光环与 Web Audio 轻响的「立即抢购」触感按钮，以及右下角悬浮的 Controls & Code 工具胶囊。

- 目标受众：打造限量发售与高转化闪购倒计时条的电商产品设计师、增长工程师与移动前端团队。
- 核心目标：在暗色纯净陈列舞台上以舒展比例展示单一高质感移动端闪购倒计时条，呈现流畅机械翻页动效、实时库存反馈与一键代码复制。
- 语气风格：紧迫而不失精致、富有机械感、暖调战术风、充满动能且利落干脆。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/space-grotesk` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可编辑默认值（品牌名、发售商品名、闪购价/原价、初始库存、倒计时时长、紧迫预设）集中保存在 `src/content.ts`。
  - 将纯 Web Audio API 翻页轻响与「立即抢购」触感确认音合成逻辑独立封装于 `src/lib/sound.ts`，且仅在用户首次手势后解锁。
  - 将独立倒计时横条清晰封装在 `src/components/FlashSaleCountdownStrip.tsx`，并在 `src/components/StageControls.tsx` 中提供对应的干净可复制 TSX/CSS 代码片段。

## 变量
- [BRAND] — 店铺或发售品牌名（默认：「隼翼工坊」）。展示于闪购横条徽标中的原创简短店铺或外设工作室名称。
- [DROP_TITLE] — 限量闪购商品名称（默认：「碳纤机械键帽套装」）。用于限时发售的简短虚构商品名称（严禁真实品牌名）。
- [SALE_PRICE] — 闪购特惠价（默认：「$89」）。含货币符号的限时闪购折扣价。
- [ORIGINAL_PRICE] — 商品原价（默认：「$149」）。展示在闪购价旁带删除线的常规标价。
- [INITIAL_CLAIMED] — 初始已抢购件数（总计 100 件）（默认：「82」）。介于 10 到 96 之间的整数，用于设定初始已抢百分比与买家数量。
- [CREDIT] — 在 Controls 抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-countdown-flash-sale-strip（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-countdown-flash-sale-strip?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
