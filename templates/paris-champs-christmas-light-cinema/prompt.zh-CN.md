> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Paris Champs Christmas Light Cinema

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个影院级、极具浪漫气息的 **Three.js 3D 雪中巴黎圣诞灯饰大道与电影工作室**（'[AVENUE_NAME]'），展示来自 [SENDER_NAME] 的发光巨型横幅 '[AVENUE_GREETING]'，并附上纪念便笺 '[CARD_WISH]'。配色唤起经典的巴黎冬日浪漫（`#080A14` 塞纳河暮色藏青、`#161826` 奥斯曼石板灰 HUD、`#C81E3A` 标志性香榭丽舍绯红灯饰、`#F6D27C` 暖香槟色石灰岩与金色瀑布 LED、`#FFF4DC` 小酒馆与糕点店橱窗暖光、`#8FC4FF` 湿鹅卵石倒影霜光），架构 24+ 个模块化 TypeScript 文件：(1) **宏伟对称的奥斯曼大道与纪念碑式泛光凯旋门** —— 华丽的新古典主义石灰岩立面配曼萨尔屋顶、锻铁阳台、发光的糕点店与精品店节日展示橱窗、红色天鹅绒咖啡馆遮阳篷、复古华莱士风格街灯，以及一座锚定灭点的纪念碑式雕塑泛光石灰岩凯旋门；(2) **18 个绯红与金色发光树冠与鲜活街道** —— 1,800+ 个实例化闪烁 LED 瀑布灯缠绕在 18 棵冬季树木上（`Crimson & Gold`、`Champagne Lumiere`、`Midnight Sapphire`），光泽湿鹅卵石大道上行驶着 8 辆动画复古欧式轿车，暖金色前灯与红宝石色尾灯在路面反射，漫步的巴黎行人，发光的头顶 `[AVENUE_GREETING]` 拱形横幅，以及 900+ 片飘落的 3D 雪花；(3) **5 个电影级相机机位与自动化 20s 导演剪辑** —— `Boulevard Triumphal Hero`、`Bistro Terrace POV`（越过温暖发光的咖啡馆烛光餐桌，径直望向雪中灯火通明的大道！）、`Classic Sedan Cruise`、`Patisserie Vitrine Dolly` 和 `Haussmann Aerial Drone`；(4) **程序化法国节日 Musette 手风琴与 Chanson 钢琴 Web Audio** + 实时 `Snowfall`、`Canopy Sparkle`、`Traffic Tempo` 和 `#gift=` 个性化横幅；以及 (5) **20s 60fps 巴黎冬日电影 `.webm` 与 2x 复古巴黎明信片 PNG 导出**！

- 受众：旅行浪漫主义者、电影创作者、奢侈品牌，以及想要送出令人惊叹的雪中巴黎圣诞电影体验的赠礼者。
- 目标：将观者直接带到雪中的巴黎鹅卵石路上，沿着发光的红宝石与金色树隧道望向灯火通明的凯旋门。
- 基调：巴黎高级定制冬日浪漫：温暖的石灰岩光辉、天鹅绒般的绯红灯光、湿鹅卵石倒影，以及怀旧的手风琴和弦。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/paris/ 下构建 24+ 个模块化 TypeScript 文件（haussmannAvenue.ts 石灰岩立面、孟莎式屋顶、咖啡馆遮阳篷、糕点店橱窗与湿润的鹅卵石大道，triumphalArch.ts 纪念碑式泛光石灰岩凯旋门，带雕刻饰带浮雕，champsTrees.ts 18 棵树，跨 3 套调色板的 1,800+ 实例化 LED 灯，parisTraffic.ts 复古轿车，带前灯/尾灯反射 + 漫步的冬季行人 + 900+ 雪花 + 实时 `[AVENUE_GREETING]` 横幅，parisEngine.ts Three.js 控制器，pixelRatio <= 1.5、OrbitControls、5 个电影摄像机 & 20s 自动导演剪辑），src/audio/（chansonAudio.ts Web Audio 法式 musette 手风琴、温暖 chanson 钢琴 & 远处钟声 + MediaStreamDestination），src/store/（parisStore.ts 带 #gift= 编码/解码），src/exporters/（exportParisFilm.ts 20s 60fps Cinema WebM + 2x Parisian Postcard PNG），以及 src/components/（ParisHeader.tsx、ParisViewport.tsx、DirectorDock.tsx、BannerGiftDrawer.tsx、ExportModal.tsx）。
  - 立即以 'Crimson & Gold' 下的 'Boulevard Triumphal Hero' 打开，框住通向发光凯旋门的明亮对称树冠。
  - 当 WebGL2 不可用时，包含丰富的插画式 Canvas2D 回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。

## 变量
- [AVENUE_NAME] — 巴黎大道标题（默认值："Avenue Lumiere"）。虚构的巴黎冬日林荫大道
- [AVENUE_GREETING] — 发光街道横幅（默认值："JOYEUX NOEL · CAMILLE"）。渲染在巴黎林荫大道上方的发光横幅
- [SENDER_NAME] — 明信片署名（默认值："Lucas & Claire"）。署名于纪念版巴黎节日明信片上
- [CARD_WISH] — 节日明信片祝福语（默认值："Golden boulevards, quiet snow, and unforgettable winter evenings."）。印在导出的明信片上
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/paris-champs-christmas-light-cinema（默认值：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/paris-champs-christmas-light-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
