> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 热电池工业供热演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一个锁定视口的 16:9 交互式工业热能储存路演演示文稿（[BRAND]，核心温度 '[PEAK_TEMP]'，热效率 '[ROUND_TRIP]'，模块规模 '[UNIT_MWH]'，目标轮次 '[ROUND_TARGET]'）。在白炽耐火炭黑与石灰岩日光幻灯片之间交替，配有交互式 SVG 窑炉核心剖面图和实时 LCOH $/MMBtu 工厂计算器。

- 受众：气候基础设施基金、工业脱碳私募股权、重工业制造能源总监，以及公用事业电网规划者。
- 目标：证明固态耐火热砖电池在成本上优于天然气锅炉，同时提供 24/7 零碳蒸汽和高温工艺热。
- 基调：建筑窑炉专著——哑光耐火炭黑、温暖石灰岩纸张、白炽炉琥珀色热力线条，以及清晰表格化的工程数字。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个视口锁定的 16:9 宽屏幻灯片引擎，桌面端为 1440x900（零裁剪或内部滚动条），移动端 390x844 为响应式堆叠演示卡片，支持 ArrowLeft/ArrowRight、Space、G（9 张幻灯片概览模态框）、N（演讲者备注抽屉）、F（全屏）和可点击的进度刻度。
  - 所有可视化均使用确定性 SVG 制作：可点击的耐火隔热砖炉剖面图、24 小时可再生充电与连续蒸汽排放曲线、交互式 $/MMBtu LCOH 与 CO2 节省计算器，以及工厂资本支出瀑布图。

## Variables
- [BRAND] — 热能电池公司名称（默认：“KilnVault”）。虚构的工业储热品牌
- [PEAK_TEMP] — 耐火砖峰值温度（默认：“1,500 °C Core”）。标题中的高温热力指标
- [ROUND_TRIP] — 热往返效率（默认：“97% Thermal Efficiency”）。保热性能规格
- [UNIT_MWH] — 模块化储热块容量（默认：“100 MWh-th / Module”）。单元工程尺寸
- [ROUND_TARGET] — 系列融资目标（默认：“$55M Series B”）。显示在收尾分配幻灯片上
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/thermal-battery-industrial-heat-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/thermal-battery-industrial-heat-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
