> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 24 小时共享静音自习室订座小程序

请严格按照下方规范构建本网站。用你的自定义内容替换 `[VARIABLES]` 中的变量，其余设计、交互与工程规范保持不变。

## 简介
为 [MEMBER_NAME] 在 [BRANCH_NAME]（[QUIET_HOURS]，价格单位为 [CURRENCY_SYMBOL]）构建 24 小时静音共享自习舱与专注工位预约小程序 [BRAND]。在视口宽度 <=640px 时，界面以 100% 满屏无外框的原生移动端小程序形态呈现；在桌面端（>640px）则以极简建筑感视口框架展示移动端界面（严禁绘制任何商用手机硬件边框、刘海、灵动岛或侧边物理按键），右侧并排呈现实时同步的自习空间总览侧栏。核心业务流程包括：带靠窗采光、100W USB-C 供电与 4K 显示器筛选角标的可交互建筑平面 SVG 静音分区地图及两步极速订座、具备票券质感的小时卡与通宵卡矩阵、内置纯代码确定性 SVG 二维码门禁与番茄专注计时器的扫码入馆页，以及默认打码、支持一键显隐与轮换的 4 位个人储物柜 PIN 码管理——所有状态持久化至 localStorage，零后端请求，且全站不出现任何公历年份与日期。

- 目标受众：考研/考证群体、远程深度办公者、独立研究者，以及经营 24 小时静音自习室与沉静办公预约应用的创业者与设计师。
- 核心目标：让会员在富有纸张质感的建筑平面图上一眼看清各静音区空位，轻点两次完成靠窗位或双屏工位预约，自由管理小时卡与通宵卡余额，一键刷码解锁门禁并轻松查看个人储物柜密码。
- 品牌语气：沉静图书馆极简主义与温润纸感手作工艺：建筑级信息清晰度、克制舒缓的衬线标题温度、精准等宽数字排版，零视觉噪音。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保相对静态资源路径正确解析且不生成 Source Map。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（500、600、700），并在 tailwind.config.ts 中分别映射为 serif/display、sans 与 mono 字体族。
  - 将全部品牌变量（[BRAND]、[BRANCH_NAME]、[MEMBER_NAME]、[QUIET_HOURS]、[CURRENCY_SYMBOL]）、2 个分馆（北阁馆与雪松庭院馆）、18 个带精确 SVG 平面坐标与所属分区（靠窗区、4K 显示器区、深度静音舱、站立微阁）的工位数据（含空闲状态、分贝噪音值 dB、每小时费率与 window/power100w/monitor4k/taskLamp 设施标记）、5 档自习通票、6 个个人储物柜与静音馆规统一集中在 src/content.ts 中管理。
  - 以 [BRAND] 为命名空间，将当前分馆、选中工位 ID、已确认预约（工位 ID、时长、签到状态、剩余专注分钟数）、当前生效通票、剩余学习小时余额、二维码会话随机码、分配储物柜 ID 以及自定义 4 位储物柜 PIN 码持久化到 localStorage。
  - 通过 Hash 路由（#/map、#/passes、#/unlock、#/locker）同步 4 个小程序页面，无 Hash 打开时默认干净落位至 #/map。

## 变量
- [BRAND] — 静音自习室品牌名（默认值：「静屿书房」）。显示在顶栏、二维码门禁通行证与桌面端总览侧栏中的虚构 24 小时静音自习舱品牌。
- [BRANCH_NAME] — 主分馆空间名称（默认值：「枫林书阁 · 北向阁楼」）。展示在顶栏分馆切换器与订座确认单中的虚构门店及区域名。
- [MEMBER_NAME] — 会员姓名（默认值：「林清禾」）。显示在电子入馆通行证与个人储物柜卡片上的虚构活跃会员名称。
- [QUIET_HOURS] — 营业时段与静音约定（默认值：「全天 24 小时 · 22:00 后全馆静音」）。展示在页头与总览侧栏的精炼开放时段与声学提示。
- [CURRENCY_SYMBOL] — 通票与计费货币符号（默认值：「¥」）。用于工位小时费率与自习通票价格前缀。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/co-study-quiet-desk-pass-mini-app（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你的自定义变量值不同，请按相同字数篇幅、品牌语气与信息结构重写全部标题、段落、标签与界面示例内容；版式布局、配色体系、字体层级与动效规范保持不变。
请将全部文案、图标映射与配置集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可一键换肤改字。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/co-study-quiet-desk-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
