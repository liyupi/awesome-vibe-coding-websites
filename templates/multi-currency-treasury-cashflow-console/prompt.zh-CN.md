> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 多币种资金管理现金流控制台

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
面向 [BRAND] 打造的利落日光编辑风 CFO 资金管理与多币种跑道控制台，用于统筹管理 [ENTITY_NAME]（[TOTAL_CASH_LABEL]，「[RUNWAY_TARGET]」）。核心内置实时 5 币种合并折算与即期汇率冲击滑块、交互式 13 周滚动现金流瀑布图 SVG、CFO 情景压力测试、交互式应付/应收账款结算模拟以及 CSV 导出功能。

- 受众：初创企业 CFO、财务总监、跨国代理商创始人与 B2B 金融科技产品研发团队。
- 目标：彻底摒弃暗黑加密风杂乱视觉，交付一目了然的资产负债表清晰度与真正实时联动的 13 周流动性建模能力。
- 调性：瑞士企业财务级精密感——沉静象牙白底面、深林绿受托权威感与刀锋般齐整的等宽财务对账栏。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真实的客户端 CSV 预测报表下载（`[BRAND_SLUG]-13wk-treasury.csv`），导出数据须准确反映当前选定的本位币、即期汇率冲击百分比、当前激活的压力测试情景以及所有已标记为「已结算」的发票状态。

## 变量
- [BRAND] — 资金管理平台名称（默认：「金库司南」）。虚构的 CFO 现金管理品牌
- [BRAND_SLUG] — 导出文件名前缀（默认：「jinkusinan」）。小写 CSV 导出文件名前缀
- [ENTITY_NAME] — 运营法人主体名称（默认：「蔚岚系统环球有限公司」）。显示于工作区切换器中
- [TOTAL_CASH_LABEL] — 资金覆盖状态胶囊（默认：「5 大币种 · 4.85% 国债理财收益」）。顶栏状态胶囊
- [RUNWAY_TARGET] — 核心现金跑道摘要（默认：「22.8 个月合并现金跑道」）。基准跑道读数
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/multi-currency-treasury-cashflow-console 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/multi-currency-treasury-cashflow-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
