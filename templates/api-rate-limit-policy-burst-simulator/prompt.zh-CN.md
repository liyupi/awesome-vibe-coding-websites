> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# API 限流策略与突发流量模拟器

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款面向 [BRAND] 的日间瑞士风格后端 API 限流策略模拟器（「[API_TAG]」，初始策略「[DEFAULT_TIER]」，初始负载「[SCENARIO_NAME]」）。在同一实时突发流量下并排对比令牌桶（Token Bucket）、滑动窗口（Sliding Window）、固定窗口（Fixed Window）与漏桶（Leaky Bucket）算法，并一键导出生产级 Nginx/Envoy/Lua 配置。

- 目标受众：后端架构师、API 平台负责人、SRE 以及设计高韧性多层级 API 限流的 SaaS 创始人。
- 核心目标：直观暴露固定窗口边界尖峰的隐蔽缺陷，验证不同配额层级下精确的 HTTP 429 突发限流行为，并在数秒内生成零错误生产网关配置。
- 整体调性：日间瑞士系统工程精密感——锐利极细分割线、一目了然的 200 与 429 遥测对比，以及严谨诚实的分布式系统数学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 始终在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现真实确定性的令牌桶、滑动窗口计数/日志、固定窗口计数与漏桶仿真引擎，在 30 秒滑动时间轴上实时运行，支持手动注入「+50 请求突发」并动态生成生产级 Nginx/Envoy/Lua 配置代码。

## 变量
- [BRAND] — 限流模拟器名称（默认：「配额工坊」）。虚构 API 开发者工具名
- [API_TAG] — 页眉网关策略标签（默认：「边缘网关 · 多层级配额策略」）。页眉技术徽章
- [DEFAULT_TIER] — 默认选中计费档位徽章（默认：「专业版 · 50 RPS / 100 突发配额」）。初始激活档位摘要
- [SCENARIO_NAME] — 默认流量突发场景（默认：「窗口边界突发流量冲击」）。初始模拟流量负载
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/api-rate-limit-policy-burst-simulator（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与配图说明——保持相近长度、语气与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/api-rate-limit-policy-burst-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
