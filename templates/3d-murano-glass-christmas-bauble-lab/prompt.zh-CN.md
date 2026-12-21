> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Murano Glass Christmas Bauble Lab

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一个令人着迷、如珠宝般的 **Three.js 3D 威尼斯穆拉诺玻璃圣诞装饰雕塑器与窑炉工坊**（'[FORNACE_NAME]'），献给 [RECIPIENT_NAME]，来自 [SENDER_NAME]，收藏家格言为 '[BAUBLE_MOTTO]'。风格仿照手工艺威尼斯玻璃画廊（`#0A080C` 黑曜石天鹅绒画廊、`#18131B` 窑炉青铜检验面板、`#C61A36` 威尼斯红宝石玻璃、`#1D4ED8` 泻湖钴蓝玻璃棒、`#F4C860` 24K 金箔金星玻璃与凹槽黄铜冠帽、`#FF7A29` 发光炉缘光、`#F7F3EA` 收藏家证书象牙白），架构 24+ 个模块化 TypeScript 文件：(1) **实时参数化雕塑 3D 穆拉诺玻璃装饰与自定义着色器**——动态程序化 `LatheGeometry` / 参数化凹槽几何体，在 5 种标志性手工艺轮廓（`Classic Sphere`、`Ribbed Venetian Onion`、`Teardrop Finial`、`Faceted Star`、`Spiral Lantern`）之间平滑变形，配有实时 `Twist Swirl`、`Rib Fluting` 和 `Elongation` 滑块！使用自定义程序化高分辨率 Canvas2D 威尼斯 *filigrana* 玻璃棒纹理、金属 24K 金箔金星玻璃斑点、发光虹彩菲涅尔边缘着色器、物理镜面反射，以及一个精细雕塑的 **凹槽古董黄铜挂冠**，其上刻有 `[RECIPIENT_NAME]` + 悬挂深红丝带环；(2) **双重戏剧性工作室环境（`Velvet Collector Box` 对比 `Glowing Venetian Kiln`）**——默认使用 `Velvet Collector Box`（奢华黑曜石天鹅绒基座、清晰的影棚柔光箱反射、微妙的金色节日散景与飘浮闪光）或切换至 `Glowing Venetian Kiln`（温暖的熔炉拱门投下炽烈琥珀色边缘光，以及在你雕塑时围绕吹管升起的余烬微粒！！）；(3) **6 种正宗穆拉诺玻璃合金与交互式轻触鸣响水晶物理**——在 `Venetian Ruby Gold`、`Lagoon Cobalt`、`Emerald Aventurine`、`Champagne Opalescent`、`Amethyst Dichroic` 和 `Frosted Milk Glass` 之间实时切换；点击/轻触 3D 装饰球会让它在其丝带上轻轻摆动，并播放一个纯净的 **尺寸与形状响应式程序化 Web Audio 吹制水晶玻璃谐波钟声**！；(4) **威尼斯竖琴与熔炉音景**——可切换的轻柔威尼斯原声竖琴/钢片琴 + 温暖低沉的玻璃窑炉炉火噼啪声；以及 (5) **可分享的定制装饰球 `#gift=` URL、2x Velvet Collector Box 证书 PNG 与 360° 转台 `.webm` 展示导出**！

- 受众：设计师、奢华礼品购物者、玻璃艺术爱好者，以及想要一个真正令人惊叹的 3D 材质与着色器展示作品的节日创作者。
- 目标：让访客着迷于在 3D 中旋转一个闪闪发光、带金箔斑点的红宝石或钴蓝穆拉诺玻璃装饰球，实时扭转其凹槽，轻触它聆听纯净的玻璃共振，并赠送他们的创作。
- 基调：手工艺威尼斯奢华：珠宝般的玻璃半透明感、熔融窑炉的温暖、24K 金箔斑点、博物馆般的宁静，以及触觉雕塑般的愉悦。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/murano/ 下架构 24+ 个模块化 TypeScript 文件（baubleGeometry.ts 参数化 5 种轮廓的凹槽/扭转玻璃网格生成器 + 凹槽古铜色吊坠冠部与悬挂丝环，caneTextureGen.ts 程序化威尼斯 filigrana 漩涡玻璃棒，aventurine 24K 金箔斑点与法线贴图 canvas 生成器，glassShaderMaterial.ts 物理清漆 + 虹彩二色性菲涅尔边缘高光 + 跨 6 种穆拉诺玻璃调色板的动态合金混合，kilnAndGalleryStage.ts 可切换的 Velvet Collector Showcase 与 Glowing Venetian Furnace Kiln，带程序化工作室 PMREM 环境贴图、散景与炉火余烬，muranoEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、射线检测点击摆动与水晶环物理 + 平滑 360 度转台相机），src/audio/（glassAudio.ts Web Audio 物理启发式模态水晶铃声，其基频随装饰轮廓/充气程度缩放 + 微妙的窑炉温暖感与威尼斯竖琴钟声 + MediaStreamDestination），src/store/（muranoStore.ts 带 #gift= 完整配方编码/解码），src/exporters/（exportMurano.ts 360 度转台 WebM + 2x Collector Box 真品证书 PNG），以及 src/components/（AtelierHeader.tsx、GlassViewport.tsx、SculptorRail.tsx、GiftEngraverDrawer.tsx、ExportModal.tsx）。
  - 立即以 'Velvet Collector Box' 打开，展示一颗闪耀的 'Venetian Ruby Gold' 罗纹洋葱形穆拉诺装饰品，带有 24K 金箔漩涡、光泽柔光箱工作室反射，以及清晰的 'Tap Glass to Ring · Drag to Spin' 提示。
  - 当 WebGL2 不可用时，包含丰富的插画式 Canvas2D 玻璃球降级方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：在全部 5 种轮廓间变形、切换全部 6 种穆拉诺玻璃合金、切换 Glowing Kiln 与 Velvet Gallery、点击装饰品触发摆动/铃声、雕刻收件人帽并测试 #gift= URL，以及验证 PNG/WebM 导出模态框。

## Variables
- [FORNACE_NAME] — 威尼斯玻璃工坊名称（默认：“Fornace Laguna”）。虚构的穆拉诺假日玻璃吹制工作室
- [RECIPIENT_NAME] — 雕刻皇冠接收者（默认：“Elena”）。雕刻在带凹槽的黄铜吊帽和证书上
- [SENDER_NAME] — 收藏家礼物签名（默认：“Marco & Sofia”）。签署在工艺证书上
- [BAUBLE_MOTTO] — 礼盒卡片留言（默认：“Hand-blown in Venetian gold and ruby light for a joyful winter.”）。印在导出的收藏盒证书内
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接至 https://vibefather.ai/t/3d-murano-glass-christmas-bauble-lab（默认：是；删除此行以移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接保存在一个内容文件中（例如 `src/content.ts`），按区块键控，以便日后无需触碰组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-murano-glass-christmas-bauble-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
