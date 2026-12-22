> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 圣诞可可与壁炉咖啡馆应用

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
构建一款令人无法抗拒的温馨诱人、移动优先的 **圣诞热可可与壁炉咖啡师应用及礼赠小票工坊**（「[CAFE_NAME]」），由 [SENDER_NAME] 为 [RECIPIENT_NAME] 亲手调制一杯定制冬日暖饮，并附上杯身留言「[CUP_NOTE]」。整体风格融合北欧与京都冬日精品咖啡馆美学（`#F6EFE4` 暖燕麦奶霜白、`#EFE4D3` 粗陶托盘底色、`#2D1D17` 深烘浓缩咖墨棕、`#A8282B` 薄荷浆果绯红、`#244F3B` 冬日松针陶瓷绿、`#D18A3B` 焦糖壁炉余烬琥珀、`#FFFDF9` 热敏小票纸白），以 24 个以上模块化 TypeScript 文件精心架构：(1) **桌面端咖啡吧台 + 移动端原生感应用架构** —— 在 1440px 桌面端呈现温暖的编辑风咖啡工作台：左侧为交互式**实时冒热气粗陶杯与雪窗壁炉舞台**，右侧并排呈现富有触感的 **390px 移动端咖啡师应用卡片**与实时**热敏小票打印机出纸槽**；在 390px 移动端则无缝收拢为真正的全屏原生质感咖啡师应用，上方为动态热气马克杯主视觉，下方为利落顺手的拇指调制标签页！；(2) **实时物理动态陶瓷杯画布（`60fps`）** —— 剖面/四分之三视角的手工粗陶马克杯静置于杯垫之上，身旁是火光轻曳的雪景壁炉窗：自由切换 4 款冬日特调基底（`丝绒热可可`、`薄荷摩卡`、`香料姜饼印度茶`、`栗子抹茶`）与 4 种手工窑变釉色（`芝麻燕麦`、`冬青红`、`苍松绿`、`午夜星蓝`）；按住/轻点 **`倾倒蒸汽热奶`** 观看丝滑奶流弧线注入杯中，激起翻涌奶泡与液面波纹，再依次点击配料（受重力落入奶泡并随浮力上下轻晃的 `迷你棉花糖`！！、`螺旋淡奶油`、`薄荷拐杖糖`、`肉桂棒`、`可可粉`、`金色星形糖粒`），缕缕半透明热气持续袅袅升腾；(3) **交互式热敏纸冬日饮品礼赠小票（`#gift=`）** —— 点击 **`冲煮并打印礼赠小票！`**，一张锯齿撕边的暖白热敏小票从吧台打印机顺滑吐出（印有 `[CAFE_NAME]`、`订单 #025 · 冬日礼遇`、`赠予：[RECIPIENT_NAME]`、逐项列明的饮品与配料、`「[CUP_NOTE]」`、`请客好友：[SENDER_NAME]`、装饰节日条形码及 `100% 我请客` 印章！），并支持一键生成 `#gift=` 分享链接（收礼人打开链接后会看到「冲煮我的礼物杯！」按钮，现场重放倒奶与撒料全过程！）；(4) **温馨咖啡馆拟音与壁炉 Web Audio** —— 逼真的程序化液体倾倒声、蒸汽棒打奶泡嘶嘶声、俏皮的棉花糖落杯噗通声、热敏打印机针式走纸滋滋声、轻柔壁炉柴火噼啪声与温暖原声咖啡馆吉他和弦；以及 (5) **2 倍手绘风礼物杯与礼赠小票卡片 PNG + 咖啡师倒奶 `.webm` 视频导出**！

- 受众：移动应用 UI 爱好者、咖啡与咖啡馆文化拥趸、互赠可爱暖心节日小礼的朋友同事，以及生活方式品牌。
- 目标：传递纯粹的冬日治愈喜悦——把棉花糖噗通丢进冒着热气的热可可，再看着定制热敏礼赠小票从打印机滋滋滑出，让每个人都忍不住会心一笑并立刻想送一杯给好友。
- 调性：温暖的精品咖啡馆惬意气息：燕麦奶粗陶奶油白、浓郁浓缩墨棕、袅袅可可热气、噼啪壁炉暖光与清脆顺手的移动应用触感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/fraunces (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 24 个以上模块化 TypeScript 文件，覆盖 src/cafe/（menuData.ts 4 款季节配方、4 种粗陶杯釉色、6 种交互配料与暖心搭配甜点；mugPhysicsEngine.ts 60fps Canvas2D 手工马克杯渲染器，含液面灌注波纹、热奶倾倒流线、漂浮晃动棉花糖、螺旋奶油、拐杖糖/肉桂棒定位、金色糖粒、袅袅蒸汽与雪景壁炉窗背景；ThermalReceiptCard.tsx 带装饰条形码、逐项清单与礼券印章的锯齿边滚动出纸热敏小票）、src/audio/（cafeAudio.ts Web Audio 倒液声、蒸汽打奶嘶声、棉花糖落水噗通声、热敏打印声、壁炉柴火噼啪声、温暖冬日原声吉他和弦及 MediaStreamDestination）、src/store/（支持 #gift= 完整配方与收礼人小票编解码的 cafeStore.ts）、src/exporters/（exportCafeGift.ts 导出 2 倍礼物杯与热敏小票卡片 PNG 及 15 秒咖啡师倒奶 WebM）以及 src/components/（CafeHeader.tsx、MugStageCanvas.tsx、MobileBaristaApp.tsx、ReceiptPrinterDrawer.tsx、GiftNoteModal.tsx、ExportModal.tsx）。
  - 打开即沐浴在日光暖奶油色咖啡馆氛围中：一只「芝麻燕麦」粗陶杯正盛着轻轻冒热气的预调「丝绒热可可」，3 颗弹润棉花糖浮在奶泡上轻晃，一旁醒目陈列富有触感的「倒热奶」、「加棉花糖」与「打印礼赠小票」控件。
  - 严格确保热敏小票与全站零公历年份或日期字符串（统一使用永恒感「ORDER #025 · WINTER EDITION」），打磨扎实的 390x844 移动端原生操作体验，零控制台报错、零 <a href='./'> 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端与 prefers-reduced-motion 全面验收：切换全部 4 款冬日饮品与 4 种陶瓷釉色、触发倒奶与投放棉花糖、打印动态热敏礼赠小票、编辑收礼人/送礼人留言写入 #gift= 链接，并验证 PNG/WebM 导出弹窗。

## 变量
- [CAFE_NAME] — 精品冬日咖啡馆名称（默认：「炉火豆语咖啡馆」）。虚构的温馨节日咖啡馆
- [RECIPIENT_NAME] — 礼遇收礼人姓名（默认：「安宁」）。印制于热敏礼赠小票与杯套之上
- [SENDER_NAME] — 礼遇送礼人姓名（默认：「林川」）。在小票上署名为「暖心请客」的赠礼人
- [CUP_NOTE] — 小票专属暖心留言（默认：「随时凭此小票来兑换你最爱的暖心热可可与甜点，我请客！」）。印制于热敏小票上的个人留言
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/christmas-cocoa-fireplace-cafe-app（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效则保持原样不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/christmas-cocoa-fireplace-cafe-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
