> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器飞行模拟游戏

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分请保持不变。

## 简介
为 [BRAND] 构建一款即开即玩的 Three.js 低多边形（Low-Poly）浏览器飞行模拟器：驾驶 [AIRCRAFT_NAME] 飞越以 [HARBOR_NAME] 为核心的程序化生成群岛 [ARCHIPELAGO_NAME]。首帧即刻处于黄金时刻的高空巡航状态，自动开启风景盘旋巡航并展示一枚小巧的「接管操控」胶囊按钮——绝不使用暗色菜单遮罩墙。功能涵盖程序化岛屿、带白沫效果的动态海洋着色器、可穿行的体积云团、日间/日落/夜间光照循环、追尾与座舱双视角、带 localStorage 幽灵回放的穿环竞速赛道、航空邮包投递、跑道降落评分、摄影模式、Web Audio 合成引擎与风声，以及移动端触控操作。

- 目标受众：游戏玩家、创意技术开发者，以及希望展示实时 3D WebGL 场景与趣味浏览器体验的 Web 开发者。
- 核心目标：在加载 1 秒内呈现出辨识度极高、阳光明媚的低多边形海岸群岛飞行画面，同时提供畅快扎实的街机飞行手感、多样化任务活动以及清爽利落的航空 HUD 仪表。
- 视觉与语气：轻快、富有探索感的海岸航空风格——清晰的仪表读数、富有温度的低多边形趣味美学，零冗余干扰。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 初始化 THREE.WebGLRenderer 时开启 antialias: true、preserveDrawingBuffer: true、powerPreference: 'high-performance'，并将 pixelRatio 上限设为 Math.min(window.devicePixelRatio, 2)（在窄屏移动端适当缩放）。
  - 在 src/sim/worldBuilder.ts 中以程序化方式构建全部 3D 网格（岛屿、沙滩、InstancedMesh 松林、港口民居、带旋转光束的灯塔、带信标灯的柏油跑道、体积云团、螺旋桨水上飞机、半透明幽灵飞机以及发光金色穿环门）。
  - 在 src/sim/audioEngine.ts 中纯基于 Web Audio API 合成螺旋桨轰鸣、油门音高变化、气流风声、穿环提示音及邮包投放音效，并在用户交互后干净激活。

## 变量
- [BRAND] — 飞行俱乐部名称（默认：「鹈鹕航空工坊」）。虚构海岛航空品牌
- [ARCHIPELAGO_NAME] — 群岛名称（默认：「晨曦列岛」）。虚构群岛地名
- [AIRCRAFT_NAME] — 机型名称（默认：「风筝四号水上飞机」）。虚构轻型飞机名称
- [HARBOR_NAME] — 主港口小镇（默认：「暖阳港」）。主岛港口小镇名称
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/browser-flight-simulator-game（默认：yes；删除本行即可移除）

「页面与区块」中的文案均围绕默认值撰写。如果你的变量值不同，请按相同的篇幅、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

## 设计规范
### 配色
- 落日地平线 `#FF9E5E` — 默认黄金时刻天空地平线辉光与机身受光面点缀
- 海岸晴空 `#3B7DD8` — 天空穹顶上部与日间大气渐变
- 泻湖青蓝 `#1C8C9E` — 自定义动态海洋着色器与海岸白色浪沫
- 陶瓦红 `#E05A47` — 机翼彩条、灯塔色带与港口小镇屋顶
- 暖阳金沙 `#F2D7A0` — 程序化岛屿沙滩与穿环赛道光门
- 松林深绿 `#2E6F52` — 实例化低多边形海岛雪松与松树丛
- 仪表深灰 `#0D1524` — 半透明航空 HUD 卡片（rgba(13,21,36,0.78)），搭配 #F4F7FC 高清文字与 #FFB547 琥珀色仪表刻度

### 字体排版
- HUD 标题与徽标：Space Grotesk (OFL)，字重 600/700
- 航空仪表与遥测数据：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全出血 100vw × 100dvh 3D 画布，HUD 信息簇克制地内嵌于距边缘 16px 处，确保至少 75% 的视口面积留给纯净天空与群岛视野。
- 圆角：半透明 HUD 仪表胶囊、活动切换器与触控操作盘统一使用 8px 圆角。
- 动效：60fps 丝滑街机空气动力学手感，配合滚转时的摄像机弹簧滞后、旋转螺旋桨光盘、起伏海浪着色器与缓缓飘移的云团。
- 动效：首帧立即进入黄金时刻自动巡航盘旋轨道，在任何用户输入前即呈现生机勃勃的飞行场景。
- 动效：尊重 prefers-reduced-motion 偏好，自动衰减镜头抖动与云层飘移速度。
- 图像与视觉：100% 程序化 Three.js 低多边形 3D 世界，包含自定义 GLSL 海浪与海岸浪沫着色器、棱面岛屿高度场、实例化松林、彩绘港口小屋、红白条纹灯塔、柏油跑道、天空渐变穹顶，以及明亮的陶瓦红配奶白色双浮筒水上飞机。

## 页面与区块
### [BRAND] · [ARCHIPELAGO_NAME] 飞行模拟器 (`#/fly`)
1. **全视口 3D 群岛画布与首帧即刻升空** — 全屏 Three.js WebGL 画布在黄金时刻即刻以高空风景巡航开场，[AIRCRAFT_NAME] 以利落的四分之三追尾视角翱翔在 [ARCHIPELAGO_NAME] 上空，俯瞰 [HARBOR_NAME]、条纹灯塔、柏油跑道、发光金色穿环门、白沫环绕的海面与沐浴夕阳的云层。底部居中设有一枚紧凑胶囊按钮（「巡航自动驾驶 · 按 W/S/A/D 或点击接管操控」），引导玩家随时无缝接管，绝不遮挡视野。
   布局：固定全视口画布（`100vw × 100dvh`），搭配不阻挡交互的四角半透明 HUD 信息簇。
2. **顶部栏：品牌、飞行模式、光照循环、视角、音效与摄影模式** — 左上角紧凑徽标显示 [BRAND] · [ARCHIPELAGO_NAME] 以及当前任务读数。顶部居中排列活动模式切换胶囊：自由飞行（Free Flight）、穿环竞速（Ring Course，8 道发光金色圆环配实时计时器 + 存入 localStorage 的最佳成绩 + 按已存路线飞行的半透明青色幽灵回放机）、邮包投递（Mail Delivery，3 处港口空投区配「投放邮包 [Space]」按钮与投递评分），以及跑道降落（Runway Landing，引导玩家对准跑道中线并按接地垂直速率与对准偏差打出百分制评分）。右上角为紧凑图标栏：时段切换（`日落` / `日间` / `夜间`）、视角切换（`追尾` / `座舱`）、Web Audio 音效开关，以及摄影模式（干净隐藏全部 HUD，仅保留「退出摄影模式」胶囊与「保存快照」PNG 导出按钮）。
   布局：贴边对齐的半透明深色毛玻璃 HUD 栏（`bg-[#0D1524]/78 backdrop-blur`），在 390px 手机端自动收拢为整洁的双行微型 HUD。
3. **底部航空仪表、2D 雷达小地图与移动端触控盘** — 左下角：清晰的 118px 圆形/方形 2D Canvas 雷达小地图，标示岛屿轮廓、跑道矢量、当前圆环/邮包空投区、玩家航向三角与幽灵机圆点；并排显示空速（KTS）、高度（FT）、油门条，以及空速过低时自动触发的琥珀/红色 STALL 失速告警指示灯。右下角：桌面端展示紧凑键位图例（`W/S 俯仰 · A/D 滚转 · Shift/Ctrl 油门 · C 视角 · Space 投放`），移动端切换为响应式屏幕触控操纵盘（俯仰/滚转虚拟摇杆 + 油门 +/- 键 + 投放按钮）；可选的 [CREDIT] 链接低调嵌入右下角边缘。
   布局：四角锚定的 HUD 组件，在 1440x900 桌面端与 390x844 移动端均实现零横向溢出。

## 素材
- 图标：安装 lucide-react (ISC) 用于 HUD 控件（视角、日/月时段、音量、拍照快门、罗盘、邮包投放）。
- 字体：安装 @fontsource/space-grotesk 与 @fontsource/jetbrains-mono (OFL) 并在 src/main.tsx 中引入。
- 图像：全部 3D 岛屿、海洋浪沫着色器、飞机、灯塔、港口小镇、云层与 2D 小地图均由 Three.js 与 Canvas 程序化实时渲染，不依赖任何外部模型或音频文件。

## 禁忌事项
- 严禁使用来自 fly.pieter.com 或任何第三方飞行模拟器的代码、素材或品牌元素。
- 严禁设置阻断式标题界面、模态启动遮罩墙、加载转圈动画或黑屏首帧——飞机必须在第 1 帧就清晰地翱翔在阳光群岛上空。
- 严禁引入外部 GLTF/OBJ 模型、外部 MP3/WAV 音频文件或 CDN 脚本/字体。
- 严禁出现日历年份或真实航空公司/飞机商标。
- 生产构建严禁输出 source map（build.sourcemap: false），且 dist/ 总大小需控制在 20 MB 以内。
- 在 1440x900 桌面端与 390x844 移动端均不得出现横向溢出或控制台报错。

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-flight-simulator-game · CC BY-NC 4.0（非商业用途；商业使用需获取 VibeFather Pro 授权） · 申请下架：https://vibefather.ai/takedown
