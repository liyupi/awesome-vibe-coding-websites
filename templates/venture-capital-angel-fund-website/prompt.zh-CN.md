> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 风险投资天使基金网站

严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余细节全部保留。

## 简介
为虚构的早期风险投资与天使基金 [BRAND]（[FUND_SIZE]）打造的高权威机构编辑风官网，专注于开发者工具、工业级气候基础设施与生物计算领域的 Pre-Seed 与 Seed 轮次投资。首屏以沐浴阳光的建筑感编辑开篇展开，呈现基金阅览室实景摄影、权威衬线体投资宣言、核心基金数据指标，以及直达“已投项目名录”与“项目计划书投递”的清晰入口。整站顺畅推进：三大支柱投资论点清单（开发者基础设施、工业级气候科技、生物计算）、可交互多维筛选的已投项目名录（支持按赛道、阶段——Pre-Seed / Seed / Series A——以及状态——活跃 / 已并购——筛选 9 家原创虚构被投企业；点击任意企业即可唤出洁净的侧滑投资备忘录弹窗，展示领投合伙人、首笔出资论点与核心里程碑）、搭配统一自然光肖像摄影的合伙人与投资团队展页、附带洁净全文阅读弹窗与阅读时长徽章的创始人随笔文库、精选被投企业热招职位条，以及结构化项目计划书投递表单（创始人姓名、邮箱、公司名、赛道、目标轮次、BP 链接、两句话技术洞察——提交后持久化存于 localStorage 并即时回显受理回执）。

- 目标受众：早期风险投资机构、独立管理合伙人（Solo GP）、天使合投俱乐部、硬科技种子基金与机构家族办公室。
- 核心目标：传递长期主义信念、扎实技术深度与沉静知性的机构权威，摒弃浮夸噱头，赢得硬核技术创始人的深度信任。
- 语调风格：沉着笃定、知性严谨、以创始人为先——人文专著气质与机构级恒久感相得益彰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/instrument-serif (400)、@fontsource/dm-sans (400, 500, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部基金变量、3 大投资支柱、9 家带备忘录详情的被投企业、3 位合伙人档案、4 篇含完整可读正文的创始人随笔、5 个被投热招岗位以及 BP 投递选项集中维护在 src/content.ts 中。
  - 将全部 6 张生成的摄影作品下载至 public/images/ 并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 风险投资基金名称（默认：「赤杨子午资本」）。虚构早期风投机构名称
- [FUND_SIZE] — 基金期数与规模摘要（默认：「四期基金 · 1.4 亿美元种子盘」）。虚构基金期数与管理规模
- [HERO_HEADLINE] — 投资理念主标题（默认：「为构筑恒久基础设施的技术创始人，押注第一笔资本。」）。知性克制的衬线编辑主标题
- [CITIES] — 办公室所在城市（默认：「旧金山 · 波士顿 · 伦敦」）。虚构基金办公地点
- [PITCH_EMAIL] — 创始人投递邮箱（默认：「notes@aldermeridian.example」）。虚构项目接收邮箱
- [CREDIT] — 在页脚保留一处小号“Template by VibeFather”链接指向 https://vibefather.ai/t/venture-capital-angel-fund-website（默认：是；删除此行即可移除）

“页面与区块”中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与配图描述。布局、色彩、排版与动效保持原规范不变。
将全部文案、图片路径与链接统一存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/venture-capital-angel-fund-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
