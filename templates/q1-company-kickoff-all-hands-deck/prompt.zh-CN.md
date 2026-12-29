> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Q1 公司启动会与全员大会交互式演示文稿

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为虚构的企业级基础设施软件公司 [BRAND] 构建一套 12 页 16:9 交互式企业 Q1 启动会与年度全员大会演示文稿。整体采用瑞士平面排版严谨度，搭配暖曜石深色画布与香槟金、信号翠绿、冰川钴蓝数据强调色；包含高扫读性的高管数据图表、可点击组织架构拓扑图、可按赛道筛选的 Q1–Q4 路线图、实时交互式 KPI 与人头情景推演沙盒、完整的浏览器演讲工具栏（键盘/触控切换、`G` 缩略图总览网格、`N` 演讲者备注与实时计时器、`F` 全屏模式）以及专属的每页一屏 `@media print` PDF 导出样式。全部内容集中维护在单个 `src/content.ts` 文件中，全站严禁硬编码公历年份或固定日期。

- 目标受众：面向全公司宣讲战略复盘、组织升级与季度经营目标的创始人、CEO、COO、VP 及业务负责人。
- 核心目标：在一套克制精炼的浏览器演示系统中统一全员认知——覆盖上周期成果验证、组织架构、Q1–Q4 核心优先级与可交互财务推演，同时支持一键导出整洁的 12 页打印版 PDF。
- 语气风格：高管级、建筑感、克制、坦诚且数据驱动——杜绝空洞口号，控制每页文字密度，凸显视觉权威感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对路径静态资源在子路径托管下正常解析且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.js` 中映射 `display`、`sans` 与 `mono` 字体家族。
  - 将全部变量（[BRAND]、[SESSION_LABEL]、[MISSION_STATEMENT]、[LEAD_METRIC]、[LEADERSHIP_CONTACT]、[CREDIT]）、12 页幻灯片数据、演讲备注、节奏参考时长、上周期财务指标、客户增购案例、可点击组织小队节点、Q1–Q4 战略支柱、季度路线图里程碑、KPI 情景沙盒默认值与预设、稳定性基准、风控护栏、文化信条以及首月 30 天承诺集中存放在结构清晰的 `src/content.ts` 文件中。
  - 将当前页码（1–12）与 URL Hash 双向同步（`#/slide/1` 至 `#/slide/12`，无 Hash 时默认平稳落在第 1 页），并将 KPI 情景滑块参数及当前预设按 [BRAND] 键名持久化到 `localStorage`。
  - 在 `src/index.css` 中编写专属 `@media print` 样式，设置 `@page { size: 16in 9in; margin: 0; }` 与 `print-color-adjust: exact`，隐藏全部演讲工具栏与浮层（顶栏、底部进度条、备注抽屉、缩略图弹窗、翻页箭头），并通过独立打印容器以精确 16:9 比例逐页排布全部 12 页幻灯片（`break-after: page`），使浏览器「打印 / 另存为 PDF」直接输出 12 页利落演示稿。
  - 在 1440×900 桌面视口下保持无溢出居中 16:9 宽屏舞台；在 390×844 移动视口下优雅自适应为纵向堆叠瑞士卡片，支持左右滑动手势且零横向溢出。

## 变量
- [BRAND] — 公司名称（默认：「星纬系统」）。显示在标志、顶栏、封面与文档标题中的虚构公司名。
- [SESSION_LABEL] — 启动会场次标签（默认：「年度 Q1 启动会暨全员大会」）。不含硬编码公历年份的常青场次标签。
- [MISSION_STATEMENT] — 公司使命一句话（默认：「为自治企业运维打造精密基础设施」）。简明扼要阐述核心价值主张。
- [LEAD_METRIC] — 封面核心成果指标（默认：「$68.4M ARR · 134% NRR」）。展示于封面徽章的标志性量化战绩。
- [LEADERSHIP_CONTACT] — 全员大会问答邮箱（默认：「allhands@meridiansystems.example」）。展示在封底页并支持一键复制的内部高管问答联络地址。
- [CREDIT] — 在页脚保留细微的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/q1-company-kickoff-all-hands-deck（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。当你的变量值不同时，请同步改写每一处标题、段落、标签与图示内容——保持相同篇幅、语气与结构。布局、配色、排版与动效保持不变。
将全部文案、图片路径与链接集中在同一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/q1-company-kickoff-all-hands-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
