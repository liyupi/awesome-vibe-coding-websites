> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# TLS 握手证书检查器

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款日光瑞士风的交互式 TLS 1.3 握手单步追踪与 X.509 证书链检查器（[BRAND]，默认主机「[DEFAULT_HOST]」，加密套件「[DEFAULT_CIPHER]」）。完整模拟 1-RTT 与 2-RTT 握手报文往返、可点击的三级 X.509 信任链校验、SAN/OCSP/mTLS 诊断，以及可一键复制的 OpenSSL CLI 命令。

- 目标受众：站点可靠性工程师（SRE）、后端开发者、安全架构师，以及排查 HTTPS 证书与双向 TLS（mTLS）故障的 DevOps 负责人。
- 核心目标：借助清晰直观的交互式可视化调试台，彻底揭开 TLS 1.3 握手流程与 X.509 证书链校验失败背后的神秘面纱。
- 视觉基调：日光瑞士风安全审计专刊——暖纸石色画布、利落的 1px 石墨分割线、翡翠绿信任验证徽章、琥珀色旧版协议警告与朱红色证书链断裂告警。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建确定性的 TLS 1.3 / 1.2 握手与 X.509 校验引擎（`src/lib/tlsEngine.ts`），建模 5 个真实诊断场景（TLS 1.3 A+、旧版 TLS 1.2、SAN 主机名不匹配、中间证书链缺失、双向认证 mTLS），支持交互式单步回放（`上一步 / 播放 / 下一步`）、可点击报文十六进制/字段拆解、交互式三级 X.509 节点检视以及动态 `openssl s_client` 命令生成。
  - 所有证书有效期标签必须严格采用相对时间表述（`有效 · 剩余 84 天` 或 `已过期 · 14 天前`）——绝不渲染公历年份。

## 变量
- [BRAND] — TLS 诊断控制台名称（默认：「密迹检视」）。原创安全工程工作台名称
- [DEFAULT_HOST] — 默认受检主机名（默认：「api.veridianmesh.dev」）。虚构的 TLS 服务端主机名
- [DEFAULT_CIPHER] — 默认协商加密套件（默认：「TLS_AES_256_GCM_SHA384」）。显示于协商会话徽章中
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/tls-handshake-certificate-inspector（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tls-handshake-certificate-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
