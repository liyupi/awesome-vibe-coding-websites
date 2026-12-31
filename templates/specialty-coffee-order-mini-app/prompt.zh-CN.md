> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品咖啡点单小程序

严格按照以下规范构建此网站。将文中的 [VARIABLES] 替换为你的实际内容，其余布局、配色、字体、动效与交互结构保持不变。

## 简介
为位于 [CITY] 的精品烘焙品牌 [BRAND] 构建一款可直接投入生产的移动优先手冲与意式咖啡点单小程序应用。整个浏览器视口本身就是应用界面，全面适配移动端底部标签栏、平板与桌面端自适应左侧导航栏加常驻点单小票侧边栏（严禁绘制假手机边框）。首屏默认预填充真实丰富的精品咖啡数据，支持按产区与处理法筛选菜单、深度饮品定制器（含实时五轴 SVG 风味雷达图）、四阶段实时冲煮进度追踪器、分层级 [LOYALTY_CLUB] 星享会员卡与可核销礼券、确定性纯 SVG 取餐二维码凭证、带交互式 SVG 街区地图的附近烘焙门店选择器、带顶部静音开关的可选 Web Audio 触感音效，以及全部基于单文件 `src/content.ts` 品牌与菜单配置的完整 `localStorage` 本地持久化。

- 目标受众：精品咖啡常客、移动端提前下单自提的通勤人群，以及希望提供细腻无摩擦提前点单体验的独立咖啡烘焙品牌主理人。
- 核心目标：让顾客探索单一产地豆款，按个人喜好精细调节豆种、烘焙度、浓缩份数、温度/冰量、奶底与甜度并实时查看风味雷达变化，下单后实时追踪四阶段冲煮进度、累积并兑换星享礼券，并在所选街区吧台出示取餐二维码凭证。
- 视觉与文案气质：温暖、有触感、从容且专业——宛如在阳光洒落的雪松木咖啡吧台上递出的一张无涂布活版印刷风味卡片。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建包可在任意子路径运行且不输出任何 sourcemap。
  - 在 `src/main.tsx` 中引入自托管字重的 `@fontsource/fraunces`、`@fontsource/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`，并在 `tailwind.config.js` 中映射 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部可编辑的品牌文案、城市与门店信息、单一产地微批次豆款、菜单饮品与烘焙点心、定制加料项、会员等级、可兑换礼券以及首次访问预填充的购物车与冲煮队列数据集中定义在单一类型清晰的 `src/content.ts` 文件中。
  - 在 React 状态中实现与 `window.location.hash` 同步的 Hash 路由（`#/`、`#/queue`、`#/pass`、`#/stores`），确保无需服务端即可直接访问深链并支持浏览器前进/后退。
  - 在基于 `[BRAND]` 派生的版本化 `localStorage` 键下持久化购物车商品、进行中与已完成冲煮订单、已选取餐门店、星享积分余额、已兑换礼券及音效静音偏好，首次打开始终预填充饱满的示例数据。
  - 创建轻量级 `src/lib/sound.ts` 模块，使用纯 Web Audio API 合成细腻的暖木轻击声、滑块刻度声与下单完成陶瓷泛音提示；仅在首次用户交互后启动，在顶栏/左侧导航提供常驻显眼的静音/开启开关，并遵循 `prefers-reduced-motion`。
  - 创建确定性纯 SVG 二维码矩阵生成器（`src/lib/qr.ts`），直接根据当前订单取餐号与会员编号绘制带清晰定位回字格与数据模块的锐利 SVG 二维码，不依赖任何外部接口或第三方库。

## 变量
- [BRAND] — 咖啡烘焙品牌名（默认：「琥珀烘豆所」）。展示于品牌字标、点单小票与会员卡上的虚构精品咖啡烘焙品牌名
- [CITY] — 所在城市（默认：「杭州」）。用于街区门店位置与步行地图文案的城市名称
- [SIGNATURE_LOT] — 主推单一产地微批次（默认：「耶加雪菲·科契尔」）。首屏主视觉与默认手冲定制器中主打的当季单一产地豆款
- [LOYALTY_CLUB] — 会员俱乐部名称（默认：「琥珀星享卡」）。展示于分层级星享会员卡上的会员计划名称
- [CURRENCY] — 货币符号（默认：「¥」）。渲染在菜单价格、定制加价与购物车合计前的货币前缀
- [CREDIT] — 在页脚/侧栏底部保留小号「Template by VibeFather」署名链接指向 https://vibefather.ai/t/specialty-coffee-order-mini-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认变量编写。当你替换变量值时，请同步改写每一处标题、段落、标签与图片说明，保持相同的篇幅、气质与结构；布局、配色、字体与动效严格按规范执行。
请将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块键值组织，方便后续无需改动组件代码即可一键换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/specialty-coffee-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
