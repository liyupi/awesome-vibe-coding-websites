> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 秘密圣诞老人礼物交换工作室

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
打造一座趣味横生、实用且极具传播力的 **Three.js 3D 秘密圣诞老人与节日礼物交换工作室**（「[PARTY_NAME]」），由 [HOST_NAME] 发起主持，预设礼金预算「[BUDGET_LIMIT]」及派对趣味规则「[EXCHANGE_NOTE]」。整体视觉致敬温暖喜庆的丝绒与黄铜节日沙龙游戏（`#130C1A` 午夜李紫沙龙背景、`#21162D` 丝绒控制台抽屉、`#F5C156` 抛光摇奖滚筒黄铜、`#E11D48` 火漆绯红缎带与摇奖行动按钮、`#10B981` 松针彩球翡翠绿、`#38BDF8` 冬霜琉璃彩球蓝、`#F8F4EC` 清晰象牙白标签），采用 24 个以上模块化 TypeScript 文件精心构建：(1) **互动式 Three.js 3D 旋转黄铜摇奖滚筒与翻滚玻璃彩球** — 精雕水平八角肋条抛光黄铜丝笼，架设于车削胡桃木与黄铜 A 字支架之上，下方铺展绯红丝绒桌旗并点缀柔焦仙女串灯；笼内翻滚着光泽流转的分色 3D 玻璃圣诞彩球（每位参与者专属一枚，动态绘制其姓名首字母纹理！），右侧配有可点击铰链 **3D 金色摇柄拉杆**，揭晓瞬间被抽中的璀璨彩球滚入丝绒托盘并在金色星辉中啵声裂开！；(2) **支持避配规则与心愿单提示的智能秘密圣诞老人配对引擎** — 预置 8 位生动有趣的参与者名单（`苏晴`、`陆鸣`、`知夏`、`周屿`、`安然`、`陈默`、`林语`、`顾川`，每人自带温馨心愿单提示并附 1 组情侣避配示例！），支持主持人增删改 3–24 位参与者、自由勾选避配组合（绝不抽到自己、绝不违背避配规则，采用回溯哈密顿/错位排列求解器确保只要数学上可行就必定找出有效配对！），并自由设定 `[BUDGET_LIMIT]` 与 `[EXCHANGE_NOTE]`；(3) **拉杆摇奖编排与零剧透个人专属 `#gift=` 揭晓链接** — 拉动 3D 金色摇柄（或点击 `转动黄铜滚筒并抽签！`），滚筒以真实惯性加速旋转，伴随彩球翻滚叮当碰撞与节日鼓点，瞬间锁定完整无剧透配对！**揭晓与专属链接面板**默认严密隐藏所有配对结果（零剧透！），为每位参与者提供一键 `复制加密链接` 与 `预览揭晓` 按钮：打开 `#gift=` 链接即进入**收礼人专属揭晓模式**（`「你好，苏晴！轻点你的密封彩球」` -> 彩球在漫天彩纸中裂开，仅展示苏晴的送礼对象、对方的心愿单提示、预算与主持人附言！）；(4) **程序化 Web Audio 沙龙声景** — 逼真的金属黄铜滚笼转动声、错落清脆的玻璃彩球翻滚碰撞声、机械摇柄咔嗒声、欢腾的铜管与铃铛揭晓号角，以及可选的温馨节日沙龙配乐；(5) **官方派对抽签证书 PNG 与 3D 滚筒摇奖高光 `.webm` 视频导出**！

- 目标受众：公司团队、好友聚会、大家庭、社群主理人以及寻找难忘秘密圣诞老人抽签工具的节日派对组织者。
- 核心目标：将刚需的节日抽签变成令人惊艳、主动转发的社交惊喜——每位成员都能收到专属的 3D 彩球裂开揭晓链接，并忍不住追问主持人从哪找到这么酷的工具。
- 品牌基调：欢腾的节日沙龙舞台感——暖调梅紫丝绒、熠熠生辉的抛光黄铜、璀璨宝石彩球、严谨的零剧透隐私保护与满怀期待的喜悦氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字集 @fontsource/fraunces (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将 24 个以上模块化 TypeScript 文件清晰划分至以下目录：src/engine/（secretSantaSolver.ts 支持避配规则与合法性诊断的回溯约束错位排列求解器、revealCodec.ts 面向零剧透个人专属链接与完整主持人派对预设的紧凑混淆 #gift= URL 编解码器）、src/drum/（raffleDrumBuilder.ts 肋条黄铜丝笼、胡桃木与黄铜 A 字支架、可点击铰链金色摇柄与丝绒展示托盘、baublePhysics.ts 带动态画布首字母的 3D 玻璃彩球 + 滚筒内碰撞翻滚物理 + 极具戏剧性的开盖彩纸迸发动画、parlorStage.ts 深梅紫丝绒桌面与暖色散景仙女灯背景、drumEngine.ts pixelRatio <= 1.5 的 Three.js 控制器含 OrbitControls、射线检测摇柄/彩球点击与主舞台/托盘镜头切换）、src/audio/（parlorAudio.ts Web Audio 黄铜摇柄转动声、玻璃彩球叮当翻滚声、节日铃音鼓点与铜管揭晓号角 + MediaStreamDestination）、src/store/（exchangeStore.ts）、src/exporters/（exportExchange.ts 官方派对名单证书 PNG + 3D 滚筒摇奖高光 WebM），以及 src/components/（ParlorHeader.tsx、DrumViewport.tsx、RosterAndRulesDrawer.tsx、SecretLinksPanel.tsx、RecipientCrackOpenModal.tsx、ExportModal.tsx）。
  - 首屏直接呈现熠熠生辉的 3D 沙龙舞台，8 枚缤纷玻璃彩球在抛光黄铜摇奖滚筒中微光闪耀，下方配醒目诱人的「拉动摇柄 · 旋转抽签！」行动按钮，右侧配清爽的派对名单与零剧透专属链接侧栏，一键即可开玩。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 插画版旋转滚筒降级画面，确保零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 环境下全面验证：新增一位参与者、添加一条避配规则、点击旋转抽签、验证零剧透个人 `#gift=` 揭晓预览裂开后仅展示该收礼人的有效配对，并验证 PNG/WebM 导出弹窗。

## 变量
- [PARTY_NAME] — 礼物交换活动名称（默认值：「绒金滚筒秘密圣诞老人」）。展示于横幅与抽签证书上的派对或团队名称
- [BUDGET_LIMIT] — 建议礼物预算（默认值：「预算上限 ¥200 · 用心又喜庆」）。显示于每张密封揭晓卡上的预算规则
- [HOST_NAME] — 派对主持人姓名（默认值：「林晚」）。署名于派对抽签证书上的组织者
- [EXCHANGE_NOTE] — 派对专属趣味规则（默认值：「在礼物吊牌上写一则两行趣味小谜语！」）。展示在每位参与者揭晓卡片中的互动说明
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/3d-secret-santa-gift-exchange-studio（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-secret-santa-gift-exchange-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
