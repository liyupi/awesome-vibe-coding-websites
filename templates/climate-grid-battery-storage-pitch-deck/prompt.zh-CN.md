> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 气候电网电池储能路演材料

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一套 10 页 16:9 北欧工业风清洁能源与电网级电池储能系统（BESS）投资者路演演示文稿，具备键盘/触控/缩略图网格导航、可折叠演讲者备注、交互式 24 小时风光套利与削峰填谷 SVG 调度模拟器页、交互式 MWh 装机规模与 CapEx/IRR 经济性探索页，以及横向 PDF 打印导出功能。

- 目标受众：基础设施私募股权基金、绿色项目融资银行、区域输电运营商及清洁技术机构投资者。
- 目标：在一套富有触感的交互式 16:9 演示文稿中，充分展现具有说服力的电网稳频工程实力与稳健的 15 年长约+峰谷套利基础设施回报。
- 语气与调性：北欧工业精密风范——沉稳、具可融资性、数学般严谨，扎根于兆瓦容量、毫秒级调频响应与合同现金流。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - npm install

## 变量
- [BRAND] — 能源基础设施公司名称（默认：“北伏电网”）。虚构的电网级电池储能开发商
- [PROJECT_TITLE] — 旗舰储能项目名称（默认：“斯卡格拉克 200 MWh 变电站储能枢纽”）。头条 BESS 项目标题
- [REGION] — 电网市场区域（默认：“北欧与北海电网区域”）。目标输电运营辖区
- [FOUNDER] — 核心高管领衔人（默认：“亨里克·索尔贝格，联合创始人兼 CEO”）。虚构清洁能源高管姓名与头衔
- [TARGET_IRR] — 核心股权回报率（默认：“15.8% 杠杆 IRR”）。预期基础设施项目内部收益率
- [CREDIT] — 在页脚保留一个精巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/climate-grid-battery-storage-pitch-deck（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与配图。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，以便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/climate-grid-battery-storage-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
