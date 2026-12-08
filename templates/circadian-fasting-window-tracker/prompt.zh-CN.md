> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 昼夜节律禁食窗口追踪器

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款宁静的无边框日光石灰岩与鼠尾草绿移动端 PWA 昼夜节律断食追踪器（[BRAND]，默认 '[DEFAULT_PROTOCOL]'、'[HYDRATION_GOAL]'、'[STREAK_BADGE]'）。它对照 4 个清晰的代谢阶段里程碑实时追踪断食已进行的小时数，一键记录水和电解质饮品杯数，并在 localStorage 中清晰绘制 14 天窗口一致性图表，不含任何虚假的手机外框。

- 受众：间歇性断食实践者、昼夜节律健康爱好者、注重白天思维清晰的创始人，以及移动端消费级 PWA 开发者。
- 目标：提供一款平静、可信赖的断食伴侣，没有嘈杂的追加销售，也没有虚假的手机外框——打开应用，瞥一眼你的代谢阶段，点一下水杯，然后继续前行。
- 基调：温暖的地中海日光健康风格——顺滑的石灰岩亚麻质感、深邃橄榄绿的宁静、从容不迫的圆形几何，以及触感十足的 48px+ 移动端按钮。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建为严格的零边框（ZERO-BEZEL）响应式移动端 PWA：在 390x844 下呈现边到边、原生感的界面，带有粘性 3 标签底部栏（`Timer`、`Stages`、`History`），在 1440x900 桌面端干净地扩展为居中的 2 列日光圣所（daylight sanctuary），零虚假手机边框。
  - 预加载一个进行中的活跃断食（例如，16h 窗口中的 13h 24m），使用真实时间戳差值每秒干净地跳动，使代谢环和已用时钟在加载时立即活跃，并在 localStorage 中完整持久化 Start/End/Edit Start Time。

## 变量
- [BRAND] — 昼夜节律禁食 PWA 名称（默认："SolFast"）。虚构的温暖日光健康应用
- [BRAND_SLUG] — 小写域名标识（默认："solfast"）。用于 localStorage 键前缀
- [DEFAULT_PROTOCOL] — 默认禁食比例标签（默认："16:8 Circadian · 20:00 → 12:00"）。初始激活方案
- [HYDRATION_GOAL] — 每日补水与矿物质目标（默认："8 Glasses · Zero-Calorie Electrolytes"）。补水小组件副标题
- [STREAK_BADGE] — 当前习惯连续打卡胶囊标签（默认："9-Day Circadian Streak"）。页眉一致性徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接至 https://vibefather.ai/t/circadian-fasting-window-tracker（默认：是；删除此行即可移除）

页面与区块下的文案按默认值撰写。若你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接集中放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
