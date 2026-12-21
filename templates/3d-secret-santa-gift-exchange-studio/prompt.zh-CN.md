> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Secret Santa Gift Exchange Studio

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个令人无法抗拒、实用且高转化的 **Three.js 3D 秘密圣诞老人与节日礼物交换工作室**（'[PARTY_NAME]'），由 [HOST_NAME] 主办，预算为 '[BUDGET_LIMIT]'，内部规则为 '[EXCHANGE_NOTE]'。风格如同温暖喜庆的天鹅绒与黄铜节日客厅游戏（`#130C1A` 李子色午夜客厅、`#21162D` 天鹅绒控制台抽屉、`#F5C156` 抛光抽奖鼓黄铜、`#E11D48` 蜡红丝带与 Spin CTA、`#10B981` 松果球翡翠绿、`#38BDF8` 冬日霜饰玻璃、`#F8F4EC` 清爽象牙白标签），架构 24+ 个模块化 TypeScript 文件：(1) **交互式 Three.js 3D 旋转黄铜抽奖鼓与翻滚玻璃球** —— 雕刻成水平八边形/带肋抛光黄铜丝笼，安装在车削胡桃木与黄铜 A 型支架上，下方是深红天鹅绒跑道，周围环绕散景童话灯；内部翻滚着闪亮的颜色编码 3D 玻璃圣诞装饰球（每位参与者一个，动态纹理印有他们的姓名首字母！），右侧有一个可活动、可点击的 **3D 金色摇柄杠杆**，以及一个天鹅绒落球托盘，抽出的闪亮球会向前滚动，并在揭晓时伴随金色火花弹开！；(2) **带排除项与心愿提示的智能秘密圣诞老人匹配引擎** —— 预置一组有趣的 8 人阵容（`Maya`、`Liam`、`Chloe`、`Noah`、`Priya`、`Lucas`、`Sofia`、`Owen`，每人都有逼真的温馨心愿提示和 1 组示例情侣排除项！），让主办方添加/编辑/删除 3–24 名参与者，切换排除配对（绝不自我匹配，绝不违反排除项，使用回溯哈密顿/错排求解器，因此在数学上可行时总能找到有效交换！），设置 `[BUDGET_LIMIT]` 与 `[EXCHANGE_NOTE]`；(3) **拉动旋转编排与零剧透个人 `#gift=` 揭晓链接** —— 拉动 3D 金色杠杆（或按下 `Spin Brass Drum & Draw!`）会让鼓以逼真的加速度加速旋转，伴随翻滚装饰球的叮当声、节日鼓点，并锁定一次干净的匹配！**揭晓与链接面板** 默认将配对安全隐藏（零剧透！），并为每位参与者提供一键 `Copy Secret Link` 按钮 + `Preview Reveal` 按钮：打开 `#gift=` 链接会让工作室进入 **收礼人揭晓模式**（`'Hello Maya! Tap Your Sealed Ornament'` -> 在彩纸中裂开一个闪亮的 3D 装饰球，仅揭晓 Maya 要送礼给谁、对方的心愿提示、预算与主办方备注！）；(4) **程序化 Web Audio 客厅音景** —— 逼真的金属黄铜笼转动声、有节奏的玻璃装饰球翻滚叮当声、清脆的机械杠杆咔嗒声、胜利的黄铜与铃铛揭晓号角声，以及可选的温馨节日客厅音乐；以及 (5) **官方派对抽签证书 PNG 与 3D 抽奖鼓旋转精彩片段 `.webm` 视频导出**！

- 受众：办公室团队、朋友群体、家庭、社区主办方，以及寻找令人难忘的秘密圣诞老人生成器的节日派对组织者。
- 目标：将实用的季节性需求转化为可分享的病毒式喜悦——每个人都能获得自己的 3D 装饰球裂开链接，并想知道主办方是从哪里找到这么棒的工具的。
- 基调：节日客厅的表演风格：温暖李子色天鹅绒、闪亮翻滚黄铜、闪耀宝石装饰球、清爽零剧透隐私，以及欢乐的期待感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 中架构 24+ 个模块化 TypeScript 文件（secretSantaSolver.ts 回溯约束满足错排求解器，支持排除项 + 验证诊断；revealCodec.ts 紧凑混淆的 #gift= URL 编码器/解码器，用于单个零剧透参与者链接以及完整主持人派对预设）、src/drum/（raffleDrumBuilder.ts 罗纹黄铜丝鼓、胡桃木/黄铜 A 型支架、可点击的铰接金色曲柄杆和天鹅绒展示托盘；baublePhysics.ts 3D 玻璃装饰球，带动态 canvas 首字母 + 翻滚桶碰撞物理 + 戏剧性裂开盖/彩纸爆发动画；parlorStage.ts 深紫红色天鹅绒桌面和温暖散景童话灯背景；drumEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、射线投射杠杆/装饰球点击和 Hero/Tray 相机）、src/audio/（parlorAudio.ts Web Audio 黄铜曲柄转动、翻滚玻璃装饰球叮当声、节日钟声鼓点 & 揭示黄铜号角 + MediaStreamDestination）、src/store/（exchangeStore.ts）、src/exporters/（exportExchange.ts 官方派对名单证书 PNG + 3D 鼓旋转高亮 WebM）和 src/components/（ParlorHeader.tsx、DrumViewport.tsx、RosterAndRulesDrawer.tsx、SecretLinksPanel.tsx、RecipientCrackOpenModal.tsx、ExportModal.tsx）。
  - 立即在闪亮的 3D Parlor 舞台中打开，8 位客人的彩色玻璃装饰球轻轻安放/闪烁在抛光黄铜抽奖鼓内，一个醒目诱人的 'Pull Lever · Spin & Draw!' CTA，以及一个清晰的右侧派对名单和零剧透链接栏，1 次点击即可使用。
  - 当 WebGL2 不可用时，包含一个丰富的插图 Canvas2D 旋转鼓回退方案，零控制台错误、零日历年，以及零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：添加参与者、添加排除规则、点击 Spin & Draw、验证零剧透个人 #gift= 揭示预览裂开以仅显示该收件人的有效匹配，并验证 PNG/WebM 导出模态框。

## 变量
- [PARTY_NAME] — 礼物交换活动标题（默认：“Velvet Drum Secret Santa”）。显示在横幅和证书上的派对或团队名称
- [BUDGET_LIMIT] — 建议礼物预算（默认：“$35 Max · Thoughtful & Festive”）。显示在每张密封揭晓卡片上的预算规则
- [HOST_NAME] — 派对主持人姓名（默认：“Elena”）。在派对抽签证书上署名的组织者
- [EXCHANGE_NOTE] — 特殊派对内部规则（默认：“Include a playful 2-line riddle on the gift tag!”）。显示在每位参与者揭晓内容中的说明
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-secret-santa-gift-exchange-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-secret-santa-gift-exchange-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
