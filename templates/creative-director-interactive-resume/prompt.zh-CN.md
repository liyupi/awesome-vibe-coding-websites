> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创意总监互动简历

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为常驻 [LOCATION] 的 [ROLE_TITLE] [PERSON_NAME]（[YEARS_EXP]，现于 [CURRENT_STUDIO] 领衔品牌体系建设）打造一份瑞士编排双模式在线简历与履历档案。网页模式将大气的报头级编排主视觉与定制 SVG 编排人物肖像及精选品牌战役视觉样本相结合，串联可交互职业履历时间轴（点击任意履历条目即可滑出丰富的「战役影响力档案抽屉」，内含代码绘制的视觉识别样本、字体/色彩图版与商业增长指标）、国际奖项索引、分组工艺与领导力矩阵以及快捷高管邀约弹窗。同时内置真正可用的「ATS 打印预览」一键切换，并配备锐利清晰的单色 1–2 页 A4 @media print 打印样式表。

- 受众：高管猎头合伙人、CMO、创意机构创始人及评估创意总监与品牌负责人的设计管理团队。
- 目标：从同一份结构化数据源出发，在屏幕上呈现极具辨识度的瑞士专著级美术指导功力，同时一键输出干净利落、无惧筛选系统的 A4 ATS 简历 PDF。
- 调性：儒雅练达、果断笃定、恪守瑞士印刷网格纪律、零冗余装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 在 Vite 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/instrument-serif (400, 400 italic)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部个人履历、领导力 KPI、4 段职业时间轴篇章（每段均关联可展开的侧滑战役影响力档案及定制 SVG 视觉样本）、6 项精选国际奖项、3 大领导力工艺维度与联络方式集中管理于 src/content.ts。
  - 构建专属清爽单色 A4 ATS 简历视图，可通过「ATS 打印预览」实时切换，并无缝适配 @media print 输出。

## 变量
- [PERSON_NAME] — 创意总监姓名（默认值：「沈知微」）。虚构的创意总监姓名
- [ROLE_TITLE] — 高管职衔（默认值：「执行创意总监 · 品牌视觉系统」）。职务与核心创意专长
- [LOCATION] — 常驻城市（默认值：「上海 & 哥本哈根 · 接受顾问邀约」）。常驻与合作地区说明
- [YEARS_EXP] — 资历摘要（默认值：「12+ 年经验 · 24 个旗舰品牌重塑」）。精炼的职业跨度指标
- [CURRENT_STUDIO] — 现任虚构公司/工作室（默认值：「琉璃工坊 Maison Verre」）。虚构的设计驱动型品牌或创意机构
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/creative-director-interactive-resume 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/creative-director-interactive-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
