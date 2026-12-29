> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 私人航空公务机包机预订官网

严格按照下方规范构建本网站。将全部 `[VARIABLES]` 替换为你自己的内容，其余布局、视觉与交互保持不变。

## 简介
面向 [BRAND] 的极简奢华暗黑秀场编辑风私人航空包机与调机空腿预订旗舰官网。以午夜停机坪曜石黑、抛光香槟金与平流层湛蓝航电仪表美学打造，首屏嵌入 HTML5 Canvas 全球子午线航线可视化球仪，并配备可交互矢量全球航程规划器（按轻型、超中型与超远程客舱等级实时计算大圆航距、飞行时长、直飞航程圈与全包估算运价）、可点击俯视建筑感 SVG 客舱座椅平面图、采用相对起飞窗口的可筛选空腿调机航班看板、飞行卡会员方案，以及侧滑式礼宾航程委托抽屉。

- 目标受众：需要直接预订按需包机、空腿调机与保障起飞飞行卡的家族办公室、企业主、高管助理、企业航务协调员与私人航空旅客。
- 核心目标：在呈现博物馆级暗黑编辑克制美感的同时提供真实的航线与运价透明度，让旅客轻松核验直飞航程、细览客舱分区并提交定制包机委托。
- 语气风格：高定编辑质感、静谧权威、定制款待与航空工程精度并重；绝不喧哗浮夸，依托地道 ICAO 航空术语与严谨技术规格建立信赖。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子路径稳定加载且不输出 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/cormorant-garamond`（500、600、700、500-italic）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`serif`（`'Cormorant Garamond', Georgia, serif`）、`sans`（`'Plus Jakarta Sans', sans-serif`）与 `mono`（`'JetBrains Mono', monospace`），并注册午夜停机坪、香槟金与平流层湛蓝配色令牌。
  - 将全部品牌变量、10 座全球私人 FBO 机场经纬度与 ICAO 代码、3 款原创虚构机型及其客舱分区规格、大圆航距与包机计费公式、6 条采用相对起飞窗口的空腿航线、会员方案与 FAQ 集中存放在 `src/content.ts`。
  - 在 CSS 与 Canvas `requestAnimationFrame` 循环中遵循 `prefers-reduced-motion`，确保开启减少动效的访客看到清晰静谧的航线轨迹图，同时完整保留航线规划器、客舱平面图与礼宾抽屉交互。

## 变量
- [BRAND] — 私人航空品牌名称（默认值：「君御航行」）。展示在顶栏、航程档案回执与页脚中的虚构私人包机航空品牌名。
- [BRAND_CODE] — 飞行签派呼号前缀（默认值：`SVR`）。用于机尾呼号与包机档案参考编号的三字母虚构运营前缀。
- [PRIMARY_TAGLINE] — 首屏展示主标题（默认值：「循您子午线谱写的私人航空体验」）。锚定于首屏的雕塑感衬线大标题。
- [HERO_METRIC] — 运营保障眉标（默认值：「4 小时全球保障起飞」）。首屏眉标条中的核心运营实测指标。
- [SUPPORT_EMAIL] — 飞行签派礼宾邮箱（默认值：`concierge@sovereignaero.example`）。展示在礼宾抽屉与页脚的 7×24 虚构签派邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/private-aviation-jet-charter-booking（默认保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/private-aviation-jet-charter-booking?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
