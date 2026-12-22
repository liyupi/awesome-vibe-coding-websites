> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 模拟胶片测光表应用

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
一款无边框移动端优先的机械胶片测光表 PWA 应用（[BRAND]，默认胶片乳剂「[DEFAULT_STOCK]」，当前胶卷「[DEFAULT_ROLL]」）。集成联动式 ISO/光圈/快门滚花拨盘、阳光十六法则（Sunny-16）EV 场景预设、ND 滤镜与迫冲/减冲曝光补偿、史瓦西（Schwarzschild）长曝光倒易律失效计时器，以及离线 36 张胶卷拍摄记录本。

- 目标受众：使用无内置测光功能复古机械相机的 35mm、120 中画幅与大画幅模拟胶片摄影师。
- 核心目标：在移动端与桌面端呈现最纯粹、具真实物理触感的机械旁轴测光表与胶卷手账体验，绝不使用虚假手机外壳边框。
- 视觉调性：精密黄铜与阳极氧化黑德/日系机械相机工艺——清晰雕刻数字、朱红基准刻度标线、机加工滚花拨盘卡顿定位与细腻触感微反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 设计真正的无边框移动应用外壳（桌面端以 `max-w-[430px] min-h-screen mx-auto` 静置在沉稳哑光石墨色工作台背景上，在 390x844 移动端 100% 满屏贴边显示——切勿绘制虚假的 iPhone 边框、状态栏、刘海或灵动岛）。
  - 实现精确的摄影曝光数学模型（`EV100 = log2(N^2 / t) - log2(ISO / 100)`）、EV 锁定状态下光圈与快门的联动等值互易移位、ND 减光档位换算、史瓦西倒易律失效校正（`t_corr = t^p`，不同通用胶片乳剂取 `p` 介于 `1.26–1.34`）、可选的轻柔 Web Audio 机械快门/拨盘棘轮声，以及基于 `localStorage` 的 36 张胶卷持久化与 CSV 导出功能。

## 变量
- [BRAND] — 胶片测光表应用名称（默认：「光刻测光」）。虚构的机械摄影工具名称
- [DEFAULT_STOCK] — 默认通用胶片乳剂（默认：「全色黑白 400（B&W）」）。不含真实商业品牌的通用胶片类型
- [DEFAULT_ROLL] — 默认当前胶卷标题（默认：「胶卷 #12 · 港湾晨雾」）。不含公历年份的示例胶卷名
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/analog-film-exposure-meter-app（默认：是；删除此行可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图描述——保持相同的篇幅、调性与结构；布局、配色、字体与动效严格按说明保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
