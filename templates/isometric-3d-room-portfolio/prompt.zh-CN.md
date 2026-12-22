> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 等距 3D 房间作品集

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为开发者打造的单页个人作品集，以一间温馨的低多边形等距 3D 房间作为舞台。房间填满整个屏幕；书架、书桌显示器、吉他与墙面信箱本身就是导航入口。悬停时物件轻浮并弹出标签，点击后镜头平滑推近该物件并打开「关于我」「项目」「音乐」或「联系我」面板；轻点台灯则能让房间在柔粉昼间与深蓝夜色之间自由切换。

- 受众：正在考察 [BRAND] 作品的招聘官、工作室负责人与潜在客户，以及乐于把玩并分享有趣作品集的同行开发者。
- 目标：在十秒内让 [BRAND] 令人过目难忘，清晰展示四个过硬项目，并促成访客复制邮箱或点击「写一封邮件」。
- 语气：温暖、俏皮且精准：一座整洁的微缩玩具模型，配以真诚、具体的第一人称文案。句式简短、数字扎实，杜绝空洞热词。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react（MIT）、react-dom（MIT）、three（r16x）（MIT）、@react-three/fiber 8（兼容 React 18）（MIT）、@react-three/drei 9（RoundedBox、Html、Sparkles、ContactShadows）（MIT）、gsap 3（GSAP Standard License，免费且允许商用）、lucide-react（ISC）、tailwindcss（MIT）、postcss（MIT）、autoprefixer（MIT）、vite（MIT）、@vitejs/plugin-react（MIT）、typescript（Apache-2.0）、@types/three（MIT）、@fontsource-variable/fredoka（OFL-1.1）、@fontsource-variable/figtree（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。项目根目录仅设单个 HTML 页面：`index.html`（入口 `src/main.tsx`），`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`，`<title>[BRAND] — [ROLE]</title>`。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, chunkSizeWarningLimit: 1500 }`。不要将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content` 设为 `['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将全部设计色值扩展为 kebab-case 键名（`peach`、`lavender`、`coral`、`butter`、`lilac`、`leaf`、`shelf`、`wood`、`ink`、`ink-muted`、`panel`、`panel-night`、`night-text`、`screen-ink`、`screen-glow`、`lamp`、`hairline`），`fontFamily` 设为 `display: ['Fredoka Variable', 'system-ui', 'sans-serif']`、`sans: ['Figtree Variable', 'system-ui', 'sans-serif']`、`mono: ['JetBrains Mono', 'ui-monospace', 'monospace']`。夜间模式通过在 `<html>` 上切换 `'night'` 类名实现（`darkMode: 'class'`）。
  - `src/fonts.ts` 导入 `'@fontsource-variable/fredoka'`、`'@fontsource-variable/figtree'`、`'@fontsource/jetbrains-mono/400.css'` 与 `'@fontsource/jetbrains-mono/500.css'`；在 `main.tsx` 中导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（全部强类型文案、项目、曲目与联系行）；`src/lib/brand.ts`（`firstName`、`brandSlug`、`email`、`codeUrl`、`notesUrl`）；`src/lib/storage.ts`（带 try/catch 的安全存取，键名以 `brandSlug + ':'` 为前缀）；`src/lib/palette.ts`（昼夜配色对与光照强度）；`src/store.ts`（基于 `useSyncExternalStore` 的轻量外部状态库，维护 `focus`、`hovered`、`night`、`playing`、`trackIndex`、`elapsed` 以及 `nightMix` ref）。
  - `src/scene/` 下的 3D 组件：Stage.tsx（Canvas、相机、灯光）、CameraRig.tsx（GSAP 代理补间、默认/聚焦视口计算、尺寸响应）、Room.tsx（地板、墙面、窗户、地毯、踢脚线）、Interactive.tsx（悬停/点击包裹器）、Bookshelf.tsx、DeskSet.tsx（书桌、带 CanvasTexture 的显示器、键盘、马克杯）、DeskLamp.tsx、Guitar.tsx（ExtrudeGeometry 琴身）与 Amp.tsx、Mailbox.tsx、Decor.tsx（绿植、豆袋、转椅、挂画、串灯）、Ambient.tsx（Sparkles、云朵、星点、音符）、themed.ts（每帧根据 `nightMix` 插值材质颜色的 `useThemedColor` Hook）。
  - `src/ui/` 下的界面组件：NameChip.tsx、NavBar.tsx、NightSwitch.tsx、IntroCard.tsx、Hint.tsx、Panel.tsx、AboutPanel.tsx、ProjectsPanel.tsx（ProjectCard.tsx、含四款 SVG 图案的 Thumb.tsx）、MusicPanel.tsx（Record.tsx、Player.tsx、TrackList.tsx）、ContactPanel.tsx（CopyRow.tsx、Toast.tsx）。`src/App.tsx` 负责组合背景层、Stage 与浮层并同步 URL Hash。
  - 通过 `matchMedia('(prefers-reduced-motion: reduce)')` 检测减弱动态偏好并监听变更；经由状态库下发 `reduced` 标志，使 GSAP 时长归零并停止闲置动效。
  - 通过 `matchMedia('(hover: none)')` 检测触控设备：跳过悬停动效，轻点即直接聚焦。
  - 首次构建前，使用 `curl -L -o` 将「素材」一节列出的两张图片按准确文件名下载至 `public/images/`。构建过程本身不发起任何外部请求。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。

## 变量
- [BRAND] — 你的名字（默认：「艾莉丝·卡洛威」）。作品集主人的全名（默认虚构），驱动姓名徽章、页面标题、开场白称呼（首词）、邮箱、代码与笔记地址及本地存储键名。
- [ROLE] — 职业头衔（默认：「创意前端开发者」）。显示在姓名下方与页面标题中的简短职位。
- [LOCATION] — 所在城市（默认：「俄勒冈州波特兰」）。常驻地点，用于姓名徽章、个人简介与联系面板。
- [FOCUS] — 专注方向（默认：「交互式数据故事与趣味网页小玩具」）。用于补全「我擅长打造……」的自然短语，决定开场白与项目调性。
- [MUSIC_ALIAS] — 音乐项目名（默认：「低潮电台」）。显示在音乐面板中的虚构副业音乐名；如果你不做音乐，可将面板保留为虚构曲目组成的「写代码时听的歌单」。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/isometric-3d-room-portfolio 的小号「Template by VibeFather」链接（默认：保留；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你替换了变量值，请同步改写所有标题、段落、标签与画面说明——保持相近篇幅、语气与结构。布局、配色、排版与动效均严格按规范保留。
请将全部文案、图片路径与链接集中放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件。

## 设计规范
### 色彩
- 昼间背景顶色 `#FDE8D7` — 画布后方白天页面渐变的顶部色标（蜜桃色）。
- 昼间背景底色 `#E4E0F6` — 画布后方白天页面渐变的底部色标（薰衣草紫）。
- 夜间背景顶色 `#121836` — 夜间背景渐变的顶部色标。
- 夜间背景底色 `#2B2459` — 夜间背景渐变的底部色标。
- 左侧墙面 昼 / 夜 `#F6E6D3 / #3A3F6E` — 左墙（x = -5 平面）的白天与夜晚配色。
- 右侧墙面 昼 / 夜 `#EFD7C0 / #30355F` — 右墙（z = -5 平面），略深于左墙以形成体积明暗。
- 地板 昼 / 夜 `#D8B28C / #3C3452` — 地板顶面；地板侧边与厚缘使用 `#B98F69` / `#2A2440`。
- 地毯 `#9DCBB6` — 圆形地毯；夜间色调 `#4A6B78`。
- 原木 `#C98D5E` — 桌面、书架外框、画框、椅面；桌腿使用更深的木色 `#A26C43`。
- 书架蓝 `#8FA7D6` — 书架柜体与墙面信箱主体。
- 珊瑚橙 `#F08A6B` — 主强调色：信箱小旗、激活导航项、播放按钮、主行动按钮、白天模式焦点环。
- 奶油黄 `#FFD27A` — 台灯灯罩、书脊、飘浮音符粒子。
- 丁香紫 `#C8B6FF` — 书脊、豆袋沙发、项目缩略图色偏。
- 吉他琥珀 `#E9A23B` — 吉他面板；侧板与背板 `#B86B2A`，琴颈 `#7A4A2A`。
- 绿叶 `#6FAF7E` — 绿植叶片；花盆 `#E7C9B0`。
- 屏幕深墨 `#1E2238` — 显示器屏幕底色与夜间浅色徽章上的文字色。
- 屏幕荧光青 `#7CE0D3` — 显示器上的代码色条、夜间显示器点光源、夜间模式焦点环。
- 台灯暖光 `#FFC873` — 夜间台灯点光源与串灯自发光颜色。
- 昼间面板 `#FFF9F2` — 白天模式下的面板与浮层徽章表面（94% 不透明度配 12px 背景模糊）。
- 夜间面板 `#1B2047` — 夜间模式下的面板与浮层徽章表面（92% 不透明度配 12px 背景模糊）。
- 墨灰 `#2C2433` — 白天模式主文字色。
- 柔墨灰 `#6E6475` — 白天模式次级文字色；夜间次级文字色为 `#A9A6CC`。
- 夜间主文 `#F3EEFF` — 夜间模式主文字色。
- 细线灰 `#EADBCB` — 白天边框与分割线；夜间边框为 `#343B72`。

### 排版
- 展示标题：姓名徽章、面板标题、悬停标签、开场白主句：Fredoka（Fontsource variable）（OFL），字重 500/600
- 正文：个人简介、卡片文案、按钮、导航：Figtree（Fontsource variable）（OFL），字重 400/500/600
- 等宽字体：眉标、技术栈徽章、曲目时长、联系方式数值：JetBrains Mono（Fontsource）（OFL），字重 400/500

### 布局与动效
- 间距：浮层距视口边缘桌面端 24px / 移动端 16px。面板内边距桌面端 28px / 移动端 20px，面板模块间距 20px，列表内部间距 10–14px。采用 4px 基础阶梯（4、8、10、12、14、16、20、24、28、40）。
- 圆角：浮层胶囊 999px；侧面板 24px；卡片与图片 18px；缩略图 12px；3D `RoundedBox` 圆角半径 0.06–0.12 世界单位，营造圆润温软的微缩玩具质感。
- 动效：单一共享状态库驱动全站：`{ focus: null | 'about' | 'projects' | 'music' | 'contact', hovered: string | null, night: boolean, playing: boolean, trackIndex: number }`。悬停 HTML 导航项会将 `hovered` 设为与悬停 3D 物件相同的 id，实现双向联动高亮。
- 动效：缓动曲线：相机移动用 GSAP `'power3.inOut'`，悬停抬升用 `'power2.out'`，开场落位用 `'back.out(1.6)'`。CSS 过渡统一用 `cubic-bezier(0.22, 1, 0.36, 1)`。
- 动效：开场入场（每次加载仅一次）：整个房间组在 1.2s `power3.out` 内从 y = -1.2 升至 0 并由 0.92 缩至 1；随后五个交互物件（书架、书桌组、吉他、信箱、台灯）自 y = +1.5 以 70ms 错峰、0.6s `back.out(1.6)` 弹落就位。浮层徽章在 300ms 后淡入。
- 动效：闲置生机：房间组以 6s 正弦周期轻浮 y ±0.06；绿植叶片组以 3.4s 正弦轻摇 ±0.05 rad；40 颗微尘（drei `Sparkles`，size 2.5、speed 0.25、opacity 0.5，白天 `#FFFFFF`、夜间 `#FFC873`）在房间体积内缓缓漂浮；显示器光标块每 530ms 闪烁切换可见性；白天两朵代码绘制的云朵在窗外天空面缓缓滑过（40s 循环），夜间 30 颗星点微闪。
- 动效：悬停反馈（仅指针设备）：物件组在 0.25s `power2.out` 内抬升 y +0.15，其下所有网格获得 `#FFFFFF` 自发光强度 0.16（夜间为 `#FFC873` 强度 0.22），光标变为 pointer，同时在物件上方 0.5 单位弹出 drei `<Html>` 胶囊标签（Fredoka 500 15px），180ms 淡入并上移 6px。信箱小旗同步上扬 70 度；吉他轻倾 3 度。
- 动效：点击聚焦：GSAP 在 1.1s `power3.inOut` 内补间代理对象 `{ px, py, pz, tx, ty, tz, zoom }`；每帧将正交相机置于代理坐标、注视代理目标、应用代理缩放并调用 `updateProjectionMatrix()`。内容面板在相机移动进行到 350ms 时自右侧滑入（桌面端 `translateX(100%)` 至 0，耗时 450ms）或自底部升起（移动端）。点击返回/关闭或按 Escape 则逆序收回：先退面板，再回全景。
- 动效：昼夜切换：GSAP 在 0.9s `power2.inOut` 内补间单一 `nightMix` 数值（0↔1）；每帧各主题材质在昼夜双色间线性插值（`THREE.Color.lerpColors`），灯光强度在昼夜值间插值，双层背景渐变按透明度交叉淡变。台灯灯泡自发光强度由 0 升至 2.5，台灯点光源 0→18，串灯 0→1.8。界面开关滑块平移 24px，太阳/月亮图标旋转 90 度切换。
- 动效：音乐播放：音乐面板黑胶唱片匀速旋转（每 2.4s 旋转 360 度），进度条实时推进，同时房间内三枚奶油黄小音符（代码绘制平面）自音箱缓缓飘升并在 2.2s 内淡出，以 0.7s 错峰循环。
- 动效：`prefers-reduced-motion`：镜头切换与昼夜切换变为即时（时长 0），关闭开场落位、房间浮沉、绿植摇曳、Sparkles 微尘、飘浮音符与唱片旋转，面板取消滑动改为 120ms 纯透明度显现。悬停仅保留自发光高亮与标签，取消抬升。
- 图像与视觉：首屏主角就是高密度、精致的 3D 房间模型本身，因此不设首屏照片。场景中全部物件均由代码基础几何体搭建（drei `RoundedBox`、方盒、圆柱、球体、基于二维轮廓的 `THREE.ExtrudeGeometry`），采用哑光 `meshStandardMaterial`（roughness 0.85，metalness 0）与柔和阴影。挂画、显示器屏幕与项目缩略图均为代码绘制（CanvasTexture 或内联 SVG）的同色系抽象几何：绝不出现真实海报、专辑封面、Logo 或可读品牌字样。全站仅有的两张照片位于「关于我」面板内，为 AI 生成的虚构主人肖像（半身人像与俯肩办公照），色调与房间的柔蜜桃与薰衣草粉彩完全统一。

## 页面与区块
### 3D 房间（单页配四个抽屉面板）（`index.html`）
1. **内容文件与改写规则** — 以下文案基于默认值编写（[BRAND] = 艾莉丝·卡洛威，[ROLE] = 创意前端开发者，[LOCATION] = 俄勒冈州波特兰，[FOCUS] = 交互式数据故事与趣味网页小玩具，[MUSIC_ALIAS] = 低潮电台）。将所有字符串、数字、项目、曲目与联系方式集中存入 `src/content.ts` 并由组件读取。派生值定义在 `src/lib/brand.ts`：`firstName` 取 [BRAND] 首词（或中文名）；`brandSlug` 由 [BRAND] 转为小写、去除重音并将非字母数字段替换为 `-`（中文品牌可提供拼音或自定义英文 slug）；`email = 'hello@' + brandSlug 去除连字符 + '.dev'`；`codeUrl = 'github.com/' + brandSlug`；`notesUrl = brandSlug 去除连字符 + '.dev/notes'`；所有 localStorage 键均加 `brandSlug + ':'` 前缀。若任一变量变更，须同步改写开场白、简介、四项趣闻、技术栈徽章、「此刻动态」、四个项目（名称、简介、角色、成果指标、三条详情与缩略图母题）、音乐简介、EP 名与六首曲目名，使其贴合新人物且保持相同结构与数量（4 项趣闻、8 枚技术栈徽章、3 条动态、4 个各含 3 条详情的项目、6 首曲目、4 行联系方式）。所有人物与经历均为虚构，严禁使用真实雇主、客户、艺人或歌曲。
   布局：非可见区块，用于规范内容存储与变量改写方式。
2. **舞台：全屏画布与昼夜背景** — 页面为单一固定全视口舞台（`100dvh`、`overflow: hidden`、页面本身不滚动）。透明的 R3F `<Canvas>` 后方叠放两层绝对定位渐变背景：白天为 `linear-gradient(180deg, #FDE8D7 0%, #E4E0F6 100%)` 叠加位于 `50% 40%` 的柔白径向高光 `rgba(255,255,255,0.55)`；夜间为 `linear-gradient(180deg, #121836 0%, #2B2459 100%)` 叠加位于 `50% 45%` 的径向微光 `rgba(124,224,211,0.08)`。夜间层透明度跟随 `nightMix`。悬浮房间下方铺设一枚柔和椭圆接触阴影（drei `ContactShadows`，opacity 0.35、blur 2.6、far 4、color `#6B5A7A`）。页面 `<title>`：`[BRAND] — [ROLE]`。若浏览器不支持 WebGL，仍渲染渐变背景、浮层 UI 与全部面板，并显示小卡片「你的浏览器无法绘制 3D 房间，但所有内容都可以通过上方菜单浏览。」，导航按钮照常打开各面板。
   布局：Canvas 使用正交相机、扁平映射（`NoToneMapping`）、开启柔和阴影（`PCFSoftShadowMap`）、`dpr` `[1, 2]`、抗锯齿。全景机位：`position (20, 18, 20)`，`lookAt (0, 1.6, 0)`，`near 0.1`，`far 200`。默认缩放桌面端为 `Math.min(innerWidth / 18, innerHeight / 15)`，768px 以下为 `innerWidth / 15.5`，窗口缩放时重算；移动端全景目标微调至 `(0, 2.4, 0)`，让房间稳居底部导航栏上方的 60% 区域。不启用 `OrbitControls`，视角保持固定。
   动效：背景双层随 `nightMix` 交叉淡变。房间入场与闲置微浮见「设计规范」动效说明。
3. **房间本体：结构、灯光与陈设** — 世界单位，Y 轴朝上，地板顶面位于 y = 0。地板：`RoundedBox` 10.6 × 0.5 × 10.6（圆角 0.12），居中于 `(0, -0.25, 0)`，顶面用地板色，外侧以略大一圈的方盒呈现深色厚边。左墙：方盒 0.4 × 6 × 10.6 位于 `(-5.1, 3, 0)`。右墙：方盒 10.6 × 6 × 0.4 位于 `(0, 3, -5.1)`。沿两面墙底边加 0.12 高的原木踢脚线。左墙窗户居中于 `(-4.88, 3.6, 0.6)`：厚 0.12 的原木窗框（宽 2.4 × 高 2.0）、十字窗格、深 0.18 的窗台；窗后天空面在白天 `#BFE3F5` 与夜间 `#1A2250` 间插值，白天飘过两朵代码绘制的圆润白云，夜间闪烁 30 颗细小星点。圆形地毯：半径 3、高 0.04 的圆柱位于 `(0.4, 0.02, 0.4)`，内嵌半径 2.3 的浅一阶同色内环。右墙书桌上方挂画位于 `(-1.6, 4.1, -4.88)`：1.6 × 1.2 原木画框配 512×384 `CanvasTexture` 抽象构图（奶油底、一枚珊瑚橙圆、半枚丁香紫半圆、一道奶油黄弧线与三条墨灰细线）；旁侧 `(1.5, 4.2, -4.88)` 挂一幅 0.6 × 1.4 窄框三色竖条画（绿叶、书架蓝、珊瑚橙）。落地绿植位于 `(4.1, 0, -4.1)`：圆柱花盆（底半径 0.45、高 0.8、顶半径 0.5）、泥土圆盘，七片由扁球缩放（0.25 × 0.05 × 0.6）而成的绿叶呈扇形插在细茎上。豆袋沙发位于 `(2.9, 0, 1.9)`：半径 1、按 `(1, 0.6, 1)` 压扁的丁香紫球体。书桌转椅位于 `(0.4, 0, -2.6)`：原木座面 `RoundedBox` 1.1 × 0.15 × 1.1（y = 1.0）、靠背 1.1 × 1.1 × 0.12、中央圆柱气压杆与五爪细方条底座。串灯：沿右墙顶部自 x = -4.6 至 4.6、y ≈ 5.6 悬垂 14 颗半径 0.07 的小球（挂点间下垂 0.25），奶油黄、珊瑚橙与屏幕荧光青交替排布，仅在夜间自发光并各自按独立相位微闪（强度 0.8–1.8，周期 2–3.5s）。
   布局：灯光配置。白天：`hemisphereLight`（天光 `#FFF4E6`、地光 `#C9B8E8`、强度 1.15）、投射阴影的 `directionalLight` `#FFFFFF`（强度 1.7、位于 `(8, 14, 6)`、mapSize 2048、阴影相机 ±9、bias -0.0004、radius 4）、`ambientLight` 0.25。夜间：半球光插值至（`#3B4A8F`、`#1A1533`、0.35），方向光插值至 `#8FA8FF` 强度 0.35（穿窗月光），台灯灯头处开启 `#FFC873` 点光源（强度 18、distance 9、decay 2、`castShadow`），显示器正前方开启 `#7CE0D3` 点光源（强度 3、distance 3）。全部家具投射并接收阴影；墙面与地板接收阴影。
   动效：绿植摇曳、云朵/星辰、串灯闪烁与微尘均按「设计规范」动效执行。
4. **交互物件（空间导航）** — 五个可点击分组，各自包裹在 `<Interactive id>` 中统一处理指针移入/移出/点击（`stopPropagation`）、悬停抬升、自发光高亮、标签与指针样式。1）书架 → 关于我，标签「关于我」：靠左墙立于 `(-4.4, 0, 3.0)`，深 1.0 × 高 4.0 × 宽 2.4 的书架蓝柜体配原木顶板与四层隔板；书本为宽 0.18–0.32、高 0.6–0.95 的珊瑚橙、奶油黄、丁香紫、绿叶、奶油白与墨灰方盒，数本斜倚 12 度，一摞平放；顶板摆一盆迷你多肉与一只无数字双针小圆钟。聚焦目标 `(-4.1, 2.2, 3.0)`，聚焦缩放 ×2.1。2）书桌组 → 项目，标签「精选项目」：靠右墙立于 `(0.4, 0, -4.1)`：y = 1.6 处的 3.4 × 0.16 × 1.6 原木 `RoundedBox` 桌面与四条深木腿；矮底座显示器：`#F3EEFF` 外壳 `RoundedBox` 1.8 × 1.1 × 0.1，屏幕面 1.64 × 0.94 贴 512×294 代码编辑器 `CanvasTexture`（`#1E2238` 底色，12 行长度与缩进各异的屏幕荧光青、珊瑚橙、丁香紫与奶油黄圆角代码条，配细窄左侧行号槽），另叠一块独立闪烁光标面片。无标简约键盘板（阵列微凸按键）、珊瑚橙马克杯（圆柱+圆环手柄）、两本叠放的笔记本。整套书桌组作为统一点击目标。聚焦目标 `(0.4, 2.3, -4.0)`，缩放 ×2.4。3）吉他 → 音乐，标签「音乐角落」：一把简约木吉他斜靠左墙后角 `(-4.5, 0, -3.4)`，琴背以 14 度倚墙。琴身由葫芦形 2D `Shape`（半径 0.55 与 0.68 双圆以贝塞尔腰线衔接）经 `ExtrudeGeometry` 挤出厚 0.28、倒角 0.04，琥珀面板配深色背侧板；深色音孔圆盘；琴桥条；0.16 × 1.5 × 0.08 深木琴颈配 5 道细品丝；朴素梯形琴头配六枚微圆柱弦钮，无任何 Logo 或可辨识品牌造型。旁放一只 0.9 × 0.8 × 0.6 墨灰小音箱，带编织网罩与两枚旋钮。聚焦目标 `(-4.2, 1.6, -3.2)`，缩放 ×2.3。4）信箱 → 联系我，标签「联系我」：挂于右墙 `(3.6, 2.8, -4.7)`：书架蓝圆顶盒（方盒加半圆柱，宽 0.7 × 高 0.6 × 深 0.9）、门缝细线、悬停上翻的细杆珊瑚橙小旗以及露出一角的白色信封。聚焦目标 `(3.6, 2.8, -4.4)`，缩放 ×2.8。5）台灯 → 切换昼夜（不打开面板），标签「开灯」/「关灯」：置于桌面 `(1.7, 1.68, -4.4)`：圆形底座、球形关节连接的两段细圆柱灯臂、朝显示器微倾的奶油黄圆锥灯罩，内嵌自发光暖光灯泡球。点击不移动镜头，直接切换昼夜并播放 120ms 轻按回弹（灯罩下压 0.05）。
   布局：相机聚焦算法：保持与全景相同的视线方向；代理机位 = `target` + 沿全景方向归一化的 `(20, 18, 20) × 0.5` 偏移；`zoom = homeZoom × factor`。桌面端（右侧打开 440px 面板）将目标沿相机屏幕右向量 `(1, 0, -1)/√2` 偏移 `(440 / 2) / zoom` 世界单位，使物件正好落在面板左侧可视区正中。移动端将目标沿相机上向量偏移 `(0.36 × innerHeight) / zoom`，使物件稳居底部抽屉上方三分之一处。聚焦状态下点击空白处或地板即可关闭面板。
   动效：悬停与聚焦严格按「设计规范」执行。聚焦期间除台灯外其余物件暂停悬停响应。
5. **浮层界面：姓名徽章、导航、昼夜开关与提示** — 左上角姓名徽章：「[BRAND]」（Fredoka 600，20px）下接「[ROLE] · [LOCATION]」（Figtree 500，13px，次级色）。右上角：HTML 导航栏（按钮「关于我」「项目」「音乐」「联系」，配 Lucide 图标：`UserRound`、`Monitor`、`Guitar`、`Mail`）与昼夜开关（56 × 32 胶囊，滑块内显示 Lucide `Sun` 或 `Moon`，`aria-label` 为「关灯进入夜间模式」/「开灯回到白天模式」，`role="switch"`，`aria-checked`）。左下角开场卡片（仅桌面端，最大宽 360px，面板打开时隐藏）：眉标「一座装满作品集的房间」（JetBrains Mono 500，11px，字距 0.12em，珊瑚橙），主句「你好，我是 [firstName]。我专注打造 [FOCUS]。」（Fredoka 600，28px，行高 1.15），提示行「点击房间里任意物件凑近看看，或直接使用右上角菜单。」（Figtree 400，15px，次级色）。右下角操作提示徽章（桌面端，首次聚焦后自动隐藏）：Lucide `MousePointerClick` +「悬停探索 · 按 Esc 退回全景」。
   布局：浮层容器设 `pointer-events-none`，内部徽章设 `pointer-events-auto`，桌面端距边缘 24px。徽章表面采用面板底色（白天 `#FFF9F2` 94% / 夜间 `#1B2047` 92%）、12px 背景模糊、1px 细线边框，导航与开关圆角 999px、卡片圆角 20px、阴影 `0 10px 30px rgba(44,36,51,0.10)`。导航按钮高 40px、左右内边距 14px、Figtree 600 14px，当前激活态珊瑚橙填充白字，悬停态细线色微染。768px 以下：姓名徽章留驻左上（距边 16px），开关留驻右上，导航栏转为底部居中固定栏（距底 16px，4 个宽 64px 的上图下文按钮），隐藏开场卡片与右下提示，在首次点击前于底栏上方显示单行提示「轻点房间物件凑近查看」。
   动效：徽章在开场动画后淡入。导航悬停同步触发 3D 物件高亮。清晰焦点环：2px 珊瑚橙（夜间为屏幕荧光青），偏移 2px。
6. **面板外壳与 Hash 路由** — 由单一 `<Panel>` 组件渲染当前激活分区。头部：JetBrains Mono 眉标（如「ABOUT」「PROJECTS · 4」「MUSIC」「CONTACT」）、Fredoka 600 32px 标题与 40px 圆形关闭按钮（Lucide `X`，`aria-label`「返回房间」）。正文底部设「上一项」「下一项」文字按钮（Lucide `ChevronLeft`/`ChevronRight`），按「关于我 → 项目 → 音乐 → 联系」循环切换，直接补间镜头滑向下一物件而无需先退回全景。URL Hash 实时镜像聚焦状态（`#/about`、`#/projects`、`#/music`、`#/contact`；空 Hash = 房间全景），带 Hash 打开页面时在开场结束后自动聚焦对应物件。按 Escape 关闭面板；打开时焦点移入面板标题（`tabIndex={-1}`），关闭时焦点还回触发导航按钮。面板设 `role="dialog"`、`aria-modal="false"` 与指向标题的 `aria-labelledby`。
   布局：桌面端：右侧固定面板，距上/右/下各 16px、宽 440px、圆角 24px、面板表面底色、内边距 28px、内容区独立滚动（细定制滚动条）。移动端：底部抽屉，左右与底部距边 8px、高 `72dvh`、顶圆角 24px 底圆角 16px、顶部设 40 × 4 拖拽条（轻点可关闭）、内边距 20px。
   动效：滑入滑出遵循「设计规范」；面板内各区块以 40ms 错峰上浮 8px 淡入。
7. **关于我面板（书架）** — 顶行：肖像照（`public/images/portrait.webp`，112 × 140，圆角 18px，`object-cover`）旁列「[BRAND]」、职位「[ROLE]」及带脉冲绿叶圆点的档期胶囊「每季度承接两个外部项目」。简介：「我是一名常驻俄勒冈州波特兰的创意前端开发者。七年来，我一直把数据表格、传感器流和博物馆档案变成人人都能上手把玩的网页体验。平日我在四人工作室空心树实验室（Hollowtree Labs）负责前端，为科技馆打造互动展项；周末则会折腾一些没人催更的网页小玩具。」趣闻网格（2 × 2 卡片，数字 Fredoka 600 28px，说明 Figtree 13px）：「7 年」前端交付经验；「31」个上线项目；「3」件博物馆常设装置；「1」只名叫分号的猫。技术栈徽章（JetBrains Mono 12px，细线胶囊）：TypeScript、React、three.js、GLSL、D3、Svelte、Figma、Node。工作照（`public/images/desk.webp`，通栏 4:3，圆角 18px）配图注「这座作品集的大半代码都写于这张书桌前。」。「此刻动态」列表配 Lucide 图标：`BookOpen`「在读 — 太平洋潮池野外图鉴」；`Sparkles`「在学 — 片元着色器里的光线步进」；`Hammer`「在做 — 一台跑在浏览器标签页里的迷你合成器」。
   布局：面板内单列排布，模块间距 20px；趣闻网格 2 列间距 10px；技术栈徽章自动换行间距 6px。
   动效：档期绿点脉冲动画（缩放 1→1.6、透明度 0.6→0，2s 循环；减弱动态模式下关闭）。
8. **项目面板（书桌）** — 导语：「四件让我引以为傲的作品。点开卡片查看细节。」四张项目卡，每张包含：16:10 代码绘制 SVG 缩略图、项目名（Fredoka 600 20px）、一句话简介、JetBrains Mono 12px 角色与指标、技术栈徽章，以及展开按钮（Lucide `ChevronDown` 旋转 180 度）以显现三条项目细节。1）「潮池（Tidepool）」—「为俄勒冈海岸海上皮划艇手打造的潮汐与涌浪规划工具。」角色：设计 + 开发。指标：月活 1.2 万划艇手。技术：React、D3、Service Worker。细节：「离线优先，在只有一格信号的下水坡道也能顺畅查看」；「拖动一天的时间轴时潮汐曲线以 60fps 实时重绘」；「用一整个冬天与两家本地皮划艇俱乐部共创打磨」。缩略图：丁香紫底，三条层叠正弦波（书架蓝、屏幕荧光青、白）与一枚停在浪尖的珊瑚橙圆点。2）「纸轨（Paper Orbit）」—「为儿童科学博物馆打造的触屏太阳系展项。」角色：主程。指标：首季吸引 4 万名观众。技术：three.js、GLSL、Kiosk mode。细节：「行星用折纸着色器绘制，隔着整个展厅也清晰可辨」；「在无风扇迷你主机上每天连续稳定运行 10 小时」；「孩子们可以随意甩出卫星，物理引擎会温柔兜底」。缩略图：墨灰底，四圈同心椭圆轨道、奶油黄太阳、珊瑚橙与绿叶行星。3）「静谧时光（Quiet Hours）」—「将通知收束为每日三次平静汇总的浏览器扩展。」角色：独立作者。指标：2,300 次安装获 4.8 分好评。技术：TypeScript、WebExtensions、IndexedDB。细节：「所有数据只留在你的本机」；「每周摘要帮你算清夺回了多少专注小时」；「完全开源，已有 60 位贡献者参与」。缩略图：奶油底，五条透明度递减的圆角通知胶囊堆叠，角落一弯奶油黄新月。4）「字形花园（Glyph Garden）」—「通过『培育生长』来测试可变字体的交互游乐场。」角色：业余项目。指标：入选两期字体设计通讯精选。技术：Svelte、Canvas、Variable fonts。细节：「拖动滑块，字母就会舒展出字重与字宽」；「支持一键导出 SVG 字样标本页」；「始于一个周末实验，至今仍在持续维护」。缩略图：奶油黄底，墨灰 Fredoka 600 大号「Aa」，小写 a 旁抽出一株绿叶嫩芽。
   布局：卡片纵向堆叠间距 14px；圆角 18px、细线边框、内边距 14px；缩略图满宽圆角 12px；详情区通过 CSS `grid-rows` 0fr→1fr（300ms）平滑展开。
   动效：卡片悬停上移 `translateY(-2px)` 并加深阴影（减弱动态下不位移）。每张缩略图各带一项克制的微循环（波浪漂移、轨道 30s 慢旋），减弱动态模式下暂停。
9. **音乐面板（吉他）** — 头部块：「低潮电台」作为项目别名（[MUSIC_ALIAS]，Fredoka 600 26px），副句「大多在午夜过后，用角落那把吉他录下的低保真器乐小品。」EP 卡片：一枚 CSS 绘制的黑胶唱片（最大 320px，墨灰径向渐变音轨，珊瑚橙唱片标签圆心印着 Fredoka 别名首字母）旁列「书桌天气 · EP」、「6 首曲目 · 21 分钟」。播放器：当前曲名、JetBrains Mono 已播 / 总时长、进度条（细线槽配珊瑚橙填充，支持点击跳转进度），控制键 Lucide `SkipBack`、`Play`/`Pause`（56px 珊瑚橙正圆）、`SkipForward` 与 Lucide `Repeat` 循环开关。曲目列表（点击即播）：1「周日编译器」3:12；2「低电量摇篮曲」2:48；3「靠窗座位（小样）」4:05；4「水壶烧开了」2:31；5「深夜构建」5:02；6「轻柔重启」3:40 — 当前播放行呈丁香紫微底并配三条动态均衡柱。列表下方 13px 次级色说明：「本构建未打包音频文件，播放器以静音计时模式运行。」不使用 audio 元素，不嵌入第三方播放器。
   布局：EP 卡片在桌面端为两列网格（唱片 132px / 文字），移动端上下堆叠；曲目行高 44px，依次为序号、曲名与右对齐时长。
   动效：播放器内置真实计时器，播放时每秒推进已播时长，播完自动切下一首（或循环）。唱片旋转、均衡柱跳动与房间音符仅在播放中且未开启减弱动态时运行。
10. **联系面板（信箱）** — 导语：「我每季度承接两个客户项目：博物馆互动展项、数据故事，以及带点玩心的发布页。发邮件最快，两个工作日内必复。」四行联系卡片，每行带细线边框、Lucide 图标、标签（Figtree 500 13px 次级色）、数值（JetBrains Mono 15px）与复制按钮（Lucide `Copy`，点击后切换为 `Check` 保持 1.6s）：`Mail`「电子邮箱」→ `email`（`hello@iriscalloway.dev`）；`Code2`「代码仓库」→ `codeUrl`；`NotebookPen`「随笔笔记」→ `notesUrl`；`MapPin`「常驻地点」→「[LOCATION] · 支持远程协作」。复制功能在 `try/catch` 内调用 `navigator.clipboard.writeText` 并附隐藏 `textarea` 回退，随后底部居中弹出 1.8s 提示条「已复制到剪贴板」。下方注明「接待时段：周二、周四当地时间 09:00–13:00」，并附珊瑚橙 `mailto:` 按钮「写一封邮件」（Lucide `Send`）。不设留言表单。
   布局：四行纵向堆叠间距 10px；每行为三列网格（图标 36px / 标签与数值 / 复制按钮 36px）；窄屏下数值自动省略号截断。
   动效：复制图标与对勾交叉淡变；提示条上浮 12px 淡入淡出（减弱动态下仅透明度变化）。

## 素材
- 图像：为本设计专属制作的两张模板照片（AI 生成虚构人物，可随模板再分发）。首次构建前请用 `curl -L -o` 下载至 `public/images/`：https://media.vibefather.ai/assets/792508cf-aec9-4dc1-96e2-a2e170c43946/portrait.webp → `public/images/portrait.webp`（「关于我」面板顶行；`object-position: 50% 30%`；alt「[BRAND] 在光线柔和的居家工作室望向窗外」）；https://media.vibefather.ai/assets/792508cf-aec9-4dc1-96e2-a2e170c43946/desk.webp → `public/images/desk.webp`（「关于我」面板工作照；alt「[BRAND] 在窗边的浅色橡木书桌前工作」）。两张均署名：`Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template`。它们仅作占位图，供使用者日后替换为本人照片。
- 代码绘制资产：其余全部视觉元素皆由代码生成：房间、家具、吉他、台灯与绿植由 three.js 基础几何体拼搭；显示器代码屏与两幅挂画为运行时绘制的 `CanvasTexture`；项目缩略图与黑胶唱片为内联 SVG/CSS；云朵与星辰为小型网格或点阵。不使用模型文件、贴图包、HDRI 或图库照片。
- 图标：全部界面图标使用 `lucide-react`（ISC）：`UserRound`、`Monitor`、`Guitar`、`Mail`、`Sun`、`Moon`、`X`、`ChevronLeft`、`ChevronRight`、`ChevronDown`、`MousePointerClick`、`BookOpen`、`Sparkles`、`Hammer`、`SkipBack`、`Play`、`Pause`、`SkipForward`、`Repeat`、`Copy`、`Check`、`Code2`、`NotebookPen`、`MapPin`、`Send`。不使用任何品牌图标。`public/favicon.svg`：32×32 `#F08A6B` 圆角方块，中央绘一枚极简奶油白等距立方体线框。
- 字体：`@fontsource-variable/fredoka`、`@fontsource-variable/figtree` 与 `@fontsource/jetbrains-mono`（400、500），均为 OFL-1.1，在 `src/fonts.ts` 中导入。drei `<Html>` 标签共用同套 CSS 字体；场景内无 3D 文字，无需字体 JSON 文件。
- 资产清单：在项目根目录编写 `ASSETS.md`，以表格列出路径、来源 URL、作者与许可证：两张照片各占一行（来源填上述 `media.vibefather.ai` URL，作者填 `'VibeFather (qwen-image-3.0-pro)'`，许可证填 `'Redistributable with this template'`），再列出三个 Fontsource 包（OFL-1.1）与 `lucide-react`（ISC），并附一行声明所有 3D 几何体、纹理、缩略图与插画均为代码绘制。

## 禁忌事项
- 严禁包含后端、API 路由、数据库、鉴权或表单提交；联系方式仅限一键复制与 `mailto:` 链接。
- 严禁包含音频文件、音频流或任何第三方音乐/视频平台嵌入；音乐播放器是纯静音计时界面。
- 严禁引入外部 3D 模型、烘焙贴图、HDRI 或 Blender 文件：全部物件须用 three.js 基础几何体与代码绘制的 `CanvasTexture` 搭建；不得抄袭任何已发布房间作品集的模型、布局或家具摆放。
- 场景中严禁出现人物虚拟形象、吉祥物、3D 宠物造型或可驾驶载具。
- 任何物件上都不得出现真实品牌 Logo 或可辨识产品外观：显示器素面、键盘无标、吉他琴头通用造型，不放游戏机、球鞋或品牌装备。
- 严禁出现真实海报、专辑封面、游戏或动漫插画；墙面挂画仅为代码绘制的抽象几何。
- 全站严禁出现真实艺人名、真实歌名或受版权保护的音乐；所有曲目与音乐项目名均须虚构。
- 肖像与书桌工作照仅展示 AI 生成的虚构人物，绝不得使用真实人物肖像。
- 严禁照搬任何现有作品集的文案、口号或区块名；全部文案须原创撰写。
- 所有资源一律自托管：字体经 Fontsource npm 包引入，图标用 `lucide-react`，图片下载至 `public/images/`。严禁使用 CDN `<script>` 或 `<link>`、Google Fonts 或统计脚本。
- 严禁使用商业字体与受限 UI 库源码（Aceternity UI、Tailwind Plus / Tailwind UI）；浮层组件全部自行编写。
- 生产构建一条命令（`npm run build`）输出至 `dist/`：代码压缩、关闭 sourcemap、相对资源路径（Vite `base: './'`）、不将 `src/` 复制到 `dist/`、`dist/` 体积控制在 10 MB 以内。
- 单页架构：所有站内链接均为 `./index.html` 或 Hash 路由（`#/about`、`#/projects`、`#/music`、`#/contact`）；绝不链接至裸目录。
- 舞台本身不可滚动，仅面板内部可滚动。严禁启用 `OrbitControls` 或自由相机；镜头仅通过聚焦补间移动。
- 必须在 1440×900 与 390×844 下零控制台报错；每个分区均可通过 HTML 导航键盘到达，Escape 关闭面板，焦点环清晰可见。
- 严格遵循 `prefers-reduced-motion`：镜头与昼夜瞬间切换，关闭开场动画、浮沉、摇曳、粒子、飘浮音符与唱片旋转。
- 所有 `localStorage` 读写（夜间模式、上次曲目）必须包裹在 `try/catch` 内，确保禁用存储时站点依然正常运行。
- 除页脚可选署名链接外，站点内绝不提及 VibeFather 或任何其他品牌；文案中不出现具体公历日期或年份。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/isometric-3d-room-portfolio · CC BY-NC 4.0（非商业用途；商业使用需获得 VibeFather Pro 授权） · 申请下架：https://vibefather.ai/takedown
