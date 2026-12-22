> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 航班搜索预订网站

严格按照以下规范构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余设计与结构保持不变。

## 简介
一套完整的杂志级航班搜索与端到端预订网站，专为以 [HOME_HUB] 为主基地的虚构精品国际航空公司 [BRAND] 打造。首屏以金色余晖下云海与海岸线之上的航空摄影铺满视野，内置开箱即用的毛玻璃航班搜索引擎（支持往返 / 单程 / 多程切换，在 4 条精选旗舰航线——里斯本 LIS、京都 KIX、雷克雅未克 KEF、苏黎世 ZRH 之间一键对调出发/到达 IATA 代码，并自由选择乘客人数与舱位等级：甄选套房 vs 精选主舱）。向下自然衔接：交互式 7 天灵活日期票价矩阵（点击任意日期格实时重算票价）、可筛选的实时航班列表（按直飞 / 经停 1 次、起飞时段与舱位筛选）、标志性交互式 SVG 客舱选座图（精细 A321 风格机身俯视图，支持点选香槟黄铜色 1-2-1 甄选商务平躺套房与 2-3-2 精选主舱座位，清晰标注座距、靠窗/靠过道属性、已占座位以及实时升舱选座差价）、托运行李与北欧/地中海餐食附加项，以及乘客信息结算与可打印数字登机牌生成器（含清晰 SVG 条形码、登机口/座位/登机分组读数、@media print 专属打印样式与 localStorage 订单持久化）。

- 目标受众：精品航空公司、高端机票预订平台、奢华旅居运营方及航空体验 UX 设计团队。
- 核心目标：将通常嘈杂拥挤的机票搜索界面升华成沉静克制、具有 Monocle 杂志质感的预订旗舰站，兼具真实的多步骤选座与登机牌交互体验。
- 语气风格：从容的瑞士与欧洲待客之道、精准的航空工业质感、清晰的触感反馈——严禁闪烁倒计时或低价聚合站式的视觉杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 600, italic)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部文案、变量默认值、与实景摄影 1:1 对应的 4 大编辑风目的地、7 天票价矩阵数据、8 条拟真航班时刻、客舱选座占用状态与定价配置、餐食/行李附加服务及示例乘客默认值集中存放在 src/content.ts 中。
  - 将全部 6 张生成的航空与目的地摄影下载至 public/images/，并通过 ./images/<file> 引用。
  - 配置干净的 @media print 样式规则，确保点击「打印登机牌」时仅输出清晰利落的登机牌票面。

## 变量
- [BRAND] — 航空公司名称（默认值：「暮星航空」）。虚构精品航空公司名称
- [HOME_HUB] — 主枢纽城市与 IATA 代码（默认值：「苏黎世 (ZRH)」）。出发枢纽机场
- [HERO_HEADLINE] — 首屏编辑主标题（默认值：「如静谧酒店般从容的长途飞行体验。」）。简短沉稳的旅行主标题
- [CARRIER_CODE] — 两位字母航班前缀（默认值：「VS」）。虚构的两位字母航班号前缀
- [CONCIERGE_EMAIL] — 礼宾服务台邮箱（默认值：「desk@vesperaair.example」）。虚构的礼宾联系邮箱
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/flight-search-booking-website（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你的变量值不同，请相应重写所有标题、段落、标签与视觉内容，保持相近的字数、语气和结构；布局、色彩、字体与动效则保持规范不变。
请将所有文案、图片路径和链接统一集中存放在一个内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/flight-search-booking-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
