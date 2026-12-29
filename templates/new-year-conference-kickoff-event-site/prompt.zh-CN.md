> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年行业峰会与启幕大会官网

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为在 [CITY] [VENUE_NAME] 举办的虚构年度行业新年启幕峰会暨高管大会 [BRAND] 构建一套旗舰级官方网站。整体采用高对比度深色瑞士编辑建筑美学，以墨砚曜石底面、骨白衬线大标题、信号朱红强调色与香槟黄铜高管点缀构建视觉秩序；页面涵盖带动态建筑立面视觉与基于 `new Date()` 实时计算的开幕主旨演讲倒计时首屏、可按赛道筛选的 Day 1 与 Day 2 多赛道议程构建器（AI 工程、产品设计、增长、领导力）并支持 `localStorage` 持久化「我的日程」收藏、采用原创瑞士编辑双色调几何肖像版画与侧滑演讲详情抽屉的演讲嘉宾阵列、带自动团体阶梯折扣与成本分解图表的早鸟/高管/团队通行证价格计算器，以及可点击的建筑级 SVG 场馆平面导览图。全部数据集中存放在单个 `src/content.ts` 文件中，全站严禁硬编码公历年份或固定日期。

- 目标受众：筹备年度启幕峰会或多赛道领导力大会的活动主办方、开发者生态团队、高管社群与行业协会。
- 核心目标：将访问的创始人、工程师与高管高效转化为持票参会者，并在到场前支持他们编排个人日程、深入查阅嘉宾议题、核算团队购票方案及熟悉场馆动线。
- 语气风格：权威、建筑感、杂志编辑化、利落且高度策展——宛如苏黎世或东京旗舰级设计与工程研讨会，绝非千篇一律的传统会议着陆页。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/instrument-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保子路径静态托管下相对路径资源正常解析且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/instrument-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.js` 中映射 `serif`、`sans` 与 `mono` 字体家族。
  - 全部视觉作品 100% 本地使用锐利的内联 SVG 与 Canvas React 组件绘制（首屏等轴测建筑场馆立面与舞台体积光束几何图、5 幅风格统一的瑞士编辑半调网点与等高线双色调嘉宾肖像版画、带动画步行路线的 6 厅建筑蓝图 SVG 平面图，以及实时响应的票价构成进度条），零外部位图与 CDN 链接。
  - 将全部变量（[BRAND]、[EDITION_LABEL]、[HEADLINE]、[VENUE_NAME]、[CITY]、[CONTACT_EMAIL]、[CREDIT]）、四大演讲赛道、16 场 Day 1 与 Day 2 议程、5 位主旨嘉宾档案与 SVG 肖像版画配色主题、6 座建筑场馆厅室几何元数据、通行证档位、团体阶梯折扣规则、附加项开关及常见问题集中维护在单个强类型 `src/content.ts` 文件中。
  - 开幕主旨演讲实时倒计时完全基于访问者当前时钟的 `new Date()` 动态生成（推算距当前 14 天 6 小时后的滚动目标时刻并存入 `sessionStorage`，确保浏览期间跳秒连贯），严禁硬编码公历年份或固定日期。
  - 将收藏的「我的日程」场次 ID 与通行证计算器配置按 [BRAND] 键名持久化于 `localStorage`，使议程构建器、嘉宾详情抽屉与场馆厅室检查器三端实时同步。

## 变量
- [BRAND] — 峰会名称（默认：「先锋启幕峰会」）。用于导航、品牌字标、首屏与页面标题的虚构年度大会名。
- [EDITION_LABEL] — 常青届次引导词（默认：「年度启幕专场 · 双日峰会」）。不含硬编码公历年份与日期的季节性峰会标签。
- [HEADLINE] — 首屏杂志感主标题（默认：「构建者在此定调下一程的节奏」）。以 Cormorant Garamond 展示的巨幅主标题。
- [VENUE_NAME] — 场馆建筑名称（默认：「港岸建筑馆」）。展示于首屏与交互式 SVG 场馆平面图的虚构会展建筑名。
- [CITY] — 举办城市（默认：「西雅图」）。展示于首屏场馆信息与交通提示中的举办地。
- [CONTACT_EMAIL] — 主办方礼宾邮箱（默认：「delegates@vanguardsummit.example」）。显示于页脚与团体席位预留弹窗的虚构联络邮箱。
- [CREDIT] — 在页脚保留细微的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-conference-kickoff-event-site（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。当你的变量值不同时，请同步改写每一处标题、段落、标签与图示内容——保持相同篇幅、语气与结构。布局、配色、排版与动效保持不变。
将全部文案、图片路径与链接集中在同一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-conference-kickoff-event-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
