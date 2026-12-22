> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 限流算法沙盒

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款日光瑞士风的后端工程限流模拟器（[BRAND]，示例受保护路由「[ENDPOINT]」，基准配额「[DEFAULT_RPS]」），在交互式流量模型下同步对比令牌桶（Token Bucket）、漏桶（Leaky Bucket）、固定窗口（Fixed Window）与滑动窗口日志（Sliding Window Log）四种算法，配备动态 SVG 桶形可视化、实时 HTTP 200/429 遥测与可一键复制的 Redis Lua / TypeScript / Nginx 生产代码导出。

- 目标受众：后端工程师、分布式系统架构师、API 平台负责人，以及设计网关限流策略的站点可靠性工程师（SRE）。
- 核心目标：通过实时交互仿真与即粘即用的生产级代码片段，让微妙的 API 限流行为差异——尤其是突发容忍度与固定窗口边界双倍毛刺——一目了然。
- 视觉基调：日光瑞士风建筑级遥测美学——温润的技术石纸底色、发丝般锐利的 1px 石墨边框、鲜明的翡翠绿 200 与朱红 429 状态指示以及高密度等宽表格指标。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现真实的确定性客户端仿真引擎（`src/lib/rateLimitEngine.ts`），对同一条带毫秒时间戳的请求流并行运行全部 4 种算法（令牌桶、漏桶队列、固定窗口计数器、滑动窗口日志），支持动态调节配额上限、突发容量、时间窗口与流量模式预设。
  - 动态生成与用户滑块参数严格同步的生产级代码导出（Redis Lua 脚本、TypeScript 中间件、Nginx `limit_req` 配置），并配备一键复制确认反馈。

## 变量
- [BRAND] — 限流工程控制台名称（默认：「限流实验台」）。原创开发者基础设施工作台名称
- [ENDPOINT] — 模拟受保护 API 端点（默认：「POST /v1/payments/authorize」）。显示于实时网关顶栏
- [DEFAULT_RPS] — 初始基准配额标签（默认：「8 req/s」）。初始限流预算徽章
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/rate-limit-algorithm-sandbox（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/rate-limit-algorithm-sandbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
