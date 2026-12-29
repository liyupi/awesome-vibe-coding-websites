> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 云端 GPU 推理集群 SaaS

严格按照下方规范构建本网站。将全部 `[VARIABLES]` 替换为你自己的内容，其余布局、视觉与交互保持不变。

## 简介
面向 [BRAND] 的商业级 AI 基础设施 SaaS 旗舰营销官网，主打亚秒级无服务器 GPU 推理与自动弹性模型集群。整站采用精密暗黑建筑网格、电光伏特青绿与高频青色遥测视觉，首屏配备可交互集群吞吐 Canvas 控制台，并内置实时 GPU 算力档位选择器与按秒计费/吞吐基准计算器、可点击的全球边缘冷启动延迟拓扑图、带模拟部署日志的多标签 CLI/SDK 快速上手工作台，以及侧滑式沙盒集群创建抽屉。

- 目标受众：评估无服务器 GPU 推理延迟、吞吐单位成本与开发者体验的机器学习基础设施负责人、AI 创业创始人、系统工程师与 CTO。
- 核心目标：通过实时可交互工具直观证明亚秒级冷启动、透明按秒计费经济性与零阻力 CLI 部署体验，将技术决策者高效转化为沙盒集群试用用户。
- 语气风格：技术化、精准克制、笃定专业、数据优先、杜绝营销空话；用扎实清晰的工程语言与等宽表格数值说话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保全部打包资源在任意静态子路径下正常加载且不输出 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display`（`'Space Grotesk', sans-serif`）、`sans`（`'Plus Jakarta Sans', sans-serif`）、`mono`（`'JetBrains Mono', monospace`），并注册自定义曜石黑表面色、伏特青绿与信号青工具类。
  - 将全部品牌变量、加速卡硬件规格、基准定价公式、全球边缘节点（PoP）、CLI/SDK 代码片段、工程客户案例、定价方案与常见问题集中存放在 `src/content.ts`，替换任意变量即可全站一致更新。
  - 在 `src/index.css` 与 Canvas 的 `requestAnimationFrame` 循环中处理 `prefers-reduced-motion` 媒体查询，当用户偏好减少动态效果时优雅停留在清晰的静态画面。

## 变量
- [BRAND] — 平台名称（默认值：「张量格云」）。显示在顶栏、首屏、CLI 文档与页脚中的虚构 AI 算力基础设施品牌名。
- [BRAND_SLUG] — CLI 与域名标识（默认值：`tensorgrid`）。用于 CLI 命令、包名与模拟推理端点的小写短标识。
- [PRIMARY_TAGLINE] — 首屏展示主标题（默认值：「全球尺度的亚秒级无服务器 GPU 推理集群」）。传达核心基础设施价值主张的首屏大标题。
- [HERO_METRIC] — 首屏延迟基准指标（默认值：「180 ms 冷启动」）。在首屏眉标与遥测读数中突出的紧凑基准标签。
- [SUPPORT_EMAIL] — 工程联系邮箱（默认值：`infra@tensorgrid.example`）。展示在企业级配置抽屉与页脚的虚构联系地址。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/cloud-gpu-inference-cluster-saas（默认保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cloud-gpu-inference-cluster-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
