> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 像素风圣诞小屋壁炉

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
构建一座令人爱不释手、动画丰富的 **16-Bit 像素艺术圣诞小屋壁炉与礼卡庇护所**（「[CABIN_TITLE]」），由 [SENDER_NAME] 为 [RECIPIENT_NAME] 专属定制（壁炉架圣诞袜绣有字母「[STOCKING_INITIALS]」）。恪守地道的复古暖色像素色板纪律（`#14101D` 午夜原木深暗、`#2A1E2E` 暮梅木墙、`#FF8B3D` 壁炉余烬橙、`#FFD66B` 彩灯暖金、`#C9363E` 羊毛冬青红、`#2D6E4E` 云杉松绿、`#9CE6FF` 霜窗青蓝），以清晰的 `320×180` 逻辑像素世界配合锐利整数倍缩放（`imageSmoothingEnabled = false`、`image-rendering: pixelated`）精雕细琢：(1) **鲜活的手工抖动像素小屋微缩场景** —— 鹅卵石壁炉里跳动着多帧动画火舌、不断升腾的火星像素，并以实时暖色 Bayer 有序抖动光晕照亮木墙、编织地毯、木质摇椅、冒热气的热可可小桌、高大装扮好的圣诞树、垂挂 3 只绣字圣诞袜的壁炉台、降临节花环，以及映照室外动态冬日天象的多格积雪木窗；(2) **9 处丰富可点击的小屋互动** —— 点击**壁炉**添入一根新木柴（火苗猛窜 + 火星迸溅 + 柴火噼啪爆发），点击**圣诞树**从 6 种像素挂饰调色盘（*红彩球*、*金星*、*拐杖糖*、*姜饼人*、*蓝铃铛*、*像素蝴蝶结*）中亲手悬挂装饰或循环切换 4 种彩灯追逐模式，点击地毯上**熟睡的橘猫**唤醒并抚摸它（摇尾、飘起像素爱心并响起轻柔 Web Audio 呼噜声！），点击**窗户**切换 4 种室外冬日奇观（*轻柔飘雪*、*惬意暴风雪*、*流光翡翠极光*、*午夜驯鹿雪橇掠过明月*），点击**热可可杯**升起袅袅新蒸汽，点击**挂钟**敲响整点钟声，点击树下 **3 只包装精美的像素礼盒**弹出由 [SENDER_NAME] 亲笔撰写的像素边框私人贺卡/礼券；(3) **4 声道 16-Bit 芯片音乐与惬意环境音混音器** —— 程序化 Web Audio 方波/三角波/噪声芯片音序器，演奏 4 首迷人原创圣诞曲目（`炉边华尔兹`、`星光铃韵`、`8-Bit 雪松`、`午夜可可摇篮曲`），外加 `音乐`、`壁炉柴火`、`冬日微风` 与 `猫咪呼噜` 独立音量推子；(4) **礼卡定制器与可分享 `#gift=` 链接** —— 编辑 `[CABIN_TITLE]`、`[RECIPIENT_NAME]`、`[SENDER_NAME]`、3 只圣诞袜字母以及 3 份隐藏礼盒的标题与寄语，将完整小屋状态（挂饰位置、窗外天气、树灯模式、礼盒留言）编码进 `#gift=` 分享链接；以及 (5) **像素明信片 PNG 与循环小屋 WebM 影片导出** —— 导出锐利 4 倍（`1280×720`）带暖色针脚像素边框与题献铭牌的像素节日明信片，以及附带芯片音乐与壁炉声的真实 12 秒循环 `.webm` 视频！

- 受众：治愈系游戏玩家、独立开发者、像素艺术爱好者，以及想送出一份可玩可分享的暖心复古像素圣诞礼物的亲友。
- 目标：瞬间点燃复古温馨的怀旧情怀——小屋里的每一处像素都会在点击后回报可爱的动画与拟音，把一张节日贺卡变成一座可以亲手游玩的微缩世界。
- 调性：温暖怀旧的 16-Bit 绘本魅力：摇曳琥珀炉火、锐利像素剪影、俏皮拟音特效与真挚暖心的礼盒惊喜。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/silkscreen (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/silkscreen (400, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 16 个以上模块化 TypeScript 文件，覆盖 src/pixel/（palette.ts 风格统一的 32 色冬日温馨像素色板；sprites.ts 圣诞袜、6 种挂饰、猫咪待机/苏醒/呼噜帧、可可蒸汽、圣诞老人雪橇、包装礼盒、木柴与花环的锐利像素矩阵精灵定义；cabinRenderer.ts 完整 320x180 像素缓冲/离屏画布渲染器，含 Bayer 有序抖动炉火光晕、雪花粒子物理、极光帷幕波浪、迸溅火星、彩灯微光及交互点击热区检测；postcardRenderer.ts 带缝线像素边框与题献铭牌的 4 倍高清 PNG 明信片合成器）、src/audio/（chiptuneEngine.ts 含 4 首原创圣诞曲目的 4 声道脉冲/三角/噪声音序器 + 程序化滤波噪声壁炉噼啪声、寒风呼啸、猫咪呼噜、钟声与拆礼盒音效 + 用于 WebM 的 MediaStreamDestination）、src/store/（支持 #gift= URL hash 编码与 localStorage 的 cabinStore.ts）以及 src/components/（TopHud.tsx、CabinCanvas.tsx、InteractiveBar.tsx、GiftNoteModal.tsx、AudioMixerDrawer.tsx、GiftCreatorDrawer.tsx、ExportModal.tsx）。
  - 打开时小屋便已暖意融融：炉火熊熊燃烧、挂有初始挂饰的圣诞树星光闪烁、窗外飘雪映着弯月、橘猫蜷在地毯上轻打呼噜、3 只可点击礼盒泛着柔和微光，并配有清爽像素悬停提示，让访客一眼便知处处鲜活可互动。
  - 严格杜绝双线性平滑导致的像素模糊（全链路保持 image-rendering: pixelated），零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验收：添柴旺火、挂上装饰、抚摸橘猫、轮换全部 4 种窗外天象、拆开全部 3 个礼盒、调节混音器以及生成分享链接 / PNG / WebM。

## 变量
- [CABIN_TITLE] — 像素小屋名称（默认：「炉火像素小屋」）。镌刻在木质小屋铭牌上的名称
- [RECIPIENT_NAME] — 收礼人姓名（默认：「小悠」）。小屋问候语中的收礼人称呼
- [SENDER_NAME] — 送礼人姓名（默认：「阿凯与露娜」）。礼盒贺卡上的送礼人署名
- [STOCKING_INITIALS] — 3 个圣诞袜字母（逗号分隔）（默认：「Y,K,L」）。绣在壁炉三只圣诞袜上的三个首字母
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/pixel-art-christmas-cabin-hearth（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效则保持原样不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pixel-art-christmas-cabin-hearth?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
