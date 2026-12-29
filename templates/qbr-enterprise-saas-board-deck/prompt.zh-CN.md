> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 企业级 SaaS 季度董事会复盘演示文稿

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局与交互保持不变。

## 简介
一套为 [BRAND] 打造的 12 页 16:9 交互式企业级 SaaS 季度业务复盘（QBR）与董事会汇报演示文稿，在董事会黑曜石深色页与建筑感瑞士瓷白浅色页之间交替推进，完整内置键盘/手势切换、缩略图总览网格、演讲者备注与实时计时器、交互式 NRR 队列留存热力图、实时 ARR 扩张情景滑块、区域商机瀑布图、客户健康度散点矩阵，以及一页一屏的干净打印导出 PDF 样式。

- 目标受众：向董事会与企业核心利益相关方汇报季度经营表现的 B2B SaaS 创始人、CFO、财务副总裁、营收运营（RevOps）与客户成功负责人。
- 核心目标：交付一套具备权威董事会质感与瑞士视觉秩序的交互式演示文稿，兼顾高密度等宽核心指标展示、现场财务情景推演与一键导出整洁 PDF 讲义。
- 视觉基调：克制权威、数据优先的瑞士董事会极简主义，融合精密深色 SaaS 仪表质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下无误加载且不生成 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource/jetbrains-mono`；所有财务 KPI、图表坐标轴、热力图与表格均强制开启 `font-variant-numeric: tabular-nums`。
  - 将全部 12 页的结构化文案、KPI 数值、区域瀑布数据、NRR 队列矩阵、12 家虚构企业客户档案、风险台账条目、预算配比与演讲者备注集中保存在 `src/content.ts`，方便一处修改全局同步。
  - 支持 Hash 深链跳转（`#/slide/1` 至 `#/slide/12`），无 Hash 初次打开时默认稳健落在第 1 页。
  - 在 `src/index.css` 中编写专属 `@media print` 样式，配置 `@page { size: 16in 9in landscape; margin: 0; }`，自动隐藏全部交互控件并将 12 页逐页平铺输出，通过 `print-color-adjust: exact` 精准保留深浅色底色。

## 变量
- [BRAND] — SaaS 企业名称（默认：「层衡数据 StrataMetric」）。进行季度经营复盘与董事会汇报的虚构 B2B SaaS 企业。
- [DECK_TITLE] — 演示文稿主标题（默认：「季度业务复盘与董事会汇报」）。显示在第 01 页封面主标题及各页页眉页脚标识条中。
- [FISCAL_PERIOD] — 相对财季标签（默认：「第 4 季度 · 第 3 财年」）。相对季度与经营年份标签（严禁出现 2025、2026 等公历年份）。
- [PRESENTER] — 汇报人姓名与头衔（默认：「林予安，首席执行官」）。显示在封面与末页治理决议栏中的高管汇报人署名。
- [HEADLINE_ARR] — 期末 ARR 核心指标（默认：「$84.6M」）。锚定在封面与高管记分卡中的核心年度经常性收入数字。
- [CREDIT] — 在末页底部保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/qbr-enterprise-saas-board-deck（默认：是；删除本行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与图表内容。布局、配色、字体与动效规范保持不变。
请将所有文案、路径与链接集中在单个内容文件（如 `src/content.ts`）中按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/qbr-enterprise-saas-board-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
