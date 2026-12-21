> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 新年前夜全球倒计时影院

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一个宏伟的、常青的 **Three.js 3D 新年前夜午夜港湾天际线与水晶球降落倒计时影院**（'[HARBOR_NAME]'），献给 [RECIPIENT_NAME]，来自 [SENDER_NAME]，承载永恒祝愿 '[NEW_YEAR_WISH]'。调色板唤起璀璨的午夜港湾庆典（`#040814` 海湾午夜靛蓝，`#0F182B` 流线型天文台 HUD，`#F5CE6C` 香槟金桥梁缆索与水晶球辉光，`#38BDF8` 港湾聚光灯青色，`#F43F5E` 午夜倒计时绯红脉冲，`#F8FAFC` 闪烁倒影白），架构 24+ 个模块化 TypeScript 文件：(1) **璀璨午夜港湾天际线与涟漪海湾水面** — 自定义动画水面，捕捉一座宏伟的**金色悬索桥**的发光垂直倒影，阶梯式装饰艺术风格滨水摩天大楼与亮灯窗户，发光的港湾游艇轻柔滑过海湾，扫掠的建筑天际探照灯，以及核心的**水晶球降落塔**，塔顶是一个旋转的多面发光水晶球体；(2) **交互式 10 秒戏剧性球降落倒计时与 16 个全球城市** — 在 16 个标志性城市（`Sydney`、`Tokyo`、`Seoul`、`Singapore`、`Dubai`、`Paris`、`London`、`New York`、`Rio` 等）之间切换，显示其标志性的当地午夜祝酒问候（`Happy New Year!`、`Bonne Annee!`、`Akemashite Omedetou!` 等）和港湾灯光调色板；按下 **`Launch 10s Countdown!`** 使璀璨的水晶球沿桅杆平滑降落，同步显示醒目清晰的 `00:00:10 → 00:00:00`，在归零时喷发为扫掠的金色天空光束、闪烁的香槟星尘，以及漂浮的个性化**新年愿望灯笼**升腾于港湾之上！；(3) **4 台电影摄影机与自动化 20 秒终场胶片** — `Harbor Skyline Hero`、`Crystal Ball Close-Up`、`Waterfront Yacht POV` 和 `Bridge Aerial Sweeper`；(4) **程序化管弦倒计时与午夜钟声 Web Audio** — 深沉有节奏的倒计时心跳脉冲，高亢的大教堂 12 响午夜钟声，凯旋的温暖铜管/弦乐号角，以及柔和的海湾波浪；以及 (5) **永恒常青 `#gift=` 分享链接（零日历年！）、2x 午夜纪念卡 PNG 与 20 秒 60fps 倒计时 `.webm` 影片导出**！

- 受众：全球庆祝者、活动主持人、品牌和创作者，在每个时区庆祝新年前夜。
- 目标：呈现令人屏息的大屏午夜鸡皮疙瘩——一颗闪耀的水晶球在反光的金色港湾大桥上方降落，可随时定制并分享为 20 秒倒计时视频。
- 基调：宏大的庆祝乐观主义：闪烁的午夜海湾水面、香槟金探照灯、水晶璀璨，以及真挚的新起点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cinzel（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cinzel（600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/harbor/ 下构建 24+ 个模块化 TypeScript 文件（globalCities.ts 包含 16 个城市，带有永恒的地方新年问候语和港口强调色调色板；harborSkyline.ts 包含发光的悬索桥、滨水摩天大楼、发光的天空探照灯和移动的港口船只；waterReflections.ts 包含波光粼粼的午夜海湾着色器，带有闪烁的光带；ballDropTower.ts 包含建筑尖顶和旋转的多面发光水晶球，带有动画下降 + 午夜爆发光束和上升的许愿灯笼；harborEngine.ts 是 Three.js 控制器，pixelRatio <= 1.5，OrbitControls，4 个电影摄像机 & 20 秒倒计时导演胶片），src/audio/（midnightAudio.ts 包含 Web Audio 倒计时脉冲、大教堂午夜钟声、庆祝管弦乐渐强和柔和的港口水声 + MediaStreamDestination），src/store/（countdownStore.ts 包含 #gift= 编码/解码），src/exporters/（exportCountdown.ts 包含 20 秒 60fps 倒计时 WebM + 2x 新年纪念 PNG），以及 src/components/（HarborHeader.tsx、HarborViewport.tsx、CountdownConsole.tsx、WishLanternModal.tsx、ExportModal.tsx）。
  - 立即以 'Harbor Skyline Hero' 打开，框住发光的悬索桥、发光的海湾倒影、矗立在尖顶上的光芒四射的水晶球，以及一个醒目的金色 'Launch 10s Countdown!' 按钮。
  - 关键：在 UI、塔楼文字或导出内容中，任何地方都零四位数字日历年（绝不写 2025、2026 或 2027）；使用永恒的 'HAPPY NEW YEAR · A BRIGHT NEW CHAPTER'。
  - 当 WebGL2 不可用时，包含丰富的 Canvas2D 回退方案，零控制台错误，零 <a href='./'> 链接。

## 变量
- [HARBOR_NAME] — 海港庆典标题（默认：“Harbor Midnight Gala”）。虚构的海滨跨年场地
- [RECIPIENT_NAME] — 祝福接收者姓名（默认：“Elena”）。署名于主视觉新年许愿灯与卡片上
- [SENDER_NAME] — 问候签名（默认：“Noah & Claire”）。签署于纪念版新年卡片上
- [NEW_YEAR_WISH] — 永恒的新年祝福（默认：“Here is to bold dreams, bright skies, and joyful days ahead.”）。不含任何日历年份的常青寄语
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接至 https://vibefather.ai/t/new-year-eve-global-countdown-cinema（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/new-year-eve-global-countdown-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
