> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 穆拉诺玻璃圣诞球实验室

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
打造一座如宝石般迷人的 **Three.js 3D 威尼斯穆拉诺玻璃圣诞挂饰雕塑与窑炉工坊**（「[FORNACE_NAME]」），由 [SENDER_NAME] 专属献给 [RECIPIENT_NAME]，附藏家铭言「[BAUBLE_MOTTO]」。整体呈现手工威尼斯玻璃艺廊质感（`#0A080C` 黑曜石丝绒展厅、`#18131B` 窑铜检查器面板、`#C61A36` 威尼斯红宝石玻璃、`#1D4ED8` 泻湖钴蓝玻璃棒、`#F4C860` 24K 金箔砂金石与棱纹黄铜挂冠、`#FF7A29` 炽热窑炉轮廓光、`#F7F3EA` 藏家证书象牙白），架构 24+ 个模块化 TypeScript 文件：（1）**实时参数化雕塑 3D 穆拉诺玻璃挂饰与定制着色器**——动态程序化 `LatheGeometry` / 参数化棱纹几何体，可在 5 种经典手工器型间平滑形变（`经典圆球`、`威尼斯棱纹洋葱球`、`泪滴宝顶`、`切面星芒`、`螺旋灯笼`），配实时 `螺旋扭纹`、`纵向棱槽` 与 `器身修长度` 滑块！采用自定义高分辨率程序化 Canvas2D 威尼斯 *filigrana* 拉丝玻璃棒贴图、24K 金属金箔砂金碎点、流光虹彩菲涅尔边缘着色器与真实物理高光反射，并精雕细琢刻有 `[RECIPIENT_NAME]` 的**复古棱纹黄铜挂冠**与垂坠绯红丝绸挂绳；（2）**双戏剧化影棚环境切换（`丝绒藏家礼盒` 与 `炽热威尼斯窑炉`）**——默认进入 `丝绒藏家礼盒`（奢华黑曜石丝绒展台、利落影棚柔光箱反射、柔和金色节日光斑与浮动星芒），或一键切换至 `炽热威尼斯窑炉`（炽烈熔炉拱门洒下琥珀火光边缘晕染，伴随吹管周围袅袅升腾的火烬微粒，边吹制边雕琢！！）；（3）**6 款纯正穆拉诺玻璃配方与轻敲发声水晶物理**——实时切换 `威尼斯红宝金`、`泻湖钴蓝`、`祖母绿砂金`、`香槟乳白`、`紫晶二向色` 与 `磨砂乳浊玻璃`；轻点/敲击 3D 玻璃球，它会沿丝绸挂绳轻盈摆荡，同时响起纯净的**随尺寸与器型动态演算的程序化 Web Audio 吹制水晶泛音铃声**！；（4）**威尼斯竖琴与窑炉声景**——可开关的轻柔威尼斯原声竖琴/钢片琴旋律，伴随温暖低沉的玻璃窑炉炉火噼啪声；以及（5）**可分享专属玻璃球 `#gift=` 链接、2x 丝绒藏家礼盒认证证书 PNG 与 360° 旋转展台 `.webm` 展演视频导出**！

- 目标受众：设计师、轻奢礼物选购者、玻璃艺术鉴赏家以及渴望惊艳 3D 材质与着色器作品的节日创作者。
- 目标：让访客沉醉于在 3D 空间中旋转一颗流光溢彩、缀满金箔的红宝或钴蓝穆拉诺玻璃球，实时扭转棱纹、轻敲聆听清越水晶共鸣，并将亲手吹制的杰作赠予挚爱。
- 语气风格：威尼斯手工奢华质感——宝石般通透玻璃、熔炉余温、24K 金箔星点、博物馆静谧氛围与触手可及的雕塑愉悦。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集的 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 24+ 个模块化 TypeScript 文件，分布于 src/murano/（baubleGeometry.ts 参数化 5 器型棱纹/扭转玻璃网格生成器 + 棱纹复古黄铜挂冠与丝绸挂绳；caneTextureGen.ts 程序化威尼斯 filigrana 螺旋玻璃棒、24K 砂金箔碎点与法线贴图画布生成器；glassShaderMaterial.ts 物理清漆涂层 + 虹彩二向色菲涅尔边缘高光 + 6 款穆拉诺玻璃配方动态混合；kilnAndGalleryStage.ts 可切换丝绒藏家展台与炽热威尼斯熔炉，含程序化影棚 PMREM 环境贴图、光斑与炉火余烬；muranoEngine.ts Three.js 主控引擎，限制 pixelRatio <= 1.5、支持 OrbitControls、射线点击轻敲摆动与水晶共鸣物理及平滑 360 度旋转展台镜头）、src/audio/（glassAudio.ts 基于物理模态启发的 Web Audio 水晶鸣响合成器，基频随挂饰器型/膨胀度变化 + 温暖窑炉声景与威尼斯竖琴泛音 + MediaStreamDestination）、src/store/（muranoStore.ts 含完整配方的 #gift= 编解码）、src/exporters/（exportMurano.ts 360 度旋转展台 WebM + 2x 藏家礼盒真品证书 PNG）以及 src/components/（AtelierHeader.tsx, GlassViewport.tsx, SculptorRail.tsx, GiftEngraverDrawer.tsx, ExportModal.tsx）。
  - 打开页面即呈现「丝绒藏家礼盒」场景，展出一颗流光溢彩的「威尼斯红宝金」棱纹洋葱形穆拉诺玻璃球，24K 金箔旋纹闪耀，柔光箱高光莹润，并附清晰的「轻敲听音 · 拖拽旋转」引导提示。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 玻璃球插画降级方案，保持零控制台报错、零具体日历年份与零 <a href='./'> 链接。
  - 在 Playwright 下全面验证 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 模式：切换全部 5 种器型形变、切换全部 6 种穆拉诺玻璃配方、在炽热窑炉与丝绒展厅间切换、点击挂饰触发摆动与清响、镌刻挂冠铭文并测试 #gift= 分享链接，同时验证 PNG/WebM 导出弹窗。

## 变量
- [FORNACE_NAME] — 威尼斯玻璃工坊名（默认值：「泻湖窑坊」）。虚构穆拉诺节日吹制玻璃工作室
- [RECIPIENT_NAME] — 挂冠镌刻受赠人（默认值：「艾琳娜」）。镌刻于棱纹黄铜挂冠与证书上
- [SENDER_NAME] — 藏家赠礼落款（默认值：「马可与索菲亚」）。签署于工艺认证证书上
- [BAUBLE_MOTTO] — 礼盒卡片寄语（默认值：「以威尼斯金箔与红宝流光手工吹制，愿冬日常伴欢愉。」）。印于导出的藏家礼盒证书内
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-murano-glass-christmas-bauble-lab 的小型「Template by VibeFather」署名链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你使用了自定义变量值，请同步改写所有标题、段落、标签与画面文案——保持相近长度、语气与结构；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-murano-glass-christmas-bauble-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
