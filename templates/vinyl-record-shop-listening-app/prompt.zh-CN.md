> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 黑胶唱片店与试听应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一款令人无法抗拒、温暖而有触感的**精品黑胶唱片店与唱机聆听应用**（'[SHOP_NAME]'），将一张精心挑选的 LP 压制唱片作为礼物，由 [SENDER_NAME] 赠予 [RECIPIENT_NAME]，并附上手写封套题词 '[SLEEVE_NOTE]'。风格仿照阳光洒落的东京 Jazz Kissa 聆听酒吧（`#F5EFE4` 温暖的档案封套奶油色、`#E8DEC9` 聆听酒吧亚麻色、`#261A14` 烤胡桃木唱片箱与墨色、`#C83E2B` 发烧级唱头朱红色、`#D9A441` 机加工黄铜唱臂与金色 Obi-Strip、`#1F4A42` 祖母绿黑胶点缀色），架构 24+ 个模块化 TypeScript 文件：(1) **交互式 3D 透视木质唱片箱（8 张定制插画专辑！）**——可物理地向前/向后翻阅 8 张原创精品 LP 封套（`01 · Midnight Kissa Jazz`、`02 · Copacabana Rain Bossa`、`03 · Fireside Holiday Swing`、`04 · Kyoto Station Lo-Fi`、`05 · Neon Expressway Synth`、`06 · Vienna Winter Strings`、`07 · Fjord Ambient Drift`、`08 · Velvet Analog Soul`），每张都展示独特的程序化 Canvas2D/SVG 现代主义专辑封面艺术、日式风格金色 Obi-Strip、半透明黑胶配色（`Amber Gold`、`Ruby Smoke`、`Cobalt Ice`、`Emerald Splatter`、`Cream Marble` 等）以及清晰的唱片内页文案；(2) **直驱聆听站 Canvas（`60fps`）**——选择一张唱片时，会动画演示彩色黑胶从封套中平滑滑出，落到拉丝金属转盘上；点击 **`Drop Needle / Play`** 会让铰接式黄铜唱臂平滑摆到旋转的纹槽上，伴随真实的唱针落下 `thump-kshhh!` 声、旋转的高光光泽纹槽、实时 `33 / 45 RPM` 与 `±8% Pitch` 推子、可交互的**转盘拖拽 Cue/Scratch**，以及微妙的模拟 VU 电平指针；(3) **8 段各具特色的程序化 Web Audio 音乐作品 + 黑胶爆豆声引擎**——8 张专辑中的每一张都会触发其各自不同的和弦进行、音色、速度与节奏型（Rhodes/立式贝斯爵士、尼龙弦波萨诺瓦、雪橇铃假日摇摆、蒙尘 lo-fi Rhodes、Juno 琶音合成器浪潮、温暖弦乐四重奏、冰川铺底、Rhodes 灵魂乐），叠加在可控的 `Vinyl Crackle` 与 `Warmth EQ` 之下；以及 (4) **手写礼物混音带封套（`#gift=`）、2x 收藏级 LP 封套 PNG 与旋转黑胶 `.webm` Reel 导出**！

- 受众：音乐爱好者、发烧友、独立设计师、移动应用粉丝，以及分享精选音乐礼物的朋友。
- 目标：让翻阅一箱华丽专辑封套、并把唱针落上 8 张各具特色彩色黑胶的过程，感觉轻松温暖、真实且令人上瘾。
- 基调：东京 Jazz Kissa 的模拟温暖：阳光洒落的奶油色纸张、手工打磨的胡桃木唱片箱、闪耀的彩色黑胶纹槽，以及令人愉悦的音乐工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/shop/ 中构建 24+ 个模块化 TypeScript 文件（catalogData.ts 包含 8 条原创记录，具有独特的黑胶颜色、BPM、调性、曲目列表和内页注释；AlbumArtCanvas.tsx 为全部 8 张专辑提供定制的程序化 Canvas2D/SVG 封面艺术；RecordCrate3D.tsx 为交互式 3D 透视唱片箱浏览器，具有翻转物理和滑出唱片动画；TurntableCanvas.tsx 为 60fps 直驱转盘，具有半透明彩色黑胶凹槽、旋转中心标签、镜面光泽、铰接黄铜唱臂和可拖拽转盘的刮擦/定位），src/audio/（vinylSynthEngine.ts 包含 8 个真正不同的程序化 Web Audio 流派循环 + 落针拟音 + 可调灰尘爆裂声 + 33/45 RPM 音高缩放 + MediaStreamDestination），src/store/（shopStore.ts 包含 #gift= 精选唱片献词编解码器），src/exporters/（exportVinyl.ts 包含 2x 收藏家 LP 封面和 Obi-Strip PNG + 15 秒旋转黑胶 WebM），以及 src/components/（ShopHeader.tsx、ListeningDeckControls.tsx、LinerNotesCard.tsx、GiftSleeveModal.tsx、ExportModal.tsx）。
  - 立即以阳光温暖的奶油色 Kissa 美学打开，'01 · Midnight Kissa Jazz' 优雅地置于直驱胡桃木转盘上，旁边是可浏览的 8 唱片木箱和醒目的朱红色 'Drop Needle · Play LP' CTA。
  - 确保唱片标签或目录代码上零日历年，清晰的 390x844 移动唱片店聆听人体工学，零控制台错误，以及零 <a href='./'> 链接。

## 变量
- [SHOP_NAME] — 精品唱片店名称（默认：“Kissa Wax Records”）。虚构的东京风格黑胶聆听店
- [RECIPIENT_NAME] — 专属聆听者姓名（默认：“Maya”）。手写在礼品 LP Obi 条与封套上
- [SENDER_NAME] — 策展人签名（默认：“Kenji”）。签在策展黑胶礼品卡上
- [SLEEVE_NOTE] — 手写封套留言（默认：“Drop the needle, pour something warm, and let Side A spin.”）。留言显示在礼品封套与 PNG 上
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/vinyl-record-shop-listening-app（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/vinyl-record-shop-listening-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
