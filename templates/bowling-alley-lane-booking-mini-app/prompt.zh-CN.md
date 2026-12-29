> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 保龄球馆订道与实时记分小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——面向 [LOUNGE_HALL] 的移动优先精品保龄球酒廊订道、球鞋尺码与球重选配、10 局制实时记分模拟器、球道边小食拼盘点单及群组 AA 分账结账小程序，提供透明 [LANE_RATE] 小时球道计费、[SHOE_FEE] 馆内保龄球鞋租赁与现场 [NIGHT_VIBE] 氛围体验。在 <=640px 移动端视口下以 100% 贴边原生小程序壳层呈现、无任何多余外框；在桌面端（>640px）则以极简建筑感移动视口展示框搭配同步复古酒廊总览侧栏呈现。所选球道、球友鞋码与球重名单、10 局制全中/补中实时比分、小食拼盘购物车及逐人分账结算状态均持久化至 localStorage，零后端请求。

- 目标受众：周五夜晚相约订道打球并轻松 AA 分账的好友小队、升级球道边点单与记分体验的精品保龄球酒廊，以及偏爱复古俏皮暗色移动界面的设计师。
- 核心目标：让好友在可视化球道平面图上秒选常规道、儿童护栏道或 VIP 酒廊包厢，录好鞋码、实时推演 10 局积分、点上球道小食拼盘并一键完成均摊分账。
- 语气风格：俏皮的中世纪复古街机格调、温润暗夜酒廊霓虹光影、灵动电子记分牌质感，微醺灯光下依然社交感十足、一眼清晰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别配置为 display、sans 与 mono 字体栈。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[LOUNGE_HALL]、[LANE_RATE]、[SHOE_FEE]、[NIGHT_VIBE]）、8 条球道的俯视 SVG 保龄球馆平面图（常规道、护栏道、VIP 酒廊）、带美码鞋号与球重的 4 位预填球友名单、按真实 10 局保龄球计分规则计算的第 6 局中盘投球数据、7 款复古球道边小食与精酿汽水拼盘，以及分账方案预设。
  - 将所选球道、相对时段、时长、球友鞋码与球重名单、10 局实时投球序列、小食拼盘购物车数量、分账模式及每人已付/待付状态按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/lanes`、`#/score`、`#/snacks`、`#/checkout`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/lanes`。

## 变量
- [BRAND] — 精品保龄球酒廊品牌名（默认：「全中湾」）。展示于顶栏、记分板横幅与球道入场凭证上的虚构复古保龄球酒廊品牌。
- [LOUNGE_HALL] — 场馆大厅与球道总数（默认：「霓虹码头馆 · 8 条球道」）。显示在吸顶顶栏与球道平面图上的紧凑虚构大厅标识。
- [LANE_RATE] — 标准球道每小时单价（默认：「¥260/小时」）。贯穿球道选区卡片与分账结账明细的透明小时包道价。
- [SHOE_FEE] — 保龄球鞋租赁单价（默认：「¥25/双」）。展示在鞋码选择器与账单明细中的单人租鞋费。
- [NIGHT_VIBE] — 现场黑胶 DJ 与酒廊氛围徽章（默认：「迪斯科黑胶 · 116 BPM」）。展示于桌面侧栏与顶栏的俏皮现场音乐氛围标签。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/bowling-alley-lane-booking-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bowling-alley-lane-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
