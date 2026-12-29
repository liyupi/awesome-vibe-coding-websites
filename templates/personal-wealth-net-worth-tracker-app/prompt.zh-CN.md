> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 个人财富与净资产追踪应用

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
为 [BRAND] 构建一款采用「电光暗黑金融科技（Electric Volt Dark Fintech）」美学的真响应式移动优先个人财富与净资产追踪 PWA。浏览器视口本身就是实时运行的应用界面，绝不绘制虚假手机边框或设备外壳。用户打开即可直接看到为 [PORTFOLIO_NAME] 预填充的多币种投资组合，内含支持指针/触控划动查值的 SVG 净资产面积走势图、交互式资产配置环形图、面向 [WEALTH_GOAL] 的实时复利增长模拟器，以及基于 localStorage 持久化存储的快捷记账与估值录入抽屉。

- 目标受众：具备金融素养的职场人士、独立创始人及全球化收入者，希望在移动端与桌面端同步追踪多币种资产、现金收益与长期复利里程碑。
- 核心目标：即时清晰呈现总净资产、资产结构、币种敞口与未来复利曲线，同时支持用户在离线状态下几秒内记录新交易或更新资产估值。
- 品牌调性：高能锐利、精准克制、沉稳且富有触感——像一件现代个人财富精密仪表，而非杂乱拥挤的交易终端。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源可在任意子路径干净加载且不产出 source map。
  - 在 `src/main.tsx` 中引入自托管字体权重：`@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）；严禁外链任何字体 CDN。
  - 在 Tailwind 主题中配置 `fontFamily` 令牌：`display`（`'Space Grotesk', sans-serif`）、`sans`（`'Inter', sans-serif`）与 `mono`（`'JetBrains Mono', monospace`），并对所有金额与数值统一启用 `font-variant-numeric: tabular-nums`。
  - 将全部默认品牌文案、虚构账户、历史净资产序列、汇率参数与初始流水记录集中存放在 `src/content.ts`，以便替换变量时完整更新整个工作区。
  - 将全部浏览器本地存储逻辑与模拟汇率换算工具隔离在 `src/storage.ts` 中，使用带版本号的 `localStorage` 键，并提供一键「重置演示数据」操作。
  - 确保在 390×844 移动端与 1440×900 桌面端均实现零横向溢出，触控视口中所有交互导航目标尺寸不小于 44×44px，严禁使用裸露的 `href='./'` 链接。

## 变量
- [BRAND] — 应用品牌名称（默认值：「电弧账本」）。展示在顶栏与左侧导航栏中的简短虚构金融科技产品名。
- [PORTFOLIO_NAME] — 默认工作区归属名称（默认值：「林栖家庭资产舱」）。展示在投资组合顶部的虚构个人或家庭名称。
- [BASE_CURRENCY] — 初始展示币种（默认值：「USD」）。从 USD、EUR、GBP、JPY 中选择作为初始激活币种。
- [WEALTH_GOAL] — 目标净资产里程碑（默认值：「1500000」）。用于进度条与复利模拟器中的纯数字目标值。
- [TAGLINE] — 产品简短副标题（默认值：「将每一笔账户、跨币种敞口与复利周期汇聚于零摩擦数字金库。」）。展示在桌面侧栏头部与页面标题元数据中的精炼说明。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/personal-wealth-net-worth-tracker-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。若你修改了变量值，请同步改写所有标题、段落、标签与图示文案——保持相近长度、语气与结构不变；布局、配色、字体与动效严格按规范执行。
请将全部文案、资源路径与链接按区块键名集中存放在单个内容文件（例如 `src/content.ts`）中，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/personal-wealth-net-worth-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
