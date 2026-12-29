> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 陶艺拉坯与手作工坊预约小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——坐落于 [STUDIO_QUARTER]、由 [LEAD_MAKER] 领衔指导的移动优先周末陶艺拉坯、毛线簇绒与大豆香薰蜡烛手作工坊预约小程序，提供透明的 [SOLO_PRICE] 单人席位与 [DUO_DISCOUNT] 双人同行套票。在 <=640px 移动端视口下以 100% 贴边满屏原生小程序呈现、无任何外框；在桌面端（>640px）则以极简建筑感移动视口展示壳层搭配同步工作室总览侧栏呈现。所有课程时段选择、交互式陶瓷釉色搭配偏好、单双人套票预订与窑烧出窑待取状态均持久化至 localStorage，零外部网络请求。

- 目标受众：周末与好友相约体验拉坯制陶、毛线簇绒或香薰手作的爱好者、管理学员烧制出窑与取件的陶艺主理人，以及创意手作工坊创始人。
- 核心目标：让来客轻松浏览周末手作课程，在交互式 SVG 炻陶器皿上实时试看陶瓷釉色效果，预约单人席位或享折双人套票，并随时追踪已烧制陶瓷作品的窑烧进度与取件货架位置。
- 语气风格：侘寂静谧、温暖触感纸质、编辑风工艺画册格调，舒缓从容且充满手作温度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700、400 italic）、`@fontsource/dm-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.ts` 中分别映射为 serif、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[STUDIO_QUARTER]、[LEAD_MAKER]、[SOLO_PRICE]、[DUO_DISCOUNT]）、涵盖陶艺拉坯、毛线簇绒与大豆蜡烛的 5 门周末手作课程及相对周末场次、含 SVG 渐变色阶与铁斑配置的 5 款真实感陶瓷釉色、4 款炻陶器型剪影、单/双人套票优惠算法，以及 2 件初始窑烧追踪作品。
  - 将所选课程与时段、器型剪影与陶瓷釉色搭配、单/双人购票模式、加购项、已确认工坊席位通行证以及窑烧阶段与预约取件时段按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/classes`、`#/glaze`、`#/book`、`#/kiln`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/classes`。

## 变量
- [BRAND] — 陶艺与手作工坊品牌名（默认：「窑日手作馆」）。展示于顶栏、窑烧批次签与预约通行证上的虚构周末陶艺、簇绒与香薰手作工坊品牌。
- [STUDIO_QUARTER] — 工坊街区与拉坯机位概览（默认：「织巷院落 · 8 台拉坯机」）。显示在工坊字标下方的简短虚构手作院落位置标签。
- [LEAD_MAKER] — 首席陶艺师与课程主理人姓名（默认：「佐藤花奈 · 首席陶艺师」）。展示于拉坯课程卡片与窑烧手记中的虚构主理人姓名。
- [SOLO_PRICE] — 标准单人手作课票价（默认：「¥298 / 席」）。展示于陶艺拉坯课程卡片上的主打单人价格。
- [DUO_DISCOUNT] — 双人同行套票优惠标签（默认：「双人套票 · 立省 16%」）。显示于购票切换卡与桌面总览侧栏的主打双人折扣胶囊。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/art-workshop-pottery-class-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/art-workshop-pottery-class-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
