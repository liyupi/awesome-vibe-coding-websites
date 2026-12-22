> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 圣诞立体纸艺剧场

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持原样。

## 简介
由 [STUDIO_NAME] 打造的一座传世级维多利亚剪纸立体圣诞纸艺剧场与可寄赠礼遇工坊，开篇即呈现已完整展开、沐浴温暖金色背光的立体纸雕舞台，专为 [RECIPIENT_NAME] 题献、寄赠人署名为 [SENDER_NAME]，并冠以烫金剧目名「[GIFT_HEADLINE]」。整体风格宛如置身红木与天鹅绒书桌上的博物馆级光影纸雕灯箱（`#171110` 书房红木桌面、`#FBF6EC` 毛边纯棉特种卡纸、`#A6262F` 威尼斯绯红丝带、`#1E4638` 深松针绿、`#D4A853` 热压烫金箔、温暖 `#FFB85C` 后台灯箱辉光），采用多模块 WebGL/Three.js + Canvas2D 立体折叠引擎精心构建：（1）**5 个可翻阅的剪纸立体篇章**（`01 · 覆雪松林拱门`、`02 · 提灯阿尔卑斯山村`、`03 · 炉畔玩具匠壁炉`、`04 · 午夜雪橇与星图夜空`、`05 · 烫金铭文献词`），每一幕均由 **7 层精密纵深排布的镂空剪纸轮廓**构成，装设于具备物理动画的 V 形折叠铰链之上，可通过 `0° → 180°` 折叠滑杆或优雅的翻章编排真实立起，并呈现实时定向投射纸影、程序化纯棉纤维法线/凹凸贴图，以及暖琥珀色镂空透光窗格；（2）**丝滑视差与可点击故事彩蛋**——顺滑阻尼指针/拖拽轨道视差，让观者得以透过层层纸拱向舞台深处探看；带深度排序的飘雪粒子穿梭于剪纸松树前后；每幕内置 3 处可点击交互故事彩蛋（烟囱猫头鹰振翅、闪烁北极星铃音、雪橇银铃迸发、壁炉火星升腾、秘密情书丝带）；（3）**程序化 Web Audio 纸张翻折拟音与钢片琴音景**——切换篇章时响起清脆逼真的纸页折痕翻动拟音，搭配 4 首原创冬日旋律的温润钢片琴八音盒琶音、可调节壁炉/冬风氛围滑杆，以及静音安全手势解锁；（4）**礼遇定制工坊与收礼人拆封模式**——可在*剧场舞台*（纯净全幅观赏体验）与*礼遇定制*抽屉间自由切换，编辑收礼人、寄礼人、主标题、3 行冬日献词、背光暖度、飘雪密度，以及 4 款典藏纸艺版本（`传世象牙与绯红`、`普鲁士午夜与鎏金`、`北欧松林与白桦`、`香槟初霜`），并将整座定制剧场无后端编码进可分享的 **`#gift=` URL**（通过该链接打开时自动进入带丝带轻启开场动画的「收礼人拆封模式」！）；（5）**真正的离线纪念品导出**——基于 **`MediaRecorder` 录制 60fps 立体纸艺动态贺卡 `.webm`**（同步合成钢片琴原声）、导出 **2x 高 DPI 可打印烫金贺卡 `.png`**（含金箔画框与献词），并支持 JSON 礼遇配置备份。

- 目标受众：热爱设计美学的伴侣、家庭、创意工作者与独立品牌，希望寄出一份富有实体纸雕触感、令人难忘的交互式圣诞珍藏，而非千篇一律的平面电子贺卡。
- 核心目标：让访问者在浏览器中真切感受手捧一座发光手工维多利亚立体纸艺剧场的惊叹瞬间，30 秒内完成专属定制，并将其作为饱含心意的节日厚礼分享给珍视之人。
- 整体基调：温暖诗意、触感细腻的博物馆手作工艺：棉纸纤维、烫金衬线字体、暖琥珀灯笼光晕与清澈钢片琴铃音。

## 技术栈
- 前端框架：Vite 5 + React 18 + TypeScript
- 样式方案：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建产物：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 单独拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/cormorant-garamond（500、600、700、600-italic）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 架构 18 个以上模块化 TypeScript 文件，分布于 src/engine/（paperTextures.ts 程序化纯棉纤维、毛边 Alpha 蒙版与烫金镜面 Canvas 贴图；chapterSilhouettes.ts 覆盖全部 5 个篇章 x 7 层纵深的高精度程序化 SVG/Path2D 模切剪纸轮廓生成器，包含层叠松枝、镂空透光窗格山村屋顶、维多利亚壁炉座钟与圣诞袜、驯鹿雪橇剪影、星图花丝与植物花环；popupStage.ts 基于 Three.js 的带铰链纸面几何、定向投影光源、后台暖琥珀体积光面、分层雪花粒子、射线拾取可点击故事彩蛋与平滑相机视差；paperAudio.ts 程序化 Web Audio 钢片琴八音盒、清脆纸页翻折噪声包络、雪橇银铃与 MediaStreamDestination 音频捕获；filmExporter.ts 真实 60fps WebM 视频与 2x 可打印贺卡 PNG 导出器）、src/presets/（chapters.ts、paperEditions.ts）、src/store/（theaterStore.ts 负责 `#gift=` URL base64url 编解码与 localStorage 持久化）以及 src/components/（TopHeader.tsx、TheaterCanvas.tsx、ChapterRail.tsx、GiftCustomizerDrawer.tsx、DedicationOverlay.tsx、ShareExportModal.tsx）。
  - 首次打开即直接落于已 100% 展开的第 02 幕（「提灯阿尔卑斯山村」），呈现暖光透窗的阿尔卑斯木屋、奶油白/绯红/深松绿层叠剪纸拱门、烫金「[GIFT_HEADLINE]」剧目横幅，以及穿过暖琥珀光束轻盈飘落的雪花，确保桌面端与移动端首屏视觉一见倾心。
  - 当 WebGL2 不可用时提供优雅的 Canvas2D 视差降级渲染，严格保证零控制台报错、零公历年份、零 `<a href='./'>` 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证：全部 5 幕切换、折叠滑杆拖动、纸艺版本切换、故事彩蛋点击、`#gift=` 礼遇链接生成及导出弹窗流程。

## 变量
- [STUDIO_NAME] — 纸艺剧场工坊名称（默认值：「纸艺剧场工坊」）。虚构的纸品文具工坊品牌
- [RECIPIENT_NAME] — 礼遇收件人姓名（默认值：「苏清禾」）。接收这座圣诞立体纸艺剧场的珍视之人
- [SENDER_NAME] — 礼遇寄赠人姓名（默认值：「陆明远与梅」）。这份节日礼物的署名寄赠者
- [GIFT_HEADLINE] — 立体剧场剧目标题（默认值：「冬夜珍藏记」）。镌刻于剧场台口拱门上的烫金标题
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/christmas-pop-up-paper-theater（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你替换了变量值，请按相同的长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），并按区块建立键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/christmas-pop-up-paper-theater?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
