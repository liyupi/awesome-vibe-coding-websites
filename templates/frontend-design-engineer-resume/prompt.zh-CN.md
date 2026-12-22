> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 前端设计工程师简历

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范保持不变。

## 简介
为坐标 [LOCATION]、联系邮箱为 [CANDIDATE_EMAIL] 的虚构 [ROLE_TITLE] [CANDIDATE_NAME] 打造一份双模交互式在线简历与严格兼容 ATS 解析的可打印 CV。视觉体系扎根于暖画廊纸色（#FAF9F6）、利落卡片纯白（#FFFFFF）、石墨墨黑（#141518）、精密信号钴蓝（#1D4ED8）、求职状态祖母绿（#059669）以及可选的深黑曜阅读模式（#111215），并搭配 Space Grotesk + DM Sans + JetBrains Mono 字体组合。严格遵循简历赛道工艺标准：(1) **吸顶极简档案顶栏**：含 [CANDIDATE_NAME] 字母徽标、区块锚点跳转（`#experience` 履历、`#craft-proofs` 实时工艺、`#projects` 项目、`#skills` 技能）、亮/暗模式切换、一键「复制邮箱」以及高辨识度主按钮「打印 / 保存 ATS PDF」；(2) **利落首屏编辑风简历英雄区**：呈现 [CANDIDATE_NAME]、[ROLE_TITLE]、精炼的 2 句话工程工艺主张、实时求职状态徽章（「开放 Staff / Principal 级设计工程师机会」）、联络链接，以及 4 项经验证的核心成果指标（-48% 交互延迟、42 个已交付无障碍基础组件、60fps 零布局偏移微动效、140 万周活跃用户）；(3) **可展开职业履历账本**：收录 3 家虚构产品公司的任职经历，采用相对在职时长标签（如「在职 · 3 年」「2.5 年」「2 年」——严禁出现带具体年份的版权页脚），便于招聘方按需展开/收起详尽的架构与业务影响要点；(4) **网页专属「实时工艺实证」工作台**（在 `@media print` 下自动隐藏！）：内置 3 个小巧却真正可交互的前端微组件，一眼印证扎实的前端设计工程功底——(a) 交互式弹簧缓动曲线可视化与阻尼球测试器、(b) 实时 WCAG AA/AAA 色彩 Token 对比度检查器、(c) 丝滑支持键盘导航的分段指令胶囊切换器；(5) **可筛选精选项目与技术写作**（按设计系统 / 动效 / 无障碍 / 工具链筛选）+ 紧凑型技术技能矩阵与教育背景；(6) **严格 ATS 友好 `@media print` 打印样式表**：输出一尘不染的 1–2 页高对比度白底黑字 A4/US Letter 简历，自动隐藏导航栏、深色底纹与交互微件，并确保每段工作经历不被分页截断（`break-inside: avoid`）。所有个人资料均集中收纳于 `src/content.ts`，2 分钟即可完成个性化替换。

- 目标受众：申请顶尖产品团队的前端工程师、设计工程师、UI 架构师以及具备产品思维的全栈开发者。
- 目标：为技术求职者提供一份出众的交互式在线简历，既能向用人经理现场展现真实工艺水准，又能一键导出 100% 兼容 ATS 筛选系统的招聘级 PDF。
- 语气与格调：沉稳克制、利落精准、技术扎实、毫不张扬——资深设计工程师的匠心表达。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部简历数据（姓名、职位、链接、简介、工作经历、核心指标、项目、技能、教育背景）统一存放在 `src/content.ts` 中，方便求职者在两分钟内完成定制。
  - 内置严格 ATS 友好的 `@media print` 样式表（`@page { size: A4; margin: 14mm; }`），呈现纯白底上的锐利纯黑文字，自动隐藏网页交互微件与导航栏、全部展开工作经历要点，并强制执行 `break-inside: avoid`。

## 变量
- [CANDIDATE_NAME] — 候选人姓名（默认：「林汐」）。虚构的资深前端设计工程师姓名
- [ROLE_TITLE] — 目标职位头衔（默认：「主任前端设计工程师」）。展示在简历顶部的精炼职位名称
- [LOCATION] — 所在城市与办公偏好（默认：「上海 · 远程 / 混合办公」）。候选人城市与工作模式偏好
- [HEADLINE_METRIC] — 标志性量化成果（默认：「42 个无障碍基础组件 · 140 万周活」）。简短可信的工艺与规模实证
- [CANDIDATE_EMAIL] — 联系邮箱（默认：「linxi@linxi.example」）。虚构简历联系邮箱地址
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/frontend-design-engineer-resume（默认：是；删除此行即可移除）

「页面与区块」下的文案按上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
将所有文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/frontend-design-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
