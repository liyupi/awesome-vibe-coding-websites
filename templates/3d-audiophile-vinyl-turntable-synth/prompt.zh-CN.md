> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 发烧级黑胶唱机合成器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND_NAME] 打造一台极其性感、富有触感的 3D 发烧级黑胶唱机合成器，播放 '[ARTIST_NAME]' 的 '[ALBUM_TITLE]'（'[DECK_SPEC]'）。将这台直驱唱机置于一间私密、温暖的 hi-fi 聆听休息室中（`#120F0D` 暖调声学炭黑、发光的真空管琥珀色 `#F59E0B`、频闪测速灯的绯红色 `#EF4444`、拉丝香槟铝与涂油胡桃木底座、漂浮的柔和尘埃微粒捕捉着温暖的头顶聆听聚光灯）：(1) **照片级真实感 Three.js 直驱唱机与电子管前级** —— 倒角底座（`Oiled American Walnut`、`Brushed Silver Aluminum`、`Matte Obsidian Slate`、`Cream Mid-Century`），厚重的倒角铝制转盘，配有发光的红色光学频闪塔，照亮转盘边缘同步的频闪测速点，**自定义各向异性同心纹路 180g 黑胶着色器**，在 `Classic Jet Black`、`Translucent Amber Wax`、`Cobalt Marble Splatter`、`Emerald Translucent` 和 `Champagne Gold Collector` 压片之上营造出真实的双领结形高光反射，清晰可编辑的圆形 **中心唱片标签 `CanvasTexture`**，显示专辑标题、艺术家、A 面、RPM 与定制的几何标签图案，铰接式 **万向 S 形镀铬唱臂**，配有配重旋钮、防滑旋钮、白色循迹目标 LED，以及平滑的液压升降杆下落/抬升物理效果，干净地移动到纹路半径上，另有一台配套的紧凑型 **发光真空管唱头前级** 就放在唱机旁边，双背光暖琥珀色模拟 VU 指针随 L/R 立体声输出实时跳动！；(2) **4 首原创程序化录音室曲目（100% Web Audio 合成 —— 零外部 MP3！）** —— `Side A1: Midnight Jazz Rhodes Trio`（行走式低音提琴、温暖的 Rhodes 七和弦、刷擦镲片摇摆）、`Side A2: Rainy Lo-Fi Tape Beats`（蒙尘的柔和和弦、微妙的闷音底鼓/军鼓、磁带抖动/颤动）、`Side A3: Twilight City-Pop Groove`（slap 合成器贝斯、闪耀玻璃质感的电钢琴琶音）以及 `Side A4: Felt-Piano Ambient Nocturne`（温暖的和声铺底与毛毡琴槌）—— 全部经过实时 **黑胶模拟链路**：可调节的 `Vinyl Crackle & Dust Pop`、`Tube Warmth Drive`、`Tape Wow/Flutter`、`33⅓ ↔ 45 RPM` 与 `±8% Pitch Fader`，同时平滑地改变物理转盘转速和音乐音高/速度！；(3) **触感物理转盘刹车、唱针下落与搓碟交互** —— 点击 `Start / Stop` 让沉重的转盘随音高滑移平滑加速/减速，点击 `Cue Lever` 轻柔地抬起/放下唱针，沿黑胶半径点击可平滑跳转到曲目 1–4，并且 **直接在旋转的 3D 黑胶转盘上拖动** 会物理性地减慢/倒转/搓动唱片，伴随响应式音频弯音与惯性释放！；(4) **实时自定义黑胶压片与标签工作室** —— 编辑专辑标题、艺术家名称、标签风格（`Swiss Minimal`、`Blue Note Geometric`、`Japanese Obi Ring`、`Archival Kraft`）、黑胶蜡质压片、底座材质与灯光氛围（`Warm Listening Lounge`、`Daylight Record Shop`、`Midnight Tube Glow`）；以及 (5) **20 秒旋转黑胶音乐短片导演与真实离线导出** —— 自动化 4 镜头电影式环绕（`00:00 Cue Drop Stylus Macro → 00:05 Anisotropic Groove Reflection Sweep → 00:10 Tube Preamp VU Meter Close-Up → 00:15 Overhead Spinning Vinyl Title Lock`），导出真正的离线 `MediaRecorder` `.webm` 音乐短片（画面 + 完整黑胶合成音频！）、2x 黑胶专辑样机 `.png`（`1:1` 或 `16:9`）以及 JSON 压片规格导出。

- 受众：独立音乐人、黑胶收藏者、lo-fi / 音乐短片创作者、发烧友，以及热爱触感 3D 交互的人。
- 目标：打造网络上最温暖、最具触感的 3D 旋转黑胶唱机与程序化音乐工作室——让用户按下 Start，看着唱臂滑入闪烁的微纹路，听到温暖的电子管爵士 + 爆豆声，物理性地搓动转盘，并导出 20 秒的 WebM 音乐短片。
- 基调：中世纪日本 hi-fi 聆听酒吧：发光的琥珀色真空管、厚重的机加工金属、温暖的模拟纹路怀旧感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/turntable/ 下架构 28–36+ 个清晰分离的 TypeScript 模块（records.ts 4 首原创多轨音乐作品与和弦进行，pressingPresets.ts 5 种黑胶压片、4 种底座饰面与 4 种标签主题，physicsState.ts 加权转盘角惯性、音高推子、33/45 RPM、唱臂径向循迹与抬臂杆阻尼），src/scene/（vinylShader.ts 自定义各向异性同心微沟槽高光与泼溅/大理石 GLSL 着色器，labelCanvas.ts 清晰可编辑的圆形唱片标签 CanvasTexture 生成器，deckGeometry.ts 胡桃木/铝制底座、带发光频闪灯的倒角频闪转盘、精密万向 S 形唱臂、配重、唱头与带实时 VU 指针的发光真空管唱头放大器，loungeBackdrop.ts 温暖声学格栅墙、漂浮聚光灯尘埃与 3 种聆听氛围，turntableEngine.ts Three.js 60fps 循环、直接转盘射线投射刮擦/制动物理、20s 音乐卷轴相机样条与 preserveDrawingBuffer），src/audio/（vinylSynth.ts 4 套程序化 Web Audio 录音室音乐编排 + 黑胶爆裂/噼啪声生成器 + 电子管饱和器 + 抖晃 + 实时 L/R RMS VU 表采样 + MediaStreamDestination），src/exporters/（webmMusicReel.ts + albumMockupPng.ts），以及 src/components/（TopBar.tsx、TurntableViewport.tsx、DeckControls.tsx、PressingInspector.tsx、ReelTimeline.tsx、ExportModal.tsx）。
  - 以明亮、超触感的 3/4 聆听吧微距构图打开预合成场景，Translucent Amber / Splatter 180g 黑胶在温暖聚光灯领结形沟槽反射下旋转，镀铬 S 形唱臂落在 Track 1 上，铝制转盘边缘的发光红色频闪点，以及双琥珀色真空管 VU 表温暖背景！
  - 在 1440x900、1920x1080 和 390x844 移动端上运行详尽的 Playwright 验证，测试 Start/Stop 电机惯性、Cue Lift/Drop、33⅓ ↔ 45 RPM、全部 4 首曲目、全部 5 种黑胶压片、在 3D 唱片标签上实时编辑 Album Title/Artist、底座饰面、20s Reel Director 模式，以及 Export 模态框，且控制台或 WebGL 错误为零。

## 变量
- [BRAND_NAME] — 高保真音响品牌（默认：“KlangDeck”）。虚构的唱机制造商名称
- [ALBUM_TITLE] — 默认黑胶专辑标题（默认：“NOCTURNE SESSIONS · VOL. IV”）。印在唱片中心标签上的标题
- [ARTIST_NAME] — 默认唱片艺术家（默认：“SORA TRIO · ANALOG MASTER”）。唱片中心标签上的艺术家署名
- [DECK_SPEC] — 硬件规格徽章（默认：“Direct Drive · 33⅓ / 45 RPM · Tube VU”）。唱机功能标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-audiophile-vinyl-turntable-synth（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-audiophile-vinyl-turntable-synth?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
