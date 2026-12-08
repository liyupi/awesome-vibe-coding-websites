> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 气候电网电池储能推介演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一份 10 页、16:9 的工业北欧清洁能源与电网级电池储能（BESS）投资者演示文稿，具备键盘/触摸/网格导航、可折叠演讲者备注、一张交互式 24-Hour Solar/Wind Arbitrage & Peak-Shaving SVG Dispatch Simulator 幻灯片、一张交互式 MWh Scale & CapEx/IRR Economics Explorer 幻灯片，以及横向 PDF 打印导出功能。

- 受众：基础设施私募股权基金、绿色项目融资银行、区域公用事业输电运营商，以及清洁技术机构投资者。
- 目标：在一份可触控、可交互的 16:9 演示文稿中，展示令人信服的电网稳定工程技术，以及可观的 15 年合约化 + 套利型基础设施回报。
- 基调：工业北欧式的精准——沉稳、可融资、数学上清晰锐利，并以兆瓦、频率响应毫秒数和合约化现金流为根基。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 能源基础设施公司（默认：“NordVolt Grid”）。虚构的电网级电池储能开发商
- [PROJECT_TITLE] — 旗舰储能部署项目（默认：“Skagerrak 200 MWh Substation Reserve”）。头条 BESS 项目标题
- [REGION] — 电网市场区域（默认：“Northern Europe & North Sea Grid”）。目标公用事业输电区域
- [FOUNDER] — 高管负责人（默认：“Henrik Solberg, Co-Founder & CEO”）。虚构的清洁能源高管姓名与头衔
- [TARGET_IRR] — 头条股权回报（默认：“15.8% Levered IRR”）。预计基础设施项目 IRR
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/climate-grid-battery-storage-pitch-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/climate-grid-battery-storage-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
