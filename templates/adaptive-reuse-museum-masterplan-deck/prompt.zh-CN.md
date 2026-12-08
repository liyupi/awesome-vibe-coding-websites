> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 适应性再利用博物馆总体规划演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的整块石灰华与混凝土建筑竞赛演示文稿，面向 [BRAND]（'[BUILDING_SPEC]'、'[CARBON_EDGE]'、'[BRIEF_TAG]'）。包含一个交互式锯齿形高侧窗采光百叶与勒克斯保护模拟器 SVG、结构剖面立面图，以及一个实时隐含碳再利用与捐赠运营建模器。

- 受众：博物馆理事、国际建筑竞赛评审团、城市文化基金会以及遗产保护委员会。
- 目标：展示在保留的钢制涡轮机大厅内插入精准的悬浮木与玻璃展廊，如何以新建建筑碳排和成本的一小部分，实现博物馆级采光保护。
- 基调：瑞士博物馆式的建筑静谧感——原始石灰华的沉静、利落的黑色剖面线条、温暖的做旧青铜点缀，以及永恒的策展严谨性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口干净地锁定为严格零溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），以及在 390x844 移动端上的响应式垂直幻灯片堆叠。

## Variables
- [BRAND] — 博物馆总体规划项目名称（默认：“Werkhalle Kunst”）。虚构的自适应再利用博物馆名称
- [BRAND_SLUG] — 小写域名标识（默认：“werkhallekunst”）。用于建筑工作室联系方式
- [BUILDING_SPEC] — 保留结构占地说明行（默认：“16,400 m² Heritage Turbine Hall · 24m Clear Span”）。覆盖场地遥测信息
- [CARBON_EDGE] — 标题性隐含碳节省数据（默认：“-71% Embodied CO₂ Saved · 9,400 t Masonry Retained”）。关键可持续性证明
- [BRIEF_TAG] — 竞赛阶段徽章（默认：“Architectural Masterplan · Final Jury Brief”）。不含日历年份的版本徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/adaptive-reuse-museum-masterplan-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案按默认值撰写。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/adaptive-reuse-museum-masterplan-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
