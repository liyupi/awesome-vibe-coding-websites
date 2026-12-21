> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Aurora Igloo Christmas Sanctuary

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一个深度宁静、令人惊叹的 **Three.js 3D 北极玻璃穹顶圣诞冰屋圣所 & GLSL 北极光许愿工作室**（'[SANCTUARY_NAME]'），献给 [RECIPIENT_NAME]，来自 [SENDER_NAME]，承载星空愿望 '[WISH_TEXT]'。调色板融合了明亮的极地极光帷幕与舒适的琥珀色炉火之光（`#030812` 深邃北极夜空、`#0D1928` 磨砂玻璃 HUD 面板、`#2CEAA3` 明亮极光翡翠绿、`#8B5CF6` 极地皇冠紫、`#FFAE52` 发光的铸铁壁炉与温暖冰屋内部琥珀色、`#E11D48` 舒适羊毛毯与装饰绯红色、`#EAF6FF` 月光下的拉普兰雪），架构跨越 22+ 个模块化 TypeScript 文件：(1) **自定义 GLSL 体积多帷幕北极光与流星天空** — 3 条起伏的层叠自定义 GLSL ShaderMaterial 极光缎带在头顶荡漾，带有动画噪声驱动的垂直光线、从翡翠绿到青色再到紫色的平滑垂直渐变、1,200+ 颗闪烁星星、周期性流星、3 种光谱（`Emerald Lapland`、`Violet Solstice`、`Rose & Gold Polar`），以及实时 `Solar Activity` 滑块；(2) **双尺度无缝 Three.js 测地线玻璃冰屋（内部 + 外部！）** — 精美细致的多面测地线木玻璃穹顶，带有磨砂雪边，坐落于圆形桦木小屋甲板上：内部设有温暖木地板、噼啪作响的铸铁木炉与动画发光余烬、舒适的北欧羊毛毯观星床、发光的微型圣诞云杉配温暖童话灯泡与包装礼物；外部环绕着发光的英雄冰屋，配有 2 座邻居冰屋、覆雪的拉普兰云杉树、温暖的小径路桩、宁静的驯鹿剪影，以及飘落的结晶雪花；(3) **4 个丝滑相机，包括穹顶内观星 POV** — 在 `Sanctuary Hero Orbit`（舞动极光下温暖发光的冰屋）、`Inside Glass-Dome Stargazing POV`（真正身处舒适小屋内部，透过测地线玻璃支柱仰望北极光！）、`Fireside Hearth Close-Up` 和 `Aurora Zenith Pan` 之间平滑滑动；(4) **交互式“释放许愿灯笼”与命名星座仪式（`#gift=`）** — 输入个人圣诞愿望与收件人姓名，点击 `Release Wish Lantern` 发射一盏温暖闪烁的发光纸灯笼，优雅地穿过雪花升入极光天空，在那里绽放成一颗闪烁的可点击命名星星！所有已发射的愿望 + 收件人献词都持久保存在 `#gift=` 分享 URL 中；以及 (5) **程序化冰川玻璃竖琴与木炉音频 + 2x 北极明信片 PNG 与 20s 极光影片 `.webm` 导出** — 空灵的 Web Audio 玻璃竖琴琶音、轻柔的亚北极风、噼啪作响的炉火余烬，以及结晶般的许愿发射铃声，路由到真实的 20s 60fps 极光假日影片导出器！

- 受众：梦想家、旅行者、冬季养生爱好者，以及寻找情感动人、宁静北极光圣诞体验的送礼者。
- 目标：创造瞬间令人屏息的平静与惊叹——一座温暖的玻璃冰屋在拉普兰雪地中发光，头顶是实时 GLSL 北极光，配有难忘的穹顶内天空景观与升起的许愿灯笼。
- 基调：超凡的北欧静谧：明亮的翡翠紫极光缎带、琥珀色木炉温暖、清脆的霜晶，以及空灵的玻璃竖琴和声。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/arctic/ 下架构 22+ 个模块化 TypeScript 文件（auroraShader.ts 自定义多幕 GLSL ShaderMaterial，含 3 种光谱、动态噪声光柱与流星轨迹；glassIglooBuilder.ts 精细的测地线木玻璃穹顶，配半透明磨砂玻璃、温暖木质露台、噼啪作响的铸铁壁炉、毛皮铺盖的床、发光的迷你圣诞树与礼物，从内外两侧均可见；laplandTerrain.ts 起伏的雪原、结霜的北极松、2 个发光的邻居冰屋、木制灯笼小径与驯鹿剪影；wishLanternSystem.ts 升起的发光许愿天灯，过渡为可点击的命名星座星 + 700 片轻柔雪花；sanctuaryEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、丝滑的 Inside-Dome 与 Exterior 相机过渡及自动 20s 极光 reel）、src/audio/（glacialAudio.ts 程序化 Web Audio 玻璃竖琴和声铺底、柔和木炉噼啪声、北极微风与水晶许愿发射铃音 + MediaStreamDestination）、src/store/（sanctuaryStore.ts 含 #gift= 编码/解码）、src/exporters/（exportAurora.ts 20s 60fps Aurora Film WebM + 2x Arctic Keepsake Postcard PNG）以及 src/components/（SanctuaryHeader.tsx、ArcticViewport.tsx、AuroraControlDock.tsx、WishLanternDrawer.tsx、ExportModal.tsx）。
  - 立即以 'Sanctuary Hero Orbit' 打开，在 'Emerald Lapland' 极光下框住温暖发光的玻璃穹顶冰屋、结霜的松树、头顶舞动的北极光丝带，以及醒目的单击 'Step Inside Igloo' 与 'Release Wish Lantern' 栏。
  - 当 WebGL2 不可用时，包含丰富的 Canvas2D 插画风北极光与玻璃冰屋回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下彻底验证：切换 Inside-Dome Stargazing POV 与 Exterior Orbit、切换全部 3 种极光光谱、发射自定义许愿天灯、测试 #gift= 分享状态，并验证 PNG/WebM 导出模态框。

## 变量
- [SANCTUARY_NAME] — 北极保护区标题（默认：“Kallio Glass Sanctuary”）。虚构的拉普兰玻璃冰屋度假村名称
- [RECIPIENT_NAME] — 许愿星接收者（默认：“Astrid”）。在主要极光许愿星座上命名
- [SENDER_NAME] — 许愿发送者签名（默认：“Soren”）。签署在北极纪念明信片上
- [WISH_TEXT] — 主要节日愿望（默认：“May northern lights guide your winter with peace and wonder.”）。由主视觉发光许愿灯笼承载的信息
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接至 https://vibefather.ai/t/3d-aurora-igloo-christmas-sanctuary（默认：是；删除此行以移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块键控，以便之后无需触碰组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-aurora-igloo-christmas-sanctuary?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
