> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 12 Days of Christmas 互动书

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一本令人惊叹的、收藏家版 **Illuminated Botanical & Gold-Leaf 12 Days of Christmas Interactive Musical Storybook**（“[PRESS_NAME]”），在其 Ex Libris 卷首插画页上献给 [RECIPIENT_NAME]，来自 [SENDER_NAME]，题词为“[DEDICATION_LINE]”。风格仿若一部奢华的手工艺美术运动 / Kelmscott 传家宝式冬季对开本，安放于温暖的胡桃木阅读桌上（`#211712` 温暖胡桃木图书馆书桌背景，`#F7F1E3` 手工抄造奶油色破布浆羊皮纸书页，`#EFE6D2` 毛边内侧书沟阴影，`#1F3328` 森林版画墨色，`#9E2A2B` 威尼斯泥金深红，`#CFA03E` 磨光闪烁金箔，`#264966` 冬季普鲁士夜空点缀色），编写 24+ 个模块化 TypeScript 文件：(1) **触感开启精装对开本与 3D 翻页引擎**——逼真的双页跨页，配亚麻书板边框、柔和中央装订书沟阴影、垂坠的深红丝带书签、镀金角饰、流畅的 3D CSS 透视卷页过渡（Next/Prev 箭头、方向键或滑动！），以及清脆的 **Web Audio 羊皮纸翻页拟音**；(2) **全部 12 天各自精心打造为定制动画插画场景**——封面/Ex Libris 卷首插画页（`For [RECIPIENT_NAME]`、`[DEDICATION_LINE]`、`[SENDER_NAME]`、可交互蜡金封印）加上全部 12 幅专属动画 Canvas2D 插画图版（1：金梨树与歌唱的 Partridge，配摇曳植物叶片；2：一对发光的 Turtle Doves 俯冲越过橄榄枝；3：三只华丽法国母鸡置身香草花环中；4：四只鸣叫的鸣禽发出漂浮的五线谱；5：**五枚闪烁旋转的金戒指**，带镜面反光与星光晕环；6：六只鹅依偎在镀金蛋上；7：七只优雅天鹅滑过波光粼粼的普鲁士月光水面；8：八盏田园灯笼与挤奶桶；9：九位旋转剪影舞者在舞厅星空下；10：十位跳跃的纹章人物越过雪白拱门；11：十一位吹笛者，配舞动的金色风之丝带；12：十二位行进中的定音鼓手，配动画节奏鼓槌敲击！）——点击任意图版上的元素即可触发交互动效、金箔闪光迸发与乐器钟鸣！；(3) **累积式程序化 Web Audio 颂歌交响曲**——真实的多乐器合成器（巴洛克大键琴、温暖木笛、为五枚金戒指而设的闪亮钢片琴铃、拨弦竖琴，以及节庆小军鼓/定音鼓），让访客点击 `Sing This Day`（播放该跨页对应的精确累积倒计时！）或 `Auto-Play 12-Day Tour`（自动翻页并与颂歌同步！）；(4) **泥金左页排版与 12 天罗马数字丝带**——华丽的首字母下沉泥金装饰、随音乐播放同步的节奏性诗句高亮，以及底部可交互的 `Frontispiece · I – XII` 罗马数字跳转栏；以及 (5) **可个性化 Ex Libris `#gift=` 传家宝链接、2x 可打印泥金图版 PNG（当前天！）与故事书导览 `.webm` 导出**！

- 受众：家庭、与孩子共读的父母、书籍艺术收藏家、插画师，以及任何寻求温暖、深具艺术性的圣诞传家宝礼物的人。
- 目标：让访客为这本互动泥金手抄本的纯粹工艺而惊叹——12 天中的每一天都被用心绘制、动画化、可点击，并在音乐中鲜活起来。
- 基调：传家宝故事书的奇妙感：温暖奶油色破布浆羊皮纸、闪耀金箔、精细植物线条、轻柔大键琴钟鸣，以及永恒的炉边怀旧。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/eb-garamond (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（600、700、600-italic）、@fontsource/eb-garamond（400、500、600、400-italic）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/book/ 下构建 24+ 个模块化 TypeScript 文件（daysData.ts 完整诗句、罗马数字、Frontispiece + Days 1–12 的音乐主题与植物图注，drawHelpers.ts 羊皮纸纹理、金箔微光渐变、植物冬青边框与木刻排线辅助函数，plates1to4.ts 为 Days 1–4 定制的动画 Canvas2D 艺术，plates5to8.ts 为 Days 5–8 定制的动画 Canvas2D 艺术，包括发光的 Five Golden Rings 与 Swans，plates9to12.ts 为 Days 9–12 定制的动画 Canvas2D 艺术，包括 Dancers、Pipers 与 Drummers，IlluminatedPlateCanvas.tsx 60fps 交互式动画画布，支持点击闪烁与乐器触发，BookSpread.tsx 3D 透视翻页对开本，左页为首字下沉诗句，右页为动画图版，FrontispieceSpread.tsx 可自定义的 Ex Libris 题献图版），src/audio/（carolSymphonyAudio.ts 程序化 Web Audio 大键琴、长笛、钢片琴、竖琴、小军鼓/定音鼓 + 羊皮纸翻页沙沙声 + 累积诗句音序器 + MediaStreamDestination），src/store/（bookStore.ts 含 #gift= 编码/解码），src/exporters/（exportStorybook.ts 为当前跨页导出 2x 可打印 Illuminated Plate PNG + Storybook Tour WebM），以及 src/components/（LibraryHeader.tsx、RomanChapterBar.tsx、DedicationDrawer.tsx、ExportModal.tsx）。
  - 立即打开 Day I（'A Partridge in a Pear Tree'）——或让用户干净地翻回 Ex Libris Frontispiece 并继续翻阅至 XII——以便首屏主视觉立即展示丰富的双页展开的泥金装饰书籍，配有金箔植物艺术、首字下沉诗句和发光的罗马数字跳转条！
  - 确保在移动端 390x844 下无缝阅读（简洁的堆叠式插图在上、诗句在下的卡片，支持滑动/点击翻页），零控制台错误、零日历年、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：翻过 Frontispiece、Day I、Day V（Golden Rings）、Day VII（Swans）和 Day XII（Drummers），点击插图画布内部以验证闪烁响应，自定义 Ex Libris 题献，测试 #gift= 链接，并验证 PNG/WebM 导出模态框。

## 变量
- [PRESS_NAME] — 传家宝出版商印记（默认："Hearthstone Press"）。虚构的泥金装饰书籍出版社名称
- [RECIPIENT_NAME] — 书籍题献接收人（默认："Amelia"）。印在 Ex Libris 卷首插画版面上
- [SENDER_NAME] — 赠礼者签名（默认："Aunt Clara & Leo"）。签在卷首插画上
- [DEDICATION_LINE] — 卷首插画题词（默认："May twelve days of music and gold-leaf magic brighten every winter."）。定制家庭题献，题写在封面内侧
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/12-days-of-christmas-interactive-book（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/12-days-of-christmas-interactive-book?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
