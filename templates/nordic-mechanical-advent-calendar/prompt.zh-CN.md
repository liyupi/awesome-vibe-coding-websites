> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 北欧机械降临节日历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
由 [WORKSHOP_NAME] 打造一座博物馆级的 **瑞士-北欧 24 抽机械木质降临节日历与互动礼物柜**，献给 [RECIPIENT_NAME]，来自 [SENDER_NAME]（'[EDITION_TAG]'）。风格为沉稳的建筑式斯堪的纳维亚克制美学（`#F4EFE6` 温暖的北欧画廊日光背景，`#E5D3B3` 细纹斯堪的纳维亚桦木柜体，`#C8A055` 车削拉丝黄铜把手与镶嵌数字，`#3F5E4D` 哑光杜松鼠尾草点缀，`#B84233` 低饱和越橘蜡封圆点，`#1E2421` 利落的炭墨色），打造一个触感极其令人满足的柜子：(1) **雕塑感 24 抽互动柜（第 01 天 → 第 24 天）**——一个精心构图的建筑式木盒网格，带有可见的榫卯阴影深度、程序化细腻木纹质感、车削黄铜拉钮、黄铜日期铭牌（`01` 至 `24`，其中第 `24` 天为盛大的双倍宽压轴展示抽屉！），以及逼真的弹簧阻尼滑开动画 + 木质摩擦/锁扣咔哒声的 Web Audio 拟音；初始加载时，预先拉开 3 个迷人的展示抽屉（`01`、`07`、`14`），让微型发光饰品柔和地探出，并在右侧的纪念品检视台干净地检视第 `07` 天，使首屏 QA 立即同时展示完整的 24 抽柜体架构和抽屉内的惊喜！；(2) **24 件各不相同的微型互动纪念品**——第 `01–24` 天中的**每一件**都在抽屉内和展开的检视台中包含一件精心制作的定制矢量/Canvas 微型作品：动态旋转的摩拉维亚星、互动雪花对称查看器、北方星座图、香料热红酒食谱卡、可摇响的微型黄铜铃、烛光窗景、桦木驯鹿、舒适针织图案样布、手写冬日诗篇，以及可自定义的特殊礼物券抽屉（`Day 12` 与 `Day 24`）；(3) **内置 24 音木质马林巴与八音盒颂歌音序器**——每个抽屉（`01–24`）对应一根调音共鸣木质马林巴琴键（`Web Audio` 击键合成，带有温暖木质泛音！）；打开抽屉会敲响其音符，一条利落的黄铜 **`Play 24-Day Carol`** 播放控制条会随着 3 首可选节日马林巴曲目（外加互动自由演奏模式！）的节奏，让金色光芒扫过柜体抽屉；(4) **4 种建筑木饰面与礼物创作工作室**——在 `Nordic Birch`、`Smoked Walnut`、`Juniper Sage Lacquer` 和 `Midnight Pine` 之间无缝切换，打开礼物创作抽屉即可编辑收礼人、送礼人以及 24 个抽屉中任意一个的标题/备注/礼券，并生成零后端的**可分享 `#gift=` 降临节日历 URL**（可选择密封发送，让收礼人从 `0/24` 开始拆封！）；以及 (5) **2x 纪念品降临节海报 PNG 与音乐柜巡览 WebM 导出**——导出一张画廊级的 2x 建筑海报，展示全部 24 天与献词，或录制一段 15 秒的动画 WebM，让马林巴颂歌扫过正在打开的抽屉！

- 受众：注重设计的送礼者、家庭、远程团队，以及热爱斯堪的纳维亚手工艺、寻求一份难忘的 24 天互动圣诞倒计时礼物的人们。
- 目标：带来纯粹的建筑式喜悦——拉开木质抽屉、敲响调音马林巴音符、发现 24 件量身定制的纪念品，让访客立刻想要自定义并送出属于自己的日历。
- 基调：沉稳、有触感的斯堪的纳维亚工业手工艺：温暖的日光桦木、拉丝黄铜的精准、利落的瑞士字体排印，以及柔和的木质声学共鸣。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/data/ 下架构 16+ 个模块化 TypeScript 文件（adventDays.ts 为全部 24 天提供完整手工制作的数据，包含分类、标题、微缩图案键、温暖寄语、冬季小贴士/食谱/诗歌、音阶音符及可选优惠券徽章；woodFinishes.ts 包含 4 种建筑材质调色板）、src/craft/（miniatureArt.tsx 包含 24 个清晰定制的交互式 SVG/Canvas 微缩纪念品，支持点击动画的愉悦效果；posterExporter.ts 包含 2x 纪念版降临节日历海报 PNG + 60fps Canvas2D 音乐柜 WebM 录制器）、src/audio/（marimbaAudio.ts 程序化 Web Audio 木质马林巴共鸣器 + 逼真的抽屉木质滑动摩擦声与黄铜锁扣咔嗒声 + 3 段节日颂歌序列 + MediaStreamDestination 捕获）、src/store/（adventStore.ts 包含 #gift= URL 编码/解码、已打开集合与自定义抽屉覆盖）以及 src/components/（CabinetHeader.tsx、AdventCabinetGrid.tsx、DrawerCell.tsx、KeepsakeInspector.tsx、MarimbaBar.tsx、GiftEditorDrawer.tsx、ShareExportModal.tsx）。
  - 打开时已有 3 个抽屉优雅地半开（01、07、14），且 Day 07 在右侧 Keepsake Inspector 面板中展示，使首屏视口立即显得有触感、丰富且生动；当带有 sealed=1 的 #gift= URL 打开时，收件人初始为 0/24 全部关闭。
  - 保证零控制台错误、零日历年份（严格为 Day 01–Day 24，绝不出现 2025/2026）、零真实品牌名称、零 `<a href='./'>` 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下彻底验证打开/关闭抽屉、测试 Day 24 终章、播放 Marimba Carol、切换全部 4 种木质饰面、自定义抽屉备注、复制 #gift= URL 以及导出 PNG/WebM。

## 变量
- [WORKSHOP_NAME] — 北欧工坊名称（默认：“SnöVerk”）。虚构的斯堪的纳维亚手工艺工坊名称
- [RECIPIENT_NAME] — 日历收件人（默认：“Freja”）。打开 24 个抽屉的人
- [SENDER_NAME] — 日历寄件人（默认：“Soren”）。策划 24 件纪念品的人
- [EDITION_TAG] — 版本副标题（默认：“24 Mechanical Winter Keepsakes”）。刻在黄铜柜头部的简短描述
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/nordic-mechanical-advent-calendar（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/nordic-mechanical-advent-calendar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
