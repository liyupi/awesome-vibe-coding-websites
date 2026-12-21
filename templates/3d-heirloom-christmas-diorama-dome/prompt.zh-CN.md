> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 传家宝圣诞立体模型穹顶

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一件精致的、博物馆级的 **Three.js 3D 传家玻璃钟罩圣诞立体模型穹顶与摇晃工作室**（'[ATELIER_NAME]'），为 [RECIPIENT_NAME] 雕刻，由 [SENDER_NAME] 赠予，黄铜铭牌格言为 '[PLAQUE_MOTTO]'。风格仿若一个暗色奢华珍奇柜（`#0B090E` 柜体午夜色，`#19141E` 暗天鹅绒 HUD 面板，`#5C3824` 手工车削胡桃木底座，`#E6BD63` 拉丝传家黄铜环与雕刻铭牌，`#FFF2CE` 温暖微缩小屋/灯塔灯光辉光，`#E8F5FF` 闪烁折射玻璃钟罩穹顶），架构 24+ 个模块化 TypeScript 文件：(1) **高挑折射玻璃钟罩钟形瓶与定制雕刻胡桃木-黄铜底座** —— 优雅拱形的玻璃钟形瓶（`MeshPhysicalMaterial` 带 clearcoat、微妙的 Fresnel 高光边缘与精致的底部唇边）置于车削木质底座之上，底座具有 4 种可切换的底座饰面（`Dark Walnut`、`Ebonized Oak`、`Nordic Birch`、`Burgundy Lacquer`）以及一块闪亮的弧形正面黄铜铭牌，动态纹理为 `FOR [RECIPIENT_NAME] · [PLAQUE_MOTTO]`；(2) **4 个精雕细琢的可切换微缩冬季世界** —— `01 · Alpine Starlight Chapel`（陡峭的雪顶教堂尖塔、发光的彩色玻璃玫瑰窗、覆霜松树与发光路灯）、`02 · Winter Harbor Lighthouse`（红白相间的石制灯塔，带旋转金色光束锥、冰封岩石与温馨的守塔人小屋）、`03 · Midnight Toy Shoppe`（温暖的拱形维多利亚式凸窗，陈列微缩玩具，旁边是一棵点亮的角落圣诞树），以及 `04 · Reindeer Aurora Clearing`（雕塑雄鹿与幼鹿，旁边是发光的冰封池塘，下方闪烁着翡翠色微型极光薄雾！）；(3) **物理抓取摇晃流体涡旋雪花与 24K 金箔闪片引擎** —— 快速指针甩动或按下 `Shake Dome!` 会以阻尼弹簧物理真实地倾斜整个钟罩，同时向 **1,500 片悬浮雪花与金箔闪片微粒** 施加旋转涡旋拖曳力，严格限制在玻璃圆柱+半球体积内，随后缓缓飘落沉降；(4) **音乐盒钢片琴与精致玻璃摇晃风铃 Web Audio** —— 与摇晃湍流同步的柔和玻璃旋涡微光 + 3 首怀旧音乐盒钢片琴摇篮曲；以及 (5) **可分享的定制穹顶 `#gift=` 链接、2x 收藏盒卡片 PNG 与 20s 摇晃揭晓 `.webm` 导出**！

- 受众：收藏家、室内设计爱好者、送礼者，以及任何被玻璃下精致微缩世界所吸引的人。
- 目标：让访客瞬间想要摇晃玻璃穹顶、切换全部 4 个微缩世界、放大旋转灯塔光束与教堂彩色玻璃，并为他们所爱之人雕刻一个。
- 基调：传家珍奇柜的惊奇感：光泽画廊玻璃反射、温暖微缩钨丝灯光辉、车削胡桃木工艺，以及舒缓的雪花旋涡。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/dome/ 下架构 24+ 个模块化 TypeScript 文件（clocheBuilder.ts 高拱形折射玻璃钟罩、带 4 种木质饰面的车削木底座与动态弧形雕刻黄铜铭牌，worldChapel.ts 雪覆高山教堂 + 彩色玻璃 + 松树，worldLighthouse.ts 冬季灯塔 + 旋转体积光束 + 冰封波浪，worldToyShop.ts 发光的维多利亚式凸窗玩具店 + 街树，worldReindeer.ts 雕塑感冬季雄鹿与幼鹿 + 冰封泉水 + 微型极光薄雾，vortexSnow.ts 钟罩体积内 1,500 个有界流体涡旋雪花与 24K 金闪粉物理效果，domeEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、阻尼晃动倾斜运动学与 3 种工作室灯光氛围），src/audio/（clocheAudio.ts Web Audio 钢片琴音乐盒旋律 + 湍流响应式水晶雪花旋舞微光 + MediaStreamDestination），src/store/（domeStore.ts 含 #gift= 编码/解码），src/exporters/（exportDome.ts 20s Shake-Reveal WebM + 2x Collector Card PNG），以及 src/components/（DomeHeader.tsx、ClocheViewport.tsx、WorldAndShakeDock.tsx、PlaqueDrawer.tsx、ExportModal.tsx）。
  - 打开后立即显示 'Alpine Starlight Chapel'，在雕刻黄铜铭牌上方闪亮玻璃钟罩内轻柔旋转着新雪与金色微粒，并突出显示 'Shake Dome!' 与 4 个 Miniature World 切换胶囊按钮。
  - 当 WebGL2 不可用时，包含丰富的 Canvas2D 插画式钟罩降级方案，零控制台错误、零日历年份、零 <a href='./'> 链接。

## 变量
- [ATELIER_NAME] — Curio atelier 品牌（默认：“Maison Cloche”）。虚构的奢华玻璃穹顶屋
- [RECIPIENT_NAME] — 铭牌接收人（默认：“Nora”）。刻在弧形黄铜底座铭牌上
- [SENDER_NAME] — 礼品卡签名（默认：“Daniel”）。签在收藏家礼品卡上
- [PLAQUE_MOTTO] — 黄铜铭牌刻字（默认：“WINTER LIGHT FOREVER”）。刻在前部黄铜铭牌上的简短永恒格言
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-heirloom-christmas-diorama-dome（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-heirloom-christmas-diorama-dome?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
