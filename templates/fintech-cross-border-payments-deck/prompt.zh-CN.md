> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 金融科技跨境支付演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 制作一份 10 页、16:9 的交互式投资者演示文稿。[BRAND] 是一个机构级 B2B 跨境结算网络，由 [RAIL_NAME] 提供支持，实现“[HERO_METRIC]”。该文稿将瑞士银行业权威感与三张实时交互幻灯片（全球外汇走廊模拟器、可点击的合规与流动性架构、实时费率 GMV 计算器）相结合，并具备完整的键盘/PDF 演示文稿操作体验。

- 受众：评估支付通道单位经济性与监管护城河的金融科技风险投资合伙人、机构银行高管和全球 CFO。
- 目标：让投资者直接在演示文稿内测试主要走廊的实时外汇点差节省，并模拟企业 TPV 收入。
- 基调：瑞士机构式的清晰感——简洁的表格化数字、宁静的森林与金色权威感、零炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）
  - 将所有幻灯片文案、6 种货币外汇走廊表格、流动性架构详情、收入计算器默认值和演讲者备注保留在 src/content.ts 中，并以 [BRAND]、[BRAND_SLUG]、[RAIL_NAME]、[ROUND_LABEL] 和 [HERO_METRIC] 为键
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互栏/模态框/备注，并以精确的 16:9 横向比例打印全部 10 张幻灯片，使用 break-after: page

## 变量
- [BRAND] — 金融科技公司名称（默认："MeridianRail"）。虚构的跨境金融科技品牌
- [BRAND_SLUG] — 小写域名标识（默认："meridianrail"）。用于联系邮箱和 API 代码片段
- [RAIL_NAME] — 核心结算引擎名称（默认："Meridian NetCore Engine"）。架构幻灯片中展示的清算引擎
- [ROUND_LABEL] — 融资阶段眉标（默认："Series B · Cross-Border Treasury"）。机密演示文稿徽章
- [HERO_METRIC] — 主打结算速度证明（默认："14s Settlement at 18 bps Spread"）。标题锚点证明
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/fintech-cross-border-payments-deck（默认：是；删除此行即可移除）

页面与区块下的文案按默认值撰写。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/fintech-cross-border-payments-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
