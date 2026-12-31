> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 基础设施 B 轮融资演示文稿

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
一套面向 [BRAND]（虚构的高吞吐 AI 推理云平台，当前以 [HEADLINE_ARR] 推进 [ROUND_TARGET]）的 12 页 16:9 机构级 B 轮融资交互演示文稿。它被工程化为简洁锐利的浏览器原生 Keynote，完整支持键盘导航、缩略图总览网格、带实时计时器的演讲者备注抽屉、全屏模式、一页一帧 16:9 打印导出 PDF 样式表，并在幻灯片内直接嵌入实时交互式财务敏感性模型、全球边缘集群延迟拓扑图、性能基准对比图、留存热力图与资金分配器。

- 目标受众：评估企业级 AI 基础设施的机构级 B 轮风投合伙人、成长期基金投委会成员与技术尽调负责人。
- 核心目标：呈现一套一眼难忘、达到董事会水准的交互式融资叙事，让投资人可以现场调节单位经济模型敏感性参数、检查全球边缘集群延迟表现、核验企业客户留存扩张，并一键打印导出整洁的 12 页 PDF 纪要。
- 整体语气：机构级、严谨、量化、克制且具备技术权威感——零空话、零浮夸修饰，每一页均以扎实数据与交互式实证为锚点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对资源路径可在任意子路径下正常运行且不生成 source maps
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）——严禁引用外部字体 CDN
  - 配置 Tailwind 主题 `fontFamily` 令牌：`display`（'Space Grotesk'）、`sans`（'Inter'）、`mono`（'JetBrains Mono'），并定义精确对应黑曜石、磷光青与琥珀色板的颜色令牌
  - 将全部幻灯片标题、文案、KPI 指标、基准测试序列、集群遥测数据、队列矩阵、高管履历、沙盒默认参数与演讲者备注集中在一个带完整类型的 `src/content.ts` 模块中，便于用户在单文件内快速替换品牌内容
  - 将当前激活页码与哈希路由（`#/slide/1` 至 `#/slide/12`）保持同步，无哈希或页码越界时始终默认展示第 1 页
  - 添加专用 `@media print` 样式表，采用 `@page { size: 16in 9in; margin: 0; }` 隐藏全部演示工具栏、抽屉与弹窗，将全部 12 页幻灯片按顺序渲染在完整 16:9 打印容器内并配置 `break-after: page` 与 `print-color-adjust: exact`

## 变量
- [BRAND] — 公司名称（默认值：「旋芯智算」）。显示在演示文稿顶栏、品牌字标、图表与数据室卡片中的虚构 AI 基础设施公司名。
- [TAGLINE] — 封面核心主张（默认值：「全球尺度下低于 20ms 的确定性 AI 推理云」）。展示在第 1 页封面的简明机构级定位宣言。
- [ROUND_TARGET] — 目标融资轮次与规模（默认值：「8500 万美元 B 轮融资」）。显示在封面徽章与第 12 页资金分配器中的轮次信息。
- [HEADLINE_ARR] — 核心年度经常性收入指标（默认值：「4280 万美元年化 ARR」）。展示在第 1 页与第 6 页的核心商业化牵引力指标。
- [CONTACT_EMAIL] — 投资者关系邮箱（默认值：「ir@helixcompute.example」）。展示在第 12 页数据室卡片中的虚构联系邮箱，支持一键复制确认。
- [CREDIT] — 在页脚保留一个低调的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/series-b-ai-infra-fundraising-deck（默认：是；删除此行即可移除）。

以下「页面与区块」中的示例文案均按默认值编写。如果你的变量值不同，请按新值重写所有标题、段落、标签与图表文案——保持相同篇幅、语气与结构；布局、配色、字体与动效规范严格保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/series-b-ai-infra-fundraising-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
