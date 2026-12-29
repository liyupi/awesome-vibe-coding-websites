> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 零信任 API 网关安全 SaaS

严格按照下方规范构建本网站。将全部 `[VARIABLES]` 替换为你自己的内容，其余布局、视觉与交互保持不变。

## 简介
面向 [BRAND] 的高转化网络安全 SaaS 旗舰官网，主打边缘零信任 API 网关与实时恶意机器人拦截盾。整站采用暗黑战术 HUD 美学与防卫翠绿、猩红威胁遥测配色，首屏内置实时可交互「威胁检测控制台」——访客可自由开关限流、WAF 核心、机器人指纹与 JSON Schema 强校验规则，并在 HTML5 Canvas 防护盾上亲眼观察模拟攻击波被拦截或穿透；页面还包含交互式 4 层边缘执行管线、实时载荷模糊测试与攻击回放沙盒、多标签策略 DSL 与 CLI 工作台、按量计费的企业级定价滑块，以及侧滑式策略部署抽屉。

- 目标受众：负责加固公网与合作伙伴 API、抵御自动化滥用与 Schema 漏洞攻击的 CISO、应用安全架构师、平台工程负责人与金融科技/SaaS CTO。
- 核心目标：直接在浏览器中直观验证 2 毫秒内确定性零信任拦截能力与开发者友好的策略即代码工作流，将技术评估者高效转化为沙盒网关部署用户。
- 语气风格：权威、战术级精准、克制零噱头；如同系统安全简报与交互式防卫驾驶舱的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/chakra-petch (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子路径下稳定加载且不输出 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/chakra-petch`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/ibm-plex-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中注册 `display`（`'Chakra Petch', sans-serif`）、`sans`（`'Inter', sans-serif`）与 `mono`（`'IBM Plex Mono', monospace`）字体令牌，以及装甲曜石、防卫翠绿、猩红威胁与战术琥珀配色变量。
  - 将全部品牌变量、威胁模拟配置、4 层执行管线指标、攻击回放样本、策略 DSL 代码模板、按量定价公式、安全工程案例与常见问题集中存放在 `src/content.ts`。
  - 在 CSS 与 Canvas `requestAnimationFrame` 循环中遵循 `prefers-reduced-motion`，确保开启减少动效的用户看到清晰的静态防护雷达视图，同时保留全部开关与攻击回放交互能力。

## 变量
- [BRAND] — 安全平台名称（默认值：「盾锋边界」）。显示在导航栏、HUD 遥测顶栏、策略文档与页脚中的虚构零信任 API 网关品牌名。
- [BRAND_SLUG] — CLI 与策略命名空间（默认值：`aegisedge`）。用于 CLI 命令、YAML 规则模式与模拟边缘主机名的小写短标识。
- [PRIMARY_TAGLINE] — 首屏展示主标题（默认值：「在恶意流量触达源站之前全面拦截 API 滥用」）。锚定于首屏的高冲击力安全主标题。
- [HERO_METRIC] — 首屏延迟性能眉标（默认值：「1.4 ms 边缘检测耗时」）。展示在首屏状态胶囊中的精炼性能实测标签。
- [SUPPORT_EMAIL] — 安全架构师联系邮箱（默认值：`secops@aegisedge.example`）。展示在企业配置抽屉与页脚中的虚构联系邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/zero-trust-api-gateway-security-saas（默认保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/zero-trust-api-gateway-security-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
