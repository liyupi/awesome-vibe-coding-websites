> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 圣诞可可与壁炉咖啡馆应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一款令人无法抗拒的温馨诱人、移动优先的 **Holiday Cocoa & Fireplace Barista App & Gift Receipt Studio**（'[CAFE_NAME]'），为 [RECIPIENT_NAME] 精心冲泡一份来自 [SENDER_NAME] 的定制冬日饮品礼物，杯身留言为 '[CUP_NOTE]'。风格宛如一家斯堪的纳维亚与京都相遇的精品冬日咖啡馆（`#F6EFE4` 暖燕麦奶奶油色、`#EFE4D3` 炻器托盘表面、`#2D1D17` 烘焙浓缩咖啡深墨色、`#A8282B` 薄荷浆果绯红、`#244F3B` 冬日松木陶瓷绿、`#D18A3B` 焦糖烤香与炉火余烬琥珀色、`#FFFDF9` 热敏收据纸白），架构 24+ 个模块化 TypeScript 文件：(1) **桌面咖啡馆台面 + 移动原生应用架构** —— 在 1440px 桌面上，呈现一个温暖的编辑风咖啡馆工作台，左侧展示可交互的 **Live Steaming Ceramic Mug & Snowy Window Hearth Stage**，右侧是富有触感的 **390px Mobile Barista App Card** 与实时 **Thermal Receipt Printer Slot**；在 390px 移动端，无缝折叠为真正的全屏原生质感 Mobile Barista App，顶部是动画蒸汽马克杯主视觉，下方是清晰易点的拇指友好工艺标签页！；(2) **实时物理动画陶瓷马克杯画布（`60fps`）** —— 剖视/四分之三视角的插画风手工炻器马克杯静置于杯垫上，旁边是柔和闪烁的雪景壁炉窗：可切换 4 种季节基底（`Velvet Hot Cocoa`、`Peppermint Mocha`、`Spiced Gingerbread Chai`、`Chestnut Matcha`）与 4 种陶瓷釉色（`Speckled Oat`、`Holly Red`、`Pine Forest`、`Midnight Star`）；按下/长按 **`Pour Steamed Milk`**，观看动画奶带流入杯中，伴随升腾的奶泡与液面波纹，然后点选配料（`Mini Marshmallows` 受重力落下并在奶泡中轻盈漂浮！！、`Whipped Cream Swirl`、`Peppermint Candy Cane`、`Cinnamon Stick`、`Cocoa Dust`、`Gold Star Sprinkles`），同时半透明卷曲蒸汽持续升腾；(3) **可交互热敏纸节日饮品礼物收据（`#gift=`）** —— 点击 **`Brew & Print Gift Receipt!`**，动画呈现一张挺括的锯齿边温热纸张收据从台面打印机中平滑送出（`[CAFE_NAME]`、`ORDER #025 · WINTER GIFT`、`FOR: [RECIPIENT_NAME]`、逐项列出的饮品 + 配料、`'[CUP_NOTE]'`、`TREATED BY: [SENDER_NAME]`、装饰性节日条形码与 `100% ON ME` 印章！）+ 一键 `#gift=` 分享 URL（当收礼者打开链接时，会看到 `Brew My Gift Cup!` 按钮，可实时重放倒奶与配料动画！）；(4) **温馨咖啡馆拟音与壁炉 Web Audio** —— 逼真的程序化液体倾倒声、奶泡蒸汽嘶嘶声、俏皮的棉花糖扑通声、收据打印机点阵拉链声、柔和壁炉噼啪声与轻柔原声咖啡馆吉他；以及 (5) **2x 插画风礼物杯与收据卡片 PNG + 咖啡师倾倒 `.webm` 视频导出**！

- 受众：移动应用 UI 爱好者、咖啡/咖啡馆爱好者、互送可爱小型节日心意的朋友与同事，以及生活方式品牌。
- 目标：传递纯粹的温馨喜悦——把棉花糖点进热气腾腾的可可中，看着定制的热敏礼物收据从打印机中拉链般送出，让每个人都会心一笑，并立刻想给朋友也寄一份。
- 基调：温暖精品咖啡馆的愉悦感：燕麦奶炻器奶油色、浓郁浓缩咖啡墨色、卷曲可可蒸汽、噼啪炉火光，以及清脆的移动应用触感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/cafe/ 下构建 24+ 个模块化 TypeScript 文件（menuData.ts 包含 4 款季节限定配方、4 种陶瓷马克杯釉色、6 种互动配料与温馨搭配糕点，mugPhysicsEngine.ts 为 60fps Canvas2D 手工马克杯渲染器，包含液体填充波浪、牛奶倾倒流、漂浮晃动的棉花糖、打发奶油旋涡、拐杖糖/肉桂摆放、金色糖粒、卷曲蒸汽缕与温暖雪窗壁炉背景，ThermalReceiptCard.tsx 为动画滚动锯齿纸热敏小票，带装饰性条形码、逐项冲泡与礼品券印章），src/audio/（cafeAudio.ts 使用 Web Audio 实现液体倾倒、蒸汽棒打奶泡嘶嘶声、棉花糖扑通声、热敏打印机咔嗒声、温馨木壁炉噼啪声与温暖原声冬季吉他和弦 + MediaStreamDestination），src/store/（cafeStore.ts 支持 #gift= 完整配方 + 收件人小票编码/解码），src/exporters/（exportCafeGift.ts 导出 2x 礼品杯与热敏小票卡片 PNG + 15s 咖啡师倾倒 WebM），以及 src/components/（CafeHeader.tsx、MugStageCanvas.tsx、MobileBaristaApp.tsx、ReceiptPrinterDrawer.tsx、GiftNoteModal.tsx、ExportModal.tsx）。
  - 打开后立即呈现阳光温暖的奶油色咖啡馆美学，一杯美味的预置 'Velvet Hot Cocoa' 在 'Speckled Oat' 陶瓷马克杯中轻轻冒热气，3 颗弹跳的棉花糖漂浮在顶部，以及醒目、富有触感的 'Pour Milk'、'Drop Marshmallow' 和 'Print Gift Receipt' 控件。
  - 确保零日历年份或小票日期/年份字符串（使用永恒的 'ORDER #025 · WINTER EDITION'），坚如磐石的原生手感 390x844 移动应用人体工学，零控制台错误，以及零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：切换全部 4 款冬季饮品与 4 种陶瓷马克杯釉色，触发牛奶倾倒与棉花糖掉落，打印动画热敏礼品小票，将收件人/寄件人备注编辑进 #gift= URL，并验证 PNG/WebM 导出模态框。

## 变量
- [CAFE_NAME] — 精品冬日咖啡馆名称（默认：“Hearth & Bean Cafe”）。虚构的温馨节日咖啡馆
- [RECIPIENT_NAME] — 礼遇收件人姓名（默认：“Hannah”）。印在热敏礼品收据和马克杯套上
- [SENDER_NAME] — 礼遇寄件人姓名（默认：“Liam”）。在收据上以“Treated with Love by”署名
- [CUP_NOTE] — 个人收据留言（默认：“Redeemable anytime for your favorite warm cocoa & pastry on me!”）。印在热敏收据上的温馨个人留言
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/christmas-cocoa-fireplace-cafe-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/christmas-cocoa-fireplace-cafe-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
