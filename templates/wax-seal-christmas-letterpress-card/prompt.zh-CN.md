> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 火漆印章圣诞活版印刷贺卡

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
由 [ATELIER_NAME] 打造、为 [RECIPIENT_NAME] 定制、来自 [SENDER_NAME] 的极致触感、浪漫的**传承火漆印章圣诞活版印刷贺卡与定制文具工坊**，背面暗藏礼品券（'[VOUCHER_TITLE]'）。风格仿若精致的佛罗伦萨文具台（`#141110` 油胡桃木台面、`#F7F1E5` 600gsm 毛边棉纸、`#8C1D24` 牛血红封蜡、`#C89D46` 拉丝烫金、`#1B3B2E` 植物常青墨、`#231D1A` 温暖活版炭黑），呈现令人深深难忘的互动体验：(1) **主舞台 + 无缝启封编排** —— 初次加载时，展示一幅惊艳的编辑式构图，呈现**烫金边活版印刷贺卡从内衬奢华的植物纹信封中部分抽出，闪亮的浮雕火漆印章醒目可见且可点击**（让首屏 QA 立即同时捕捉到丰富的活版贺卡图案与标志性火漆印章！），并配有即时一键 **`Seal & Replay Unsealing Ritual`** 模式（当通过共享的 `#gift=` 链接打开时，自动呈现密封信封开场！），收件人按住/点击光泽的 3D 立体火漆印章，使其以物理蜡片碎裂，展开信封翻盖，顺滑抽出贺卡，并听到清脆的蜡裂声 + 厚重棉纸滑动声 + 闪烁的竖琴和弦；(2) **光感金属烫金与 3D 倾斜 / 翻转** —— 在贺卡上移动指针，驱动真实的实时镜面光泽着色器/渐变，扫过金箔铜版冬青花环、星形纹章、边框花丝以及收件人的书法姓名，并配有丝滑的 **`Flip for Secret Gift Voucher`** 3D 贺卡翻转，揭示一张雕刻打孔纪念票（`[VOUCHER_TITLE]`、兑换说明、动画烫金印章 `CLAIMED` 互动打孔！）；(3) **程序化 Web Audio 文具拟音与竖琴铃音** —— 合成的脆蜡折断声、质感棉纸信封滑动声、轻柔贺卡翻转呼啸声、金印闷响，以及 3 段精致的原声竖琴/大键琴冬日小品，配有静音安全开关；(4) **完整文具工坊定制器** —— 自定义 `[RECIPIENT_NAME]`、`[SENDER_NAME]`、贺卡标题、私人信件（最多 4 行）、秘密礼品券标题与详情、4 种纸张（`Florentine Cotton Ivory`、`Botanical Pine Velvet`、`Midnight Indigo Linen`、`Warm Parchment Rose`）、5 种蜡色（`Oxblood Crimson`、`Antique Gold`、`Emerald Pine`、`Midnight Plum`、`Champagne Pearl`）、5 种黄铜印章图案（`Winter Stag`、`North Star`、`Holly Sprig`、`Pinecone`、`Custom Monogram`）以及 4 种信封内衬（`Gold Starburst`、`Botanical Toile`、`Tartan Plaid`、`Snowfall Stipple`）；以及 (5) **分享密封 `#gift=` 链接 + 2x 打印级 PNG 与启封 WebM 导出** —— 一键复制密封 `#gift=` URL（带实时 `Test as Recipient` 按钮）、高分辨率 2x 正反面纪念 PNG，以及一段真正的 10 秒 Canvas2D **`MediaRecorder` 启封仪式 `.webm` 视频**，同步拟音与竖琴音频！

- 受众：希望发送极具格调、有实体触感的数字圣诞贺卡与个人体验券的情侣、家庭、精品品牌创始人和高管。
- 目标：呈现令人惊叹的文具工艺，让打破火漆印章、感受烫金微光、翻转发现个人礼品券的体验真正珍贵且即刻值得分享。
- 基调：亲密、永恒的传承奢华：活版盲压、牛血红蜡光、低语般的竖琴泛音，以及定制的个人温度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/eb-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/playfair-display（500、600、700、600-italic）、@fontsource/eb-garamond（400、500、600、400-italic）和 @fontsource/inter（400、500、600）。
  - 在 src/craft/ 下架构 16+ 个模块化 TypeScript 文件（paperMaterials.ts 程序化棉纤维、胡桃木桌面纹理和信封内衬图案生成器，copperplateArt.ts 精细程序化 SVG 植物冬青花环、角落装饰、冬季雄鹿/星星/松果蜡封浮雕与金箔遮罩，waxPhysics.ts 3D 高光蜡封画布渲染器 + 裂纹断裂与碎片物理，cardStageCanvas.ts 高 DPI 动画 WebM 仪式渲染器与 2x 打印就绪 PNG 合成器）、src/audio/（stationeryAudio.ts 程序化 Web Audio 蜡封脆响瞬态、纸张滑动摩擦噪声、竖琴/羽管键琴拨弦 Karplus-Strong/FM 合成 + MediaStreamDestination 捕获）、src/store/（cardStore.ts 含 #gift= URL base64url 编码/解码与 localStorage）以及 src/components/（AtelierHeader.tsx、DeskStage.tsx 交互式信封/蜡封/3D 倾斜翻转卡片、WaxSealInteractive.tsx、GiftVoucherBack.tsx、StationeryDrawer.tsx、ShareExportModal.tsx）。
  - 默认以华丽的 'Revealed Keepsake' 编辑式主视图打开（凸版印刷卡片 + 打开的花纹内衬信封 + 信封舌旁/上闪亮的压花蜡封 + 发光的 'Replay Wax-Seal Ritual' 与 'Flip for Gift Voucher' 控件），当存在 #gift= URL 参数时自动以 'Sealed Envelope' 悬念模式启动！
  - 保证零控制台错误、零日历年份、零真实品牌名和零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证封蜡/裂蜡、翻转到凭证并打孔 CLAIMED、切换全部 4 种纸张库存与 5 种蜡封图案、生成 #gift= 链接以及导出 PNG/WebM。

## 变量
- [ATELIER_NAME] — 文具印刷工坊名称（默认：“Cartiera Nord”）。虚构的传承活版印刷工坊名称
- [RECIPIENT_NAME] — 卡片收件人（默认：“Evelyn”）。以金色书法字体书写的收件人
- [SENDER_NAME] — 卡片寄件人（默认：“Oliver”）。节日信末尾的签名
- [VOUCHER_TITLE] — 隐藏的礼品券（默认：“Winter Cabin Weekend Escape”）。在卡片背面揭晓的秘密个人礼物
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/wax-seal-christmas-letterpress-card（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/wax-seal-christmas-letterpress-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
