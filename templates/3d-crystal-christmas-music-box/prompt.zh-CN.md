> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 水晶圣诞音乐盒

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
由 [ATELIER_NAME] 打造、为 [RECIPIENT_NAME] 定制并由 [SENDER_NAME] 题刻（'[ENGRAVING_LINE]'）的璀璨珠宝般 **Three.js 3D 水晶与发条黄铜圣诞音乐盒**。风格仿若瑞士钟表珠宝展柜（`#090C14` 午夜蓝宝石天鹅绒、`#121724` 深色阳极氧化表圈面板、`#E6C27A` 抛光香槟黄铜、`#A8D4FF` 切割水晶棱镜折射高光、`#F5F2EB` 暖象牙色衬线文案、`#C43A4A` 天鹅绒缎带点缀），打造一件令人难忘的机械视听乐器：(1) **精细的程序化 Three.js 3D 音乐盒装配** —— 倒角透明水晶外壳（`MeshPhysicalMaterial` 透射/清漆/棱镜边缘），配有可交互的**铰链水晶盒盖**（打开 / 半开 / 关闭的声学共鸣！），内嵌黄铜铭牌刻有 `For [RECIPIENT_NAME] — [ENGRAVING_LINE]`，旋转的 3D 镀金瓷**冬季旋转木马**（雕塑般的腾跃驯鹿、水晶雪花与微型松树环绕于镜面基座之上），可见的**18 齿钢梳与钉齿黄铜滚筒**，微小黄铜销钉从各梳齿下方经过，使每根被拨动的梳齿物理振动并迸发上升的金色光火花，啮合的黄铜擒纵齿轮 + 旋转的空气制动飞轮调速器，以及侧面可交互的**可转动黄铜上弦钥匙**；(2) **上弦物理 + 真正 1:1 同步 Web Audio 音铃引擎** —— 点击/拖动黄铜钥匙（或点击 `Wind Key`）为主发条上弦（`0% → 100%`），伴随清脆的机械棘轮咔嗒声；播放时，滚筒平滑旋转，拨动出闪烁的 FM/谐波 Web Audio **瑞士音乐盒音铃**（明亮的金属音齿起音 + 温暖的桃花心木盒共鸣，盒盖关闭时声音会微妙地变闷！），驱动 5 首精选节日旋律（`Silent Starlight`、`Sugar Plum Waltz`、`Alpine Sleigh Chime`、`Solstice Lullaby`、`Cathedral Bells`）+ 可切换的 `Auto-Wind` 循环；(3) **交互式钉辊旋律作曲器** —— 打开一个时尚的浮动 16 步 × 12 音五声/大调**黄铜滚筒钉编辑器**，发送者可点击在滚筒上放置/移除黄铜销钉，并立即在 3D 中看到并听到他们个人旋律被拨奏出来！；(4) **4 种水晶版本、相机预设与 `#gift=` 分享链接** —— 在 `Sapphire & Champagne Brass`、`Ruby Velvet & Antique Gold`、`Glacier Frost & Silver` 和 `Emerald & Rose Brass` 之间切换；切换相机视角（`Hero Showcase`、`Comb & Pins Macro`、`Carousel Close-Up`、`Top Engraving`）；自定义收件人/发件人/题刻，并复制一个编码了自定义旋律 + 铭牌的 `#gift=` URL；以及 (5) **真正的离线 60fps 同步音频 WebM 影片与 2x 纪念 PNG 导出** —— 捕获一段 15 秒的电影级环绕 `.webm`，包含真实的 Web Audio 音铃 + 2x 高 DPI 纪念卡 PNG。

- 受众：礼物赠送者、设计爱好者、音乐家，以及任何寻求一件拥有真实音乐灵魂、令人着迷的交互式 3D 圣诞纪念品的人。
- 目标：在第一帧就创造令人瞬间惊叹的奇观——闪耀的水晶、发光的黄铜钟表机械、旋转的旋转木马——然后通过触感十足的钥匙上弦、实时音齿拨奏和自定义旋律赠礼来吸引访客。
- 基调：钟表珠宝般的奢华：明亮的水晶焦散、拉丝黄铜的精密、私密的天鹅绒暗调，以及水晶般纯净的音铃。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cinzel（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cinzel（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/scene/ 下架构 18+ 个模块化 TypeScript 文件（crystalBoxBuilder.ts 程序化 Three.js 倒角水晶外壳、铰链盖与黄铜铭牌 canvas 纹理，clockworkBuilder.ts 18 齿钢梳及逐齿弯曲动画、固定黄铜圆柱网格、啮合齿状黄铜齿轮、空气制动调速器与侧面发条钥匙，carouselBuilder.ts 雕塑式 3D 驯鹿/雪花/松树转盘 + 上升闪光音符 + 环境飘落雪花/星尘，musicBoxController.ts Three.js PMREM 环境光照、OrbitControls、平滑相机预设、射线投射钥匙/盖子交互与 60fps 物理循环），src/audio/（chimeSynth.ts 金属齿 FM + 响应盖子角度的体共振滤波器 + 机械棘轮咔嗒声 + 5 首节日钉辊乐谱 + MediaStreamDestination），src/store/（boxStore.ts 含 #gift= URL base64url 状态与自定义钉辊持久化），src/exporters/（exportMedia.ts 60fps 带音频 WebM + 2x Keepsake PNG），以及 src/components/（TopBar.tsx、StageViewport.tsx、TransportAndWindDeck.tsx、PinRollComposer.tsx、GiftEngravingDrawer.tsx、ExportModal.tsx）。
  - 打开时水晶盖优雅地倾斜打开，发条预紧至 85%，黄铜鼓与驯鹿转盘轻柔旋转，闪烁的金色音符微粒向上飘移，雕刻有 '[ENGRAVING_LINE]' 的黄铜铭牌在温暖的工作室轮廓光下清晰可读。
  - 如果 WebGL2 被禁用，提供干净的 Canvas2D 回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下彻底验证发条钥匙、切换旋律、切换盖子开/关、编辑钉辊音符、更换水晶版本、相机预设、#gift= 分享和导出模态框。

## 变量
- [ATELIER_NAME] — 音乐盒工坊名称（默认：“Maison Carillon”）。虚构的发条音乐盒工坊
- [RECIPIENT_NAME] — 镌刻的收礼人姓名（默认：“Elise”）。蚀刻在内侧黄铜铭牌上的名字
- [SENDER_NAME] — 赠礼人姓名（默认：“Clara”）。铭牌下方的赠礼人签名
- [ENGRAVING_LINE] — 镌刻的节日祝福（默认：“Winter Light & Endless Music”）。蚀刻在黄铜上的简短诗意短句
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-crystal-christmas-music-box（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-crystal-christmas-music-box?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
