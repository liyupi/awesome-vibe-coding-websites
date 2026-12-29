> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创作者订阅营收 CRM 仪表盘

请严格按照下方规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余结构、视觉与交互规范保持不变。

## 简介
面向 [BRAND] 打造的流光金融科技（Luminous Fintech）多视图 SaaS 营收分析与订阅者 CRM 工作台，默认预载独立出版品牌 [CREATOR_STUDIO] 的完整运营数据。内置实时 MRR/NRR/LTV/流失率图表、8 期群组留存热力图、支持搜索筛选且带侧滑会员档案与 CSV 导出的订阅者账本、持久化至 `localStorage` 的自动化邮件触发规则工作室，以及利落的浅色/深色主题切换器。

- 目标受众：需要持续追踪订阅会员健康度的独立通讯作者、付费社群创始人、数字课程创作者以及独立 SaaS 运营者。
- 核心目标：在 `1440px` 桌面端与 `390px` 移动端首帧即呈现高触感、管理层级别的金融工作台，让数据立即可交互、可执行。
- 整体语气：通透流光、权威清晰、冷静克制，兼具金融科技级精度与极佳的等宽数字可读性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, outDir: 'dist' }` 以支持静态托管。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 开启 Tailwind `darkMode: 'class'`，并将用户的浅色/深色主题偏好、自动化规则开关、新建自定义规则以及订阅者套餐/抵扣修改全部持久化至 `localStorage`。
  - 将品牌标识、创作者工作室信息、时间周期数据集（30D、90D、12M）、8 期群组留存矩阵、18 条虚构订阅者记录与默认自动化工作流全部集中管理在 `src/content.ts` 中。
  - 通过 URL Hash（`#/overview`、`#/cohorts`、`#/subscribers`、`#/automations`）在 4 个工作台视图间干净路由，无 Hash 时默认进入 `#/overview`，杜绝任何裸 `href='./'` 链接。
  - 严禁在界面外绘制虚拟手机壳或设备边框；桌面端（`>= 1024px`）呈现真正的响应式左侧导航栏，移动端（`< 768px`）呈现原生质感的底部 4 标签栏与紧凑顶栏，触控热区 `>= 44px` 且零横向溢出。
  - 全程严格使用不含公历日期的相对标签（`P1`..`P12`、`Cohort C1`..`Cohort C8`、`M0`..`M7`、「已订阅 14 个月」、「2 小时前」），确保界面绝不出现公历年份或日历日期。

## 变量
- [BRAND] — CRM 平台品牌名称（默认：「盈脉账本」）。虚构的创作者营收 CRM 平台名称。
- [CREATOR_STUDIO] — 当前创作者工作空间名称（默认：「科拉与原野通讯」）。工作台内展示的虚构独立出版物或工作室名称。
- [MONTHLY_GOAL] — 月度经常性收入目标（默认：「$55,000」）。展示于左侧栏 MRR 目标进度仪表中的月度目标金额。
- [PRIMARY_CTA] — 顶栏主操作按钮文案（默认：「新建触发规则」）。点击后打开创建新自动化留存邮件规则的弹窗。
- [CREDIT] — 在页脚保留一行低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/creator-subscription-crm-dashboard（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写每一处标题、段落、标签与画面文案，而布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/creator-subscription-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
