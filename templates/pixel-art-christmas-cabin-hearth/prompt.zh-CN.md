> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 像素风圣诞小屋壁炉

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [RECIPIENT_NAME] 打造一个令人无法抗拒的温馨、动画丰富的 **16-Bit 像素艺术圣诞小屋壁炉与礼品卡庇护所**（'[CABIN_TITLE]'），由 [SENDER_NAME] 赠送（壁炉架上的袜子绣有姓名首字母 '[STOCKING_INITIALS]'）。以纯正温暖的复古像素艺术调色纪律精心打造（`#14101D` 午夜木深色、`#2A1E2E` 暮色梅木色、`#FF8B3D` 壁炉余烬橙、`#FFD66B` 彩灯金、`#C9363E` 羊毛冬青红、`#2D6E4E` 松树云杉绿、`#9CE6FF` 霜窗青），构建一个清晰的 `320×180` 逻辑像素艺术世界，以锐利的整数缩放渲染（`imageSmoothingEnabled = false`、`image-rendering: pixelated`）：(1) **活灵活现的手工抖动像素小屋立体场景** —— 鹅卵石壁炉配有多帧动画火焰舌、升腾的火星像素，以及实时温暖的 Bayer 抖动光衰减照亮木墙、编织地毯、木摇椅、冒热气的可可桌、高大的装饰圣诞树、挂有 3 只绣字袜子的壁炉架、降临节花环，以及一扇多格雪缘窗户，窗外框住动态的户外天气；(2) **9 个丰富的可点击小屋互动** —— 点击 **壁炉** 投入一根新木柴（火焰涌动 + 余烬飞溅 + 噼啪爆响），点击 **圣诞树** 从 6 种装饰品调色板（*Red Bauble*、*Gold Star*、*Candy Cane*、*Gingerbread Man*、*Blue Bell*、*Pixel Bow*）中挂上装饰品，或循环 4 种彩灯追逐模式，点击地毯上 **睡觉的姜黄色猫咪** 唤醒/抚摸它（摇尾巴、漂浮的像素爱心和柔和的 Web Audio 呼噜声！），点击 **窗户** 循环 4 种户外景象（*Gentle Snowfall*、*Cozy Blizzard*、*Shimmering Emerald Aurora*、*Midnight Reindeer Sleigh Crossing the Moon*），点击 **可可杯** 冒出新的蒸汽卷曲，点击 **挂钟** 敲响整点，点击树下的 **3 个包装好的像素礼物** 弹出由 [SENDER_NAME] 撰写的像素边框个人礼品卡/礼券；(3) **4 通道 16-Bit 芯片音乐与温馨氛围音效混音器** —— 程序化 Web Audio 方波/三角波/噪声芯片音乐音序器，播放 4 首原创迷人节日曲目（`Hearthside Waltz`、`Starlight Bells`、`Snowy Pines 8-Bit`、`Midnight Cocoa Lullaby`），外加 `Music`、`Fireplace Crackle`、`Winter Wind` 和 `Cat Purr` 的独立音量推子；(4) **礼物个性化与可分享的 `#gift=` 链接** —— 编辑 `[CABIN_TITLE]`、`[RECIPIENT_NAME]`、`[SENDER_NAME]`、3 个袜子字母，以及 3 条秘密礼盒留言 + 标题，将完整小屋状态（装饰品位置、天气、树灯、留言）编码进 `#gift=` 分享 URL；以及 (5) **像素明信片 PNG 与循环小屋 WebM 导出** —— 导出一张清晰的 4x（`1280×720`）像素节日明信片，带有温暖的缝线边框和题献铭牌，外加一段真正的 12 秒循环 `.webm` 视频，包含芯片音乐 + 壁炉音频！

- 受众：温馨游戏玩家、独立开发者、像素艺术爱好者、朋友和家人，他们想要一份可以玩耍和分享的暖心复古像素圣诞礼物。
- 目标：创造瞬间击中的温馨怀旧感，让小屋里每一个像素都能响应点击，配以令人愉悦的动画和拟音音效，将一份礼物问候变成一个可玩的小世界。
- 基调：温暖、怀旧的 16-bit 故事书魅力：发光的琥珀色火光、清晰的像素剪影、俏皮的声音效果，以及真挚的礼物惊喜。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/silkscreen (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/silkscreen（400、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/pixel/ 下构建 16+ 个模块化 TypeScript 文件（palette.ts 连贯的 32 色冬季温馨像素调色板，sprites.ts 清晰的像素矩阵精灵定义，用于袜子、6 个装饰品、猫的待机/清醒/呼噜帧、可可蒸汽、圣诞老人的雪橇、包装好的礼物、木柴与花环，cabinRenderer.ts 完整的 320x180 像素缓冲区/离屏画布渲染器，带有有序 Bayer 抖动的炉火光晕、雪花粒子物理、极光帘幕波动、噼啪火花、彩灯泛光以及交互式命中测试区域，postcardRenderer.ts 4x 清晰 PNG 明信片合成器，带有缝线像素边框与题词），src/audio/（chiptuneEngine.ts 4 通道脉冲/三角/噪声音序器，带有 4 首原创节日歌曲 + 程序化滤波噪声壁炉噼啪声、风啸声、猫呼噜声、铃声与礼物拆封音效 + 用于 WebM 的 MediaStreamDestination），src/store/（cabinStore.ts 带有 #gift= URL 哈希编码与 localStorage），以及 src/components/（TopHud.tsx、CabinCanvas.tsx、InteractiveBar.tsx、GiftNoteModal.tsx、AudioMixerDrawer.tsx、GiftCreatorDrawer.tsx、ExportModal.tsx）。
  - 打开时小屋已温暖点亮：熊熊燃烧的壁炉、闪烁的树与初始装饰品、窗外轻柔的雪花 + 发光的弯月、蜷缩在地毯上呼噜的猫、3 个可点击且柔和发光的包装礼物，以及干净的像素悬停提示，让访客立即看到它是活的且可点击。
  - 保证零模糊缩放（image-rendering: pixelated）、零控制台错误、零日历年份，以及零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下彻底验证，涵盖添柴生火、放置装饰品、抚摸猫、循环全部 4 个天气场景、打开全部 3 个礼物、混合音频，以及生成礼物 URL / PNG / WebM。

## 变量
- [CABIN_TITLE] — 像素小屋名称（默认："HearthBit Cabin"）。刻在木屋铭牌上的名字
- [RECIPIENT_NAME] — 礼物收件人（默认："Maya"）。在小屋问候语中称呼的收件人
- [SENDER_NAME] — 礼物寄件人（默认："Kai & Luna"）。在包装好的礼物上署名的寄件人
- [STOCKING_INITIALS] — 3 个圣诞袜字母（逗号分隔）（默认："M,K,L"）。缝在壁炉圣诞袜上的三个单字母缩写
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/pixel-art-christmas-cabin-hearth（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/pixel-art-christmas-cabin-hearth?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
