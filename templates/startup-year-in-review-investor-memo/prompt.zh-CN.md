> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创业公司年度投资人备忘录

请严格按照下方规范构建本网站。用你自己的内容替换所有 [VARIABLES]；其余布局、配色、排版与交互规范保持不变。

## 简介
为 [BRAND]（[SERIES_STAGE]）打造的高管级交互式年度股东与投资人备忘录网站。整体采用严谨的瑞士编辑网格与日光磨砂玻璃卡片，将交互式 SVG 与 Canvas 财务可视化（支持基准方案 / 冲刺方案切换的 ARR 增长轨迹、净美元留存 NRR 瀑布桥图、同期群留存热力图以及实时现金跑道敏感度计算器），与 Q1–Q4 产品交付时间轴、跨部门致谢墙、下一周期战略路线图、JSON 数据导出以及出版级 `@media print` 董事会 PDF 汇报样式表融为一体，全部业务数据由单一 `src/content.ts` 文件统一驱动。

- 目标受众：风险投资合伙人、董事会成员、机构股东，以及准备年度周期复盘的 B2B SaaS 创始人。
- 核心目标：在交互式网页简报与清爽可打印的董事会 PDF 文件两种形态下，清晰呈现透明财务证据、产品交付动能、资本效率纪律与下一周期战略信心。
- 品牌语气：沉稳克制、理性分析、瑞士编辑质感、坦诚务实，以可核验的运营数字而非营销空话建立信任。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态构建产物在任意子路径均可运行且不含 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/instrument-serif/400.css`、`@fontsource/ibm-plex-sans`（400/500/600/700）与 `@fontsource/ibm-plex-mono`（400/500/600），实现全部字体本地自托管。
  - 将 100% 的公司文案、财务数据集、基准/冲刺预测、同期群留存矩阵、Q1–Q4 发布记录、团队致谢寄语及路线图里程碑集中放入单一强类型文件 `src/content.ts`，支持 5 分钟内完成全站内容替换。
  - 以基于 [BRAND] 派生的命名空间，将用户当前的方案选择（基准方案 / 冲刺方案）、已收藏章节、私密董事尽调批注及里程碑点赞状态持久化至 `localStorage`。
  - 在 `src/index.css` 中内置完整的 `@media print` 样式规则，将整份备忘录格式化为干净的 US Letter / A4 董事会汇报 PDF，自动隐藏导航控件并对图表与卡片启用 `break-inside: avoid`。

## 变量
- [BRAND] — 公司名称（默认：「先策指标」）。发布本年度股东备忘录的虚构 B2B SaaS 企业。
- [SERIES_STAGE] — 融资阶段与文档副标题（默认：「B 轮 · 年度股东备忘录」）。展示于报头处的简短阶段与报告类型标签，不包含公历年份。
- [HQ_CITY] — 总部运营城市（默认：「苏黎世与波士顿」）。显示于报头信息与页脚保密声明中的一至两个运营枢纽。
- [FOUNDER_NAME] — 首席执行官 / 创始人姓名（默认：「林艾琳」）。用于股东信落款与矢量签名的虚构高管姓名。
- [CFO_NAME] — 首席财务官 / 财务负责人姓名（默认：「奥卡福·马库斯」）。共同签署资本效率核验声明的虚构财务负责人。
- [PRIMARY_METRIC_HEADLINE] — 核心业绩摘要标题（默认：「期末 ARR $28.4M · 净美元留存率 134%」）。展示于高管封面数据带的一行核心业绩指标。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/startup-year-in-review-investor-memo（默认开启；删除本行即可移除）。

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数长度、语气与结构重写每一处标题、段落、标签与图表说明；布局、色彩、字体与动效保持原规范不变。
请将全部文案、数据指标与链接集中在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/startup-year-in-review-investor-memo?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
