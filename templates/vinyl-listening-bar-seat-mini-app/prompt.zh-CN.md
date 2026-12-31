> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黑胶聆听酒吧选座与点碟小程序

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持一致。

## 简介
面向 [DISTRICT] 的 [BRAND] 打造的东京爵士吃茶风 Hi-Fi 黑胶聆听酒吧声学选座、交互式声场皇帝位平面图与黑胶唱机点碟队列小程序。提供真正的三断点原生响应式界面（768px 以下为移动端毛玻璃底部标签栏与上滑抽屉；768px 及以上为平板/桌面端左侧导航栏与常驻实时聆听会话栏——绝不套用假手机边框）。核心亮点涵盖带纯代码 Web Audio API 温润 Lo-Fi 爵士/氛围音乐试听合成的实时旋转黑胶「正在播放」唱机甲板、标示号角扬声器立体声三角区与声压分布的交互式皇帝位选座平面图、带原创几何和纸封套与点碟代币的淘碟黑胶目录、印于温润和纸卡片上的日式嗨棒与吃茶小食菜单，以及基于 `localStorage` 本地持久化的可打印二维码入场券。

- 目标受众：在黑胶聆听酒吧预约声学皇帝位的发烧友与黑胶收藏者、偏爱静谧东京深夜吃茶氛围的情侣听客，以及搭建音乐空间预约 Web 应用的主理人与开发者。
- 核心目标：让听客直观查看双号角扬声器的实时声场分区以锁定理想座位，通过 Web Audio 试听温润黑胶唱片，消耗点碟代币将心仪唱片排入唱机队列，加点日式嗨棒，并即刻获得触感和纸二维码入场通行证。
- 语气风格：安静、克制、富有仪式感的日式吃茶手作质感——温润的模拟声线、从容的唱片内页排版、精准克制的声学参数，杜绝喧嚣浮夸的夜店口吻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源在任意子路径下正确加载。
  - 在 `src/main.tsx` 中引入 `@fontsource/newsreader`（500、600、700）、`@fontsource/dm-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.ts` 中配置色彩与字体族令牌（serif: Newsreader、sans: DM Sans、mono: JetBrains Mono），将墨黑暗调声学空间与温润和纸封套/票券材质有机融合。
  - 将全部品牌变量、14 个声学厅座位（坐标、分区、立体声夹角、结像度分值、声压级 dB、音乐座位费）、10 张原创虚构黑胶唱片（音乐人、专辑名、目录编号、转速 RPM、压盘规格、和弦声部种子与几何封套配置）、10 款嗨棒/茶饮/小食条目、相对晚间场次以及初始预置的队列与预约数据统一集中于 `src/content.ts` 单文件。
  - 在 `src/lib/storage.ts` 中使用带版本号的 `localStorage` 键名（`kissa_analog_state_v1`）持久化当前已选座位、场次时段、宾客姓名、剩余点碟代币、唱机点碟队列、嗨棒吧台加点项与黑胶炒豆声开关，做好安全 JSON 降级，确保首次访问即呈现完整活跃的聆听室状态。
  - 在 `src/lib/vinylAudio.ts` 中实现纯代码 Web Audio API 温润 Lo-Fi 爵士/氛围黑胶合成引擎（零外部音频文件）：生成柔和的电钢七/九和弦进行，经由温和低通滤波器与细腻回声延迟润色，叠加温润低音提琴根音脉动、轻拂军鼓空气节拍与可选微弱黑胶底噪炒豆声，并通过实时 `AnalyserNode` 电平驱动双模拟 VU 电平表指针跳动。严格仅在用户点击播放交互后启动或恢复。
  - 使用基于 Hash 的前端路由（`#/room`、`#/crates`、`#/bar`、`#/pass`），默认干净回退至 `#/room`，确保直接打开 `index.html` 或任意路由刷新体验一致。
  - 为温润和纸二维码入场券编写整洁的 `@media print` 打印样式，点击「打印 / 保存入场券」即可输出独立清晰的实体感门票。

## 变量
- [BRAND] — 黑胶聆听酒吧名称（默认：「模拟吃茶」）。虚构东京风吃茶酒廊名称，用于导航徽标、唱机铭牌与二维码入场券。
- [DISTRICT] — 所在街区与城市（默认：「东京·下北泽」）。展示于位置胶囊、场馆声学抬头与入场票券。
- [TAGLINE] — 聆听室标语（默认：「定制雪松木号角声场、皇帝位选座与深藏黑胶点碟」）。展示在聆听室页眉的一句话定位。
- [ADDRESS] — 酒吧街道地址（默认：「北泽小巷 2-14-8 地下一层 B1F」）。虚构街道地址，用于桌面左侧导航栏底部与入场券。
- [LISTENING_HOURS] — 相对晚间营业时段（默认：「今晚 · 18:00 – 次日 01:00」）。不含公历年份与日期的相对营业时间，显示于应用顶栏与入场券。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/vinyl-listening-bar-seat-mini-app（默认保留；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同长度、语气与结构重写全部标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/vinyl-listening-bar-seat-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
