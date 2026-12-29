> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年职业转型 Bento 个人品牌作品集

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与交互规范保持原样。

## 简介
面向 `[BRAND]`（`[CURRENT_ROLE]`，`[CITY_TIMEZONE]`）打造的雕塑感新年职业转型个人品牌 Bento 作品集与双模式可打印简历旗舰站。默认采用通透的「瓷白日光（Porcelain Daylight）」磨砂玻璃视觉体系，融合冰川钴蓝与新年朱砂红点缀；首屏直接铺开非对称 12 列 Bento 网格，整合日光棚拍人像身份卡与转型宣言「`[PIVOT_HEADLINE]`」、带可点击合作档期的 Q1 在线可用性状态灯塔、对比过往基线与转型目标的 6 轴交互式 SVG 能力雷达图、配 SVG 趋势折线的职业影响力核心指标带、四张带原创交互式 SVG 产品界面预览并支持滑出详情抽屉的可筛选代表作卡片、覆盖虚构科技企业（曦光智算、极速云、北桥金融科技、隼翼系统、流明网格）的可展开常青职业轨迹时间轴、同行高管推荐语、3 套实时主题皮肤切换器（瓷白日光 / 暖纸棉麻 / 曜石玻璃）、接入 `localStorage` 的 Q1 约谈预约抽屉，以及干净利落的 ATS 友好 `@media print` 简历打印单——全部内容均由单一 `src/content.ts` 文件驱动，2 分钟即可完成个人资料替换。

- 目标受众：正在评估资深产品架构师新年职业转型潜力的招聘副总裁、创始团队、设计与工程总监、高管猎头及顾问客户。
- 核心目标：在第一屏即刻建立专业权威与设计审美辨识度，借助交互式代表作与能力增量雷达证明跨领域转型实力，将访客兴趣转化为 Q1 初步约谈预约，并支持一键导出清晰可打印的 ATS 规范纸质简历。
- 语气风格：建筑感、通透、笃定、凝练且精工细作——宛如以磨砂玻璃呈现的独立工业设计专著。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保所有静态资源在任意相对子路径下正确解析且不输出 source map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/fraunces`（字重 500、600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600），实现 100% 字体自托管，零外部 CDN 请求。
  - 在 `src/index.css` 中分别为 `[data-skin='porcelain']`、`[data-skin='warm-paper']` 与 `[data-skin='obsidian']` 定义完整 CSS 自定义属性，涵盖画布底色、磨砂玻璃卡片填充、顶部高光棱线、细边框、主次文字色、冰川钴蓝/赤陶红/电光蓝主强调色、朱砂红/深林绿/珊瑚粉次强调色及翡翠状态灯塔色值。
  - 将 100% 可编辑个人品牌数据——个人档案、人像路径、Q1 档期窗口、6 轴雷达能力基准分、核心指标折线序列、4 个带抽屉交互规格的代表作、职业转型履历、同行推荐语以及可打印简历资历——集中存放于单一强类型文件 `src/content.ts` 中，并配清晰注释以便 2 分钟快速替换。
  - 使用基于 `BRAND` 派生的命名空间，将当前主题皮肤、代表作筛选分类、展开的职业履历条目及已提交的 Q1 咨询预约信息持久化至 `localStorage`。
  - 在 `src/index.css` 中编写完整的 `@media print` 打印样式表，自动隐藏所有交互控件（`.no-print`）、环境光晕、抽屉及 Bento 阴影，输出 1–2 页 US Letter / A4 规格的高对比白底黑字 ATS 友好简历单，并严格配置 `page-break-inside: avoid` 防止段落被截断。

## 变量
- `[BRAND]` — 姓名 / 个人品牌（默认："林叙言"）。展示于顶部玻璃导航栏、首屏身份 Bento 卡、简历打印页眉与页面标题。
- `[PIVOT_HEADLINE]` — 新年职业转型主宣言（默认："从设计系统架构迈向 AI 产品架构"）。6–14 字凝练表述，置于首屏身份卡核心视觉位置。
- `[CURRENT_ROLE]` — 目标 / 首席岗位头衔（默认："首席产品架构师"）。与个人姓名及简历抬头配对展示的核心专业定位。
- `[CITY_TIMEZONE]` — 所在城市与时区标签（默认："上海 · 东八区时间"）。展示于 Q1 实时可用性状态灯塔与本地时钟读数旁。
- `[CONTACT_EMAIL]` — 直连联系邮箱（默认："hello@linxuyan.studio"）。用于一键复制邮箱交互、咨询预约回执与可打印简历页眉。
- `[CREDIT]` — 在页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-career-pivot-bento-portfolio（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若替换了变量值，请按同等篇幅、语气与结构改写所有标题、段落、标签与配图说明；布局、色彩、排版与动效保持原规范。
请将全部文案、图片路径与链接集中存放于单一内容文件（如 `src/content.ts`），按区块键值组织，便于后续无需修改组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-career-pivot-bento-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
