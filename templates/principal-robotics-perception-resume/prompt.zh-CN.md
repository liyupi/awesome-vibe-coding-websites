> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 首席机器人感知工程师简历

严格按照以下规范构建本网站。请将方括号内的 `[VARIABLES]` 替换为你自己的内容，其余所有布局、配色、字体与交互细节保持不变。

## 简介
为目前就职于 [PRIMARY_LAB]、身处 [LOCATION] 的 [ROLE_TITLE] [BRAND] 构建一款双模式瑞士精密工程风格交互式网页简历与严格 A4 ATS 可打印简历，内置交互式 LiDAR/SLAM 感知架构抽屉、多传感器融合延迟预算、可筛选论文与专利台账、开源 C++ 与 Rust 基础库展示，以及一键「打印 / 导出 PDF」与双模式视图切换。

- 目标用户：首席机器人工程师、SLAM 与三维计算机视觉研究员、自主移动系统架构师，以及评估资深感知人才的工程副总裁与技术招聘负责人。
- 核心目标：在屏幕上以极具辨识度的瑞士工程精密排版呈现硬核实时感知延迟指标、传感器融合架构、发明专利与 C++ 底层系统，同时确保点击浏览器打印即可输出无可挑剔、兼容 ATS 机器解析的 1–2 页纯白黑字 A4 PDF。
- 视觉与文案气质：严谨、克制、瑞士编辑部美学、数据驱动且低调权威。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，保证静态资源在任意子路径下无误解析且不生成 source map。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、600），并在 Tailwind 中配置为 `display`、`sans`、`mono` 字体家族。
  - 将候选人身份信息、量化指标、职业履历（严格使用任职时长而非公历年份）、感知系统架构规格、论文与专利清单、开源基础库、技术能力矩阵与教育背景 100% 集中存放在 `src/content.ts` 中，两分钟即可完成全部个人资料替换。
  - 新建独立的 `src/print.css` 并在 Tailwind 之后引入，定义 `@page { size: A4 portrait; margin: 12mm 14mm; }` 与严格的 `@media print` 规则：强制纯白纸底与高对比黑字、隐藏全部 `.no-print` 交互控件/抽屉/深色示波器视窗、切换为规整的单栏 ATS 阅读流，并通过 `break-inside: avoid` 避免工作履历、系统与论文条目跨页断裂。
  - 在顶部工具栏实现交互式视图状态切换（`'web' | 'ats-print'`），让求职者在点击「打印 / 保存 PDF」（调用 `window.print()`）前即可在屏幕上实时校对完全一致的单栏 A4 ATS 排版。

## 变量
- [BRAND] — 候选人全名（默认：「林衡 博士」）。显示在瑞士风格页眉主标题与 A4 ATS 打印页头的工程师姓名
- [ROLE_TITLE] — 目标工程职级（默认：「首席机器人与 SLAM 感知架构师」）。紧随姓名下方的核心岗位头衔
- [LOCATION] — 所在城市与履职状态（默认：「苏黎世 / 上海 · 支持跨城履职」）。城市、区域与搬迁意愿概览
- [CONTACT_EMAIL] — 联系邮箱（默认：「linheng@perception-lab.example」）。展示在联络抽屉与 ATS 打印页头的主联系邮箱
- [PRIMARY_LAB] — 当前所属机构（默认：「赫尔维蒂自主系统实验室」）。当前就职的原创虚构机器人实验室或科技企业名称（严禁使用真实企业名）
- [CREDIT] — 在页脚保留一行克制的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/principal-robotics-perception-resume（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请保持相同的长度、语气与信息结构重写对应标题、段落、标签与画面说明；布局、色彩、字体与动效严格保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块键值组织，便于后续无痛替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/principal-robotics-perception-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
