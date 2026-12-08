> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 酸面团含水量与主发酵计时器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款为零边框、离线优先的手工匠酸面包水合率计算器与批量发酵计时器 PWA，面向 [BRAND]（'[BATCH_TAG]'，起始配方 '[DEFAULT_FORMULA]'，厨房温度 '[DEFAULT_TEMP]'°C）。计算精确的克数配方，绘制厨房温度下的发酵时间曲线，通过 Web Audio 为每次拉伸折叠鸣响提示，并将烘焙日志持久化保存在 localStorage 中。

- 受众：家庭酸面包烘焙者、周末面包制作者、糕点爱好者，以及寻求快速、无广告厨房伴侣的微型面包房厨师。
- 目标：消除水合率计算与环境温度批量发酵中的猜测——大号清晰、隔着操作台也能读到的克重数字，可点选勾选的配料清单，以及轻柔的折叠闹钟。
- 基调：温暖的斯堪的纳维亚手工面包房——未漂白面粉的亚麻色、烘烤栗色的墨色、富有触感的琥珀色计时环，以及毫不费力的厨房清晰感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 390x844 移动端和 1440x900 桌面端均渲染真正的边到边响应式 PWA 外壳（零虚假 iPhone 边框、刘海或手机模型框架）。
  - 实现精确的面包师百分比计算（考虑 100% 水合酵种的面粉/水分拆分以获得真实有效水合率！）、环境温度 Q10 发酵曲线估算、Web Audio 木铃折叠提示音，以及 localStorage Crumb Journal 持久化。

## 变量
- [BRAND] — 酸面团烘焙师 PWA 名称（默认：“LevainClock”）。虚构的手工烘焙伴侣名称
- [DEFAULT_FORMULA] — 预加载的酵种面包配方（默认：“Country Boule · 75% Hydration”）。初始激活的面包预设
- [DEFAULT_TEMP] — 初始面团/厨房温度 °C（默认：“23”）。环境温度介于 18 到 30 °C 之间
- [BATCH_TAG] — 烘焙批次徽章（不含日历年份）（默认：“BAKE #14 · WEEKEND COUNTRY LOAF”）。细微的批次计数器标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/sourdough-hydration-bulk-ferment-timer（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
