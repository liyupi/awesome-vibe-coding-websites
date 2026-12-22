> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 京都匠心和菓子礼盒 App

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
打造一款静谧且极具触感的 **京都匠心和菓子精品移动 App 与 3D 漆器礼盒工坊**（`[ATELIER_NAME]`），为来自 `[SENDER]` 赠予 `[RECIPIENT]` 的四季礼盒题写祝语 `[BLESSING]`。日光侘寂配色：温润本色和纸（`#F5EFE4`）、浅淡桧木柏（`#E7DAC3`）、深邃炭黑大漆（`#1E1A18`）、宇治抹茶苔绿（`#4B6E47`）、山茶朱红（`#B83B35`）与浅柚金箔（`#D9A84E`）。采用 24+ 模块化 TypeScript 文件架构：（1）**桌面双栏展台 + 原生感移动端掌上精品店**——在 1440px 桌面端，左侧（约 56%）呈现沐浴在日光障子窗影下、静置在浅色桧木柜台上的**交互式 Three.js 3D 桧木大漆和菓子礼盒**，右侧（约 44%）搭配精致的 **390px 原生质感精品移动终端**（3 个清爽标签页：`选果`、`包袱`、`礼笺`）；在 390px 移动端则直接清爽呈现全屏原生 App，上方集成紧凑的交互式 3D 礼盒视窗！（2）**6 款程序化精雕 3D 季节和菓子**——从精选和菓子名录中挑选填满漆盒 6 个内衬方格（`雪兔上生菓子`、`红山茶练切`、`宇治抹茶金团`、`柚花大福`、`梅珀羊羹`、`金箔栗子蒸菓子`），每款均由独特程序化 Three.js 几何体精雕而成（立体花瓣纹路、哑光糯米粉表层、半透寒天琼脂质感、细碎金箔点缀），入盒时伴随富有弹性的轻盈跃入动效与一声清越的筝弦拨音！（3）**动态真丝风吕敷包袱与水引绳结**——在 `包袱` 标签页中挑选 4 款提花真丝风吕敷纹样（`靛蓝麻叶纹`、`山茶朱红`、`抹茶苔绿`、`暖柿秋色`）与金/朱红水引绳结，轻点 `包裹礼盒` 即可观赏 3D 丝绸四角柔顺折叠包裹礼盒并系上仪式感蝴蝶结（亦可解开细赏盒内和菓子！）；（4）**竖排和纸专属祝语笺（`#gift=`）、轻柔古筝与和纸折声 Web Audio、2x 礼盒画册 PNG 与包袱过程影片 `.webm` 导出**。

- 目标受众：移动端 UI 设计师、高端零售/食品品牌、礼盒定制赠礼者，以及钟爱精致日式手作美学的人群。
- 目标：将五星级移动电商的细腻交互触感，与京都手作和菓子挑拣、包袱的静谧仪式之美融为一体。
- 语气与调性：静谧京都侘寂奢华——日光温润和纸、浅淡桧木杉香、深邃大漆对比与从容克制的编辑排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './'、build: { sourcemap: false }，并将 three 单独拆分为 manualChunk。
  - 在 src/main.tsx 中本地打包 OFL 字体 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 跨 24+ TypeScript 模块构建工程：src/wagashi/（scene.ts、boxGeometry.ts、wagashiMeshes.ts 6 款程序化精雕和菓子、furoshikiWrap.ts 动态折叠丝绸包袱与水引结、catalog.ts、proceduralTextures.ts）、src/audio/（kyotoAudio.ts 轻柔筝拨、木盒轻叩与和纸沙沙声 + MediaStreamDestination）、src/store/（wagashiStore.ts 含 #gift= 编解码）、src/exporters/（exportGiftFolio.ts 2x PNG + 包袱 WebM）以及 src/components/（AtelierHeader.tsx、MobileBoutiqueApp.tsx、CurateTab.tsx、WrapTab.tsx、GiftCardTab.tsx、ExportModal.tsx）。
  - 初始打开即呈现日光和纸奢华氛围：左侧为敞开的 6 格大漆礼盒（盛满精雕冬日和菓子），右侧精致移动终端默认停留在「选果」标签页。
  - 始终以标准方式干净初始化 Three.js WebGLRenderer（绝不因 failIfMajorPerformanceCaveat 或软件渲染器检测而拒绝 WebGL2）；将 pixelRatio 上限设为 Math.min(window.devicePixelRatio, 1.5)。

## 变量
- [ATELIER_NAME] — 京都菓子工坊名称（默认：“京都果芳”）。和菓子品牌徽记
- [RECIPIENT] — 礼盒收件人（默认：“美依”）。题写于和纸熨斗礼笺上
- [SENDER] — 赠礼人署名（默认：“健二”）。落款于祝语下方
- [BLESSING] — 四季祝语（默认：“愿冬日静谧甘甜，为案头添一抹暖意。”）。印于礼笺上的祝福语
- [CREDIT] — 在页脚保留一个精巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/artisan-kyoto-wagashi-gift-box-app（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与配图。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，以便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisan-kyoto-wagashi-gift-box-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
