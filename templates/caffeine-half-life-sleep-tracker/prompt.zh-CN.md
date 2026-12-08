> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 咖啡因半衰期与睡眠追踪器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款零边框暖纸风格的移动端 PWA 咖啡因药代动力学与睡眠截止时间追踪器（[BRAND]，默认 '[BEDTIME_DEFAULT]'、'[HALF_LIFE_DEFAULT]'、'[DAILY_CAP]'）。一键记录浓缩咖啡/手冲咖啡/抹茶摄入量，渲染从 06:00 到 02:00 的实时指数式血液咖啡因衰减曲线 SVG，并配有可交互的时间刷选器；当睡前残留量超过你的睡眠安全阈值时发出警告，并将记录持久化保存在 localStorage 中。

- 受众：精品咖啡爱好者、开发者、生物黑客、优化深度睡眠的创始人，以及消费级移动端 PWA 构建者。
- 目标：用诚实的药代动力学计算和温暖触感的手工艺，瞬间回答“我现在能不能再来一杯浓缩咖啡，而不毁掉今晚的睡眠？”
- 语调：温暖精品烘焙坊式的平静——燕麦亚麻纸、浓郁浓缩咖啡墨色、清晰的药代动力学精度，以及零虚假手机边框。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建为严格的零边框（ZERO-BEZEL）响应式移动端 PWA：在 390x844 下呈现边缘到边缘的原生感界面，触摸目标 48px+，并带有粘性 3 标签底部栏（`Today`、`Drinks`、`Profile`），在 1440x900 桌面端干净地扩展为居中的 2 列日光布局，且零虚假手机边框。
  - 实现真正的指数吸收 + 半衰期衰减数学（`src/lib/caffeineMath.ts`，建模 30 分钟平滑上升至峰值，然后指数 `0.5^(dt/halfLife)` 衰减），并将所有饮品、个人半衰期、就寝时间和 7 天摘要持久化到 localStorage。

## 变量
- [BRAND] — 咖啡因追踪 PWA 名称（默认："HalfCup"）。虚构的温暖移动健康应用
- [BRAND_SLUG] — 小写域名标识（默认："halfcup"）。用于 localStorage 键前缀
- [BEDTIME_DEFAULT] — 目标睡眠与 mg 阈值徽章（默认："22:30 Bedtime · <50 mg Target"）。显示在衰减曲线标记上
- [HALF_LIFE_DEFAULT] — 默认代谢速率标签（默认："5.2h Average Half-Life"）。显示在顶部遥测条中
- [DAILY_CAP] — 每日推荐摄入上限（默认："320 mg Daily Limit"）。进度条上限
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/caffeine-half-life-sleep-tracker（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
