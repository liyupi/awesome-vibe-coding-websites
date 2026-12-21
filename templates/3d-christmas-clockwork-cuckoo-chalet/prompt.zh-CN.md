> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Christmas Clockwork Cuckoo Chalet

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一座令人惊艳的钟表传家宝 **Three.js 3D Swiss Black-Forest Christmas Cuckoo & Automata Clock**（'[WORKSHOP_NAME]'），为 [RECIPIENT_NAME] 雕刻，由 [SENDER_NAME] 赠送，并附黄铜铭牌刻文 '[PLAQUE_INSCRIPTION]'。风格仿照钟表大师温馨的冬日工坊（`#140D0A` 温暖深胡桃木护墙板背景、`#241712` 钟表匠工作台抽屉、`#6B3F24` 手工雕刻的黑森林胡桃木小屋、`#E2B857` 精密钟表黄铜齿轮、指针与摆叶、`#B91C1C` 彩绘阿尔卑斯百叶窗绯红、`#1F4A36` 彩绘松木常青饰边、`#F6EFE2` 积雪木瓦屋檐与罗马表盘象牙白），构建 24+ 个模块化 TypeScript 文件：(1) **雕花雪顶黑森林圣诞小屋与摆动钟摆** —— 精雕细琢的木制小屋，带积雪坡顶木瓦屋顶、微型冰柱、雕刻冬青山花、发光的温暖罗马数字表盘（`I–XII`）与平滑扫动的华丽镂空黄铜指针、上部弹簧铰链红金布谷鸟老虎窗百叶、下部木制阳台配发光微型圣诞树与花环、平滑摆动的 **Carved Oak-Leaf Brass Pendulum**，其上带有动态雕刻的 `[RECIPIENT_NAME]`，以及 3 个悬挂的雕塑 **Cast-Iron Pinecone Weights** 挂在闪亮黄铜链上（点击任意松果或 `Wind Weights`，即可伴随清脆棘轮咔嗒声明显提升重锤并恢复动力储备！）；(2) **整点报时自动人偶编排** —— 按下 `Strike Christmas Hour!`（或点击布谷鸟门！）触发完整的欢庆表演：上部百叶弹开，一只关节可动的彩绘 **Winter Cuckoo Songbird** 滑行而出，点头、张嘴并扇动翅膀，与真实的 `'Coo-Coo!'` 鸣叫同步，同时下方亮灯的阳台上，一座 **Rotating Wooden Carousel of 4 Carved Holiday Carolers & a Snowman** 升起，伴随阿尔卑斯音乐盒颂歌平滑旋转！；(3) **X-Ray Skeleton Gearworks Inspection Mode** —— 切换 `X-Ray Skeleton`，将雕花胡桃木外壳渲染为优雅的半透明，露出 **14 procedural meshing Brass Escapement Gears, Anchor Pallet Fork, Balance Wheel, and Pinned Chime Drum**，以精确的齿比机械同步旋转！；(4) **4 Horological Cameras & Workshop Lighting** —— `Chalet Hero Orbit`、`Cuckoo Dormer Macro`、`Internal Gearworks View` 和 `Pendulum & Pinecone Low Angle`，外加 `Fireside Warmth` / `Winter Morning` / `Candlelit Midnight` 灯光氛围与 `Set Hour Hand` 交互式表盘滑块；(5) **Procedural Web Audio Horological Foley & Heirloom Export (`#gift=`)** —— 钟摆锁定的机械 `tick... tock...`、黄铜链棘轮上弦、逼真的双管木风箱 `'Coo-Coo'` 哨音、深沉共鸣的螺旋音簧锣声、闪烁的阿尔卑斯颂歌梳齿音，外加定制雕刻钟摆铭牌（`#gift=` 分享链接）、**2x Horological Gift Certificate PNG** 和 **20s Full Hour-Strike Automata `.webm` Film Export**！

- 受众：钟表与钟表学爱好者、手工艺与机械玩具爱好者、家庭，以及寻求独一无二、令人惊叹的触感 3D 圣诞传家宝的送礼者。
- 目标：呈现纯粹的机械魅力——每个齿轮都在滴答转动、松果重锤在上弦、布谷鸟弹出歌唱、颂歌者旋转，并能 X-Ray 窥视鲜活的黄铜钟表机械。
- 基调：旧世界瑞士工坊的温暖：手工打磨的胡桃木、闪亮的精密黄铜齿轮、积雪的雕花屋檐、舒适的滴答节奏，以及欢快的自动人偶魔法。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/clock/ 下构建 24+ 个模块化 TypeScript 文件（chaletCaseBuilder.ts 雕刻胡桃木小屋、积雪斜屋檐、冰柱、罗马数字钟面 canvas 纹理、华丽黄铜指针与 X-Ray 不透明度切换，automataBuilder.ts 铰链布谷鸟百叶窗、可动拍翅冬季布谷鸟与旋转发光阳台旋转木马，含 4 个雕刻节日颂歌者 + 小树，gearworksBuilder.ts 14 个程序化齿状黄铜正齿轮、锚形擒纵机构与钉式音乐盒滚筒按精确齿轮比动画，pendulumAndWeights.ts 摆动雕刻橡树叶摆锤与实时 canvas 雕刻铭牌 + 3 个可点击铸铁松果配黄铜链，clockEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、射线检测松果上弦 / 百叶窗点击与 4 个钟表学相机），src/audio/（cuckooAudio.ts Web Audio 摆锤锁定滴答声、黄铜棘轮上弦、真实双音木风箱 'Coo-Coo' 鸣叫、共鸣螺旋钟声与阿尔卑斯颂歌音乐盒 + MediaStreamDestination），src/store/（clockStore.ts 含 #gift= 编码/解码），src/exporters/（exportClock.ts 20s Hour-Strike Automata WebM + 2x Horological Gift Certificate PNG），以及 src/components/（WorkshopHeader.tsx、ClockViewport.tsx、HorologyDock.tsx、PlaqueEngraverDrawer.tsx、ExportModal.tsx）。
  - 立即在 'Fireside Warmth' 下的 'Chalet Hero Orbit' 中打开，展示雪顶雕刻黑森林圣诞小屋，摆锤平滑摆动、松果重锤闪闪发光、温暖罗马表盘亮起，以及醒目的金色 'Strike Christmas Hour!' 与 'X-Ray Gearworks' 控制坞。
  - 当 WebGL2 不可用时，包含一个插画风格的钟表学 Canvas2D 回退方案，零控制台错误、零日历年、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：触发 Strike Christmas Hour（验证布谷鸟出现与颂歌者旋转木马旋转）、切换 X-Ray Skeleton Gearworks、拉动松果重锤上弦、切换全部 4 个相机、自定义黄铜铭牌与 #gift= URL，并验证 PNG/WebM 导出模态框。

## 变量
- [WORKSHOP_NAME] — 钟表工坊名称（默认："Atelier Schwarzwald"）。虚构的黑森林钟表匠工坊
- [RECIPIENT_NAME] — 镌刻的收礼人姓名（默认："Henrik"）。镌刻在黄铜橡树叶摆锤与证书上
- [SENDER_NAME] — 赠礼人签名（默认："Clara & Thomas"）。签署在钟表礼品证书上
- [PLAQUE_INSCRIPTION] — 摆锤黄铜铭文（默认："May every winter hour chime with warmth and wonder."）。铭文展示在证书与铭牌上
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-christmas-clockwork-cuckoo-chalet（默认：是；删除此行即可移除）

页面与区块下的文案均按默认值撰写。若你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气与结构。布局、颜色、字体与动效保持所述不变。
将所有文案、图片路径和链接集中放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-christmas-clockwork-cuckoo-chalet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
