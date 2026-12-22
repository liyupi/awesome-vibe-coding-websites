> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 硅光子光学路演 PPT

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一套视口锁定 16:9 的交互式硅光子芯片投资路演演示文稿（品牌 [BRAND]，芯粒带宽「[LINK_SPEED]」，链路能效「[ENERGY_EFF]」，光传输距离「[REACH_M]」，目标轮次「[ROUND_SIZE]」）。交替采用洁净室晶圆日光白与光学暗房深邃海军蓝页面，内置可交互的 SVG 芯片剖面图与实时 AI 集群兆瓦级节能测算器。

- 目标受众：硬科技风险投资基金、主权半导体基金、超大规模数据中心架构师以及 AI 基础设施 CTO。
- 核心目标：通过无可挑剔的工程原理图与交互式能耗数学模型，清晰阐释共封装硅光子技术如何打破超大规模 AI 训练集群中的铜互连功耗墙。
- 整体调性：洁净室瑞士半导体专著风——清透的晶圆纸面日光白、光学暗房曜石黑章节、1310nm 激光青光波导以及光子金触点焊盘。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（严禁使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建适配 1440x900 桌面端的视口锁定 16:9 演示引擎（零裁切、无内部滚动条），并在 390x844 移动端自适应为纵向卡片堆叠布局；支持 ArrowLeft/ArrowRight、Space、G（9 页总览缩略图网格）、N（演讲者备注抽屉）、F（全屏模式）以及可点击的进度节点。
  - 使用精密 SVG 绘制全部技术图示：可点击共封装硅光子芯片剖面图、铜互连对比光互连的传输距离/功耗包络曲线、交互式 AI 集群兆瓦能耗与 OPEX 测算器、300mm 晶圆良率光罩分布图以及 PAM4 眼图波形。

## 变量
- [BRAND] — 硅光子芯片公司名称（默认值：「光芯互连」）。虚构的半导体光互连品牌
- [LINK_SPEED] — 芯粒总带宽核心指标（默认值：「1.6 Tbps / 芯粒」）。光收发器吞吐量指标
- [ENERGY_EFF] — 光链路能效指标（默认值：「2.1 pJ / bit」）。单位比特核心能耗指标
- [REACH_M] — 单模光纤传输距离（默认值：「300 米单模光纤」）。数据中心跨机柜互联跨度
- [ROUND_SIZE] — 融资轮次标签（默认值：「7500 万美元 B 轮融资」）。展示于结尾联合投资页
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/silicon-photonics-optical-pitch-deck（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/silicon-photonics-optical-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
