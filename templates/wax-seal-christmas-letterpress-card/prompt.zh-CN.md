> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 火漆封印圣诞活版印刷贺卡

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持原样。

## 简介
由 [ATELIER_NAME] 精心打造的极具触感与浪漫仪式的**传世火漆封印圣诞活版印刷贺卡与私人文具工坊**，专为 [RECIPIENT_NAME] 敬献、署名为 [SENDER_NAME]，并在卡片背面暗藏一份私密礼遇券（「[VOUCHER_TITLE]」）。整体视觉宛如佛罗伦萨高级文具作坊案头（`#141110` 浸油胡桃木桌面、`#F7F1E5` 600gsm 毛边纯棉纸、`#8C1D24` 牛血红火漆蜡、`#C89D46` 拉丝烫金箔、`#1B3B2E` 植物常青墨绿、`#231D1A` 温润活版炭黑），呈现令人铭记的五大交互体验：（1）**主视觉舞台 + 丝滑启封仪式编排**——首次加载时即呈现惊艳的编辑感构图：**镶金边活版印刷贺卡半抽于华丽植物暗纹内衬信封之外，温润浮雕火漆印章醒目可见且可直接点击**（确保首屏即可同时定格繁复精美的活版贺卡艺术与标志性火漆印章！），并提供一键**「重新封印并重播启封仪式」**模式（当通过分享的 `#gift=` 链接打开时，自动进入「火漆密封信封」悬念开场！），收信人长按或点击带有 3D 高光质感的火漆印章即可触发带物理碎屑飞溅的裂纹启封、展开信封封舌、丝滑抽出贺卡，并伴随清脆火漆折断声、厚实棉纸摩擦声与竖琴泛音和弦；（2）**随光流转的金属烫金箔与 3D 倾斜 / 翻转**——移动指针即可实时驱动镜面高光着色器/渐变扫过烫金铜版画冬青花环、星徽印记、边饰花丝及收信人书法署名的金属光泽，并支持丝滑的**「翻转查看私密礼券」**3D 翻卡动效，展现背面带齿孔撕裂线的精雕纪念礼券（包含 `[VOUCHER_TITLE]`、可兑现附言，以及可交互按压盖戳的烫金 `已核销` 印记！）；（3）**程序化 Web Audio 文具拟音与冬日竖琴音律**——实时合成脆裂火漆声、肌理棉纸抽拉声、轻柔翻卡风声、烫金印章落戳声，以及 3 首细腻的冬日竖琴/羽管键琴原声小品，配备静音安全开关；（4）**全套文具工坊深度定制器**——自由编辑 `[RECIPIENT_NAME]`、`[SENDER_NAME]`、贺卡主标题、私人信笺（最多 4 行）、私密礼券名称与细则，并可在 4 款高级纸材（`佛罗伦萨纯棉象牙白`、`植物松针丝绒绿`、`午夜靛蓝亚麻`、`暖羊皮纸玫瑰粉`）、5 款火漆蜡色（`牛血绯红`、`复古鎏金`、`祖母绿松`、`午夜梅紫`、`香槟珍珠`）、5 枚黄铜印章浮雕图案（`冬日雄鹿`、`北极星`、`冬青枝叶`、`松果`、`定制姓名字母纹章`）与 4 款信封内衬花纹（`金色星芒`、`植物托伊尔版画`、`苏格兰格纹`、`落雪点彩`）之间自由搭配；（5）**分享火漆密封 `#gift=` 链接 + 2 倍高清印刷级 PNG 与启封仪式 WebM 视频导出**——一键复制密封态 `#gift=` 专属链接（内置「以收信人视角预览」按钮）、导出 2x 正反面高清纪念 PNG，以及通过 Canvas2D `MediaRecorder` 录制真实的 10 秒**启封仪式 `.webm` 影像**（同步合成拟音与竖琴原声！）。

- 目标受众：伴侣、挚友家人、独立精品品牌主理人与企业高管，希望寄出一张富有实体触感、格调隽永的数字圣诞贺卡与私人体验礼券。
- 核心目标：打造令人叹为观止的纸品工艺体验，让亲手掰开火漆印章、摩挲流光烫金浮雕与翻面收获专属礼券的瞬间显得珍贵动人、值得立刻珍藏与分享。
- 整体基调：亲密温存、历久弥新的传世奢雅：活版盲压凹印、牛血红火漆莹润光泽、低语般的竖琴泛音与私人定制的温度。

## 技术栈
- 前端框架：Vite 5 + React 18 + TypeScript
- 样式方案：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/eb-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建产物：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入纯拉丁字符集 @fontsource/playfair-display（500、600、700、600-italic）、@fontsource/eb-garamond（400、500、600、400-italic）与 @fontsource/inter（400、500、600）。
  - 规划 16 个以上模块化 TypeScript 源码文件，分置于 src/craft/（paperMaterials.ts 程序化棉纸纤维、胡桃木桌面木纹及信封内衬图案生成器；copperplateArt.ts 精细程序化 SVG 植物冬青花环、角饰花丝、冬鹿/北极星/松果火漆浮雕与烫金蒙版；waxPhysics.ts 3D 镜面高光火漆印章 Canvas 渲染器、裂纹扩散与碎屑物理引擎；cardStageCanvas.ts 高 DPI 动画 WebM 启封渲染器与 2x 印刷级 PNG 合成器）、src/audio/（stationeryAudio.ts 程序化 Web Audio 火漆脆裂瞬态、纸张摩擦噪声、Karplus-Strong/FM 拨弦竖琴与羽管键琴合成器及 MediaStreamDestination 音频捕获）、src/store/（cardStore.ts 负责 `#gift=` URL base64url 编解码与 localStorage 持久化）以及 src/components/（AtelierHeader.tsx、DeskStage.tsx 交互式信封/火漆/3D 倾斜翻卡舞台、WaxSealInteractive.tsx、GiftVoucherBack.tsx、StationeryDrawer.tsx、ShareExportModal.tsx）。
  - 默认以惊艳的「已启封珍藏」编辑感首屏视图打开（半抽出的活版贺卡 + 展露花纹内衬的信封 + 封舌旁熠熠生辉的浮雕火漆印章 + 醒目的「重播火漆启封仪式」与「翻转查看礼券」按钮），而在检测到 `#gift=` URL 参数时则自动进入「火漆密封信封」悬念开场模式！
  - 严格确保零控制台报错、零公历年份、零真实品牌名，且杜绝任何 `<a href='./'>` 链接。
  - 在 Playwright 下针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 模式全面验证：火漆封印与裂解启封、翻转礼券并盖下「已核销」金戳、切换全部 4 款纸材与 5 款火漆印章图案、生成 `#gift=` 链接以及导出 PNG/WebM。

## 变量
- [ATELIER_NAME] — 纸品印刷工坊名称（默认值：「北境纸艺工坊」）。虚构的传统活版印刷文具屋名称
- [RECIPIENT_NAME] — 贺卡收信人（默认值：「林晚晴」）。以烫金书法题写的收信人称呼
- [SENDER_NAME] — 贺卡寄信人（默认值：「顾沉舟」）。节日信笺末尾的落款署名
- [VOUCHER_TITLE] — 隐藏私密礼券名称（默认值：「冬日山居木屋周末逃离计划」）。翻转贺卡背面揭示的专属私人礼遇
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/wax-seal-christmas-letterpress-card（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你替换了变量值，请按相同的长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），并按区块建立键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/wax-seal-christmas-letterpress-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
