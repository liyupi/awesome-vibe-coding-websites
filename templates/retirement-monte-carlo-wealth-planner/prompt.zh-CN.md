> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 退休蒙特卡洛财富规划器

请严格按照下方说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一款沉静、可信赖的编辑金融风退休与净资产蒙特卡洛规划器 PWA（「[PLAN_TITLE]」，货币符号「[CURRENCY_SYM]」，「[TARGET_SWR]」）。整体以温润羊皮纸象牙白、深邃云杉绿、柔和鼠尾草、古董金与克制赤陶风险带勾勒——绝不使用任何假手机外框——能够从宽敞的桌面端左侧导航栏多窗格工作台无缝自适应为利落的移动端底部标签栏应用（`概览`、`人生事件`、`资产组合`、`压力测试`、`债务清偿`）。底层由带固定种子的纯前端 1,000 次蒙特卡洛仿真引擎驱动，横跨相对年龄轴（32 岁 → 95 岁，严格杜绝任何日历年份！），核心呈现：（1）首屏生存概率仪表（「92.4% 方案达成率 · 1,000 次模拟」）、95 岁中位传承资产、FIRE 财务自由目标年龄与月均安全支出；（2）主视觉高 DPI Canvas2D 蒙特卡洛扇形概率图（P10/P25/P50/P75/P90 概率锥 + 方案 B 虚线对比叠加 + 交互式年龄悬停擦洗）；（3）紧贴图表下方的交互式可拖拽人生事件轨道，用户可直接左右拖动里程碑胶囊（36 岁购房、41 岁间隔年、52 岁目标退休、67 岁养老金起领）即时重算全部 1,000 条模拟路径；（4）资产配置、税务账户桶与下滑轨道工作室；（5）通胀 / 收益顺序崩盘风险 / 安全提取率压力实验室；（6）债务雪球法（Snowball）与雪崩法（Avalanche）清偿对比模拟器；以及（7）真正离线导出（`@media print` 高管级规划报告 PDF、逐龄 `.csv` 明细表与 `.json` 存档读写）。

- 受众：科技行业从业者、独立创业者、规划财务自由的家庭以及个人理财教育者。
- 目标：用一款宁静、深度可交互且在笔记本与手机上同样顺手的蒙特卡洛财富工作台，取代令人生畏的传统退休电子表格。
- 语调：私人财富杂志般的沉静格调、透明清晰的数学推演、温润克制的安心感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 实现带固定种子的 1,000 次 Box-Muller 蒙特卡洛退休仿真器（src/engine/monteCarlo.ts），完整建模实际（通胀调整后）与名义收益、各类资产预期收益率与波动率矩阵（权益、债券、不动产、现金）、年度储蓄投入、税务账户提取顺序（应税账户 → 递延税账户 → 免税账户）、一次性与周期性人生事件、可选的退休初期市场暴跌冲击（收益顺序风险测试），并输出从当前年龄至 95 岁每一年的 P10/P25/P50/P75/P90 分位数。
  - 实现纯 TypeScript 债务雪球法 vs 雪崩法逐月摊还对比引擎（src/engine/debtPayoff.ts），精确计算节省的总利息与提前还清月数。
  - 遵循 track-standards.md 移动优先 PWA 规范：绝不绘制假手机外框；`<768px` 采用利落原生底部标签栏（5 个导航项，触控热区 >=44px）且零水平溢出；`>=768px` 切换为清爽左侧导航栏 + 宽敞分栏工作台。
  - 严格杜绝真实日历年份（不得出现 2026–2089）；所有图表坐标轴、事件胶囊与 CSV 行均以年龄（`32 岁` → `95 岁`）和相对年份（`第 +0 年` → `第 +63 年`）标注。
  - 在 src/content.ts 中预置 3 套贴近现实的家庭档案（32 岁早退 FIRE 工程师、38 岁双职工家庭、54 岁准退休优化方案），支持 localStorage 持久化、方案 A 与方案 B 快照对比，以及离线 CSV + JSON + `@media print` 高管级财务规划书 PDF 导出。
  - 遵循 prefers-reduced-motion 规范，确保在 1440x900 与 390x844 下零控制台报错、零水平溢出。

## 变量
- [BRAND] — 财富应用品牌名（默认：「港湾规划」）。虚构的个人财富规划器名称
- [PLAN_TITLE] — 默认规划方案标题（默认：「32→95 岁财务自由蓝图」）。初始激活的家庭场景
- [CURRENCY_SYM] — 展示货币符号（默认：「¥」）。所有资产余额使用的货币符号
- [TARGET_SWR] — 默认安全提取率标注（默认：「3.75% 安全提取率」）。安全提取率状态胶囊
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接并指向 https://vibefather.ai/t/retirement-monte-carlo-wealth-planner（默认：保留；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同长度、语调与结构改写每一处标题、段落、标签与图示说明；布局、色彩、排版与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/retirement-monte-carlo-wealth-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
