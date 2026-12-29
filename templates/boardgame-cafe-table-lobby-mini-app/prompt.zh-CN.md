> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 桌游馆包间预约与拼桌大厅小程序

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为位于 [NEIGHBORHOOD] 的桌游休闲馆 [BRAND]（营业时间 [OPEN_HOURS]，桌位收费 [TABLE_RATE]）构建一款移动端优先的包间预约、开放拼桌组局与数字游戏库小程序，并内置 [ACTIVE_BOOTH] 的实时包间控制台。在 <=640px 视口下以无外框的沉浸式原生移动端铺满全屏；在桌面端（>640px）则呈现极简建筑风移动端互动展台与同步状态侧栏。核心流程包括：按人数、时长与重度筛选的原创虚构桌游库、交互式开放拼桌认领卡与发布组局抽屉、内置触感骰子工具与换房预约的实时包间计时器，以及常驻悬浮的「送餐到桌」点单胶囊——全部数据存于 localStorage，全程零外部网络请求。

- 目标受众：桌游馆主理人、寻找空位拼局的桌游爱好者、预约独立包间的朋友聚会群体，以及构建温暖触感移动端产品的餐饮娱乐设计师。
- 核心目标：让到店客人按人数与时长快速挑选心仪桌游，一键占座加入开放拼桌，实时掌握包间剩余时长，掷骰决定起始玩家，并将不脏牌的轻食饮品直达桌边。
- 语气与风格：温暖、富有纸墨与木质触感、杂志编辑质感、友好亲切，宛如一间精心策展的木质桌面客厅。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保相对路径资源正常加载且不输出 source map。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中配置 serif、sans 与 mono 字体家族。
  - 将全部品牌变量、8 款 100% 原创虚构桌游书架条目（含书架编号、适合人数、游戏时长、重度、一句话卖点与封面配色 Token）、初始拼桌列表、私密包间房源及不脏牌茶歇菜单统一集中在 src/content.ts。
  - 在 src/lib/tabletopAudio.ts 中实现轻量级 Web Audio API 音效合成器，仅在用户首次交互后启用，支持显眼静音按钮，并合成轻柔木质米宝落子声、木骰翻滚咔嗒声与温润黄铜呼叫铃音。
  - 将已认领座位、新发布的拼桌、借到包间的桌游、实时包间计时状态、换房预约选择、点餐托盘及已提交订单与静音偏好持久化存储在以 [BRAND] 为命名空间的 localStorage 中。
  - 通过哈希路由（#/lobby、#/library、#/booth、#/snacks）同步四个核心界面，无哈希访问时默认进入 #/lobby。

## 变量
- [BRAND] — 桌游馆品牌名称（默认：「橡木骰桌游客厅」）。显示在顶栏、桌面展台侧栏与包间账单中的虚构桌游馆名称。
- [NEIGHBORHOOD] — 门店所在街区（默认：「赤杨坊 · 旧磨坊区」）。显示在顶栏副标与总览面板的虚构街区位置。
- [ACTIVE_BOOTH] — 当前使用包间名（默认：「橡木 03 号包间」）。显示在实时计时器与送餐到桌胶囊中的默认包间名。
- [TABLE_RATE] — 桌费价格说明（默认：「¥48 畅玩票 · 3 小时」）。显示在总览面板与包间预约页顶部的简短资费说明。
- [OPEN_HOURS] — 每日营业时段（默认：「每日 13:00 – 23:00」）。不含任何公历日期或年份的相对营业时间。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/boardgame-cafe-table-lobby-mini-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/boardgame-cafe-table-lobby-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
