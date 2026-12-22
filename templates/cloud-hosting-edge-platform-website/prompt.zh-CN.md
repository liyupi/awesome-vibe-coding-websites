> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 云托管边缘平台网站

请严格按照下方说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造的开发者云托管与全球边缘计算平台旗舰官网——这是一家驱动 [EDGE_POPS] 边缘计算区域的虚构基础设施品牌。首屏采用锐利精密的深色工程风，将交互式部署 CLI 模拟器（切换运行时——TypeScript / Rust / Python，点击「重放部署」即可观看确定性的构建至全球边缘节点分发流程）与交互式 SVG 全球边缘节点延迟地图（18 个可点击 PoP 节点，实时呈现从所选源区域出发的模拟 p50/p99 延迟）有机结合。随后顺畅展开四大交互式核心平台支柱（边缘计算、全球 Postgres、对象存储、事件队列——每项均配有一键复制的 CLI/SDK 配置片段）、交互式月度计费计算器（vCPU 核数、内存 GB、对象存储 TB 与月度边缘带宽 TB 滑块实时更新分项报价，并提供免费 / 专业 / 全球规模预设切换）、带悬停故障提示的 90 天交互式可用性条带 + 冷启动耗时对比 SVG 横向柱状图、带一键复制的分页式快速入门文档面板（CLI、Next/Vite 适配器、Postgres 分支），以及持久化至 localStorage 的开发者工作空间启动弹窗。

- 受众：云基础设施初创企业、无服务器边缘运行时团队、托管数据库厂商以及开发者 DevOps 平台。
- 目标：通过富有触感的交互式基础设施演示、透明的实时计费公式与零营销水分的技术呈现，第一时间赢得工程师信赖。
- 语调：锋利明晰的系统工程语境、利落的等宽节奏、如终端输出般坦诚可信。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500、600）。
  - 将全部品牌变量、18 个边缘 PoP 节点坐标与延迟矩阵、4 大基础设施支柱代码片段、计费单价费率、90 天可用性柱条、基准测试数据与快速入门文档代码统一集中存放在 src/content.ts 中。

## 变量
- [BRAND] — 云平台名称（默认：「矢界边缘」）。虚构的开发者云基础设施品牌
- [CLI_CMD] — CLI 命令行指令（默认：「vk deploy --global」）。虚构的部署命令行字符串
- [EDGE_POPS] — 边缘节点数量（默认：「42 个全球边缘节点」）。用于首屏主徽章的全球 PoP 区域数
- [HERO_HEADLINE] — 首屏主标题（默认：「将全栈算力部署至每位用户 18ms 之内。」）。精炼有力的开发者基础设施主标题
- [STATUS_EMAIL] — 工程联络邮箱（默认：「infra@vektoredge.example」）。虚构的工程团队联系邮箱
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接并指向 https://vibefather.ai/t/cloud-hosting-edge-platform-website（默认：保留；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同长度、语调与结构改写每一处标题、段落、标签与图示说明；布局、色彩、排版与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cloud-hosting-edge-platform-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
