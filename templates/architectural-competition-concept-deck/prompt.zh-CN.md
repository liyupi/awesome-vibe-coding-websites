> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑竞赛概念演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
由 [FIRM_NAME] 打造的 12 页 16:9 巨构风格国际建筑设计竞赛演示文稿，面向国际美术馆评审团呈报位于 [SITE_CITY] 的 [PROJECT_NAME] 方案。整体以粗面洞石石灰岩（#F2EFE9）、木模板清水混凝土灰（#DCD9D2）、深影岩板黑（#17181A）、做旧古铜（#9A7242）与技术立面青（#2B5B6C）构筑视觉基调，搭配 Space Grotesk + DM Sans + JetBrains Mono 制图级精密排版。将 4 张零文字建筑实景摄影（./images/arch-cover-travertine-museum.webp、./images/arch-scale-model-studio.webp、./images/arch-concrete-atrium-light.webp、./images/arch-material-palette-tray.webp）融入 12 页疏朗克制的 16:9 幻灯片：（01）竞赛封面图版（./images/arch-cover-travertine-museum.webp，左侧以克制的天空渐暗遮罩承托 [PROJECT_NAME]、[FIRM_NAME]、[SITE_CITY] 与 [GROSS_AREA]）；（02）城市滨水文脉与场地策略（SVG 滨水场地分析图 + 动线轴网）；（03）概念体块与实体比例模型研究（./images/arch-scale-model-studio.webp + 3 项雕塑感体块生成操作）；（04）建筑功能配比（展览空间 48% / 公共回廊 26% / 藏品档案与修复 16% / 公共教育 10%）；（05）核心交互页——日照朝向与体块容积率 FAR 探索器（可切换体块方案：悬挑展馆 / 庭院回廊 / 退台阶梯，季节：夏至 / 春秋分 / 冬至，以及 09:00–17:00 日照时刻滑块，实时渲染带动态倾斜天窗采光束的 SVG 建筑剖面图，并同步计算总建筑面积 sqm、容积率 FAR、公共广场占比 % 与隐含碳排放 kgCO2/m2）；（06）自然采光中庭与展厅序列（./images/arch-concrete-atrium-light.webp + 照度控制指标）；（07）结构工程与悬挑跨度示意图（SVG 后张预应力箱梁结构原理图）；（08）材料与建构色板（./images/arch-material-palette-tray.webp——罗马洞石、低碳清水混凝土、做旧青铜、白橡木、长虹压花玻璃）；（09）被动式气候策略与滨海韧性表现；（10）施工分期与造价拆解（第一阶段 地下基础 → 第二阶段 主体结构 → 第三阶段 室内精装，不含任何具体日历年份）；（11）主持建筑师与工程顾问名录；（12）评审团卷宗收尾与竞赛联络台（[STUDIO_EMAIL]）附打印为 PDF 按钮。具备完备的演讲者人体工学：方向键/空格/Home/End 翻页、触控滑动、底部青铜进度细线、G 总览网格、N 演讲者备注 + 实时计时器、F 全屏，以及 @media print 16:9 横向 PDF 导出。

- 受众：建筑事务所、城市设计师、景观设计工作室、地产开发商以及面向竞赛评委汇报的展览空间设计师。
- 目标：交付一款美术馆级的竞赛主题演示文稿，将画册级建筑摄影与评委可现场测试的交互式采光及体块剖面探索器有机融合。
- 语调：巨构质感、澄明克制、精准度量、建构严谨——宛如国际建筑竞赛专著。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (400, 500, 600, 700)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 4 张生成的建筑摄影图下载至 public/images/，并通过 ./images/<file> 相对路径引用。
  - 将全部 12 页幻灯片数据、日照体块参数与评委演讲备注集中维护在 src/content.ts 中。
  - 包含专用的 @media print 样式表，隐藏演讲者操作条并将全部 12 页 16:9 幻灯片以每页一张横向页面干净打印。

## 变量
- [FIRM_NAME] — 建筑事务所名称（默认：「卡斯特纳·索尔建筑事务所」）。虚构的国际建筑设计事务所名称
- [PROJECT_NAME] — 竞赛提案标题（默认：「海港当代艺术馆」）。虚构的文化建筑或美术馆竞赛方案名
- [SITE_CITY] — 竞赛场地城市（默认：「奥斯陆滨水区 · 04 号地块」）。封面展示的虚构场地位置
- [GROSS_AREA] — 总建筑面积规格（默认：「14,800 m² 总建面 · 容积率 1.42」）。建筑体量汇总指标
- [STUDIO_EMAIL] — 竞赛联络台邮箱（默认：「competitions@kastnersol.example」）。收尾页展示的虚构事务所邮箱
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/architectural-competition-concept-deck 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architectural-competition-concept-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
