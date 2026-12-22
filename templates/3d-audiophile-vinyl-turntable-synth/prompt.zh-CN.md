> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 发烧友黑胶唱机合成器

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
为 [BRAND_NAME] 打造一台极富感官魅力与机械触感的 3D 发烧友黑胶唱机合成器，正在播放由「[ARTIST_NAME]」演绎的「[ALBUM_TITLE]」（「[DECK_SPEC]」）。将这台直驱黑胶唱机置身于私密温暖的 Hi-Fi 听音室之中（`#120F0D` 暖调声学炭黑、泛光真空电子管琥珀 `#F59E0B`、频闪测速灯绯红 `#EF4444`、拉丝香槟铝与油润胡桃木底座，柔和微尘在暖色顶灯聚光下缓缓浮游）：（1）**照片级 Three.js 直驱唱机与胆机唱放**——倒角唱机底座（`油润北美胡桃木`、`拉丝银铝`、`哑光黑曜石板`、`中古奶油白`）、厚重斜边铝合金转盘配发光红色光学频闪灯塔，精准照亮盘缘同步转动的频闪测速点；**自定义各向异性同心微沟 180g 黑胶着色器**，在 `经典墨黑`、`半透琥珀彩胶`、`钴蓝大理石泼墨`、`翡翠半透彩胶` 与 `香槟金典藏压片` 上折射出逼真的双蝴蝶结形高光光带；清晰可实时编辑的圆形**唱片中心纸标 `CanvasTexture`**，印有专辑名、艺术家、A 面、转速与定制几何厂牌图案；精密铰接**万向 S 形镀铬唱臂**配备针压配重环、抗滑旋钮、白色循迹照明 LED 以及柔顺的液压举臂杆升降物理，平稳落针于沟槽半径；旁边并置一台紧凑型**发光真空管唱头放大器**，双枚暖琥珀背光模拟 VU 表针随 L/R 立体声输出实时跳动！；（2）**4 首原创程序化录音室黑胶曲目（100% Web Audio 合成——零外部 MP3！）**——`Side A1：午夜爵士电钢三重奏`（行走低音提琴、温暖 Rhodes 七和弦、爵士鼓刷摇摆）、`Side A2：雨夜 Lo-Fi 磁带节拍`（复古慵懒和弦、柔和闷音底鼓与军鼓、磁带抖晃）、`Side A3：暮色都市流行律动`（拍弦合成贝斯、晶莹电钢分解和弦）与 `Side A4：毛毡钢琴氛围夜曲`（温润和声铺底与毛毡琴槌敲击）——全部曲目均经由实时**黑胶模拟效果链**处理：可调 `黑胶炒豆与爆音`、`电子管暖度过载`、`磁带抖晃 Wow/Flutter`、`33⅓ ↔ 45 RPM` 与 `±8% 音高推子`，同步平滑改变物理转盘转速与音乐音高/速度！；（3）**真实触感的物理刹停、液压落针与搓盘交互**——点击 `启动 / 停止` 以真实惯性平滑加减速并伴随音高滑移，点击 `举臂杆` 柔和抬起/放下唱针，沿黑胶半径点击即可顺畅切轨至第 1–4 曲，更支持**直接在旋转中的 3D 黑胶转盘上拖拽**，实时物理减速、倒转或搓盘，并触发同步音频弯音与惯性回弹！；（4）**实时定制黑胶压片与纸标工坊**——实时修改专辑名称、艺术家姓名、纸标风格（`瑞士极简`、`蓝调几何`、`日式侧标环`、`复古牛皮纸`）、黑胶彩胶压片、底座材质以及灯光氛围（`温暖听音酒吧`、`日光唱片行`、`午夜胆机微光`）；以及（5）**20 秒黑胶旋转音乐短片导演与真实离线导出**——自动化 4 镜头电影环绕运镜（`00:00 落针唱头微距 → 00:05 各向异性沟槽流光横移 → 00:10 胆机前级 VU 指针特写 → 00:15 俯拍旋转黑胶片名定格`），支持离线 `MediaRecorder` 导出 `.webm` 音乐短片（画面 + 完整黑胶合成音轨！）、2x 黑胶专辑样机 `.png`（`1:1` 或 `16:9`）以及压片参数 JSON 导出。

- 目标受众：独立音乐人、黑胶藏家、Lo-Fi 与音乐短视频创作者、音响发烧友以及痴迷触感 3D 交互的探索者。
- 目标：打造网页上最温润、最具机械触感的 3D 旋转黑胶唱机与程序化音乐工作室——让用户按下启动键，目睹唱臂缓缓落入流光微沟，聆听暖胆爵士与细碎炒豆声，亲手搓动转盘，并一键导出 20 秒 WebM 音乐短片。
- 语气风格：中古日式 Hi-Fi 爵士听音酒吧质感——温润发光的琥珀真空管、沉稳精加工金属与充满怀旧温度的模拟沟槽氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 架构 28–36+ 个清晰拆分的 TypeScript 模块，覆盖 src/turntable/（records.ts 4 首原创多轨乐曲编排与和弦进行；pressingPresets.ts 5 款彩胶压片、4 种底座饰面与 4 款纸标主题；physicsState.ts 配重转盘角惯性、音高推子、33/45 RPM、唱臂径向循迹与举臂杆阻尼）、src/scene/（vinylShader.ts 自定义各向异性同心微沟高光与泼墨/大理石 GLSL 着色器；labelCanvas.ts 清晰可编辑圆形唱片纸标 CanvasTexture 生成器；deckGeometry.ts 胡桃木/铝底座、带发光频闪灯的斜边频闪转盘、精密万向 S 形唱臂、配重块、唱头及带实时 VU 指针的发光真空管唱放；loungeBackdrop.ts 暖木声学格栅墙、聚光浮尘粒子与 3 种听音氛围；turntableEngine.ts Three.js 60fps 主循环、转盘直接射线搓盘/刹停物理、20 秒音乐短片镜头样条与 preserveDrawingBuffer）、src/audio/（vinylSynth.ts 4 首程序化 Web Audio 录音室编曲 + 黑胶炒豆爆音发生器 + 电子管饱和器 + 抖晃调制 + 实时 L/R RMS VU 表取样 + MediaStreamDestination）、src/exporters/（webmMusicReel.ts + albumMockupPng.ts）以及 src/components/（TopBar.tsx, TurntableViewport.tsx, DeckControls.tsx, PressingInspector.tsx, ReelTimeline.tsx, ExportModal.tsx）。
  - 首屏默认定格在流光温润、触感极致的 3/4 听音酒吧微距构图：半透琥珀/泼墨 180g 彩胶在暖光下旋转并折射出双蝴蝶结形微沟反光，镀铬 S 形唱臂稳稳落在第 1 曲，铝转盘边缘亮起红色频闪测速点，背景双枚琥珀真空管 VU 表泛着柔和暖光！
  - 在 1440x900、1920x1080 与 390x844 移动端运行全面的 Playwright 验证，测试启停电机惯性、举臂杆抬落、33⅓ ↔ 45 RPM 切换、全部 4 首曲目、全部 5 种黑胶压片、实时编辑 3D 纸标上的专辑名/艺术家、底座饰面切换、20 秒短片导演模式及导出弹窗，全程保持零控制台或 WebGL 报错。

## 变量
- [BRAND_NAME] — Hi-Fi 音响品牌（默认值：「声韵唱机」）。虚构唱机制造商名称
- [ALBUM_TITLE] — 默认黑胶专辑名（默认值：「午夜录音室 · 第四辑」）。印在唱片中心纸标上的专辑标题
- [ARTIST_NAME] — 默认唱片艺术家（默认值：「空青三重奏 · 模拟母带」）。印在唱片中心纸标上的演出署名
- [DECK_SPEC] — 硬件规格徽标（默认值：「直驱 · 33⅓ / 45 RPM · 胆机 VU 表」）。唱机特性标签
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-audiophile-vinyl-turntable-synth 的小型「Template by VibeFather」署名链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你使用了自定义变量值，请同步改写所有标题、段落、标签与画面文案——保持相近长度、语气与结构；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-audiophile-vinyl-turntable-synth?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
