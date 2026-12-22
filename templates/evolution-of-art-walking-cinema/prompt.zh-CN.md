> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 艺术风格演变行走影院

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
打造一部令人过目难忘、具备病毒级传播力的**交互式艺术风格演变行走影院**（`[FILM_TITLE]`，副标题 `[SUBTITLE]`，导演 `[DIRECTOR]`）：画面中央一位肢体流畅舒展的旅人持续实时向前迈步，与此同时**行走人物本身与整座多层视差世界、乃至艺术绘画媒介都在无缝连续蜕变**，一路横跨人类文明与艺术史的 8 大经典纪元！配色体系：影院画廊黑曜石边框（`#0D0C0B`）、温润博物馆羊皮纸界面文字（`#F5EFE4`）、古董赭石金（`#D9A441`）、岩洞赤陶（`#B85334`）、浮世绘普鲁士蓝（`#1E436E`）与流光未来青（`#3EE2FF`）。架构 26+ 个模块化 TypeScript 文件：(1) **连续骨骼步态运动学与形态蜕变人物绑定** —— 真实的正/逆向运动学双腿 + 双臂 + 躯干/头部行走周期，具备自然骨盆起伏、肩部反向摆动、足底触地与飘逸衣袂物理；随着连续纪元进度 `t ∈ [0, 8)` 推进，旅人丝滑化身为 8 种纯正艺术时代形象与画风（手持长矛的炭笔洞窟猎人 → 亚麻短裙执杖的侧面古埃及书吏 → 宽袍大袖的水墨文士 → 垂褶披风的文艺复兴行者 → 头戴斗笠手提纸灯笼的浮世绘旅人 → 旋转厚涂笔触中的印象派风衣客 → 几何锐利的装饰艺术摩登人物 → 霓虹勾边且自带全息光环的赛博星际行者）；(2) **8 套手工雕琢的程序化艺术媒介世界渲染器 + 无缝跨纪元融合合成器** —— 为每个纪元打造专属程序化渲染器与丰富的多层视差景观（天空/背景幕、远景标志性遗迹或山峦、中景建筑或林木、前景行进路面、氛围粒子及真实画面媒介叠加层：摇曳火把光影下的岩石颗粒与洞窟野牛岩画；砂岩浮雕方砖与太阳圆盘；晕染渗化的生宣水墨远山与竹林；暖色调油画罩染下的托斯卡纳柏树与穹顶圣殿；风格化普鲁士蓝海浪与木版木纹；旋转飞舞的弧形厚涂油彩短笔触与星空漩涡；鎏金装饰艺术摩天楼光束与太阳射线；湿润反光的霓虹赛博高架桥与悬浮 3D 全息网格！）。相邻纪元之间通过划变/溶叠与色盘/笔触实时变形柔和过渡，让播放或拖拽都宛如一镜到底的传世动画长卷！；(3) **影院播控与交互式时间轴进度条** —— 打开即自动进入灵动鲜活的实时行走状态，落位在纪元 01→02 的高张力过渡处（或从「洞窟赭石」丝滑自动播起，配以考究的博物馆画幅边框与底部 8 纪元可点击章节轨，确保第一帧即呈现丰富触感岩画肌理 + 辨识度极高的行走身影 + 全部 8 个纪元里程碑！），并配备 `播放/暂停`、`步速（0.5x–2.0x）`、`笔触与纸纹质感`、`视差深度`、`自动循环`；(4) **跨纪元变形程序化 Web Audio 原声配乐 + `#gift=` 定制片头卡 + 2 倍超清剧照海报 PNG 与 20 秒 60fps 影院 `.webm` 导出**（一键将完整的 8 纪元精华旅程录制为可下载 `.webm` 影片！）。

- 目标受众：动态图形设计师、创意编程开发者、艺术爱好者、影像创作者，以及寻求惊艳视觉锚点的社交媒体内容作者。
- 核心目标：将风靡全网的艺术风格演变行走动画魔力 100% 搬进浏览器，做到实时运行、自由交互拖拽并可一键导出成片。
- 整体调性：标准收藏级艺术影院邂逅鲜活美术馆：丰厚的手工媒介肌理、克制的画幅比例、内敛的金与象牙白博物馆级控件。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 OFL 许可的 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 26+ 个 TypeScript 模块，分布在 src/cinema/（eras.ts 全部 8 大纪元的元数据与调色盘、walkerRig.ts 程序化骨骼步态与衣袂物理、surfaceTextures.ts 离屏程序化石面/莎草纸/宣纸/油画布/木版/网点纹理、eraCave.ts、eraEgypt.ts、eraInkWash.ts、eraRenaissance.ts、eraUkiyoe.ts、eraImpasto.ts、eraArtDeco.ts、eraFuture.ts、compositor.ts 双纪元无缝溶叠变形与笔触后处理）、src/audio/（evolutionAudio.ts 跨纪元变形 Web Audio 骨笛/竖琴/古琴/羽管键琴/弦乐/合成器 + 脚步质感 + MediaStreamDestination）、src/store/（cinemaStore.ts 含 #gift= 编解码）、src/exporters/（exportCinema.ts 2 倍画廊海报 PNG + 20 秒 60fps 8 纪元 WebM 影片录制器），以及 src/components/（CinemaHeader.tsx、EraTimelineDock.tsx、StyleControlsDrawer.tsx、TitleCardModal.tsx、ExportModal.tsx）。
  - 打开页面即以行走与蜕变中的高对比经典瞬间起场（例如落在纪元 05/06，或从纪元 01 暖色火光洞窟赭石野牛与利落行走猎人流畅自动播放，或更佳：从水墨丹青与星空厚涂之间的活跃跨媒介溶叠起场，确保第 1 帧就饱含博物馆级艺术细节，令静态缩略图也如获奖影展剧照般迷人！）。
  - 确保界面任何角落均无公历年份（仅使用纪元名称：「纪元 I · 洞窟赭石」至「纪元 VIII · 流光未来」），零控制台错误，零 <a href='./'> 链接。

## 变量
- [FILM_TITLE] — 影院影片标题（默认：「无尽漫步」）。展示于影院画框与导出的海报/成片上
- [SUBTITLE] — 策展副标题（默认：「一步不停，踏过人类文明的八重纪元。」）。片头卡与导出画版副标题
- [DIRECTOR] — 创作者署名（默认：「时序工坊」）。印于导出成片与 #gift= 献词卡
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/evolution-of-art-walking-cinema（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/evolution-of-art-walking-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
