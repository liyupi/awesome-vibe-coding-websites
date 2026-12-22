> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 清洁能源微电网仪表盘

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一款名为 [BRAND] 的工业级清洁能源 SCADA 监控与仿真控制台，负责统筹监控 [SITE_NAME]（[SOLAR_CAPACITY] + [BESS_CAPACITY]）。核心亮点是一张实时动态 SVG 能量流拓扑图，调度员可一键切换运行场景（正午光伏盈余、晚峰电价套利、风暴离网孤岛模式）、手动分合各分支馈线断路器、调节光伏辐照度与负荷比例滑块，并实时见证电池荷电状态（SoC）、净并网倒送功率与实时每小时节省电费（$/hr）瞬时联动响应。

- 受众：能源运维工程师、可持续发展园区设施经理以及清洁能源科技 SaaS 产品团队。
- 目标：以纯正的 SCADA 工业交互体验，提供涵盖分布式发电、储能与关键负荷的实时态势清晰度。
- 调性：主控室级精密感——高对比度深色黑曜石仪表、利落等宽字体 kW/MWh 遥测读数、明确无误的色彩语义。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500, 600)
  - 在 src/content.ts 中基于 [BRAND]、[SITE_NAME]、[SOLAR_CAPACITY]、[BESS_CAPACITY] 和 [TARIFF_RATE] 集中管理逼真的微电网站点参数、3 套运行情景预设、6 路分支馈线断路器负荷、24 小时发用电曲线以及电芯机柜健康遥测数据，并将断路器状态与当前运行模式持久化至 localStorage

## 变量
- [BRAND] — SCADA 平台名称（默认：「曦网智控」）。虚构的微电网运维平台品牌
- [SITE_NAME] — 被监控园区站点（默认：「至日科研园区」）。显示在主控室顶栏中
- [SOLAR_CAPACITY] — 光伏装机容量（默认：「1.8 MWp 屋顶光伏」）。显示在光伏拓扑节点上
- [BESS_CAPACITY] — 储能装机容量（默认：「4.5 MWh 磷酸铁锂储能」）。显示在储能拓扑节点上
- [TARIFF_RATE] — 电网峰时电价徽章（默认：「$0.29 / kWh 峰时电价」）。用于套利节费遥测栏
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/clean-energy-microgrid-dashboard 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/clean-energy-microgrid-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
