> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端触感小费与AA账单小票卡

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）移动端交互式餐厅小费与 AA 分账小票卡片组件，居中陈列于温润的暖雪花石膏（#F7F4EE）陈列舞台。包含可编辑等宽账单金额输入框、弹簧滑移触感小费比例胶囊（10% / 15% / 18% / 22% 与自定义）、带可选向上取整开关的用餐人数步进器、带锯齿撕裂底边与人均滚动里程表数字的棉纸小票预览、支持一键复制分账明细与轻提示反馈的底部主按钮、可选手势解锁的 Web Audio 纸感微响，以及固定于 `fixed bottom-4 right-4` 的紧凑 Controls & Code 工具胶囊。

- 目标受众：打造触感计算器、AA 结账流程与微交互票据组件的移动 UI 工程师、产品设计师及餐饮/消费金融团队。
- 核心目标：呈现单一博物馆级精度的独立移动端小费与分账小票卡片，在 1440x900 桌面端与 390x844 移动端均留有充裕呼吸空间，且底部锯齿小票边缘绝不被视口裁切。
- 语气风格：温润棉纸手作质感、触感餐饮极简主义、克制编排与清晰精准的等宽数字可读性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/newsreader (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/newsreader` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（[BRAND]、[CHECK_LABEL]、[CURRENCY_SYMBOL]、[DEFAULT_BILL]、[DEFAULT_DINERS]）、小费档位及微文案、快捷场景预设、舞台主题及可复制 TSX/CSS 代码片段集中维护在 `src/content.ts`。
  - 将纯 Web Audio API 纸质微触点击、步进器棘轮轻响与小票盖章确认提示音独立封装在 `src/lib/sound.ts`，仅在用户首次手势后解锁并在静音时保持静默。
  - 在 `src/components/RollingOdometer.tsx` 中构建逐位纵向滚动数字轮组件，在 `src/components/TipSplitReceiptCard.tsx` 中构建独立小费计算器与 SVG 锯齿小票卡片，在 `src/components/StageControls.tsx` 中构建右下角悬浮 Controls & Code 胶囊。

## 变量
- [BRAND] — 虚构小酒馆或餐厅名称（默认：「赤杨与盐小馆」）。清晰印制于小票卡片顶部的原创街区餐厅或咖啡馆名称。
- [CHECK_LABEL] — 精简桌号与账单编号（默认：「08号桌 · 单号 #412」）。简洁的等宽编号标签，不含任何公历日期或时间戳。
- [CURRENCY_SYMBOL] — 货币符号（默认：「¥」）。展示于账单金额、小票明细行与人均滚动里程表数值前的货币符号。
- [DEFAULT_BILL] — 初始账单小计金额（默认：「368.50」）。首屏默认加载的账单数值，确保小票预览打开即处于完整填充状态。
- [DEFAULT_DINERS] — 初始用餐人数（默认：「4」）。默认参与 AA 分账的人数（范围 1–12）。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-smart-tip-split-calculator-card（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-smart-tip-split-calculator-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
