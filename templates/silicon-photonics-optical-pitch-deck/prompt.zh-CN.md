> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 硅光子光学路演幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一个锁定视口的 16:9 交互式硅光子投资人路演演示文稿（[BRAND]，chiplet 带宽 '[LINK_SPEED]'，能效 '[ENERGY_EFF]'，光传输距离 '[REACH_M]'，目标融资轮 '[ROUND_SIZE]'）。在清爽洁净的洁净室晶圆日光与光学暗房海军蓝幻灯片之间交替，配有交互式 SVG 裸片剖面图和实时集群兆瓦节省计算器。

- 受众：深科技风险投资基金、主权半导体基金、超大规模数据中心架构师，以及 AI 基础设施 CTO。
- 目标：通过无可置疑的工程示意图和交互式数学，传达为什么共封装硅光子技术打破了超大规模 AI 训练集群内部的铜互连功耗墙。
- 基调：洁净室瑞士半导体专著风格——清爽的晶圆纸日光、光学暗房黑曜石章节、1310nm 激光青色波导，以及光子金接触焊盘。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个视口锁定的 16:9 演示引擎，桌面端为 1440x900（零裁剪或内部滚动条），移动端 390x844 为响应式垂直卡片堆叠，支持 ArrowLeft/ArrowRight、Space、G（9 张幻灯片概览网格）、N（演讲者备注抽屉）、F（全屏）和可点击的进度点。
  - 用精确的 SVG 绘制所有技术图表：可点击的共封装硅光子裸片剖面图、铜与光学的覆盖范围/功耗包络图、交互式 AI 集群兆瓦与 OPEX 计算器、300mm 晶圆裸片良率光罩图，以及 PAM4 眼图波形。

## 变量
- [BRAND] — 硅光子学公司名称（默认："LumenDie"）。虚构的半导体光互连品牌
- [LINK_SPEED] — 头条 chiplet 聚合带宽（默认："1.6 Tbps / Chiplet"）。光收发器吞吐量指标
- [ENERGY_EFF] — 光链路能效（默认："2.1 pJ / bit"）。头条每比特能耗指标
- [REACH_M] — 单模光传输距离（默认："300 m Single-Mode"）。数据中心机架到机架跨度
- [ROUND_SIZE] — 融资轮次标签（默认："$75M Series B"）。显示在银团交割幻灯片上
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/silicon-photonics-optical-pitch-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/silicon-photonics-optical-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
