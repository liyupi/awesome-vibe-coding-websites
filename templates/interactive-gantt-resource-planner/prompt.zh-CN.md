> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式甘特图资源规划器

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND] 打造的沉静浅色系高触感交互式甘特图与关键路径资源规划器，用于管理「[PROGRAM_NAME]」（「[TEAM_LABEL]」、「[HORIZON]」）。视觉采用温润板岩白底、利落细线边框、钴蓝活跃任务条、朱红关键路径高亮与翡翠绿已完成进度填充，将左侧可折叠 WBS 任务分解树与右侧直接操控式 SVG/HTML 甘特画布有机结合，并全程使用相对排期坐标（第 W01–W20 周 / 冲刺 S01–S10 / 第 D01–D100 天——零公历日期！）。项目负责人可直接拖拽任务条重新排期、拖拽左右边缘调整工期、一键开启关键路径高亮（通过正向/反向 CPM 拓扑遍历实时动态计算！）、切换基线偏差虚影条、点击任意任务条在滑出检视器中编辑完成百分比、负责人、每日投入工时、状态及前置依赖；同步监控底部团队产能与超负荷热力图（以琥珀/绯红色醒目标出负荷 >100% 的成员）；自由切换 4 大视图（甘特图 + 产能分栏、全量负荷矩阵、可筛选任务表、里程碑追踪器）；在 3 套预置完整项目计划间切换，支持撤销/重做，并可离线导出高清 SVG/PNG 排期图、CSV 任务清单或横向 `@media print` 高管汇报 PDF。

- 目标受众：研发经理、技术项目经理（TPM）、创意机构制片人、创业团队创始人以及软硬件发布负责人。
- 核心目标：交付一款真正可交互、稳健可靠的 CPM 甘特图 + 团队产能工作台，首帧即展现精良工程美学，并能实时解决排期冲突与超负荷问题。
- 整体调性：利落的产品工程清晰感、Linear 级别的克制触感、高可读性的沉稳运维美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 实现真实的关键路径法（CPM）图调度引擎（src/engine/cpm.ts），计算最早开始/结束时间、最晚开始/结束时间、总浮动/宽裕天数、关键路径任务 ID、依赖编辑循环检测、拖动前置任务时的完成-开始自动级联顺延，以及每周每人产能利用率 %（标准产能 = 40h/周）。
  - 在 src/content.ts 中编写 3 套完整逼真、各含 16–20 项任务的多工作流项目计划，且仅使用相对排期坐标（第 D01–D100 天、第 W01–W20 周、冲刺 S01–S10——绝不使用公历日期）：（1）平台 v2.0 正式发布；（2）移动端应用架构重写；（3）硬件 EVT 至量产（MP）项目。
  - 支持甘特任务条直接指针拖拽移动与边缘拖拽缩放（自动吸附整天）、实时 SVG 正交/贝塞尔依赖连线、可切换的关键路径高亮描边、基线虚影对比条、新建任务 / 新建里程碑 / 一键自动平衡超负荷操作，以及 40 步撤销/重做与 localStorage 持久化。
  - 实现真正的离线导出：利落的独立甘特图 `.svg` 下载、Canvas 渲染的高 DPI `.png`、`.csv` 任务与资源排期表、JSON 项目保存/载入，以及横向 `@media print` 高管排期打印样式表。
  - 严格遵循 prefers-reduced-motion，确保在 1440x900 与 390x844 分辨率下控制台零报错且无横向溢出。

## 变量
- [BRAND] — 规划工具名称（默认：「节拍排期」）。虚构的项目排期工具名称
- [PROGRAM_NAME] — 默认项目路线图名称（默认：「平台 v2.0 正式发布」）。初始载入的多工作流项目名称
- [TEAM_LABEL] — 默认研发团队名称（默认：「核心产品与基础架构组」）。顶栏副标题中的团队标识
- [HORIZON] — 相对排期跨度标签（默认：「16 周 · 8 个冲刺」）。不含日期的周期跨度标签
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/interactive-gantt-resource-planner 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持原规范。
将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-gantt-resource-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
