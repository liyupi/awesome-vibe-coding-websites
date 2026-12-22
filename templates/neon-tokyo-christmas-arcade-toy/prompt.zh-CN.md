> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 霓虹东京圣诞街机玩具

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
打造一台电感十足、触感极佳的**复古未来主义霓虹东京圣诞扭蛋礼赠街机**（「[ARCADE_BRAND]」），由 [SENDER_NAME] 精心装填并献给 [RECIPIENT_NAME]（「[MARQUEE_LINE]」）。整体视觉洋溢赛博涩谷冬夜街机的炽烈能量（`#090714` 午夜霓虹靛蓝、`#141028` 阳极氧化机柜机身、`#FF2E88` 电光霓虹洋红、`#22E5FF` 全息霜青、`#FFD24C` 街机代币金、`#F7F5FF` 澄澈发光白），以 18+ 模块化架构打造趣味爆棚的互动礼物机：（1）**发光霓虹扭蛋主柜与赛博冬夜背景**——高精细程序化 Three.js / WebGL 或高清 2.5D-3D 物理扭蛋机柜矗立在流光溢彩、大雪纷飞的赛博冬夜街头剪影前，背景点缀霓虹散景招牌；透明玻璃球舱内盛满 18 颗绚丽幻彩节日扭蛋，在实时 2D/3D 刚体弹性物理下自由翻滚碰撞；发光顶部灯箱滚动展示 `[ARCADE_BRAND] · 致 [RECIPIENT_NAME]`，配备发光投币口（`代币：∞`）、手感十足的背光旋转**摇杆旋钮**与底部发光取蛋滑道（同时支持切换细腻的 **CRT 扫描线**滤镜及 3 套霓虹主题：`涩谷洋红`、`秋叶原青`、`黄金街机`）；（2）**多阶段爽感闭环：投币 → 旋转摇杆 → 落蛋 → 扭开惊喜**——访客点击 **`投入金色代币`**（旋转代币弧线飞入币槽 + 清脆金属投币音效），点击或拖拽 **`旋转摇杆`**（伴随利落棘轮咔哒声顺滑旋转 360°，同时球舱内 18 颗扭蛋剧烈翻涌弹跳！），目送闪耀扭蛋滚入取蛋口，再点击 **`开启扭蛋`** 触发全息棱镜光效迸发，揭晓 **6 款可收藏稀有节日挂件**之一（*赛博驯鹿*、*霓虹雪人*、*全息松树*、*机甲胡桃夹子*、*星光新干线*、*黄金冬日柴犬*——附带 `R / SR / SSR` 稀有度分级与随指针倾斜变幻的全息镭射卡面！），并同步附赠由 [SENDER_NAME] 亲笔撰写的**专属节日礼券**（如`深夜拉面请客券`、`街机狂欢之夜`、`黑胶唱片任选`、`神秘盲盒`、`冬日咖啡通票`、`终极冬日惊喜`）；（3）**实时收藏柜（`0/6` → `6/6`）与随时重温**——已解锁的全息挂件卡片整洁收纳在右侧「街机奖品金库」（初始内置 1 枚展示预览徽章或清爽待集齐的 `0/6` 金库），收礼人可随时点击任意已解锁挂件再次欣赏其 3D 镭射流光并核销礼券；（4）**4 曲目程序化合成波圣诞 Web Audio 引擎**——以模拟锯齿波合成贝斯、闪耀琶音钟琴、门控复古军鼓与清冽冬日铺底音色驱动 4 首可选节日合成波曲目，叠加利落街机音效（`投币`、`棘轮`、`落道`、`开蛋`、`SSR 庆典号角`）与实时音频频谱柱；以及（5）**礼物装填创作模式、`#gift=` 分享链接与全息礼券 PNG / 开蛋影片 WebM 导出**——打开「创作者控制台」即可自由编辑全部 6 颗隐藏扭蛋礼券、收礼人、送礼人与顶部灯箱滚字，一键复制 `#gift=` 链接让好友畅玩你亲手装填的专属扭蛋机，并支持下载 **2x 全息礼券 PNG** 或录制带合成波配乐的 **12 秒落蛋开箱 `.webm` 视频**！

- 目标受众：Z 世代与千禧一代好友、游戏玩家、开发者以及创意团队，期待一场酷炫好玩、打破陈规的赛博朋克圣诞换礼体验。
- 建设目标：在第一秒即点燃街机肾上腺素与电光视觉反差——让访客忍不住一遍遍转动扭蛋旋钮集齐全部 6 款挂件，并亲手定制专属神秘礼券。
- 风格基调：电光炽烈、玩心十足、触感充沛的复古未来主义——流光霓虹玻璃、律动合成波圣诞节拍、爽快机械反馈与满满惊喜。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字集 @fontsource/syne (600, 700, 800)、@fontsource/space-grotesk (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 700)。
  - 按 18+ 模块化 TypeScript 文件组织架构：src/arcade/（capsulePhysics.ts 负责 18 颗扭蛋在圆形球舱内的重力、搅动冲量与弹性碰撞解算；gachaRenderer.ts 负责高清 Canvas2D 赛博涩谷冬夜飘雪街景、光泽透明扭蛋球舱、金属幻彩扭蛋、投币与滑道物理动画以及可选 CRT 扫描线叠层；charmArt.tsx 负责 6 款凌厉矢量全息冬日挂件插画及指针跟随棱镜镭射 CSS/SVG 光泽；ticketExporter.ts 负责 2x 全息礼券 PNG 与 60fps 开蛋影片 WebM 导出）、src/audio/（synthwaveAudio.ts 负责 4 首程序化 Web Audio 合成波圣诞曲目、实时频谱分析器、投币/棘轮/落道/开蛋/SSR 号角音效及 MediaStreamDestination）、src/data/（charms.ts 负责 6 款默认挂件与初始礼券，themes.ts 负责 3 套霓虹配色方案）、src/store/（arcadeStore.ts 负责 #gift= URL 编解码与解锁收藏状态），以及 src/components/（ArcadeHeader.tsx、GachaMachineStage.tsx、TactileCrankPanel.tsx、CapsuleRevealModal.tsx、PrizeVaultSidebar.tsx、GiftCreatorDrawer.tsx、ExportModal.tsx）。
  - 打开页面即刻呈现霓虹扭蛋机全灯点亮：青红霓虹雪花纷飞，18 颗幻彩扭蛋在玻璃球舱内熠熠生辉，背光灯箱展示「[ARCADE_BRAND] · 致 [RECIPIENT_NAME]」，右侧奖品金库预展示 1 枚流光 SSR 全息礼券，主控台闪烁醒目的「投币并转动」按钮。
  - 确保零控制台报错、零公历年份、零真实 IP/品牌名称、零 <a href='./'> 链接。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 环境下全面验证：投币、转动旋钮、开启扭蛋、解锁多款挂件、切换 CRT 滤镜与 3 套霓虹主题、在创作者抽屉编辑礼券、复制 #gift= 分享链接以及 PNG/WebM 导出。

## 变量
- [ARCADE_BRAND] — 霓虹街机品牌名（默认：「绮罗圣诞机」）。简短有力的赛博街机机柜名称
- [RECIPIENT_NAME] — 玩家 / 收礼人（默认：「阿健」）。畅玩礼物扭蛋机的好友姓名
- [SENDER_NAME] — 机柜创作者 / 送礼人（默认：「雪音」）。亲手装填 6 颗神秘礼蛋的好友姓名
- [MARQUEE_LINE] — 滚动灯箱标语（默认：「6 枚全息冬日盲蛋已就位」）。机柜顶部霓虹 LED 滚动字幕
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/neon-tokyo-christmas-arcade-toy（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写每一处标题、段落、标签与配图描述——保持相同的篇幅、语气与结构；布局、配色、字体与动效则严格按规范保留。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/neon-tokyo-christmas-arcade-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
