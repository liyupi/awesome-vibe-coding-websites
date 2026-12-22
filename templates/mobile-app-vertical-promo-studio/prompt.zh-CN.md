> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动应用竖屏宣传片工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [STUDIO_NAME] 打造一座极度精致、以转化为导向的移动应用竖屏宣传片工作室，预载虚构旗舰应用「[APP_NAME]」（「[APP_TAGLINE]」、「[FORMAT_SPEC]」）。整体采用利落的北欧创意制作工具风格（`#0F1117` 沉稳深色工作室外壳搭配温润磨砂玻璃检视面板，正中呈现澄澈鲜活的竖屏与宽屏宣传片画布）：（1）**5 套完整程序化移动应用展示套件（零外部图片！）**——`曜石支付`（现代多币种财富与卡片应用，内置动态余额环、实时消费走势微折线、金属虚拟卡与快捷转账胶囊）、`律动训练`（AI 体能训练与恢复环教练，含心率曲线与训练卡片）、`云图行程`（极简登机牌、登机口时间轴与实时地图图钉卡片）、`回声笔记`（语音转纪要工作区，含动态音频柱与结构化待办清单）以及 `森境家居`（智能环境温控旋钮与灯光场景磁贴）——每一块应用界面都以 2x DPI 锐利实时渲染于逼真的倒角钛金属手机机身内，配有灵动岛胶囊、柔和真实棚拍投影与细腻动态屏幕反光；（2）**6 幕动态编排商业广告场景（00:00 → 00:15）**——`场景 1：首屏 3D 倾斜登场`、`场景 2：三机扇形展开堆叠`、`场景 3：悬浮实时通知弹出`（磨砂玻璃通知横幅以弹簧回弹效果从边框跃出）、`场景 4：1.8x 核心功能聚焦放大`（特写放大交互式仪表板卡片）、`场景 5：对角线浅色至深色主题扫光切换`，以及 `场景 6：品牌标识与下载行动号召收尾`；（3）**实时品牌、硬件与场景编辑器**——支持即时修改应用名称、分幕标题、副标题、主强调色相、机身材质（`原色钛金属`、`曜石哑黑`、`阿尔卑斯铜`、`陶瓷银`）、影棚背景（`柔和日光渐变`、`曜石网格`、`暖调编辑沙色`、`钴蓝辉光`），以及重排或开关各场景；（4）**一键 `9:16 竖屏短片` ↔ `16:9 宽屏展示` 智能重排**——自动重新编排机身缩放比例、多机展开弧度与动态字体排版，兼顾竖屏信息流广告与横屏发布页；（5）**富有触感的 Web Audio 宣传片音效设计**——干脆利落的转场扫风声、玻璃通知弹出清脆提示音、克制低音节拍律动以及明亮收尾和弦（附静音开关）；（6）**真实离线导出**——支持原生 `MediaRecorder` `.webm` 宣传片导出（含同步音轨）、2x 高清应用商店主图帧 `.png` 导出及 JSON 工程文件导出。

- 目标受众：独立移动应用创始人、产品营销人员、UI/UX 设计师与创意代理机构。
- 核心目标：让访客直观体验将移动应用概念迅速转化为工作室级 9:16 或 16:9 发布宣传片的流畅流程，并导出真实可用的 WebM 文件。
- 整体调性：高转化旗舰产品营销质感：闪耀的硬件工艺、锐利的动态 UI 界面、充满活力的现代动感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/plus-jakarta-sans (500, 600, 700, 800)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 14 个以上模块化 TypeScript 文件，分布于 src/promo/（phoneDevice.ts 照片级 Canvas2D 钛金属智能手机机身，带动态边框高光、反射与投影；appScreens.ts 5 套风格迥异的高 DPI 实时动态程序化移动端 UI 渲染器；scenes.ts 6 幕编排镜头/多机展开/悬浮通知/深色扫光场景引擎；promoDirector.ts 60fps 时间轴与 9:16/16:9 自适应合成器）、src/audio/（promoAudio.ts 含 MediaStreamDestination 的 Web Audio 扫风、玻璃弹音与低音律动合成器）、src/presets/（appKits.ts 5 套完整原创应用套件）、src/exporters/（webmExporter.ts）及 src/components/（TopBar.tsx、PromoStage.tsx、SceneList.tsx、AppInspector.tsx、PromoTimeline.tsx、ExportModal.tsx）。
  - 首次打开即预设停帧在场景 3 / 场景 2 精彩高光帧（例如 t=4.8s 的利落 16:9 展示或居中锐利构图的 9:16 竖屏），呈现倾斜钛金属机身 + 扇形副卡 + 半透明悬浮通知胶囊 + 犀利动态大标题，让首屏瞬间具备真实商业大片质感！
  - 在 Playwright 中针对 1440x900、1920x1080 与 390x844 移动端全面验证全部 5 套应用套件、6 个场景、4 种机身材质、9:16 ↔ 16:9 切换、标题内联编辑、播放/拖拽控制条以及导出弹窗。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：「映帧工坊」）。虚构的移动宣传片工作室名称
- [APP_NAME] — 默认展示应用名称（默认：「曜石支付」）。虚构的移动应用名称
- [APP_TAGLINE] — 默认应用口号（默认：「轻松掌控多币种资金管理」）。简短的应用核心价值主张
- [FORMAT_SPEC] — 支持的视频格式规格（默认：「9:16 竖屏短片 · 16:9 横屏预告」）。画幅比例规格标签
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/mobile-app-vertical-promo-studio 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持原规范。
将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-app-vertical-promo-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
