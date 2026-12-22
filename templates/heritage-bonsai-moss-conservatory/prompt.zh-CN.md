> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 传承盆景与苔藓温室

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与规范保持不变。

## 简介
为位于 [CONSERVATORY_REGION] 的虚构桧木温室苗圃与活苔艺廊 [BRAND] 打造的静谧建筑感盆景温室旗舰网站。首屏步入一座雾光弥漫的温室，一株历经岁月雕琢的日本黑松植于无釉深色常滑烧陶盆之中，静置于现浇清水混凝土台面之上（./images/hero-black-pine-bonsai.webp），左侧留出宁静的浅色石灰泥墙负空间，托起 Cormorant Garamond 展示字体、标本培育遥测读数，以及直通「交互式四季养护规划器」与「标本档案抽屉」的核心入口。整站顺畅流转于：标志性的「交互式四季微气候与盆景养护规划器」（选择树种——日本黑松 / 桧柏 / 日本山红枫 / 真柏，选择摆放气候——温带户外庭院 / 明亮高山露台 / 遮蔽式越冬冷床，选择火山基质——纯烧结赤玉土 / 赤玉土+轻石排水配土 / 酸性鹿沼土配方，实时绘制 SVG 四季活力、浇水与修剪节律图谱，涵盖春/夏/秋/冬的每日日照时长目标、翻盆周期以及标本收藏或季节寄养费用，并可一键存入持久化至 localStorage 的滑入式标本档案抽屉）、三组「传承标本画廊」（雪松长凳常青盆景列阵、逆光透影秋日山红枫、老黑松盘根与天鹅绒绿苔微距）、「整姿工具与苔藓庭院养护规程」（./images/bonsai-shears-akadama-bench.webp 与 ./images/moss-courtyard-alcove.webp），以及「私密温室观展与越冬寄养预约区」。

- 目标受众：建筑感盆景苗圃、植物温室馆、日式庭院设计工坊与活体植物雕塑藏家。
- 核心目标：传递跨越数十载的园艺耐心、常滑陶器之美与严谨的四季照护之道，将藏家转化为私密温室观展预约、标本收藏与越冬寄养客户。
- 语气风格：静谧、建筑感、园艺精准、雾光氤氲——京都桧木亭阁与缓速草木修行的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、4 种传承树种及其四季浇水/日照/修剪数组、3 种微气候摆放环境、3 种火山植料基质、3 株精选标本（含冠幅 cm 与常滑烧盆器规格）以及 4 个四季培育阶段统一存放在 src/content.ts 中。
  - 将全部 6 张生成的摄影图下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 盆景温室名称（默认：「苔与桧」）。虚构的建筑感盆景与苔藓温室名称
- [CONSERVATORY_REGION] — 温室所在区域（默认：「京都与班布里奇岛」）。虚构的温带植物温室所在地
- [HERO_HEADLINE] — 首屏标题（默认：「山间古松，随四时风石缓缓成境。」）。7-10 字静谧建筑感盆景标题
- [SPECIMEN_BASE] — 标本收藏起步价（默认：「$1,850」）。精选成熟盆景标本收藏起步价格
- [CONSERVATORY_EMAIL] — 温室预约邮箱（默认：「bench@kokehinoki.example」）。虚构的盆景温室邮箱
- [CREDIT] — 在页脚保留一处小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/heritage-bonsai-moss-conservatory（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。若你使用了不同的变量值，请同步重写所有标题、段落、标签与配图描述，并保持同等篇幅、语气与结构；布局、配色、字体与动效须严格遵循下文规范。
将全部文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键值组织，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/heritage-bonsai-moss-conservatory?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
