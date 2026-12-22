> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 阳光陶艺拉坯工坊

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
构建一座充满阳光与杂志静谧质感的 **Three.js 3D 交互式陶艺拉坯与窑变施釉工坊**（「[STUDIO_NAME]」），为 [RECIPIENT_NAME] 亲手拉坯定制一枚底款印有「[MAKER_MARK]」的专属器物，并附典藏卡寄语「[VESSEL_NOTE]」。整体采用暖阳石膏墙、湿润赤陶原泥、斑点燕麦釉与窑炭深棕配色（`#F4EFE7` 暖阳石膏工坊底色、`#EAE1D3` 亚麻工作台抽屉、`#2B2520` 窑炭墨色、`#B8613E` 湿润赤陶泥、`#4D7B6A` 冰裂青瓷釉、`#9E2F2B` 铜红郎窑釉、`#D49B4B` 暖琥珀窑火辉光），由 24 个以上模块化 TypeScript 文件工程化构建：（1）**阳光陶艺工作室与实时旋转 3D 陶泥车削器型**——斜射日光窗影洒落在温润石膏墙面，木质置物架陈列极简素坯剪影，厚重旋转拉丝金属拉坯转盘托举高精度实时可塑形 3D `LatheGeometry` 器皿（包含内壁、圆润口沿、外壁指压拉坯纹路与圈足！）；（2）**丝滑直觉式指针/触控拉坯塑形**——直接在旋转的 3D 陶泥器身上拖拽，即可向内轻推（收窄瓶颈/束腰）、向外拉展（丰满器腹/敞口）或纵向提拉（拉高器身！），依托高斯平滑纵向样条权重，令每一次手势都能塑出自然优雅、博物馆级的器物轮廓（杜绝尖刺畸变！），并配 `指压宽度`、`修坯刮板`、`撤销`、`转盘转速` 与 5 款大师经典器型预设（`茶碗`、`双耳细颈瓶`、`长颈水瓶`、`直棱花盆`、`宽口浅盘`）；（3）**入窑烧制转场与 6 款真实窑变工作室釉色**——在 **`湿泥拉坯`** 模式与 **`入窑烧制与釉色赏鉴`** 模式间无缝切换（温暖琥珀窑光掠过器身，将生陶转化为莹润玻化炻器，支持 6 款程序化 Canvas2D 真实窑变釉：`冰裂青瓷`、`铁锈天目`、`斑点燕麦`、`钴蓝草木灰`、`铜红郎窑` 与 `哑光素陶`，每款皆具逼真的口沿流釉渐变与清漆釉面光泽！）；（4）**定制圈足陶印底款与共鸣叩瓷音效**——翻转查看器底压印的 `[MAKER_MARK]` 与 `赠予 [RECIPIENT_NAME]` 铭文，轻叩烧成器物即可聆听**随器皿容积动态变化的真实 Web Audio 炻器清越叩击音**，拉坯时还伴有舒缓的转盘电机低鸣与湿泥水浆摩擦声！以及（5）**可分享专属器物 `#gift=` 链接（完整保留精确塑形轮廓与釉色！！）、2 倍高清工坊器物肖像 PNG 与 360° 旋转展台 `.webm` 导出**！

- 目标受众：设计师、手作工艺爱好者、触感交互玩具玩家以及热爱暖阳工作室美学与亲手造物的礼赠人群。
- 核心目标：传递用光标亲手塑形旋转湿泥的深层疗愈愉悦，见证器物出窑绽放温润窑变釉光，并将独一无二的器型赠予挚友。
- 语气风格：暖阳手作宁静美学：温润日光石膏墙、湿润炻器陶泥触感、莹润窑变釉彩、柔和转盘低鸣与历久弥新的匠艺精神。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 24 个以上模块化 TypeScript 文件，分布于 src/pottery/（vesselProfile.ts 32 控制点平滑样条轮廓，含高斯塑形算法、壁厚控制、5 套经典器型预设与紧凑 URL 序列化；clayLatheBuilder.ts 实时 3D 车削器皿网格，带外壁拉坯旋纹、圆润口沿、内腔中空与底款压印 Canvas 贴图；reactiveGlazes.ts 生泥与 6 款真实窑变釉的程序化 Canvas2D 纹理与清漆材质，含口沿流釉与冰裂开片贴图；sunlitStudioStage.ts 暖阳窗影石膏墙、木架素坯陈列、拉丝铝拉坯转盘与窑火辉光光源；potteryEngine.ts Three.js 主控引擎，限制 pixelRatio <= 1.5，智能切换拖拽塑形与轨道查看、窑烧流光动画及 360° 赏鉴机位）、src/audio/（potteryAudio.ts Web Audio 低沉转盘电机声、随拖动速度响应的湿泥滑润摩擦声、暖窑烘鸣与按器皿容积调谐的瓷器叩击清音 + MediaStreamDestination）、src/store/（potteryStore.ts 集成 #gift= 精确轮廓与釉色编解码）、src/exporters/（exportVessel.ts 360° 旋转展台 WebM + 2x 工坊器物肖像 PNG）与 src/components/（AtelierHeader.tsx、WheelViewport.tsx、SculptAndGlazeRail.tsx、StampGiftDrawer.tsx、ExportModal.tsx）。
  - 打开页面即置身暖阳漫洒的陶艺工坊，转盘上正优雅旋转着一只「双耳细颈瓶」，可直接用光标拖拽塑形（附清晰的「拖拽陶泥塑形 · 入窑施釉烧制」提示与 6 款釉色即时预览）。
  - 当 WebGL2 不可用时提供丰富的交互式 Canvas2D 拉坯轮廓塑形回退方案；全程零控制台报错、零日历年份且不使用任何 <a href='./'> 链接。

## 变量
- [STUDIO_NAME] — 陶艺工坊名称（默认：「窑光陶社」）。虚构阳光陶艺工作室名称
- [RECIPIENT_NAME] — 礼卡收礼人（默认：「克拉拉」）。印于器物礼卡与器底落款上的收礼人姓名
- [MAKER_MARK] — 圈足陶艺底款（默认：「A. KOVA · 制陶」）。压印于陶瓷器皿底部的匠人印记
- [VESSEL_NOTE] — 典藏卡片寄语（默认：「于拉坯盘上亲手成形，经窑火施釉，专为你居所而生。」）。印制在 2x 工坊器物肖像卡上的寄语
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-sunlit-ceramic-pottery-wheel-lab 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-sunlit-ceramic-pottery-wheel-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
