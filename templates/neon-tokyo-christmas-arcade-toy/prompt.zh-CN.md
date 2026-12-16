> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 霓虹东京圣诞街机玩具

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一台令人兴奋、极具触感的**复古未来主义霓虹东京圣诞扭蛋礼物街机**（'[ARCADE_BRAND]'），为 [RECIPIENT_NAME] 装载，来自 [SENDER_NAME]（'[MARQUEE_LINE]'）。以大胆的赛博涩谷冬季街机能量为风格（`#090714` 午夜霓虹靛蓝、`#141028` 阳极氧化机柜底盘、`#FF2E88` 电光霓虹洋红、`#22E5FF` 全息霜青、`#FFD24C` 街机代币金、`#F7F5FF` 清透亮白），设计一台爆炸般有趣的 18+ 模块交互式礼物机器：(1) **主视觉发光霓虹扭蛋机与赛博冬季背景** —— 精细的程序化 Three.js / WebGL 或高 DPI 2.5D-3D 实体扭蛋机柜，矗立在发光的雪扫夜街剪影前，背景有散景霓虹招牌，玻璃球体内满溢 18 颗彩色虹彩节日胶囊，在实时 2D/3D 刚体弹跳物理下翻滚，发光跑马灯显示 `[ARCADE_BRAND] · FOR [RECIPIENT_NAME]`，发光投币口（`TOKENS: ∞`），大型触感背光旋转**摇柄盘**，以及下方发光奖品滑槽（另附可切换的细微 **CRT 扫描线**滤镜与 3 种霓虹主题：`Shibuya Magenta`、`Akihabara Cyan`、`Golden Arcade`）；(2) **多阶段 juicy 投币 → 摇柄 → 掉落 → 裂开循环** —— 访客点击 **`Insert Gold Token`**（动画旋转代币飞入投币口 + 金属硬币叮当 SFX），点击/拖动**`Crank Dial`**（旋转 360° 伴随清脆棘轮咔嗒声，同时穹顶内全部 18 颗胶囊可见地翻搅与弹跳！），观看一颗闪烁胶囊滚入奖品舱，然后点击 **`Crack Capsule`** 触发全息棱镜爆裂，揭晓 **6 款收藏级稀有节日挂饰**之一（*Cyber Reindeer*、*Neon Snowman*、*Hologram Pine*、*Mecha Nutcracker*、*Starlight Bullet Train*、*Golden Winter Shiba* —— 附稀有度等级 `R / SR / SSR` 与闪烁箔卡倾斜效果！），并配上一张由 [SENDER_NAME] 撰写的**个性化节日礼物券**（例如 `Midnight Ramen Treat`、`Arcade Night Out`、`Vinyl Record Pick`、`Mystery Box`、`Coffee Pass`、`Grand Winter Surprise`）；(3) **实时收藏架（`0/6` → `6/6`）与即时重新查看** —— 已解锁的全息挂饰卡整齐停靠在右侧街机奖品库（附 1 个初始预览徽章或清爽的 `0/6` 奖品库等待填充！），让收礼者可点击任意已解锁挂饰，重新欣赏其 3D 全息箔光泽并领取礼物；(4) **4 轨程序化合成波圣诞 Web Audio 引擎** —— 驱动模拟风格锯齿波合成贝斯、闪烁琶音铃音、门控复古军鼓与冰冷冬季铺底，横跨 4 首可选节日合成曲目 + 清脆街机 SFX（`coin`、`ratchet`、`chute`、`crack`、`SSR fanfare`）+ 实时音频频谱条；以及 (5) **礼物创建者模式、`#gift=` 分享链接与全息票券 PNG / 胶囊揭晓 WebM 导出** —— 打开创建者面板编辑全部 6 张秘密胶囊礼物券、收礼人、送礼人与跑马灯文字，复制 `#gift=` URL 让朋友玩你的自定义机器，下载 **2x 全息礼物票券 PNG**，或录制一段带合成波音频的 **12s 胶囊掉落与揭晓 `.webm` 视频**！

- 受众：Z 世代与千禧一代朋友、玩家、开发者，以及想要一场狂野有趣、非老套的赛博朋克圣诞礼物交换体验的创意团队。
- 目标：传递即时街机肾上腺素与电光视觉对比——让访客一遍又一遍转动扭蛋摇柄，解锁全部 6 款挂饰，并自定义他们自己的秘密礼物券。
- 基调：电光、俏皮、触感复古未来主义：发光霓虹玻璃、有力合成波节日律动、juicy 机械反馈，以及欢乐惊喜。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/syne（600、700、800）、@fontsource/space-grotesk（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、700）。
  - 在 src/arcade/ 下构建 18+ 个模块化 TypeScript 文件（capsulePhysics.ts 18 胶囊圆形穹顶重力、搅动冲量与反弹求解器，gachaRenderer.ts 丰富的高 DPI Canvas2D 赛博涩谷街道飘雪背景 + 光泽透明扭蛋穹顶 + 金属虹彩胶囊 + 动画硬币掉落与滑道物理 + 可选细微 CRT 扫描线叠加，charmArt.tsx 6 个大胆的矢量全息冬季挂饰插画，带实时指针响应的棱镜全息箔 CSS/SVG 光泽，ticketExporter.ts 2x 全息礼品券 PNG 与 60fps 胶囊揭晓 WebM 导出器）、src/audio/（synthwaveAudio.ts 4 首程序化 Web Audio 合成波节日曲目，带实时分析器频谱 + 硬币/棘轮/滑道/开裂/SSR 号角音效 + MediaStreamDestination）、src/data/（charms.ts 6 个默认挂饰与入门礼品券，themes.ts 3 个霓虹配色方案）、src/store/（arcadeStore.ts 带 #gift= URL 编码/解码与已解锁收藏状态）以及 src/components/（ArcadeHeader.tsx、GachaMachineStage.tsx、TactileCrankPanel.tsx、CapsuleRevealModal.tsx、PrizeVaultSidebar.tsx、GiftCreatorDrawer.tsx、ExportModal.tsx）。
  - 打开时立即呈现：霓虹扭蛋柜在飘落的青色/品红色雪中完全点亮，18 个闪烁胶囊在玻璃穹顶内熠熠生辉，背光招牌显示 '[ARCADE_BRAND] · FOR [RECIPIENT_NAME]'，右侧 Prize Vault 中预览 1 张闪亮的展示级 SSR 全息礼品券，以及一个明亮脉动的 'INSERT TOKEN & SPIN' 控件。
  - 保证零控制台错误、零日历年、零真实 IP/品牌名称，以及零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证，覆盖插入代币、转动曲柄、裂开胶囊、解锁多个挂饰、切换 CRT 与 3 个霓虹主题、在 Creator Drawer 中编辑礼品券、#gift= 分享以及 PNG/WebM 导出。

## 变量
- [ARCADE_BRAND] — 霓虹街机标题（默认："KIRA-XMAS"）。简短有力的赛博街机柜名称
- [RECIPIENT_NAME] — 玩家 / 收礼人（默认："Ken"）。玩这台礼物扭蛋机的朋友
- [SENDER_NAME] — 机器制作者 / 发送者（默认："Yuki"）。装入了 6 个秘密礼物胶囊的朋友
- [MARQUEE_LINE] — 滚动跑马灯标语（默认："6 HOLOGRAPHIC HOLIDAY DROPS READY"）。横跨机柜顶部的霓虹 LED 走字文本
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/neon-tokyo-christmas-arcade-toy（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/neon-tokyo-christmas-arcade-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
