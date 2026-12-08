> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 模拟胶片曝光计应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款零边框、移动优先的机械胶片曝光表 PWA（[BRAND]，默认乳剂 '[DEFAULT_STOCK]'，当前胶卷 '[DEFAULT_ROLL]'）。具备联动的 ISO/光圈/快门滚花拨盘、Sunny-16 EV 场景预设、ND 与推/拉补偿、Schwarzschild 长曝光倒易律计时器，以及离线 36 帧胶卷记录。

- 受众：使用无测光表的复古机械相机拍摄的 35mm、120 中画幅和大画幅模拟胶片摄影师。
- 目标：在移动端和桌面端提供最真实、最具触感的机械旁轴测光表和胶卷笔记本体验，零虚假设备边框。
- 基调：精密黄铜与阳极氧化黑德国/日本机械相机工艺——清晰雕刻数字、朱红色索引标记、机加工滚花拨盘定位感，以及触觉微反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 设计一个真正的无边框移动应用外壳（桌面端为 `max-w-[430px] min-h-screen mx-auto`，置于安静的哑光石墨工作室表面上；在 390x844 移动端上 100% 边到边填充——绝不渲染仿 iPhone 边框、状态栏、刘海或灵动岛）。
  - 实现准确的摄影曝光计算（`EV100 = log2(N^2 / t) - log2(ISO / 100)`）、联动的 EV-Lock 光圈/快门互易偏移、ND 滤镜档位计算、Schwarzschild 互易校正（`t_corr = t^p`，其中 p 在 `1.26–1.34` 之间，按通用胶片类型）、可选的柔和 Web Audio 机械快门咔嗒声（在拨盘步进/帧记录时触发），以及 localStorage 36 帧胶卷持久化与 CSV 导出。

## 变量
- [BRAND] — 胶片测光表应用名称（默认："LuxDial"）。虚构的机械摄影工具名称
- [DEFAULT_STOCK] — 默认通用胶片乳剂（默认："Panchromatic 400 (B&W)"）。不含真实品牌名称的通用胶片
- [DEFAULT_ROLL] — 默认活动胶卷标题（默认："ROLL #12 · HARBOR FOG"）。不含日历年份的示例胶卷标题
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/analog-film-exposure-meter-app（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
