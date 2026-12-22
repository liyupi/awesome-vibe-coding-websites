> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 网络安全事件复盘演示文稿

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一套面向安全工程与 SRE 团队的 10 页 16:9 深色网络安全事件复盘演示文稿，具备键盘/触控/总览网格导航、可折叠演讲者备注抽屉、交互式 SVG 事件爆炸半径与时间线回放浏览器页、交互式 MTTD/MTTR 恢复曲线模拟器页、可筛选加固整改矩阵页以及横向 PDF 打印导出功能。

- 受众：主持无指责事后复盘汇报的 CISO、工程副总裁、董事会审计委员会、企业安全评审团队与 SRE 事件指挥官。
- 目标：以毋庸置疑的工程严谨度，清晰传达根本原因、爆炸半径遏制过程、如实披露的客户影响以及可落地的零信任整改方案。
- 调性：无指责、利落、取证级严谨、公开透明且沉着冷静——精确时间戳（`T+00m`）、绝不含糊其辞、视觉层级严明克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - npm install

## 变量
- [BRAND] — 工程组织名称（默认：「神盾云平台」）。发布此次复盘报告的虚构云平台或 SaaS 平台
- [INCIDENT_ID] — 事件编号（默认：「INC-4092 · SEV-1 事后复盘」）。不含日历年份的恒久事件标识符
- [COMMANDER] — 事件指挥官（默认：「陈明远 · 主任 SRE 负责人」）。虚构的事件指挥官姓名与职级
- [DURATION_HEADLINE] — 总影响时长摘要（默认：「47 分钟 · 零数据泄露」）。核心高管安抚指标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/cybersecurity-incident-postmortem-deck 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cybersecurity-incident-postmortem-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
