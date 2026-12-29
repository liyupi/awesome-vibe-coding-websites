> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 实时特性开关与 A/B 实验 SaaS 官网

请严格按照以下规范构建该网站。仅将 `[VARIABLES]` 替换为你自己的内容，其余布局、色彩、字体与交互保持不变。

## 简介
面向 [BRAND] 打造的精密深色开发者 SaaS 高转化官网，聚焦实时特性开关、渐进式灰度金丝雀发布与统计 A/B 实验引擎。首屏直接内置可交互的灰度发布比例滑块与紧急熔断开关控制台并联动实时遥测曲线，向下延展确定性规则命中调试台、贝叶斯实验检验舱、多语言 SDK 代码切换器以及透明 MAU 用量计价器。

- 目标受众：研发副总裁、平台架构师、产品工程师以及高频发布 Web、移动端与后端版本的 DevOps 负责人。
- 核心目标：在首屏直接以真实可操作的交互控件证明亚毫秒级本地评估速度、安全的渐进发布与严谨的统计实验能力，将技术评估者转化为沙箱注册用户或架构评审线索。
- 语气与气质：精准、坦诚、开发者原生且数据驱动——杜绝空洞营销词汇，用具体毫秒延迟、确定性哈希计算与干脆代码片段说话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保全部打包资源按相对路径加载且零 source map。
  - 在 `src/main.tsx` 中自托管引入字重：`@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display`（'Space Grotesk', system-ui, sans-serif）、`sans`（'Inter', system-ui, sans-serif）与 `mono`（'JetBrains Mono', monospace）。
  - 将全部品牌变量、开关控制台默认态、定向规则、实验数据集、基于 `[BRAND_SLUG]` 动态生成的多语言 SDK 代码片段、MAU 计价档位、工程师口碑与常见问答集中存放在 `src/content.ts`。
  - 实现纯前端确定性哈希分桶算法（FNV-1a / Murmur 风格 32 位哈希映射至 0..999），令定向规则调试台在每次切换上下文属性时输出真实可复现的命中追踪结果。

## 变量
- [BRAND] — 品牌名称（默认：「脉枢实验室」）。虚构的开发者特性开关 SaaS 品牌名称
- [BRAND_SLUG] — SDK 包名标识（默认：「switchboard」）。用于 CLI 命令与多语言 SDK 包导入路径的小写标识符
- [TAGLINE] — 首屏副标题（默认：「亚毫秒边缘延迟下的渐进式特性开关、瞬时熔断回滚与贝叶斯 A/B 实验平台。」）。置于主标题下方的凝练技术价值主张
- [PRIMARY_CTA] — 主行动按钮（默认：「开启免费沙箱」）。核心开发者注册转化按钮
- [ENTERPRISE_CTA] — 次行动按钮（默认：「预约架构评审」）。企业级技术咨询转化按钮
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/realtime-feature-flag-experiment-saas（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范。
将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）并按区块键名组织，以便后续替换内容时无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/realtime-feature-flag-experiment-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
