> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年情侣回忆棉纸明信片工坊

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局与交互保持不变。

## 简介
打造一款温暖、典藏级的双面重磅棉纸新年明信片与城市邮戳盖印工坊（'[BRAND]'），专为情侣与挚友而设。整体视觉围绕传世亚麻书桌（`#F3ECE1`）、600gsm 暖棉纸（`#FBF8F1`）、炭黑活版墨（`#231B16`）、压纹香槟金箔（`#B88A3E`）、威尼斯封蜡红（`#A5382F`）、普鲁士航空蓝（`#2D4C64`）与冬日松针橄榄绿（`#4D6352`）展开，呈现一张盖有 '[ORIGIN_CITY]' 城市邮戳、由 '[SENDER_NAME]' 寄给 '[RECIPIENT_NAME]' 的定制双面明信片（正面标题 '[FRONT_TITLE]'，背面手写信 '[LETTER_BODY]'）。采用清晰模块化的 TypeScript 工程架构，将所有可编辑默认值、精选矢量版画元数据、典藏邮票目录、信件模板与界面文案集中维护在 `src/content.ts` 中：(1) **带实体分量的 3D 可翻转 600gsm 棉纸明信片书桌舞台** —— 在洒满暖阳的织纹亚麻书桌（`#F3ECE1`，饰以柔和植物投影与温润黄铜文具边框细节）正中央，悬浮一张比例考究的 3:2 重磅棉纸明信片；指针跟随的柔和 3D 弹簧微倾效果会带动金属香槟金箔高光斜掠正面压纹标题，书桌底部的多层接触投影亦同步响应倾斜角度；访客点击明信片、横向拖拽、按下 `Space` 键或点击 **`翻转明信片`**（Flip Postcard），即可在 3D 透视空间中以真实抬升弧度与棉纸边缘厚度顺滑翻转 180 度（`preserve-3d`），自由切换于**杂志感正面拼贴**与**经典航空信背面**之间，亦可一键切换 **`正反双面同览`**（Side-by-Side Desk View）并排欣赏两面细节；(2) **杂志感正面拼贴（5 幅原创艺术矢量版画或本地浏览器照片拖入 + 烫金压纹标题）** —— 从零原创绘制五幅博物馆级内联 SVG 细密版画（`午夜阳台` / `冬日列车窗` / `港湾烟火` / `冬至植物志` / `屋顶灯笼`），具备丰富建筑层次、点画夜色明暗与星光烫金笔触；同时支持 100% 浏览器本地拖拽或文件选择导入个人合照（通过 `FileReader` 本地读取，零网络上传，即时套用柔和暖胶片颗粒画框并可一键 `恢复艺术版画`）；提供 3 种杂志正面版式（`画廊卡纸装裱`、`满版烫金框`、`双联叙事拼贴`）、4 款棉纸纸色（`暖棉原浆`、`象牙棉絮`、`浅霞羊皮`、`灰鸽亚麻`）、3 种物理纸边工艺（`经典齐切`、`毛边手工纸`、`描金切口`），以及实时更新的烫金压纹 `[FRONT_TITLE]` 与常青副题 `'MIDNIGHT EDITION · FIRST ISSUE'`（严禁任何公历年份或具体日期）；(3) **经典航空明信片背面（手写信笺、定制城市邮戳、封蜡印章与典藏邮票选择器）** —— 还原经典中缝分隔式航空明信片背面，配有威尼斯红与普鲁士蓝斜纹 `PAR AVION` 航空滚边、精细虚线书写格与左下角 `'NEW YEAR PRESS · FIRST ISSUE'` 典藏微印；左侧书写栏呈现 `Dear [RECIPIENT_NAME],`、以自然钢笔手写体 `Caveat` 书写的深情 `[LETTER_BODY]`（提供 3 款墨水色：`深焙墨褐`、`普鲁士蓝`、`梅子酒红`）、落款 `Always, [SENDER_NAME]`，以及可点击盖压的立体**威尼斯封蜡印章**（`新月星芒`、`冬青松枝`、`双心徽记`、`花体纹章`）；右侧邮资栏配备**典藏齿孔邮票选择器**（6 枚原创雕刻风内联 SVG 锯齿邮票：`星月邮票`、`高山特快`、`金色山茶`、`午夜灯笼`、`纸鸽传书`、`海岸灯塔`）、可交互叠加的**定制城市销票邮戳**（双环圆形墨印包含 `[ORIGIN_CITY]` 与 `'WINTER POST · MIDNIGHT EDITION'` 字样及波浪销票线 —— 点击 **`重盖城市邮戳`** 即触发物理橡皮章下压动画、随机微偏倾角与新鲜油墨颗粒，严禁公历年份或具体日期），以及工整的收件人横线地址栏；(4) **触感 Web Audio 文具拟音（零外部音频文件）** —— 在 `src/audio/stationeryAudio.ts` 中纯代码通过 Web Audio API 合成细腻真实的纸品与盖章拟音：随翻转动作同步的清脆棉纸划空声、沉实温厚的橡胶邮戳盖印闷响、轻柔封蜡压印共振以及切换邮票时的细微纸片轻弹声；严格仅在用户首次交互后解锁，并在顶栏常驻清晰可见的静音/开启按钮；(5) **可折叠明信片工坊抽屉、`#card=` 分享链接、高清 2x 正反面 PNG 与可打印 `@media print` PDF 导出** —— 右侧可折叠暖棉纸编辑抽屉（初始加载时严格默认收起）让发件人一站定制正面画作或本地照片、版式、烫金标题、纸张工艺、信件正文、墨水色、`[ORIGIN_CITY]` 邮戳、典藏邮票与封蜡印章；一键生成并复制紧凑 base64url 编码的 `#card=` 分享链接（`复制 #card= 链接` + `预览收信人拆封`，打开时浮现温暖的封蜡信封到达横幅，收信人点击 `拆封翻阅明信片` 即可亲手翻转并阅读专属信件）；离线导出由 Canvas2D 渲染的 2x 超清（`2400×1600`）正面与背面 PNG 纪念图（完美兼容矢量版画与本地拖入照片，零画布跨域污染、零公历年份与日期）；并提供专属的双面可打印 **`@media print` PDF 排版样式**，自动隐藏全部工坊工具栏，将 6in × 4in 正反双面明信片连同精细裁切角线居中排入单页标准打印纸，便于直接打印裁切赠予挚爱。

- 目标受众：情侣、异地恋伴侣、挚友、纸品文具控，以及希望在线寄出或亲手打印一份重磅棉纸新年回忆明信片的用心送礼者。
- 核心目标：打造一座传世质感 600gsm 棉纸 3D 可翻转新年明信片工坊，让用户轻松编排正面艺术拼贴或私密照片、书写手写体航空信、加盖定制城市邮戳与典藏邮票、聆听细腻纸张与盖章拟音、通过 `#card=` 分享可翻转明信片，并离线导出 2x 正反面 PNG 与打印级 PDF。
- 整体气质：温暖的传世编辑文具美学 —— 600gsm 触感重磅棉纸、香槟烫金流光、钢笔手写的真挚温度、复古欧式航空信怀旧感与静谧的新年浪漫。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/caveat (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态产物至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保静态对象存储托管开箱即用。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/caveat`（500、600、700）、`@fontsource/dm-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），确保所有字体完整本地打包进 `dist/`，零外链字体请求。
  - 将全部可编辑默认值、5 幅精选矢量版画说明、6 枚邮票定义、4 款封蜡徽章、3 组情侣与挚友新年信件预设、快捷城市邮戳选项、纸张/墨水色板与界面文案集中维护在单一清晰的 `src/content.ts` 文件中。
  - 按清晰模块划分工程目录：`src/content.ts`、`src/art/`（`vectorPrints.tsx`、`postageStamps.tsx`、`postmarkStamp.tsx`、`waxSeals.tsx`）、`src/audio/stationeryAudio.ts`、`src/utils/`（`cardHash.ts`、`postcardCanvasExport.ts`）以及 `src/components/`（`TopBar.tsx`、`PostcardStage3D.tsx`、`PostcardFront.tsx`、`PostcardBack.tsx`、`ActionDock.tsx`、`AtelierDrawer.tsx`、`RecipientRibbon.tsx`、`PrintSheet.tsx`、`ToastNotice.tsx`）。
  - 在 `src/index.css` 中编写专属 `@media print` 打印样式，隐藏全部工坊界面控件（`data-no-print`），并将 `<PrintSheet />` 渲染为带精确 6in × 4in 正反双面明信片、精细裁切角线与 `print-color-adjust: exact` 完整保真色彩的无溢出单页 Letter/A4 打印版面。

## 变量
- [BRAND] — 展示于页眉、明信片典藏版权尾注与打印单页的虚构高级棉纸文具工坊名称（默认值：「寄语棉纸社」）。典雅的原创欧式或独立活版印刷工坊名（2–3 个词，严禁真实商业品牌）。
- [FRONT_TITLE] — 压印于明信片杂志正面上的香槟烫金标题（默认值：「敬前方每一程闪亮」）。温柔常青的新年明信片正面主标题（4–6 个词，零公历年份或日期）。
- [RECIPIENT_NAME] — 展示于手写信称呼与航空地址栏中的伴侣或挚友姓名（默认值：「林知夏」）。收件人姓名或亲昵称呼。
- [SENDER_NAME] — 落款于明信片背面手写信末尾及 `#card=` 收信到达丝带上的寄件人签名（默认值：「沈屿」）。手写信末尾的温暖个人落款。
- [ORIGIN_CITY] — 盖印于明信片背面圆形墨水销票邮戳内的城市名（默认值：「KYOTO」）。显示在冬日邮局圆形销票戳上的大写城市名。
- [LETTER_BODY] — 书写于背面横线信笺栏内的真挚手写风新年回忆留言（默认值：「从雨夜安静的书店到午夜灯笼小巷，和你一起走过的每件小事都成了我最珍藏的记忆。愿新的一季依然有慢煮咖啡、勇敢绕路，和并肩看过的每一次金黄落日。」）。温暖亲密的两句新年手写寄语，严禁硬编码公历年份或具体日期。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/new-year-couple-memory-postcard-atelier（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写每一处标题、文案、标签与视觉内容；整体布局、色彩、排版与动效规范保持不变。
请将全部文案、资源路径与链接统一维护在一个内容文件（例如 `src/content.ts`）中并按区块键值组织，便于后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-couple-memory-postcard-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
