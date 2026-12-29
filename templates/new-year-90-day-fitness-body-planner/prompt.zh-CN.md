> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年 90 天健身塑形计划器

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与交互保持不变。

## 简介
构建 `[BRAND]`，一款循证科学的暗色工业风新年 90 天体型重塑与力量训练规划 Web 应用，服务于 `[ATHLETE_NAME]` 执行「`[PROGRAM_GOAL]`」（起始体重 `[START_WEIGHT_KG]` kg，目标腰围 `[TARGET_WAIST_CM]` cm）。界面采用哑光枪铁炭黑模块面板、1px 精加工钢丝分割线、高辨识度信号橙（Signal Orange）交互高亮与战术青（Tactical Teal）体征指示器。应用开屏直达预填充真实训练数据的运动指挥台，包含：（1）顶部固定战术指令栏，内置全局公制/英制（`kg/cm` 与 `lb/in`）实时单位切换、第 1–12 周周期切换器以及一键「打印周训练表」按钮；（2）首屏运动遥测总览，集成了 4 项实时联动 KPI 铭牌与自定义 SVG 宏量营养及周期就绪度仪表；（3）实时 Mifflin-St Jeor 基础代谢（BMR）、每日总能耗（TDEE）与蛋白质/碳水/脂肪宏量计算器，提供减脂（Cut）、体态重塑（Body Recomp）、精益增肌（Lean Bulk）三种预设、活动系数选择及每餐克数拆分；（4）可交互 12 周训练分化计划与组次打卡器，支持四分化上/下肢（4-Day Upper/Lower）与六分化推/拉/腿（6-Day Push-Pull-Legs）一键切换、单组点击打卡、重量/次数行内编辑、实时训练总容量计算及减载/渐进超负荷中周期徽章；（5）双纵轴交互式 SVG 体重与腰围趋势曲线图及行内每周打卡录入；（6）全量 `localStorage` 本地持久化、JSON 导入导出备份以及清晰的黑字白底 `@media print` 健身房周训练打印表。全部变量、分化动作库与示例打卡记录均集中存于单一 `src/content.ts` 文件中，严禁出现任何硬编码公历年份或固定日历日期。

- 目标受众：执行 90 天系统化减脂、体态重塑或精益增肌周期的力量训练者、高压职场人士、健身内容创作者与自主训练者。
- 产品目标：提供一款富有机械触感、零废话的运动规划仪表，让宏量营养算式、训练分化打卡、单次总容量、体围趋势曲线与可打印健身房记录板在浏览器离线环境下完全实时同步。
- 视觉与文案语气：工业感、战术化、循证科学、自律克制、实用至上——摒弃浮夸健身口号，每一项数字皆源于真实运动生理与营养学公式。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在子路径托管下正常解析且不生成 source map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/barlow-condensed`（字重 600、700、800）、`@fontsource/ibm-plex-sans`（字重 400、500、600）与 `@fontsource/ibm-plex-mono`（字重 400、500、600），并在 `tailwind.config.js` 中映射 `fontFamily.display`、`fontFamily.sans` 与 `fontFamily.mono`。
  - 将全部变量（`[BRAND]`、`[ATHLETE_NAME]`、`[PROGRAM_GOAL]`、`[START_WEIGHT_KG]`、`[TARGET_WAIST_CM]`、`[CREDIT]`）、Mifflin-St Jeor 活动系数、减脂/重塑/精益增肌预设、完整的四分化上/下肢与六分化推/拉/腿动作库（含目标组数/次数/RPE/负重）、12 周中周期阶段提示（含 W04、W08、W12 减载/收峰指引）以及第 1–5 周初始体重与腰围记录集中存放在单一强类型文件 `src/content.ts` 中。
  - 内部所有体征与杠铃负重数值统一采用公制标准（kg 与 cm）存储，当用户在公制（kg / cm）与英制（lb / ft-in / in）之间切换时进行无损换算展示与回写，杜绝反复切换导致的浮点漂移。
  - 将全部用户状态（单位制、当前周次 1–12、宏量计算器档案与预设、当前分化模式上/下肢或推/拉/腿、每周每日动作组次打卡状态与编辑后的重量/次数、自定义动作以及第 1–12 周体围记录）持久化至 `localStorage`（键名基于 `[BRAND]` 生成 slug，如 `kinetic90-planner-v1`），并提供 JSON 备份导出、JSON 导入与重置示例数据功能。
  - 在 `src/index.css` 与 React 中编写专属 `@media print` 打印样式及周健身房打印表组件：隐藏交互导航栏、滑块、弹窗与操作按钮，切换为白底深黑字高对比度表格，清晰打印当前周的每日宏量目标以及所选分化下每个训练日的动作、目标次数/RPE 与手写组次/重量/次数方格。
  - 对所有热量数值、宏量克数、重量、次数、总容量、周次角标及趋势图坐标轴刻度启用 `font-variant-numeric: tabular-nums`。
  - 保障桌面端（1440x900）与移动端（390x844）无页面级横向溢出：移动端顶部指令栏收拢为紧凑粘性栏配横向可滚快捷锚点条，宏量输入面板与宏量图表垂直堆叠，12 周进度条与体围台账置于独立的 `overflow-x-auto` 容器内。

## 变量
- [BRAND] — 训练系统名称（默认：「动能90」）。显示在顶栏、工业喷漆风字标、文档标题与可打印训练表头部的虚构运动规划品牌名。
- [ATHLETE_NAME] — 训练者姓名（默认：「陈曜」）。显示在遥测总览栏与可打印周训练表上的虚构训练者名称。
- [PROGRAM_GOAL] — 90 天塑形核心目标（默认：「精益力量与体态重塑周期」）。展示在指挥台与打印表页眉的简练训练块目标描述。
- [START_WEIGHT_KG] — 起始基准体重（kg）（默认：「82.5」）。用于初始化第 1 周基准点与 TDEE 计算器默认体重的纯数字公斤值。
- [TARGET_WAIST_CM] — 90 天目标腰围（cm）（默认：「79.0」）。在体围趋势图上绘制目标参考线的纯数字厘米值。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-90-day-fitness-body-planner（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。当你更换变量值时，请同步改写所有标题、正文、标签与示例数据，保持相近篇幅、语气与结构；布局、色彩、字体与动效保持原规范。
请将所有文案、资源路径与链接集中保存在单一内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-90-day-fitness-body-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
