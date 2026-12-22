> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# DNS 传播记录检查器

请严格按照以下规范构建本网站。请将所有 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款日光瑞士风格 DNS 解析追踪与区域文件检查器（[BRAND]，示例域名「[DEFAULT_DOMAIN]」，权威域名服务器「[DEFAULT_NS]」）。内置从根服务器到权威服务器的递归查询瀑布流模拟、带实时 SPF/DKIM/DMARC/根域名校验的 BIND 记录编辑器，以及覆盖全球 12 个区域的 TTL 传播收敛矩阵。

- 受众：负责排查域名迁移与邮件认证问题的 SRE 工程师、DevOps 团队、云架构师及全栈开发者。
- 目标：为基础设施团队提供开箱即用、一目了然的可视化诊断工作台，用于追踪 DNS 跳转链路、在生产切换前拦截隐蔽的区域文件或 SPF/DMARC 配置隐患，并一键复制规范的 BIND 记录。
- 调性：日光瑞士网络工程账簿风格——清爽的纸石底色、利落的 1px 细线边框、祖母绿传播完成徽章、琥珀色旧缓存 TTL 预警，以及朱红色语法校验诊断。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 使用相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建确定性的纯客户端 DNS 解析器、校验器与传播模拟器（`src/lib/dnsEngine.ts`），实现真实的 SPF 查询次数检查（RFC 7208 的 10 次查询上限）、DMARC 标签语法校验、根域名 CNAME 冲突检测、覆盖 12 个模拟全球边缘节点的 TTL 切换收敛模拟，以及干净的 BIND 区域文件与 `dig` 命令行导出。
  - 首屏即为 `[DEFAULT_DOMAIN]` 预加载丰富的示例区域记录，让递归追踪瀑布流、规则校验面板与 12 节点传播矩阵在首帧就充实鲜活。

## 变量
- [BRAND] — DNS 诊断控制台名称（默认：「域迹解析」）。虚构的开发者基础设施工具品牌
- [DEFAULT_DOMAIN] — 默认检查域名（默认：「edge.beichenops.io」）。首屏预加载的虚构域名
- [DEFAULT_NS] — 默认权威域名服务器（默认：「ns1.beichen-dns.net」）。显示在递归跳转追踪链路中
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/dns-propagation-record-inspector（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你的变量值不同，请按相同的篇幅、调性与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效须严格保持一致。
请将所有文案、图片路径和链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
