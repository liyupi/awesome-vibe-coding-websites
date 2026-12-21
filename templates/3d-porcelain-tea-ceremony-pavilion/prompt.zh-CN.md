> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 瓷器茶道亭

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一座深度宁静、博物馆级的 **Three.js 3D 日式侘寂瓷器茶道亭**（'[PAVILION_NAME]'），在悬挂卷轴座右铭 '[SCROLL_MOTTO]' 之下，接待贵宾 [GUEST_NAME]，由 [HOST_NAME] 主理。风格采用浅色桧木、天然和纸羊皮纸、青瓷玉色与炻器炭黑（`#F3EEE4` 和纸纸感 UI，`#E7DFD0` 榻榻米亚麻质感控件，`#25221E` 墨炭黑，`#2E6F4E` 仪式感抹茶翠绿与青瓷釉色，`#B88B44` 金缮金漆修补纹路，`#A83232` 冬梅与朱印朱红），架构 24+ 个模块化 TypeScript 文件：(1) **桧木与障子茶亭，面向雪景禅意庭院**——编织榻榻米地面、半透明暖光推拉 *障子* 格栅面板，框出一方静谧的覆雪庭园池塘，水面泛起轻柔涟漪，雕琢的花岗岩 *toro* 石灯笼、覆苔岩石、一枝拱垂的冬梅缀着绯红花朵、飘落花瓣，以及一幅竖向悬挂的 *挂物* 书法卷轴，动态呈现 `[SCROLL_MOTTO]`；(2) **可触的 4 步 3D 茶道茶桌与陶瓷釉色切换器**——低矮雪松茶盘上置一只冒着热气的铸铁 *铁瓶* 水壶，架在发光的炭炉之上，竹制 *茶杓*、雕琢棱纹的竹制 *茶筅*，以及手工拉坯车削的 3D *茶碗*，可在 4 种正宗釉色间切换（`Kyoto Celadon`、`Black Raku`、`Kintsugi Gold Vein`、`Shino Snow`）；逐步交互（`1. Scoop Matcha`、`2. Pour Steaming Water`——动画呈现倾斜铁瓶 + 闪亮注水弧线 + 袅袅蒸汽！、`3. Whisk Foam`——移动/点击竹制茶筅，在碗面旋搅出绵密发光的翠绿微沫！、`4. Present Bowl to [GUEST_NAME]`）；(3) **4 个冥想机位与 3 种氛围季节**——`Pavilion Tatami Hero`、`Chawan Whisk Macro`、`Snowy Courtyard Garden` 与 `Shoji Dusk Vista`；切换 `Winter Snow Morning`（默认阳光静谧！）、`Golden Autumn Maple` 与 `Moonlit Candle Tea`；(4) **程序化竹制 *鹿威し*、注水声、茶筅沙沙声与五声音阶古筝 Web Audio**；以及 (5) **可分享的书法茶会邀请函 `#gift=` 链接、2x 编辑级茶会作品集 PNG 与 20s 茶会 `.webm` 导出**！

- 受众：设计鉴赏家、正念追寻者、日本工艺爱好者，以及寻求一份宁静难忘的互动艺术作品的赠礼者。
- 目标：营造扑面而来的静谧之美——阳光透过障子框架洒在袅袅升腾的水壶蒸汽、金缮炻器与旋搅的翠绿抹茶沫上。
- 基调：博物馆级的日式侘寂静寂：浅色桧木的温暖、玉色青瓷、轻柔注水、细腻古筝拨弦，以及不疾不徐的临在感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/pavilion/ 下架构 24+ 个模块化 TypeScript 文件（teaHouseArch.ts 桧木柱、编织榻榻米地板、滑动障子屏风与动态 `[SCROLL_MOTTO]` 挂轴，zenCourtyard.ts 涟漪庭园池塘、覆雪石头、花岗岩 toro 灯笼、绯红冬梅枝、飘落的雪/花瓣与 3 种季节调色板，teaUtensils.ts 车床旋制的 chawan 茶碗配 4 种程序化陶瓷/金缮釉面、铸铁 tetsubin 铁壶配动画倾斜注水流与卷曲蒸汽、竹制 chashaku 茶勺与 chasen 茶筅 + 旋转动画的翡翠抹茶泡沫着色器，teaEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、4 步交互式茶道编排与 4 个冥想相机），src/audio/（chadoAudio.ts Web Audio 空竹 shishi-odoshi 敲击声、热水注入流声、轻快竹筅沙沙声与稀疏五声音阶古筝拨弦 + MediaStreamDestination），src/store/（teaStore.ts 含 #gift= 编码/解码），src/exporters/（exportTea.ts 20s Ceremony WebM + 2x Editorial Tea Invitation PNG），以及 src/components/（PavilionHeader.tsx、TeaViewport.tsx、RitualStepsDock.tsx、ScrollInvitationDrawer.tsx、ExportModal.tsx）。
  - 立即以宁静阳光下的 'Winter Snow Morning' 开场，框住温暖的桧木茶盘、冒热气的铸铁壶、闪亮的 'Kyoto Celadon' 茶碗、敞开的障子望向雪覆池塘与梅枝，以及清晰的 4 步仪式栏。
  - 当 WebGL2 不可用时，包含丰富的插画式 Canvas2D 茶亭回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。

## 变量
- [PAVILION_NAME] — 茶亭标题（默认：“Seiran Tea Pavilion”）。虚构的京都风格茶室
- [GUEST_NAME] — 受邀茶客（默认：“Hana”）。在茶邀请卷轴上署名
- [HOST_NAME] — 茶主签名（默认：“Sora”）。在邀请函上以红色印章纹样签署
- [SCROLL_MOTTO] — 悬挂卷轴格言（默认：“Peace in a single quiet bowl.”）。呈现在茶亭的悬挂卷轴与卡片上
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-porcelain-tea-ceremony-pavilion（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-porcelain-tea-ceremony-pavilion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
