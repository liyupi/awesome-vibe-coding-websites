> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 离线航班登机牌旅行钱包

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款零边框、移动优先的离线登机牌与行程钱包 PWA，面向 [BRAND]，预载 '[TRIP_NAME]'（[TRAVELER_NAME] 的 [PRIMARY_ROUTE]）。融合清晰的打孔式数字登机牌、实时中转时间线、可交互的 2D 客舱座位图、行李清单，以及基于 localStorage 的航班创建功能。

- 受众：频繁国际飞行的旅客、数字游民，以及构建旅行伴侣 PWA 的独立开发者。
- 目标：交付一款快速、一目了然、可在飞行模式下使用的旅行钱包，在 390x844 移动端上感觉像一款备受喜爱的原生移动应用，同时在 1440x900 桌面端无缝适配为干净的双栏旅行仪表盘（绝不困在仿手机边框内）。
- 基调：瑞士机场导视系统与触感航空文具的结合——平静清晰、高对比度机场标识、轻松的拇指人体工学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将用户添加的登机牌、行李清单完成情况和座位选择干净地持久化到 localStorage 中的 `[BRAND_SLUG]_wallet_v1` 下，并提供重置演示选项。

## 变量
- [BRAND] — 飞行钱包应用名称（默认："GatePocket"）。虚构的旅行通行证钱包 PWA 名称
- [BRAND_SLUG] — LocalStorage 键前缀（默认："gatepocket"）。小写存储标识符
- [TRIP_NAME] — 当前多段行程标题（默认："Kyoto -> Copenhagen Autumn Run"）。预加载的行程标题
- [PRIMARY_ROUTE] — 主导航班头部标签（默认："KIX -> CPH · Flight AX 408"）。当前登机牌航线
- [TRAVELER_NAME] — 登机牌乘客姓名（默认："SORA TAKAHASHI"）。虚构的大写乘客姓名
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/offline-flight-boarding-pass-trip-wallet（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/offline-flight-boarding-pass-trip-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
