> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 太阳系 3D 科普演示

严格按照以下说明构建此网站。用你自己的值替换 [VARIABLES]；其余内容保持不变。

## 简介
由虚构小型科普出版商 [BRAND] 打造的 [SYSTEM] 单页交互式 3D 比例模型。固定铺满全视口的 WebGL 画布从第一帧起即为视觉主角，上方叠加纤细精密的仪器风界面。页面包含两种模式：「探索」（拖拽环绕、点击任意天体飞近查看详细数据、比例切换开关与时间流速滑块）与「导览」（从 [CENTER_BODY] 向外推进的九站式滚动旅程，配以编排好的镜头运动，以真实比例揭晓收尾，并附一份可在真实街道上用脚步丈量的比例换算表）。整站的标志性瞬间在于比例切换：当轨道距离与星球半径动画收缩至真实比例时，行星几乎从画面中消失，而实时读数会告诉你 [HOME_BODY] 此刻在屏幕上究竟只剩多少像素宽。

- 目标受众：[AUDIENCE]。默认受众：在教室投影授课的教师，以及在电脑或手机上浏览的好奇成年人。
- 目标：让一个观念刻骨铭心——宇宙空旷得超乎想象，而每一张科普海报都画错了比例。让访客在数秒内按下比例开关，随后开启滚动导览。
- 语气风格：冷静、准确且略带冷幽默，像一位优秀的科学老师。短句为主，优先采用真实数值（保留清晰单位换算），不用感叹号，杜绝「浩瀚无垠」「震撼人心」「宇宙漫游」等浮夸太空套话。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript + three.js
- 样式：Tailwind CSS 3.4
- 依赖库：three 0.169（渲染器及 three/addons 中的 OrbitControls）(MIT)、gsap 3.12 含 ScrollTrigger（GSAP Standard License，免费含商用）、lucide（图标）(ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 不使用 React 或其他 UI 框架：整个场景是一个命令式画布，界面为轻量化 DOM 浮层。除非用户主动要求更改，技术栈保持固定。
  - vite.config.ts 配置：base './'，build.sourcemap false，build.chunkSizeWarningLimit 1200。npm 构建脚本为：tsc --noEmit && vite build。
  - tailwind.config：扩展「设计规范」中的 void、panel、hairline、ink、muted、solar 颜色，以及 fontFamily 中的 display (Instrument Serif)、sans (IBM Plex Sans)、mono (IBM Plex Mono)。自定义样式与 prefers-reduced-motion 规则写在 src/styles.css 中。
  - 目录结构：src/content.ts（全部文案与所有天体数据）、src/main.ts（启动引导与模式切换）、src/scene/system.ts（天体、轨道与比例逻辑）、src/scene/bake.ts（地表程序化烘焙）、src/scene/shaders.ts、src/scene/camera.ts（飞近镜头与导览路径）、src/ui/instruments.ts、src/ui/panel.ts、src/ui/labels.ts、src/ui/tour.ts。
  - src/content.ts 中每个天体对象包含：id、name、kind、kicker、note、facts（标签与数值字符串数组）、diameterKm、distanceKm、orbitDays、rotationHours（负值表示逆向自转）、tiltDeg、startAngleDeg、tourAngleDeg、surface（着色配方名与色板十六进制值）、atmosphere（颜色与强度，或 null）、rings（或 null）、stop（azimuth、elevation、以天体半径计的 distance、caption、chips、side）。场景代码仅读取该数据文件，因此替换其他星系无需改动场景逻辑。
  - 若 [SYSTEM]、[CENTER_BODY] 或 [BODIES] 不同于默认值：使用公开天文数据并用自己的语言重写对应字段；导览按「[CENTER_BODY] + 各环绕天体」自动编号；从同一套程序化配方库挑选地表样式与色板；不存在小行星带或行星环时将 belt 和 rings 设为 null；按「3D 场景」中的公式重算可读比例表，并按「亲脚丈量」中的方法重算街道模型表；改写不适用的事实项（例如「卫星：暂无已知」、「自转日：可能始终以同一面朝向恒星」）。
  - WebGL 初始化：THREE.WebGLRenderer 开启 antialias true、logarithmicDepthBuffer true、powerPreference high-performance、ACESFilmicToneMapping、exposure 1.05、清屏色 #05070D。桌面端像素比取 min(devicePixelRatio, 2)，粗指针设备取 min(devicePixelRatio, 1.5)。所有自定义 ShaderMaterial 必须在顶点与片元着色器中引入 three.js 的 logdepthbuf 代码块，否则深度排序会错乱。
  - 创建渲染器前先检测 canvas.getContext('webgl2')。若返回 null，则不创建渲染器，直接展示「3D 场景」中定义的降级页面，确保控制台零报错。

## 变量
- [BRAND] — 出版方或项目名称（默认值：「蕨丘星历」）。虚构的科普出版商、校园项目或博物馆微型网站。
- [SYSTEM] — 讲解的星系（默认值：「太阳系」）。任意恒星及其环绕行星系统。
- [CENTER_BODY] — 中心天体（默认值：「太阳」）
- [BODIES] — 环绕天体（由内向外）（默认值：「水星、金星、地球、火星、木星、土星、天王星、海王星」）。5 至 8 颗天体最适合控制导览篇幅。
- [HOME_BODY] — 实时像素读数参考天体（默认值：「地球」）。读者最关心的那颗星球。
- [AUDIENCE] — 目标受众（默认值：「中学课堂与充满好奇心的成年人」）
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/solar-system-3d-explainer 的小号「Template by VibeFather」链接（默认：开启；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面说明——保持相同的长度、语气与结构。布局、配色、字体与动效保持如下规范。
将所有文案、资源路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/solar-system-3d-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
