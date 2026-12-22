> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 圣诞火车站大厅

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一座气势恢宏、充满建筑纪念碑美感的 **Three.js 3D 学院派（Beaux-Arts）圣诞火车站大厅与机械翻牌信息板工作室**（“[STATION_NAME]”），驱动巨型出发信息板翻动呈现来自 [SENDER_NAME] 的祝福“[BOARD_GREETING]”（`[DEST_LABEL]`）。色彩体系捕捉阳光洒照的暖石灰岩、穹顶星空青金与熠熠铁路黄铜质感（`#14110E` 暖调建筑黑曜石、`#221C16` 黄铜饰边车站 HUD、`#DEC9A4` 暖色波蒂奇诺石灰岩与日光大理石、`#194D54` 穹顶天文星图青、`#E8BD5B` 四面黄铜大钟与金色星座星辰、`#A61E2B` 阳台松枝花环缎带与登车 CTA、`#FFF3D6` 冬日体积丁达尔光束），架构 24+ 模块化 TypeScript 文件：(1) **宏伟 Beaux-Arts 车站大厅建筑与体积光束**——高耸拱形筒状穹顶绘以程序化 Canvas2D 青金天文星图，3 扇巨型拱形高窗倾泻下斜照半透明金色**体积日光光束**，光柱中悬浮着沐浴阳光的微尘并映照于反光大理石地面；石灰岩栏杆阳台垂挂点亮的松枝花环与深红丝绒蝴蝶结，大厅耸立巨型流光圣诞云杉，背光旅客剪影悠然穿行；(2) **标志性四面黄铜中央大钟与实时咔嗒翻动的机械翻牌出发信息板**——圆形黄铜大理石问询台顶部矗立着经典的四面乳白玻璃发光黄铜大钟；更有宽幅锐利的 **3D 机械翻牌出发信息板**（通过高分辨率翻页动态 Canvas2D 贴图实时渲染），展示 5 条风景如画的冬日快车线路，每当点击“翻转祝福信息板！”或编辑 `[BOARD_GREETING]` / `[DEST_LABEL]` 时，第一行字母逐格翻转，并与令人上瘾的程序化 **Web Audio 机械翻牌咔嗒咔嗒声** 1:1 精准同步；(3) **4 组建筑级机位与 3 种大厅光影氛围**——支持“宏伟候车大厅全景”、“翻牌信息板微距”、“四面黄铜大钟环绕”与“阳台日光光束远眺”；一键切换“金色晨光”（默认日光微尘光束！）、“蓝调黄昏”与“午夜星辉”；(4) **温暖大厅混响、机械翻牌脆响、车站钟声与大厅三角钢琴音频**；(5) **可分享 `#gift=` 车站抵达链接（打开瞬间自动翻牌呈现祝福！）、2x 复古烫金登车纪念票 PNG 与 20 秒大厅 `.webm` 影像导出**！

- 受众：建筑美学爱好者、旅行者、复古情怀收藏家及送礼者，期待一幕宏阔而极具辨识度的节日归乡场景。
- 目标：传递令人屏息的建筑空间尺度——冬日晨光斜照在四面黄铜大钟与巨型圣诞树上，随后伴随清脆机械咔嗒声，翻牌信息板逐字翻出挚爱之人的名字。
- 调性：宏伟 Beaux-Arts 永恒格调：日光暖洞石、青金星空穹顶、闪耀铁路黄铜、清脆机械翻牌声与动人归乡情怀。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集的 @fontsource/cormorant-garamond (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 架构 24+ 模块化 TypeScript 文件，分布于 src/station/（concourseArch.ts Beaux-Arts 石灰岩墙体、拱形高窗、青金星空穹顶贴图、点亮松枝花环阳台与反光大理石地面；sunbeamsAndTree.ts 斜照体积日光光束、悬浮日光微尘、巨型点亮圣诞云杉与漫步旅客剪影；brassCentralClock.ts 圆形大理石问询台与闪耀四面乳白玻璃发光黄铜钟；splitFlapBoard.ts 真实的逐字符动态翻牌画布渲染器，支持 6 行显示及实时编辑 `[BOARD_GREETING]` 与 `[DEST_LABEL]`；stationEngine.ts Three.js 主控制器，含 pixelRatio <= 1.5、OrbitControls、4 组机位与 20 秒自动导演运镜）、src/audio/（stationAudio.ts Web Audio 高速翻牌咔嗒拟音、回荡的黄铜车站报时钟、柔和大厅混响三角钢琴与细腻空间氛围音 + MediaStreamDestination）、src/store/（stationStore.ts 含 #gift= 编解码）、src/exporters/（exportStation.ts 20 秒大厅影像 WebM + 2x 复古登车票 PNG）以及 src/components/（StationHeader.tsx、ConcourseViewport.tsx、ConcourseDock.tsx、BoardCustomizerDrawer.tsx、ExportModal.tsx）。
  - 打开即默认以“金色晨光”氛围下的“宏伟候车大厅全景”视角构图，完整呈现阳光洒照的星空穹顶大厅、四面黄铜大钟、巨型点亮云杉以及清晰发光的机械翻牌信息板。
  - 当 WebGL2 不可用时提供精美的 Beaux-Arts 火车站插画与可用翻牌 Canvas2D 降级方案，确保零控制台报错、零日历年份、零 <a href='./'> 链接。

## 变量
- [STATION_NAME] — 宏伟总站名称（默认：“冬日中央总站”）。虚构的 Beaux-Arts 铁路候车大厅
- [BOARD_GREETING] — 翻牌板主祝福语（默认：“圣诞快乐 林星辰”）。翻动显示于机械翻牌板第一行的大写祝福信息
- [SENDER_NAME] — 登车纪念票署名（默认：“苏晚 & 陈屿”）。印签于节日纪念登车票上的寄语人
- [DEST_LABEL] — 快车路线副标题（默认：“北极星快车 · 25 号站台”）。显示于第二行及登车票上的副标题
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-christmas-train-station-grand-hall 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-christmas-train-station-grand-hall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
