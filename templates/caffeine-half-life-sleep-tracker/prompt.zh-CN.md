> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 咖啡因半衰期与睡眠追踪器

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款无边框暖纸质感的移动端 PWA 咖啡因药代动力学与睡眠截止时间追踪器（[BRAND]，默认「[BEDTIME_DEFAULT]」、「[HALF_LIFE_DEFAULT]」、「[DAILY_CAP]」）。支持一键记录意式浓缩/手冲/抹茶剂量，在 06:00 至 02:00 时间轴上实时渲染带交互时间滑块的指数级血药咖啡因衰减 SVG 曲线，当睡前残留量超出安全阈值时主动预警，并将所有记录持久化至 `localStorage`。

- 目标受众：精品咖啡爱好者、开发者、生物黑客、追求深度睡眠的创始人以及消费级移动 PWA 开发者。
- 核心目标：以诚实严谨的药代动力学数学模型与温润触感工艺，瞬间回答「现在再喝一杯意式浓缩会不会毁掉今晚的睡眠？」。
- 整体调性：精品烘焙馆般的温润宁静——燕麦亚麻纸面、浓郁双份浓缩墨色、清晰药代动力学精度，且绝无假手机边框。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 始终在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 严格打造零边框响应式移动 PWA：在 390x844 视口下呈现贴边原生感界面，配备 48px+ 触控热区与吸底 3 标签导航栏（`今日`、`饮品`、`档案`）；在 1440x900 桌面端舒展为居中双栏日间布局，严禁出现任何假手机壳。
  - 实现真实的指数吸收 + 半衰期衰减数学模型（`src/lib/caffeineMath.ts`，模拟 30 分钟平滑爬升至峰值，随后按指数 `0.5^(dt/halfLife)` 衰减），并将全部饮品记录、个人半衰期、就寝时间与 7 日汇总持久化在 `localStorage`。

## 变量
- [BRAND] — 咖啡因追踪 PWA 名称（默认：「半杯时钟」）。虚构温润移动健康应用名
- [BRAND_SLUG] — 小写域名标识（默认：「halfcup」）。用于 `localStorage` 键名前缀
- [BEDTIME_DEFAULT] — 目标就寝时间与 mg 阈值徽章（默认：「22:30 就寝 · <50 mg 安全阈值」）。显示于衰减曲线标记处
- [HALF_LIFE_DEFAULT] — 默认代谢速率标签（默认：「5.2 小时平均半衰期」）。显示于顶部遥测信息条
- [DAILY_CAP] — 每日建议摄入上限（默认：「每日上限 320 mg」）。进度条上限基准
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/caffeine-half-life-sleep-tracker（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与配图说明——保持相近长度、语气与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
