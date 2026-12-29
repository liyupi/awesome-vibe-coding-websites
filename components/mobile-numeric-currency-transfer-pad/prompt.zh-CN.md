> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端数字货币转账键盘

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）暗黑金融科技移动端货币转账数字键盘组件，居中陈列于纯净曜石黑画布舞台（`#090A0E`）。具备自动缩放的超大滚动数字显示与弹簧字符入场、快捷加额预设芯片（`+25`、`+100`、`Max`）、带径向按压涟漪与 Web Audio 轻触音效的 3x4 触感数字键盘、实时余额超限校验抖动反馈，以及可拖拽的电光青柠滑动确认转账胶囊。

- 目标受众：打造高信任感支付输入流程的金融科技产品设计师、移动 Web 工程师与设计系统团队。
- 核心目标：以利落的陈列比例呈现单一可复用的触感移动端货币键盘组件，兼具实时数字物理动效、真实余额校验、可拖拽发送确认与一键代码复制。
- 语气风格：高精密、富有动能、触感清晰、果断自信、零干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/space-grotesk` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（品牌名、收款人、货币符号、初始金额、可用余额、预设档位）集中维护在 `src/content.ts`。
  - 将纯 Web Audio API 触感按键点击音、超限低频提示音与转账完成和弦合成逻辑独立封装在 `src/lib/sound.ts`，且仅在用户首次手势后解锁。
  - 将可复用转账键盘 cleanly 封装于 `src/components/CurrencyTransferPad.tsx`，并在 `src/components/StageControls.tsx` 中提供干净可复制的 TSX/CSS 代码片段。

## 变量
- [BRAND] — 金融科技应用品牌名（默认：「弧光钱包」）。精炼展示于转账键盘顶部的虚构钱包或工作区名称。
- [RECIPIENT_NAME] — 收款人显示名（默认：「陈明雅」）。显示在转账顶部胶囊中的虚构收款人姓名。
- [RECIPIENT_HANDLE] — 收款人账号标识（默认：「@chen.mingya」）。显示在收款人姓名旁的虚构收款句柄。
- [CURRENCY_SYMBOL] — 默认货币符号（默认：「$」）。单个货币字符，例如 `$`、`€` 或 `£`。
- [AVAILABLE_BALANCE] — 初始可用余额（默认：「1480.00」）。用于实时限额校验与「全部」预设芯片的数字钱包余额。
- [CREDIT] — 在 Controls 抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-numeric-currency-transfer-pad（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-numeric-currency-transfer-pad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
