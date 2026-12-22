> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 匠人京都和菓子礼盒应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一个宁静、极具触感质感的**京都手作和果子精品店移动应用与 3D 漆器礼盒工作室**（`[ATELIER_NAME]`），为 `[RECIPIENT]` 制作一份季节性礼盒，由 `[SENDER]` 赠送，并附上祝福 `[BLESSING]`。日光和侘寂（wabi-sabi）调色板：温暖未漂白和纸（`#F5EFE4`）、浅色桧木（`#E7DAC3`）、深色漆器炭黑（`#1E1A18`）、宇治抹茶苔绿（`#4B6E47`）、山茶朱红（`#B83B35`）以及浅柚子金（`#D9A84E`）。架构 24+ 个模块化 TypeScript 文件：(1) **分屏式桌面展示 + 原生移动应用手持设备** —— 在 1440px 桌面上，左侧（约 56%）呈现一个阳光洒落的**交互式 Three.js 3D 桧木与漆器和果子礼盒**，置于浅色桧木台面上，并带有温暖的障子窗影；右侧（约 44%）搭配一个精致的 **390px 原生质感移动精品手持设备**（3 个清晰标签页：`Curate`、`Wrap`、`Gift Card`）；在 390px 移动端上，则干净地渲染为全屏原生应用，并带有紧凑的交互式 3D 礼盒头部！；(2) **6 个雕塑式程序化 3D 季节和果子** —— 从精选系列（`Snow Rabbit Usagi`、`Crimson Camellia Nerikiri`、`Uji Matcha Kinton`、`Yuzu Blossom Mochi`、`Plum Amber Yokan`、`Gold-Leaf Chestnut Kuri`）中填充漆盒的 6 个内衬隔间，每一个都以独特的程序化 Three.js 几何体打造（雕刻花瓣纹路、哑光粉状麻糬、半透明琼脂果冻、金箔碎屑），伴随触感弹簧动画和轻柔的古筝拨弦声，轻轻弹入到位！；(3) **动画丝绸风吕敷布包裹与水引绳** —— 在 `Wrap` 标签页内，选择 4 种编织丝绸布料图案（`Indigo Hemp Asanoha`、`Camellia Crimson`、`Matcha Moss`、`Warm Persimmon`）以及金色/朱红色水引绳，然后点击 `Wrap Gift Box`，让 3D 丝绸布角平滑地折叠覆盖礼盒并系上仪式性蝴蝶结（或解开包裹以欣赏点心！）；(4) **个性化竖版和纸题献卡（`#gift=`）、细腻的古筝与和纸折叠 Web Audio、2x 礼盒作品集 PNG 与包裹短片 `.webm` 导出**。

- 受众：移动 UI 设计师、奢侈零售/食品品牌、送礼者，以及精致日本工艺美学的爱好者。
- 目标：将五星级移动电商的触感与挑选、包裹京都手作和果子时那份宁静、仪式感的美感融为一体。
- 基调：静谧的京都侘寂奢华：温暖阳光下的和纸、浅色桧木、深色漆器对比，以及沉静的编辑式排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './'、build: { sourcemap: false }，并将 three 拆分为独立的 manualChunk。
  - 在 src/main.tsx 中打包本地 OFL @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/wagashi/（scene.ts、boxGeometry.ts、wagashiMeshes.ts 6 个雕塑式程序化和果子、furoshikiWrap.ts 动态折叠丝绸布与 mizuhiki 结、catalog.ts、proceduralTextures.ts）、src/audio/（kyotoAudio.ts 微妙的古筝拨弦、木盒轻叩与和纸沙沙声 + MediaStreamDestination）、src/store/（wagashiStore.ts 含 #gift= 编解码器）、src/exporters/（exportGiftFolio.ts 2x PNG + Wrapping WebM）和 src/components/（AtelierHeader.tsx、MobileBoutiqueApp.tsx、CurateTab.tsx、WrapTab.tsx、GiftCardTab.tsx、ExportModal.tsx）中架构 24+ 个 TypeScript 模块。
  - 立即以阳光照射的和纸奢华风格打开，左侧展示装满雕塑式冬季和果子的打开 6 格漆盒，右侧在时尚移动手机中展示活动的 Curate 标签页。
  - 始终干净地初始化标准 Three.js WebGLRenderer（绝不在 failIfMajorPerformanceCaveat 或软件渲染器探测失败时拒绝 WebGL2）；将 pixelRatio 限制为 Math.min(window.devicePixelRatio, 1.5)。

## 变量
- [ATELIER_NAME] — 京都工坊名称（默认：“Kaho Kyoto”）。糕点品牌徽标
- [RECIPIENT] — 收礼人（默认：“Mei”）。题写于和纸熨斗卡片上
- [SENDER] — 寄礼人姓名（默认：“Kenji”）。署名于祝福语下方
- [BLESSING] — 季节性祝福语（默认：“May the quiet sweetness of winter bring warmth to your table.”）。印于礼品卡上的留言
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/artisan-kyoto-wagashi-gift-box-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接集中放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisan-kyoto-wagashi-gift-box-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
