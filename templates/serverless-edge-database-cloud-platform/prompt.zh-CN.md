> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 无服务器边缘数据库云平台

请严格按照下方规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余结构、视觉与交互规范保持不变。

## 简介
面向全球无服务器边缘 SQL 数据库 [BRAND] 打造的旗舰级精密暗黑 SaaS 平台官网。融合实时流光边缘电路拓扑首屏、交互式 SQL 分支与亚 15ms 全球区域延迟演练场、架构 Bento 展板、实时按量计费计算器以及多语言开发者文档快速上手区。

- 目标受众：评估现代无服务器 SQL 基础设施的后端工程师、技术创始人、全栈团队与平台架构师。
- 核心目标：首屏即建立无可置疑的工程技术可信度，让开发者直接在着陆页上新建分支、运行 SQL 查询、对比全球边缘读取耗时并核算月度账单，实现高转化。
- 整体语气：精密工程、锐利克制、沉稳专业、零营销空话，且每一处控件均具备即时交互反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, outDir: 'dist' }`，确保相对静态路径托管零异常。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将品牌变量、CLI 前缀、全球 PoP 区域遥测、SQL 分支预设、查询结果数据集、计费单价与 SDK 快速上手代码片段全部集中存放在 `src/content.ts`，修改 [BRAND] 与 [CLI_BIN] 即可同步刷新全部代码与命令。
  - 使用高 DPI HTML5 Canvas 叠加可交互 SVG 节点绘制首屏流光边缘电路板，第 1 帧即启动连续光脉冲动效。
  - 所有区块默认即刻可见，杜绝 `opacity: 0` 或 `clip-path` 的 `IntersectionObserver` 隐藏陷阱，并为所有电路脉冲动画遵循 `prefers-reduced-motion`。

## 变量
- [BRAND] — 数据库云平台名称（默认：「脉核数据库」）。虚构的无服务器数据库云平台名称。
- [CLI_BIN] — CLI 命令与包作用域前缀（默认：「shardline」）。用于 CLI 安装命令与 SDK 导入示例的小写标识。
- [TAGLINE] — 简短技术定位语（默认：「支持零拷贝瞬时分支与亚 15ms 全球边缘读取的无服务器 SQL。」）。展示于首屏副标题与页脚。
- [PRIMARY_CTA] — 主注册/沙盒按钮文案（默认：「启动免费集群」）。点击后打开本地交互式集群开通弹窗。
- [CREDIT] — 在页脚保留一行低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/serverless-edge-database-cloud-platform（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写每一处标题、段落、标签与画面文案，而布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/serverless-edge-database-cloud-platform?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
