> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 杠铃力量超负荷举重追踪器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款为零边框、离线优先的力量训练与杠铃配重片加载 PWA，面向 [BRAND]（'[SESSION_TAG]'，默认单位 '[UNIT_DEFAULT]'，当前分化 '[ATHLETE_SPLIT]'）。提供全面屏移动端人体工学体验（无虚假手机边框）、实时可视化杠铃配重片加载、Web Audio 休息计时器，以及持久化 localStorage 个人纪录追踪。

- 受众：力量举运动员、杠铃力量运动员、增肌训练者，以及希望获得干净、无广告、即时离线的训练记录与配重片计算器的健身房用户。
- 目标：消除健身房场景中的摩擦——查看上次训练的精确重量/次数，1 秒内确认每侧卡箍应装哪些赛级配重片，用一根拇指点击完成组数，并在不离开应用的情况下听到干净的休息提示音。
- 基调：经过校准的运动硬件质感——清晰的滚花深色碳纤维、易读的高对比度表格数字、电光青柠色完成爆发，以及零臃肿的社交噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 渲染一个真正的边到边响应式 PWA 应用外壳（max-w-md 居中列，或干净整洁的响应式双列平板/桌面视图，不含任何假的 iPhone 刘海、扬声器开孔或手机边框模型）。
  - 将所有训练组、自定义动作、单位偏好（kg/lb）和个人记录持久化到 localStorage，支持一键 JSON 导出/重置，并使用 Web Audio API 原生合成休息计时器完成提示音。

## 变量
- [BRAND] — 力量追踪 PWA 名称（默认："IronRack"）。虚构的杠铃力量应用名称
- [UNIT_DEFAULT] — 默认重量单位（kg 或 lb）（默认："kg"）。可在应用内切换 kg 和 lb
- [SESSION_TAG] — 当前中周期训练区块徽章（默认："MESOCYCLE 02 · WEEK 6"）。不含日历年份的区块/周徽章
- [ATHLETE_SPLIT] — 默认激活的训练分化（默认："Lower Power — Back Squat & RDL"）。预加载的入门训练模板
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/barbell-strength-overload-lift-tracker（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/barbell-strength-overload-lift-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
