> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 建筑竞赛概念演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
由 [FIRM_NAME] 提交的单体式 12 页 16:9 建筑设计竞赛演示文稿，在 [SITE_CITY] 为国际博物馆评审团提交 [PROJECT_NAME]。以原始洞石石灰岩（#F2EFE9）、木模板浇筑混凝土色调（#DCD9D2）、深阴影石板灰（#17181A）、锈蚀青铜（#9A7242）和技术立面青（#2B5B6C）为基调，搭配 Space Grotesk + DM Sans + JetBrains Mono 的制图精度。将四张零文字建筑摄影（./images/arch-cover-travertine-museum.webp、./images/arch-scale-model-studio.webp、./images/arch-concrete-atrium-light.webp、./images/arch-material-palette-tray.webp）分布于 12 页不拥挤的 16:9 幻灯片中：(01) 竞赛封面版（./images/arch-cover-travertine-museum.webp，配以平静的左侧天空遮罩，框定 [PROJECT_NAME]、[FIRM_NAME]、[SITE_CITY] 和 [GROSS_AREA]）；(02) 城市滨水语境与场地策略（SVG 海岸场地示意图 + 流线轴线）；(03) 概念体量与实体模型研究（./images/arch-scale-model-studio.webp + 3 个体量雕塑动作）；(04) 建筑功能分布（展览 48% / 公共回廊 26% / 档案与保护 16% / 学习 10%）；(05) 标志性互动幻灯片 — 太阳朝向与功能体量 FAR 探索器（切换体量方案：悬挑展亭 / 庭院回廊 / 阶梯露台，季节：夏至 / 春分秋分 / 冬至，以及太阳时刻滑块 09:00–17:00，实时渲染 SVG 剖面立面，动态倾斜日光射线进入高侧窗，并实时显示总建筑面积 sqm、FAR 容积率、公共广场 % 和隐含碳 kgCO2/m2）；(06) 采光中庭与画廊序列（./images/arch-concrete-atrium-light.webp + 照度控制指标）；(07) 结构工程与悬挑跨度图解（SVG 后张法箱梁示意图）；(08) 材料与构造 palette（./images/arch-material-palette-tray.webp — 罗马洞石、低碳混凝土、锈蚀青铜、白橡木、凹槽玻璃）；(09) 被动气候与海岸韧性性能；(10) 施工分期与成本估算分解（第一阶段 下部结构 → 第二阶段 外壳 → 第三阶段 内装，零日历年）；(11) 设计主创与工程顾问名单；(12) 评审档案收尾与工作室联络台（[STUDIO_EMAIL]），带打印为 PDF 按钮。完整的演讲者人体工学：方向键/空格/Home/End 键、触摸滑动、底部青铜进度线、G 概览网格、N 演讲者备注 + 实时计时器、F 全屏，以及 @media print 16:9 横向 PDF 导出。

- 受众：建筑事务所、城市设计师、景观工作室、房地产开发商和展览设计师，面向竞赛评审团提案。
- 目标：交付一场博物馆级竞赛主题演讲，将编辑式建筑摄影与评审团可现场测试的互动日光与体量剖面探索器融为一体。
- 基调：单体式、清晰、克制、构造感 — 国际建筑竞赛专著。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（400、500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 4 张生成的建筑照片下载到 public/images/，并通过 ./images/<file> 引用。
  - 将所有 12 张幻灯片、太阳能体量参数和评审团演讲者备注集中到 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将全部 12 张 16:9 幻灯片清晰地渲染为每张横向页面一张，并隐藏演示者界面元素。

## 变量
- [FIRM_NAME] — 建筑事务所名称（默认："Kastner & Sol Architects"）。虚构的国际建筑工作室名称
- [PROJECT_NAME] — 竞赛提案标题（默认："Harbor Pavilion of Contemporary Art"）。虚构的文化建筑或博物馆竞赛标题
- [SITE_CITY] — 竞赛场地的城市（默认："Oslo Waterfront · Parcel 04"）。显示在封面上的虚构场地位置
- [GROSS_AREA] — 总建筑面积规格（默认："14,800 m² GFA · FAR 1.42"）。建筑规模摘要指标
- [STUDIO_EMAIL] — 竞赛事务邮箱（默认："competitions@kastnersol.example"）。结尾幻灯片上的虚构工作室邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/architectural-competition-concept-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/architectural-competition-concept-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
