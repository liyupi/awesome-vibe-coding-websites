> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 室内电动卡丁车赛道通行证与圈速遥测小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——位于 [ARENA_BAY] 的移动优先室内电动卡丁车赛段预约与实时遥测圈速计时小程序，配备 [KART_CLASS] 旗舰电车（单场 12 圈 [HEAT_PRICE] 起）与 [TRACK_RECORD] 全场赛道纪录。在 <=640px 移动端视口下以 100% 满屏贴边原生小程序呈现、无任何多余外框；在桌面端（>640px）则以极简暗黑建筑感移动视口展示框搭配同步维修区遥测总览侧栏呈现。核心流程涵盖支持点选弯道测速遥测与模拟飞驰圈计时的交互式矢量 SVG 赛道图、带剩余发车席位的相对场次预约选择器、个人最佳（PB）与赛道纪录分段差值排行榜，以及头盔尺码预设与车队多人赛道通行证生成器（输出确定性 SVG 检票二维码）——全部状态持久化至 localStorage，零后端请求且全程零日历日期。

- 目标受众：预约室内电动卡丁车竞速赛段的周末车手与好友车队、升级移动端维修区签到体验的赛车场馆，以及偏好暗黑战术电竞风格的 UI 开发者。
- 核心目标：让车手在不到一分钟内于矢量赛道图上查看弯心速度与遥测数据、对比个人最佳与赛道纪录的分段差值、选定发车场次与头盔尺码，并签发团队赛道通行证。
- 语气风格：战术电竞赛事控制中心融合高电压金融科技美学——碳纤维黑曜石精密质感、锐利等宽表格遥测数据、霓虹电光酸橙速度信号，零冗余干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保所有相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[ARENA_BAY]、[HEAT_PRICE]、[TRACK_RECORD]、[KART_CLASS]）、7 处带 SVG 坐标及弯道速度/横向 G 值/刹车点遥测的室内赛道弯心节点、涵盖 48V 进阶组与 36V 竞速组的 6 个相对发车场次、8 位带三段计时成绩的虚构排行榜车手、5 档头盔尺码预设（XS–XL）以及 3 档赛道通行证套餐。
  - 将当前选中弯心、模拟飞驰圈记录与个人最佳圈速、所选电车组别、选定相对发车场次、车队人数（1–6 人）、头盔尺码预设、装备加购项、通行证套餐档位及已确认电子团队通行证按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/track`、`#/heats`、`#/timing`、`#/pass`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/track`。

## 变量
- [BRAND] — 电动卡丁车赛道场馆品牌名（默认：「极电弯道」）。展示于顶栏、桌面控制侧栏与赛道通行证上的虚构室内电动卡丁车场馆品牌。
- [ARENA_BAY] — 赛道场馆与发车区标识（默认：「04 号机库 · 北区发车格」）。显示在吸顶顶栏与团队通行证上的简短虚构室内赛道大厅标签。
- [HEAT_PRICE] — 单场 12 圈竞速赛段价格（默认：「¥188」）。用于场次卡片与团队赛道通行证价格计算的单人单场基准价。
- [TRACK_RECORD] — 室内赛道历史最快圈速纪录（默认：「34.190s」）。展示于顶部徽章及个人最佳分段差值排行榜的标杆最快圈速。
- [KART_CLASS] — 旗舰电动卡丁车组别名称（默认：「48V 极电进阶组」）。展示于赛道遥测与场次选择器中的主力大扭矩电车规格。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/go-kart-racing-track-pass-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/go-kart-racing-track-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
