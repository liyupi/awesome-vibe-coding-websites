> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 生物科技临床总监 ATS 简历

严格按照以下说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一款双模式交互式生物科技临床高管档案与可打印单栏 ATS 简历（[CANDIDATE_NAME]，「[ROLE_TITLE]」，常驻「[LOCATION]」，专攻「[PRIMARY_AREA]」）。内置可筛选的 I–III 期临床试验项目矩阵、药政注册获批履历、临床领导力年表、学术发表，以及一键纯文本 ATS 复制与 PDF 打印功能。

- 目标受众：生物科技高管猎头合伙人、首席医学官（CMO）、临床阶段生物制药企业董事会及生命科学招聘委员会。
- 核心目标：以兼具招聘官友好交互体验的临床档案与坚不可摧的单栏 ATS 打印简历，充分证明候选人在 I–III 期临床试验领导与药政审批方面的深厚积淀。
- 语气风格：医学期刊专著质感融合瑞士编辑级精准度——静谧象牙纸面、深沉临床云杉绿权威感、高可读性排版与零视觉冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/source-serif-4 (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/source-serif-4（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 实现顶部无缝工具栏，可在 `交互档案模式`（可筛选临床试验组合表、可展开项目成果摘要、治疗领域筛选）与 `ATS 打印视图`（语义化单栏文档布局，采用规范标题与要点列表）间一键切换，并配合利落的 `@media print` CSS 隐藏交互控件，使 `window.print()` 输出无瑕的 1–2 页高管 PDF。
  - 内置真正可用的 `复制纯文本 ATS` 按钮，生成排版整洁的 ASCII/UTF-8 ATS 友好纯文本版本直接写入剪贴板，并弹出视觉确认提示。

## 变量
- [CANDIDATE_NAME] — 虚构临床高管全名（默认：「林清岚博士，MD PhD」）。虚构的医学总监人物设定
- [ROLE_TITLE] — 临床高管头衔（默认：「全球临床开发高级总监」）。候选人姓名下方的头衔标题
- [LOCATION] — 所在城市与办公/调动说明（默认：「波士顿 / 上海 · 混合办公 / 全球协作」）。城市与调动备注
- [EMAIL] — 虚构职业邮箱（默认：「qinglan.lin@clinicaldossier.example」）。用于一键复制邮箱
- [PRIMARY_AREA] — 核心治疗专攻领域（默认：「自身免疫生物制剂与罕见神经疾病」）。在摘要与资质中重点呈现
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/biotech-clinical-director-ats-resume（默认：开启；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与视觉内容。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/biotech-clinical-director-ats-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
