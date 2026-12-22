> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 量子计算硬件路线图演示文稿

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一套 10 页 16:9 深度物理专论风格的超导量子计算硬件路线图演示文稿，完整支持键盘/触控/网格总览导航、可折叠演讲者备注，内含交互式 SVG 表面码量子比特晶格探索页、交互式 300K->15mK 稀释制冷机温区剖面检查页、逻辑量子比特扩展曲线页，以及横向 PDF 打印导出功能。

- 受众：硬科技风险投资基金、国家科研实验室合作伙伴、医药分子模拟团队以及量子系统顾问委员会。
- 目标：以博物馆级演示水准，扎实传达可信的量子纠错物理原理、极低温系统工程能力与容错扩展里程碑。
- 调性：严谨的实验物理气质——冷静、精确，在极低温深邃黑曜石底色上折射克制辉光，摒弃浮夸科幻噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - npm install

## 变量
- [BRAND] — 量子公司名称（默认：「霜格量子」）。虚构的超导量子硬件公司
- [PROCESSOR_NAME] — 旗舰量子处理器名称（默认：「CL-256 磁通量量子处理器」）。核心量子芯片架构名称
- [CHIEF_PHYSICIST] — 首席量子架构师（默认：「林清禾博士 · 首席量子物理学家」）。虚构的首席科学家姓名与头衔
- [GATE_FIDELITY] — 核心双比特门保真度指标（默认：「99.82% 双比特门保真度」）。旗舰实测双比特门保真度指标
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/quantum-computing-hardware-roadmap-deck 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/quantum-computing-hardware-roadmap-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
