> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 巴黎甜品店节日橱窗

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
打造一座令人陶醉的博物馆级 **3D 巴黎甜品店节日橱窗与定制礼盒工坊**（`[PATISSERIE_NAME]`），承载来自 `[SENDER]` 赠予 `[RECIPIENT]` 的节日祝福 `[GREETING]`。配色体系：深邃圣日耳曼祖母绿松木护墙板（`#0F2922`）、温柔巴黎暮色深蓝（`#0B1220`）、温润香槟金箔（`#DFB466`）、象牙白大理石展台（`#F4ECE0`）、浓郁甘纳许深棕（`#2D1B14`）以及覆盆子深红丝绒缎带（`#A92638`）。采用 24+ 模块化 TypeScript 文件架构：（1）**全视口 Three.js 3D 鎏金节日橱窗**——雕花凹槽壁柱、鎏金 `[PATISSERIE_NAME]` 门楣招牌、带细腻霜花暗角的斜切玻璃橱窗、卡拉拉大理石基座上精致呈放的 3D 巧克力树干蛋糕 Bûche de Noël（树皮肌理、蛋白霜蘑菇、轻撒糖霜、冬青枝叶）、缓缓自转的分层粉彩马卡龙金字塔（开心果、玫瑰、香槟、可可、莓果、柠檬）、拉丝焦糖泡芙塔 Croquembouche、微型黄铜发条旋转木马、散发摇曳烛晕的暖光壁灯，以及窗外 800 片轻盈飘落的冬雪；（2）**4 组电影级机位与 3 种氛围光影**（`橱窗全景`、`树干蛋糕微距`、`马卡龙塔尖`、`雪夜街景`；`暮光流金`、`午夜飞雪`、`烛光之夜`），配备阻尼平滑镜头切换与 OrbitControls 轨道交互；（3）**交互式 6 枚缎带礼盒定制器**——精致侧滑抽屉让访客自选 6 款节日甜点装入缎面礼盒，挑选缎带色彩（绯红丝绒 / 松绿真丝 / 香槟鎏金）与火漆印章，实时见证定制礼盒在中央大理石展台上熠熠生辉；（4）**程序化法式钢片琴与手风琴 Web Audio 配乐 + `#gift=` 可分享链接 + 2x 纪念明信片 PNG 与 20 秒橱窗影片 `.webm` 导出**。

- 目标受众：节日赠礼者、创意工作室、精品酒店与烘焙甜品品牌，以及 3D 网页设计爱好者。
- 目标：捕捉冬夜飘雪时，贴近巴黎街头温暖发亮的甜品店橱窗那一刻满怀憧憬的童话悸动。
- 语气与调性：温润的巴黎百年奢华工艺——鎏金祖母绿木作、烛光映照下的法式甜点匠心、富有触感的丝绒缎带细节与宁静优雅的排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './'、build: { sourcemap: false }，并将 three 单独拆分为 manualChunk。
  - 在 src/main.tsx 中本地打包 OFL 字体 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 跨 24+ TypeScript 模块构建工程：src/vitrine/（scene.ts、storefrontMesh.ts、bucheDeNoel.ts、macaronTower.ts、croquembouche.ts、giftBoxMesh.ts、snowfall.ts、proceduralMaterials.ts、cameras.ts）、src/audio/（parisianAudio.ts 程序化钢片琴/手风琴 + 铃音 + MediaStreamDestination）、src/store/（patisserieStore.ts 含 #gift= URL 编解码）、src/exporters/（exportPostcard.ts 2x PNG + 20s WebM）以及 src/components/（VitrineHeader.tsx、CameraMoodBar.tsx、GiftBoxDrawer.tsx、DedicationModal.tsx、ExportModal.tsx）。
  - 始终以标准方式干净初始化 Three.js WebGLRenderer（绝不因 failIfMajorPerformanceCaveat 或软件渲染器检测而拒绝 WebGL2）；将 pixelRatio 上限设为 Math.min(window.devicePixelRatio, 1.5)。

## 变量
- [PATISSERIE_NAME] — 甜品店名称（默认：“星光甜点屋”）。鎏金门楣招牌名
- [RECIPIENT] — 礼盒收件人（默认：“卡米尔”）。展示在鎏金缎带与贺卡上
- [SENDER] — 赠礼人署名（默认：“亨利”）。落款于节日祝语下方
- [GREETING] — 节日题辞祝语（默认：“愿圣日耳曼的暖灯与甜香，伴你度过最温柔的冬夜。”）。印于礼盒内贺卡的祝福语
- [CREDIT] — 在页脚保留一个精巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/3d-parisian-patisserie-holiday-window（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与配图。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，以便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-parisian-patisserie-holiday-window?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
