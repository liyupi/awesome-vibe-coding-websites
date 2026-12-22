> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 租车预订网站

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范均保持不变。

## 简介
为 [BRAND] 构建一个精致的多视图租车预订网站，服务于 [CITY] 周边的 [AUDIENCE]。完整流程从搜索优先的首页出发，依次串联可筛选的车队结果页、可自由配置的车辆详情页、三步模拟结账流程以及本地确认单。以 [BRAND_PROMISE] 作为核心客户承诺，确保在执行最终演示操作前，每一笔费用均清晰透明。

- 受众：核心访客是希望快速对比实用车型、了解费用包含项目并在预订前看清全部总价的 [AUDIENCE]。模板使用者则是租车运营方、出行初创团队或小型移动出行公司，需要一套无需后端基础设施即可运行的逼真预订界面。
- 目标：帮助访客找到合适的通用车型，通过调整日期、保障方案与附加服务实时查看价格变化，随后完成一次逼真但明确标注为模拟演示的预订流程。所有车队、政策、网点、费率与营销文案均须集中管理，便于一站替换。
- 语气：从容、精准、深谙出行之道，不浮夸也不过度渲染奢华。采用简洁标签、明确包含项、平实易懂的条款与温暖的杂志式文案。界面应给人可靠且具触感的印象，杜绝催单倒计时、虚构稀缺提示或隐藏收费。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion 12 (MIT)、lucide-react (ISC)、@fontsource-variable/bricolage-grotesque (OFL)、@fontsource-variable/inter (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在项目根目录初始化 Vite React TypeScript 工程。在 `vite.config.ts` 中设置 `base: './'`、`build.outDir: 'dist'`、`build.sourcemap: false`、`build.emptyOutDir: true`；`npm run build` 须仅在 `dist/` 中生成生产站点。
  - 在 `tailwind.config.ts` 中配置下方确切的色彩令牌与字体族。将全局样式、焦点态、原生日期控件样式、打印规则与减弱动态效果覆盖规则写入 `src/index.css`。
  - 在 `src/main.tsx` 中从两个 Fontsource 可变字体包本地导入 Bricolage Grotesque 与 Inter。不得引用任何远程字体样式表。
  - 使用 `<MotionConfig reducedMotion="user">` 包裹全站。使用 Motion 与 `AnimatePresence` 实现规定的路由、筛选、抽屉与结账过渡动效；不再引入其他动画库或路由库。
  - 基于 `window.location.hash` 与 `hashchange` 事件手写轻量哈希路由，支持 `index.html`、`#/results`、`#/vehicle`、`#/checkout` 与 `#/confirmation`。空哈希或未知哈希均渲染首页内容，首页链接统一指向 `./index.html`。
  - 将全部文案、变量值、网点、车型、费率、附加服务、保障方案、评价、条款与常见问题存入 `src/content.ts`。变量值变更时须连贯改写相关文案，严禁在组件中散落默认品牌内容。
  - 在单一 React Context 中使用 `useReducer` 管理搜索条件、筛选项、已选车型、附加服务、保障方案及结账步骤。仅将非敏感预订状态持久化至 `sessionStorage`（通用键名 `'rental-booking-v1'`）；卡号、有效期与安全码等字段仅存组件内存。
  - 使用原生日期输入框与基于 UTC 的统一租期天数计算。默认取车日为访客本地当天起 3 天后、还车日为 6 天后，拦截早于或等于取车日的还车日期，并按 `max(1, round((returnUTC - pickupUTC) / 86400000))` 计算 `rentalDays`。
  - 用圆角方框内的两条弧形道路线条绘制简洁的原创 SVG 网站图标与路线标识。界面控件仅使用 Lucide 图标，且纯图标按钮须配备无障碍标签。

## 变量
- [BRAND] — 租车品牌（默认值：「晨途出行」）。虚构的简短租车品牌名，用于文字标志、标题、文案与确认单中。
- [CITY] — 核心服务区域（默认值：「俄勒冈州波特兰」）。主要取车地区，用于搜索默认值、首屏文案与网点指引。
- [AUDIENCE] — 核心客群（默认值：「周末出游者与小家庭」）。描述车队与文案所服务客群的简明短语。
- [BRAND_PROMISE] — 客户承诺（默认值：「价格明晰，一路从容。」）。简短的原创品牌承诺，用作首屏眉标与页尾收束语。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/car-rental-booking-website（默认保留；删除本行即可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构改写所有标题、段落、标签和配图文案；布局、色彩、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/car-rental-booking-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
