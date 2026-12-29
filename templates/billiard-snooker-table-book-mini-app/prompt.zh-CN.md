> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 台球与斯诺克俱乐部实时订台小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——位于 [PARLOR_WING] 的移动优先现代美式九球与斯诺克俱乐部实时订台小程序，九球桌 [NINE_BALL_RATE] 起、12 英尺锦标赛斯诺克台 [SNOOKER_RATE] 起，并实时呈现 [OPEN_TABLES] 平面图状态遥测。在 <=640px 移动端视口下以 100% 满屏贴边原生小程序呈现、无任何多余外框；在桌面端（>640px）则以极简暗黑丝绒建筑感移动视口展示框搭配同步俱乐部礼宾总览侧栏呈现。核心流程涵盖直观区分空闲与开台九球桌/斯诺克台的交互式 SVG 球房平面图与相对预约时段、实时按分钟计费的二维码台灯控制计时器、带球杆配重预设的专业球杆与巧克套装租借选择器，以及支持多人 AA 分摊的酒廊特饮与轻食账单——全部状态持久化至 localStorage，零后端请求且全程零日历日期。

- 目标受众：预约实时球房球台的台球与斯诺克爱好者、推出会员自助开台小程序的精品球房会所，以及偏好暗黑丝绒轻奢风格的移动 UI 开发者。
- 核心目标：让客人在不到一分钟内于球房平面图锁定空闲九球桌或斯诺克台、扫码控制专属台灯计费计时器、选配专业球杆租借，并顺畅管理整桌酒水账单。
- 语气风格：私人会员丝绒俱乐部轻奢质感——深邃锦标赛台呢祖母绿、暗夜黑曜石、温润拉丝黄铜灯光，从容优雅的礼宾体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/playfair-display`（600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 serif、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[PARLOR_WING]、[NINE_BALL_RATE]、[SNOOKER_RATE]、[OPEN_TABLES]）、6 张可交互球房平面图球台（4 张美式九球台与 2 张 12 英尺锦标赛斯诺克台，含 SVG 平面坐标、实时状态、台呢规格与小时费率）、5 个相对到店预约时段、4 项专业球杆与巧克租借加购项、4 档球杆配重预设以及 6 款零真实商标原创酒廊饮品与佐酒轻食。
  - 将当前选中球台、平面图筛选条件、相对到店时段、实时台灯开/关状态、已计费秒数、计费模式（实时按分计费对比 2 小时包场）、已选专业球杆租借与球杆配重、酒廊饮品数量、账单分摊人数（1–4 人）及已确认结账状态按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/floorplan`、`#/timer`、`#/cues`、`#/tab`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/floorplan`。

## 变量
- [BRAND] — 台球与斯诺克俱乐部品牌名（默认：「绅杆会所」）。展示于顶栏、桌面礼宾侧栏与二维码开台通行证上的虚构现代台球与斯诺克会所名称。
- [PARLOR_WING] — 球房楼层与沙龙区标识（默认：「贝尔蒙特沙龙 · 夹层」）。显示在吸顶顶栏与台灯通行证上的简短虚构俱乐部区域副标题。
- [NINE_BALL_RATE] — 美式九球台小时费率（默认：「¥128/小时」）。展示于平面图详情面板与实时计费计时器上的标准九球小时单价。
- [SNOOKER_RATE] — 12 英尺斯诺克台小时费率（默认：「¥188/小时」）。展示于斯诺克球台卡与计费表上的锦标赛级 12 英尺斯诺克小时单价。
- [OPEN_TABLES] — 实时空闲球台状态胶囊（默认：「3 台空闲」）。显示在吸顶顶栏与桌面球房侧栏上的紧凑就绪徽章。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/billiard-snooker-table-book-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/billiard-snooker-table-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
