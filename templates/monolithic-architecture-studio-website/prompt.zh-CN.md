> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 单体建筑工作室网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个宁静、博物馆级建筑事务所专著网站，位于 [CITY]（'[TAGLINE]'，[EMAIL]）。以温暖的石灰岩奶油色、炭化雪松墨色、原生态铜绿和深森林苔藓色为基调，用交互式程序化 Canvas2D 建筑庭院立面取代通用图库照片，置于首屏；访客可拖动太阳方位角从黎明到黄昏，观看清晰的投影扫过悬挑混凝土、木百叶和倒影水面。全站日光／黄昏切换开关，在 6 幅精选建筑项目图版间转换建筑氛围，每幅图版可打开一个正交 SVG 平面图与横截面专著抽屉，内含结构跨度、材料色板和定制委托咨询弹窗。

- 受众：建筑事务所、空间设计工作室、定制房地产开发商的、文化建筑策展人。
- 目标：在第一帧传达安静、永恒的普利兹克级建筑声望，并展现真正的空间绘图工艺与可触知的日光交互性。
- 基调：巨石般的沉静、印刷专著的精确、可触知的材质感、克制的编辑式奢华。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源在任何位置都能干净地解析。
  - 在 src/main.tsx 中直接导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 以清晰的高 DPI Canvas2D / SVG 程序化渲染 Hero Sunlit Courtyard Architectural Elevation 和全部 6 个非对称项目建筑立面图版，具备真实几何透视、木模板混凝土纹理颗粒、与 Solar Time / Daylight-Dusk 状态联动的投射方向阴影，以及 Dusk 时微妙的温暖室内窗光。
  - 在 src/content.ts 中集中管理品牌变量、6 个虚构建筑委托（包含坐标、总建筑面积 m²、结构体系、材料调色板、正交平面图 SVG 路径和纵向剖面图）、工作室荣誉和委托阶段。
  - 干净地遵循 prefers-reduced-motion，并保证在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 建筑事务所名称（默认：“Atelier Kova”）。虚构的建筑公司名称
- [CITY] — 主要工作室所在城市（默认：“Zurich”）。事务所总部，显示在页眉和版权页中
- [TAGLINE] — 事务所建筑理念（默认：“Monolithic form carved by natural light.”）。简短的英雄区理念陈述
- [EMAIL] — 事务所联系邮箱（默认：“studio@atelierkova.ch”）。虚构的工作室咨询地址
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/monolithic-architecture-studio-website（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/monolithic-architecture-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
