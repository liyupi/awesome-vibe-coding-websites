> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Cron 表达式调度模拟器

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余结构、视觉与交互保持不变。

## 简介
[BRAND] 是一款瑞士明昼工程风格的交互式 Cron 表达式构建器与多时区执行模拟器，集自然语言语义解释、24 小时径向表盘与线性触发频次可视化、全球多时区调度对照表（UTC、纽约、伦敦、东京及自定义第五时区）、夏令时（DST）冲突预警、宕机漏触发（Misfire）恢复策略测试、多任务重叠冲突检测与精选预设库于一体——底层由纯前端 TypeScript 实时解析引擎驱动，零后端依赖。

- 目标受众：后端工程师、SRE 站点可靠性工程师、DevOps 专家、数据平台团队以及独立开发者，日常需要调试定时任务、核查跨区域批处理窗口并规避隐蔽的夏令时或任务碰撞事故。
- 核心目标：提供一个开箱即用的明昼精密工作台，让用户粘贴或点选构造任意 5 位 Cron 表达式，借助无公历年份的相对星期与偏移时间读懂全球各时区触发节奏，第一时间捕捉夏令时与多任务重叠冲突，并离线模拟节点宕机后的恢复负载。
- 语气与质感：瑞士明昼精密仪器质感——利落的 1px 建筑发丝网格、高对比子夜墨黑命令主带、等宽数字对齐读数，以及清晰的钴蓝/朱红/翠绿信号编码。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 可在任意静态子路径下完整运行且不生成 source map。
  - 在 `src/main.tsx` 中引入本地自托管字体 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600、700）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display`（`'Space Grotesk', sans-serif`）、`sans`（`'Inter', sans-serif`）与 `mono`（`'JetBrains Mono', monospace`）。
  - 将默认工作台文案、预置 5 任务调度队列、12 套精选 Cron 预设与时区目录集中存放在 `src/content.ts` 中，替换变量即可统一更新品牌与默认任务标识。
  - 在 `src/lib/cronEngine.ts` 中编写纯前端确定性 5 位 Unix Cron 解析器、自然语言翻译器、未来 25 次相对执行时间推演器、DST 风险诊断器、重叠冲突检测器与漏触发策略模拟引擎，完整支持 `*`、`*/n`、`a-b`、`a-b/n`、逗号列表、英文星期缩写（SUN-SAT）与月份缩写（JAN-DEC），并给出精准到字段的语法报错。
  - 所有未来执行时刻一律基于干净的相对星期与偏移周期计算（例如「今天 · 周一 14:15」「明天 · 周二 00:15」「第 +3 天 · 周四 08:15」「+4h 15m」），界面任意位置绝不渲染 4 位公历年份或硬编码固定公历日期。
  - 将多任务队列与用户偏好持久化至 `localStorage`，并将当前激活的 Cron 表达式同步至 URL 哈希状态（`#cron=...`），刷新或分享链接均可原样还原。

## 变量
- [BRAND] — 工作台品牌名（默认：「节拍网格」）。简洁虚构的 Cron 调度模拟工具名
- [WORKSPACE_NAME] — 工作区环境标识（默认：「核心调度 · 生产仿真」）。顶部仪表栏展示的技术环境标签
- [DEFAULT_CRON] — 初始 Cron 表达式（默认：「15 */4 * * 1-5」）。首次打开时预载的合法 5 位 Cron 表达式
- [PRIMARY_JOB_NAME] — 主任务标识符（默认：「ledger-reconcile-sweep」）。Crontab 导出行与多任务队列中展示的默认任务代号
- [HOME_TIMEZONE] — 基准参考时区（默认：「UTC」）。默认调度评估基准时区（如 UTC、America/New_York、Europe/London、Asia/Tokyo）
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/cron-expression-schedule-simulator（默认开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若替换了变量，请按相同字数、语气与信息结构同步改写全部标题、段落、标签与示例数据；布局、配色、字体与动效保持不变。
请将全部文案、素材路径与配置集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cron-expression-schedule-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
