> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 清洁能源微电网仪表盘（Clean Energy Microgrid Dashboard）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [BRAND] 的工业清洁能源 SCADA 监控与仿真控制台，负责监管 [SITE_NAME]（[SOLAR_CAPACITY] + [BESS_CAPACITY]）。其核心是一个带动画的实时 SVG 功率流拓扑图，操作员可在其中切换场景（Solar Peak、Tariff Arbitrage、Storm Island Mode）、跳闸/恢复子馈线断路器、调节太阳辐照度与负载滑块，并即时观察电池荷电状态、净电网输出以及实时 $/hr 节省额的变化。

- 受众：能源运营工程师、可持续发展设施经理，以及清洁技术 SaaS 产品团队。
- 目标：以真实的 SCADA 交互性，在分布式发电、储能与关键负载之间提供实时态势清晰度。
- 基调：控制室级的精准——高对比度深色黑曜石仪表、清晰的等宽 kW/MWh 遥测数据、毫不含糊的颜色语义。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500, 600)
  - 在 src/content.ts 中集中管理真实的微电网站点参数、3 个运行场景预设、6 个子馈线断路器负载、24 小时发电/负载曲线以及电池架健康遥测数据，以 [BRAND]、[SITE_NAME]、[SOLAR_CAPACITY]、[BESS_CAPACITY] 和 [TARIFF_RATE] 为键，并将断路器状态和活动模式持久化到 localStorage

## 变量
- [BRAND] — SCADA 平台名称（默认："HelioGrid"）。虚构的微电网运营品牌
- [SITE_NAME] — 受监控的园区站点（默认："Solstice Research Campus"）。显示在控制室页眉中
- [SOLAR_CAPACITY] — 已安装光伏额定容量（默认："1.8 MWp Solar PV"）。显示在 PV 拓扑节点上
- [BESS_CAPACITY] — 已安装电池额定容量（默认："4.5 MWh LFP Storage"）。显示在 BESS 拓扑节点上
- [TARIFF_RATE] — 公用事业峰时电价徽章（默认："$0.29 / kWh Peak"）。用于套利节省 HUD
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/clean-energy-microgrid-dashboard（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/clean-energy-microgrid-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
