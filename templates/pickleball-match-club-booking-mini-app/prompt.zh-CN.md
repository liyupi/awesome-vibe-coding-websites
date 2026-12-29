> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 匹克球约球俱乐部订场小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——面向社区球馆与匹克球社群的移动优先社交约球大厅、室外/室内订场、球拍试打租借及双打 11 分制实时记分板小程序，驻场于 [CLUB_ZONE]，由驻场主教练 [HEAD_PRO] 领衔，提供透明 [COURT_RATE] 订场与 [DEMO_FEE] 碳纤维球拍试打加购。在 <=640px 移动端视口下以 100% 满屏原生小程序壳层呈现、无任何多余外框；在桌面端（>640px）则以极简建筑感移动视口展示框搭配同步实时总览侧栏呈现。所有约球占座、球场预订、试打球拍加购与双打实时记分回合数据均持久化至 localStorage，零后端请求。

- 目标受众：寻找 3.0/3.5/4.0+ 同段位双打局的社交匹克球玩家、升级球场签到体验的社区球馆，以及运动社群创业者。
- 核心目标：让球友在手机上几秒内即可按水平段位加入双打约球局、预订室外或室内场地并加购碳纤维试打球拍，同时在场边精准记录带发球轮换的 11 分制双打比分。
- 语气风格：轻快俏皮、日光通透、富有活力、清爽磨砂日光质感、极简克制又具温润社交氛围，户外阳光下依然清晰易读。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[CLUB_ZONE]、[HEAD_PRO]、[COURT_RATE]、[DEMO_FEE]）、预填的 3.0 / 3.5 / 4.0+ 分级约球局列表、含 SVG 坐标与实时状态的 4 片室外与 3 片室内球场布局、4 款含重量/芯材/旋转/控球参数的虚构试打球拍，以及默认双打对局球员数据。
  - 将已加入的约球局、新发起的约球局、已确认的场地预订、所选试打球拍加购以及完整双打实时记分状态（比分、发球方、1/2 号发球手、撤销历史）按 [BRAND] 为键持久化到 localStorage。
  - 通过哈希路由（`#/lobby`、`#/courts`、`#/scoreboard`、`#/gear`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/lobby`。

## 变量
- [BRAND] — 社交匹克球俱乐部品牌名（默认：「轻拍跃场」）。展示于顶栏、会员通行证与订场确认单的虚构匹克球俱乐部小程序品牌。
- [CLUB_ZONE] — 球馆园区与场地概览（默认：「湾畔球院 · 7 片球场」）。显示在顶部导航与球场地图上的简短虚构社区场馆标识。
- [HEAD_PRO] — 球馆主教练或局主（默认：「陈舒瑶 教练」）。展示于开放约球主办卡片与球拍试打推荐中的虚构驻场教练。
- [COURT_RATE] — 每小时订场单价（默认：「¥180/小时」）。贯穿球场选择卡与预订明细的透明小时场费标签。
- [DEMO_FEE] — 试打球拍加购单价（默认：「¥38 试打」）。显示于试打球拍加购开关上的简短租赁价格标签。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/pickleball-match-club-booking-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pickleball-match-club-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
