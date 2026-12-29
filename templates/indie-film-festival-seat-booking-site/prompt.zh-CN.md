> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 独立电影节排片与在线选座官网

请严格按照下方规范构建本网站。用你自己的内容替换方括号中的 [VARIABLES] 变量，其余视觉系统、布局、字体与动效规范保持不变。

## 简介
采用暗黑秀场画册（Runway Lookbook）美学打造的先锋国际独立电影节官网。整合胶片质感 35mm 电影静帧摄影、支持多维筛选的 4 场馆排片时间表、真实的池座与楼座交互式影厅选座图，以及实时生成的收藏级打孔纸质风电子影票预览。

- 目标受众：迷影观众、电影节套票持有人、独立电影创作者、影评人及在线预订展映席位的文化观众。
- 核心目标：兼具美术馆级欧洲胶片期刊的编辑冲击力，同时让观众流畅筛选 4 大影厅场次、精确勾选影院座位并预览收藏级电子票根。
- 品牌语气：电影感、知性、凌厉且富有夜色氛围——仿佛印制在深墨黑卡纸上的欧洲 35mm 艺术影院展映手册。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保静态产物可随处迁移托管。
  - 在 src/main.tsx 中引入 @fontsource/syne (600, 700, 800)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)，并在 tailwind.config.ts 中映射对应字体族。
  - 将全部虚构入围片单、导演信息、4 座场馆参数、排片时刻、默认已售座位矩阵、FAQ 及本地图片路径统一存放在 src/content.ts 中。
  - 将各场次锁定票根与已选座位状态持久化存储于基于 [BRAND] 派生的 localStorage 键中，且首次访问时默认预选开幕夜场次与 2 个池座样席，令选座图与收藏票根开屏即显鲜活状态。

## 变量
- [BRAND] — 电影节品牌名（默认值：「夜影独立电影节」）。虚构的先锋独立电影节名称
- [CITY] — 主办城市与场馆概览（默认值：「维也纳 · 四大展映场馆」）。展示于报头与收藏电子票根
- [TAGLINE] — 电影节策展副标题（默认值：「连续四日呈现 35mm 全球首映、夜色论文电影与馆藏修复拷贝，全程以胶片与 4K DCP 放映。」）。简洁凝练的策展宣言
- [EDITION] — 届别标签（不含公历年份）（默认值：「第七届 · 秋季展映单元」）。采用罗马数字或季节表述，严禁公历年份
- [PRIMARY_CTA] — 首屏主行动按钮（默认值：「选择场次与影厅座位」）。平滑滚动至 4 场馆排片表与选座区
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/indie-film-festival-seat-booking-site（默认保留；如不需要可删除此行）

下方「页面与区块」中的示例文案均按默认变量编写。若你替换了变量值，请同步改写每一处标题、段落、标签与配图说明，保持相近字数、语气与结构；布局、配色、字体与动效严格沿用本规范。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，以便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/indie-film-festival-seat-booking-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
