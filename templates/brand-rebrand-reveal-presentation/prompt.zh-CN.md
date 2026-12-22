> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 品牌焕新揭晓演示

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一套极具张力的瑞士包豪斯风 12 页 16:9 品牌视觉焕新揭晓演示文稿，专为虚构的全球企业财资管理平台 [BRAND] 打造，讲述其如何从繁杂陈旧的旧版视觉全面升级为由 [STUDIO_NAME] 操刀的严谨建筑感识别系统。整体色彩锚定在画廊白（#FAFAFA）、工作室黑曜石（#111214）、电光群青（#1D4ED8）与信号朱红（#E0462B）之上，配以 Space Grotesk + Instrument Serif + JetBrains Mono 字体组合。12 页利落的 16:9 幻灯片层层递进：(01) 品牌焕新揭晓封面，配醒目的几何网格制图标志；(02) 为何此刻焕新——诊断旧版视觉碎片化问题（3 项锐利审计信号）；(03) 战略定位跃迁（「从后台账务工具 → 建筑级资本清晰度」）；(04) 图形标志与字体徽标制图网格（纯代码 SVG 比例辅助线、安全留白规范与视觉重心平衡）；(05) 标志性交互页 #1——可拖拽焕新前后视觉分屏幕帘（0%–100% 顺滑拖拽手柄，左侧呈现杂乱渐变的旧版卡片与界面，右侧呈现利落的全新瑞士建筑感卡片与产品界面，并附 0% / 50% / 100% 一键吸附胶囊）；(06) 色彩体系与严格界面面积比例（60% 画廊白 / 28% 黑曜石 / 9% 群青 / 3% 朱红，附 WCAG 对比度认证徽章）；(07) 字体层级与模数字阶标本；(08) 标志性交互页 #2——实时品牌设计令牌与介质沙箱（自由切换画廊白 / 工作室黑曜石 / 电光群青表面模式与强调色模式，同步实时重绘三款纯代码绘制的品牌触点：金属企业卡、移动端财资顶栏与城市交通户外海报）；(09) 数字产品与营销介质一致性规范；(10) 动效语法与触感阻尼（支持点击实测对比缓动曲线）；(11) 分阶段落地清单（内部工具包 → 产品界面 → 公开上线，零公历年份）；(12) 品牌资产门户与品牌服务台联系页（[BRAND_EMAIL]），内置一键打印导出 PDF 按钮。具备完备的演讲者操控体验：方向键/空格/Home/End 翻页、触控滑动、底部细线进度条、G 键缩略图总览网格、N 键演讲者备注与实时计时器、F 键全屏，以及 @media print 16:9 横版 PDF 导出。

- 目标受众：品牌总监、设计代理机构、企业内部设计系统团队、CMO 以及即将发布视觉识别升级的创始人。
- 核心目标：为品牌团队提供一套令人惊艳的交互式品牌焕新发布会演示文稿，通过实时焕新前后分屏幕帘与设计令牌沙箱，当场说服高管与客户认可新识别体系。
- 视觉调性：笃定、建筑感、锋利、美术馆般纯净——瑞士平面设计专著遇上可实时交互的数字品牌手册。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（字重 400、500、600、700）、@fontsource/instrument-serif（字重 400）与 @fontsource/jetbrains-mono（字重 400、500）。
  - 将全部 12 页幻灯片内容、新旧视觉对比数据、色彩令牌以及演讲者备注集中维护在 src/content.ts 中。
  - 内置专用 @media print 样式表，隐藏界面操作控件，将全部 12 页 16:9 幻灯片以每页一帧横向页面整洁打印导出。

## 变量
- [BRAND] — 焕新品牌名称（默认值：「澄脉财资」）。正在揭晓全新视觉识别的虚构企业名
- [STUDIO_NAME] — 品牌设计机构或内部团队（默认值：「形构识别设计所」）。封面署名的虚构品牌团队名
- [TAGLINE] — 全新品牌定位宣言（默认值：「全球资本的精密视觉架构」）。用于揭晓封面的简短有力定位主标题
- [PRIMARY_COLOR_NAME] — 标志性品牌主色名（默认值：「信号群青」）。本次焕新的核心品牌色命名
- [BRAND_EMAIL] — 品牌服务台邮箱（默认值：「brand@chengmai-treasury.example」）。虚构的品牌规范联系邮箱
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接并指向 https://vibefather.ai/t/brand-rebrand-reveal-presentation（默认值：yes；删除此行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请按相同篇幅、语气与结构重写每一处标题、段落、标签与视觉内容；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/brand-rebrand-reveal-presentation?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
