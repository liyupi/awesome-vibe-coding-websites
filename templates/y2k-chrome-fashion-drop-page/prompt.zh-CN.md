> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Y2K 金属质感时装发售页

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
为立足于 [HOME_BASE]、主理 [PRODUCT_LINE] 的品牌 [BRAND] 打造单页限量发售站。本页发布 [DROP_NAME]：四款单品，每款限量 [EDITION_SIZE] 件，永不补货。首屏在近黑底色上呈现巨大的液态金属 3D 艺术字徽标，辅以电光青、丁香紫与霓虹粉三色光扫及实时发售倒计时。下方依次为斜切跑马灯、带模切贴纸的可拖拽单品轮播、含尺码选择器的单品详情、造型画册横带、纯前端且生成排队凭证票根的候补名单、发售规则与页脚。

- 目标受众：关注小众独立厂牌与创作者胶囊系列、习惯在手机端抢购、熟悉限量发售节奏并会为此设闹钟的潮牌玩家。模板复用侧：在固定发售日推出小批量单品的独立时装厂牌、联名周边团队与创作者。
- 核心目标：引导访客选定心仪单品与尺码，并在倒计时归零前加入候补队列。页面每一区块都联动同一选择状态，最终生成一张令人忍不住截屏分享的排队凭证。
- 语调风格：张扬、高光且略带桀骜，句式简短、数字确凿。听起来像一支对自己限量件数了然于胸的小团队，而非传统零售商。禁用感叹号，禁用「提升格调」「甄选」等套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react@18 与 react-dom@18 (MIT)、three@0.169.0 (MIT)、@react-three/fiber@8.17.10 (MIT)、@react-three/drei@9.114.0 (MIT)、motion@11.18.2（从 `motion/react` 引入）(MIT)、lucide-react@0.456.0 (ISC)、@fontsource/unbounded@5 (OFL-1.1)、@fontsource/hanken-grotesk@5 (OFL-1.1)、@fontsource/martian-mono@5 (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与配置：
  - 上述技术栈固定不变。务必将 `three`、`@react-three/fiber` 与 `@react-three/drei` 精确锁定在指定版本，因为下文的着色器补丁与加载器依赖这些版本。将 `@types/three@0.169.0`、`typescript`、`autoprefixer` 与 `postcss` 添加为开发依赖。
  - `vite.config.ts`：`base: './'`、`build.outDir: 'dist'`、`build.sourcemap: false`、`build.chunkSizeWarningLimit: 1600`。`package.json` 的 `build` 脚本为 `'tsc --noEmit && vite build'`。
  - Tailwind `theme.extend.colors`：`void` `#07060D`、`ultra` `#160B36`、`cyan` `#27F2FF`、`pink` `#FF2FB3`、`lilac` `#B79CFF`、`acid` `#E8FF3A`、`chrome` `#F2F5FC`、`steel` `#A9B0C6`。`fontFamily`：`display` `'Unbounded'`、`sans` `'Hanken Grotesk'`、`mono` `'Martian Mono'`。全部关键帧（`marquee`、`drift`、`twinkle`、`globe`）定义在 `src/index.css` 中。
  - 在 `src/index.css` 中定义并全局使用以下变量：`--holo: linear-gradient(115deg,#27F2FF 0%,#B79CFF 38%,#FF2FB3 70%,#E8FF3A 100%)`、`--chrome-ring: linear-gradient(180deg,#FFFFFF 0%,#9AA3B8 18%,#2A2C3A 47%,#0D0D16 53%,#6E7488 82%,#F2F5FC 100%)`、`--chrome-text: linear-gradient(180deg,#FFFFFF 0%,#C7CFDF 44%,#6F7689 50%,#E9EEF7 100%)`。全息边框通过 `padding-box #0B0A14` 叠加 `border-box var(--holo)` 与 `1.5px` 透明边框实现。
  - 将所有可见文案、单品数据、尺码表、FAQ 问答及发售配置集中存放在 `src/content.ts`。若变量值与默认值不同，请据此重写所有文案以匹配新品牌与产品线，同时保持相同的区块结构、句长与条目数，并保留服装品类以匹配现有产品图（除非用户自行替换图片）。
  - 文件结构：`src/content.ts`、`src/App.tsx`（管理 `activeProductId` 与 `selectedSize` 状态并下发至所有区块）、`src/lib/countdown.ts`、`src/three/ChromeWordmark.tsx`（通过 `React.lazy` 懒加载以将 three.js 拆分为独立 chunk），以及 `src/components` 下的 `Header`、`Hero`、`Marquee`、`PieceCarousel`、`PieceDetail`、`Lookbook`、`Waitlist`、`Rules`、`Footer`、`Sticker`、`PixelStar`、`WireGlobe`、`PillWindow`。
  - 引用 `public/` 中的资源时使用 `import.meta.env.BASE_URL + 'images/piece-shell.webp'`，确保相对 `base` 路径正常工作。引入字体：`@fontsource/unbounded/700.css`、`/900.css`、`@fontsource/hanken-grotesk/400.css`、`/500.css`、`/600.css`、`@fontsource/martian-mono/500.css`、`/700.css`。在 `public/favicon.svg` 放置内联 SVG 图标，展示近黑底上的电光青像素星。HTML 标题为 `'[BRAND] / [DROP_NAME]'`。
  - `ChromeWordmark.tsx` 中的艺术字字体必须严格按以下方式加载：`import fontUrl from '@fontsource/unbounded/files/unbounded-latin-900-normal.woff?url'`；用 `fetch` 转为 `ArrayBuffer`；再经 `const font = new Font(new TTFLoader().parse(buffer))` 解析（其中 `TTFLoader` 来自 `three/examples/jsm/loaders/TTFLoader.js`，`Font` 来自 `three/examples/jsm/loaders/FontLoader.js`）。借此在运行时将 OFL 字体轮廓转为三维几何体，更换 [BRAND] 无需额外字体文件。务必使用 `.woff` 文件，因该加载器不支持 `.woff2`。

## 变量
- [BRAND] — 品牌名（默认："Moonfoil"）。作为全大写 3D 艺术字徽标呈现。仅支持拉丁字母，单个不超过 9 个字母的词效果最佳；两个词在手机端会在空格处换行。
- [DROP_NAME] — 本次发售系列名（默认："余晖限定系列"）
- [PRODUCT_LINE] — 品牌主营品类（默认："小批量重磅街头服饰"）
- [HOME_BASE] — 所在城市与地区（默认："俄勒冈州波特兰"）
- [EDITION_SIZE] — 单款限量件数（默认："200"）。纯数字，驱动「1 OF ...」贴纸与稀缺性文案。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/y2k-chrome-fashion-drop-page（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。若你的变量值不同，请按相同长度、语调与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需改动组件。

## 设计规范
### 色彩
- 虚空黑 Void `#07060D` — 页面底色、首屏、轮播、画册、页脚；全息表面上的文字色
- 紫外暗调 Ultraviolet `#160B36` — 单品详情与发售规则区块底色，使页面随滚动呈现色温切换
- 电光青 Electric Cyan `#27F2FF` — 首屏扫光、线框地球、焦点环、有货圆点、青色贴纸
- 霓虹粉 Hot Pink `#FF2FB3` — 首屏扫光、库存告急态、粉色贴纸、画册色块
- 丁香紫 Lilac `#B79CFF` — 全息渐变中段、地面透视网格、次级边框
- 酸黄 Acid Yellow `#E8FF3A` — 全息渐变尾段与最抢眼的贴纸，仅小面积点缀
- 镀铬白 Chrome Light `#F2F5FC` — 深色背景上的主文字、贴纸外描边
- 钢灰 Steel `#A9B0C6` — 深色背景上的次要文字与标签

### 字体排版
- 展示字体：区块大标题、单品名、跑马灯及 3D 艺术字轮廓。全大写，字距 -0.02em。H2 为 `clamp(34px, 5vw, 72px)`、行高 1.02：Unbounded (OFL)，字重 700/900
- 正文字体：正文 17px/1.55、按钮 15px 字重 600、表单输入框：Hanken Grotesk (OFL)，字重 400/500/600
- 等宽字体：倒计时数字、贴纸、价格、尺码芯片、规格标签、凭证票根。标签为 12px 大写、字距 0.08em：Martian Mono (OFL)，字重 500/700

### 布局与动效
- 间距：8px 基础单位。区块纵向内边距桌面端 120px、移动端 72px。内容最大宽度 1320px，水平留白桌面端 40px、移动端 16px。卡片间距 24px。
- 圆角：通篇采用胶囊与柔和视窗形态：按钮、尺码芯片与倒计时面板 999px，单品卡片 28px，胶囊视窗 20px，输入框 16px。贴纸保留各自模切异形轮廓。
- 动效：3D 艺术字通过着色器持续流动涟漪，并随鼠标做阻尼倾斜（rotation y 最大 0.22 rad，x 最大 0.14 rad，`THREE.MathUtils.damp` 阻尼系数 lambda 4）；触屏设备上改为按 `sin(t*0.4)` 缓慢摇曳。
- 动效：首屏扫光：三层径向渐变以 CSS 在 18s 内交替漂移最多 6%。
- 动效：倒计时数字：每位变动数字借由 Motion `AnimatePresence` 在 200ms 内自 `y: -12px` 滑入。
- 动效：跑马灯：CSS `translateX(0 to -50%)` 28s 匀速循环，悬停暂停。
- 动效：单品卡片：最高 6deg 透视倾角，以及跟随指针移动的全息光泽，过渡 120ms。
- 动效：贴纸：悬停时弹簧弹出（`scale 1.14`、`stiffness 520`、`damping 14`）并浮现折角细节。
- 动效：区块显现：内容通过 Motion `whileInView`（仅一次）在 500ms 内上浮 24px 淡入，子项交错 60ms。
- 动效：像素星以 `steps(3)` 每 2.4s 闪烁一次。线框地球经线在 14s 内交错执行 `scaleX` 1 至 -1 动画，视觉上形成自转。
- 动效：`prefers-reduced-motion` 下：3D 艺术字采用 `frameloop='demand'` 仅渲染一次且无涟漪或倾斜；跑马灯静止；光晕漂移、星芒闪烁、地球旋转、礼花爆发与淡入上浮全部关闭；倒计时数字瞬切；卡片光泽静置于 25% 不透明度。
- 图像与视觉：全站保持统一棚拍质感：服装与模特置于近黑无缝幕布前，以青色与品红轮廓光照亮，高光、高对比度，使照片边缘自然融入页面底色。共六张生成实拍图（四张单品图与两张画册图）。其余视觉均以代码绘制：3D 艺术字、渐变、贴纸、线框地球、像素星、透视网格、锁定状态的第五张卡片。

## 页面与区块
### [BRAND] / [DROP_NAME]（`index.html`）
1. **共享内容与状态** — `src/content.ts` 存储 `drop = { weekdayUtc: 5, hourUtc: 17, label: '周五 17:00 UTC', number: 'Drop 07' }`。按序定义四款单品，每款含名称、slug、价格、贴纸、描述、规格行与尺码库存表：1)「余晖反光羽绒夹克」（`afterglow-shell`），$248，贴纸 `'1 OF [EDITION_SIZE]'`（放射星形、酸黄）：「皱感镜面锡箔短款羽绒。夜归路上的每一盏街灯都会落在这件外套上。」面料：再生镜面尼龙，120 gsm 填充。版型：廓形短款，收至腰线。尺码：XS 紧张（仅剩 3 件）、S 有货、M 有货、L 紧张（仅剩 5 件）、XL 售罄、XXL 售罄。2)「静电重磅连帽卫衣」（`static-hoodie`），$148，贴纸 `'库存告急'`（胶囊形、霓虹粉）：「厚实到能独自立住，左侧拼接一整道全息镭射箔片。」面料：480 gsm 毛圈纯棉。版型：落肩宽松。尺码：XS 售罄、S 紧张（仅剩 2 件）、M 有货、L 有货、XL 有货、XXL 紧张（仅剩 4 件）。3)「轨道工装阔腿裤」（`orbit-cargo`），$178，贴纸 `'最终批次'`（票券形、电光青）：「行走间从丁香紫流转至液态银的阔腿防撕裂布。六口袋，无袋盖设计。」面料：幻彩防撕裂尼龙。版型：阔腿，可调抽绳裤脚。尺码：XS 有货、S 有货、M 紧张（仅剩 6 件）、L 售罄、XL 有货、XXL 售罄。4)「信号双层网纱长袖」（`signal-mesh-top`），$84，贴纸 `'最后 30 件'`（放射星形、电光青）：「双层霓虹粉弹力网纱，长袖配拇指洞，叠穿任何内搭都成立。」面料：双层弹力网纱。版型：修身长摆。尺码：XS 有货、S 有货、M 有货、L 紧张（仅剩 4 件）、XL 售罄、XXL 售罄。每款单品还附带规格行「产地：'[HOME_BASE]，3F 工作室'」与「限量：'独立编号 [EDITION_SIZE] 件，永不补货'」。当前候补人数为 3,482。初始状态：`activeProductId` 为余晖反光羽绒夹克，`selectedSize` 为 `M`。切换单品时，若原尺码在新单品上未售罄则保留，否则重置为 `null`。
   布局：由 `src/content.ts` 统一导出驱动全站区块，`App.tsx` 持有 `activeProductId` 与 `selectedSize`。页面底色为虚空黑 `#07060D` 并设 `overflow-x: hidden`，锚点链接以 `scroll-behavior: smooth`（减弱动态效果下为 `auto`）跳转至对应区块 id。
2. **顶部导航栏** — 左侧：电光青像素星与 Unbounded 700 字体的 `'[BRAND]'`。中间导航链接：「单品」、「尺码」、「画册」、「规则」。右侧：紧凑等宽倒计时（格式 `03:14:22:09`）与全息按钮「加入候补」。
   布局：固定悬浮胶囊栏，距顶 16px，水平居中，最大宽 1120px，高 56px，背景 `rgba(14,12,26,0.72)` 加 16px 背景模糊与全息边框。768px 以下仅保留左侧像素星加品牌名与右侧「加入候补」按钮，隐藏中间导航与紧凑倒计时。
   动效：页面滚动超过 80px 后，胶囊高度在 200ms 内收缩至 48px。
3. **首屏** — 顶部胶囊眉标：`'Drop 07 / [DROP_NAME]'`。视觉隐藏的 `h1`：`'[BRAND] [DROP_NAME]'`。3D 艺术字以全大写展示 [BRAND]。副标（20px Hanken Grotesk）：「四款单品，每款限量 [EDITION_SIZE] 件。裁剪于 [HOME_BASE]，周六前清仓。」四枚倒计时胶囊依次标注「天」、「时」、「分」、「秒」（等宽小标签），下方一行等宽说明：「周五 17:00 UTC 准时开售」。主按钮「加入候补队列」滚至 `#waitlist`；次按钮描边样式「浏览全部单品」滚至 `#pieces`。两枚贴纸覆于艺术字画布边缘：`'1 OF [EDITION_SIZE]'`（酸黄放射星形，旋转 -9deg，画布左上）与 `'最终批次'`（电光青票券形，旋转 7deg，画布右下）。左侧胶囊视窗，标题栏 `'next_up'`：64px 余晖反光羽绒夹克缩略图、单品名与 `$248`。右侧胶囊视窗，标题栏 `'the_line'`：等宽大字 `'3,482 人排队中'` 及副注 `'Drop 06 用时 4 分 12 秒售罄'`。

`ChromeWordmark.tsx` 中 3D 艺术字实现细则：`Canvas` 相机 `fov: 30`、位于 `z: 12`，`dpr: [1, 1.75]`，`gl: { alpha: true, antialias: true }`，`pointer-events: none`。使用加载的字体生成 `TextGeometry`：`size: 1`、`depth: 0.28`、`curveSegments: 14`、`bevelEnabled: true`、`bevelThickness: 0.05`、`bevelSize: 0.028`、`bevelSegments: 8`，每行用 `geometry.center()` 居中。将字组缩放到 `Math.min(viewport.width*0.9/width, viewport.height*0.84/height)` 并在窗口尺寸变化时重算。画布宽度小于 700px 时拆为相距 1.12 单位的两行，优先按空格换行，无空格则从字符串中点折行（如 `MOON / FOIL`）。材质：`meshPhysicalMaterial`，`color: '#DFE6F2'`、`metalness: 1`、`roughness: 0.12`、`envMapIntensity: 1.5`、`iridescence: 1`、`iridescenceIOR: 1.7`、`iridescenceThicknessRange: [120, 520]`、`clearcoat: 1`、`clearcoatRoughness: 0.05`。光照仅来自 drei `Environment`，`files = BASE_URL + 'hdri/studio_small_09_1k.hdr'`、`resolution: 256`、`frames: 1`，内含三枚 `rect` 形态、强度为 6 的 `Lightformer`：电光青 `#27F2FF` 位于 `[-6, 1, 3]` 缩放 `[4, 8, 1]`；霓虹粉 `#FF2FB3` 位于 `[6, -1, 3]` 缩放 `[4, 8, 1]`；丁香紫 `#B79CFF` 位于 `[0, 6, 2]` 缩放 `[10, 2, 1]`。

液态涟漪通过 `material.onBeforeCompile` 注入并在 `useFrame` 中推进共享 `uTime` uniform。顶点着色器：声明 `'uniform float uTime; varying vec3 vRipple;'`，并在 `'#include <begin_vertex>'` 之后追加 `'vRipple = position; transformed.y += sin(position.x*1.3 + uTime*0.7)*0.035; transformed.z += sin(position.x*0.9 + position.y*1.6 + uTime*0.5)*0.05;'`。片元着色器：声明相同变量，并在 `'#include <normal_fragment_maps>'` 之后追加 `'vec3 rp = vRipple*2.2; normal = normalize(normal + 0.16*vec3(sin(rp.x*1.7 + rp.y + uTime*0.9) + 0.5*sin(rp.x*4.1 - uTime*0.6), sin(rp.y*2.3 - rp.x*0.8 - uTime*0.7) + 0.5*sin(rp.y*5.3 + uTime*0.5), 0.0));'`。

在 3D 首帧就绪之前或 WebGL 不可用时（在 `try/catch` 中检测 `getContext('webgl2')`），在同一容器内展示 `aria-hidden` 的 DOM 文本降级版（Unbounded 900，通过 `background-clip` 填充 `--chrome-text`），就绪后在 400ms 内交叉淡入至 Canvas。借由 `IntersectionObserver` 在首屏离开视口时将 `frameloop` 设为 `'never'`。捕获字体加载异常并静默保持 DOM 降级版，保证控制台零报错。

`src/lib/countdown.ts` 倒计时逻辑：根据 `drop.weekdayUtc` 与 `drop.hourUtc` 计算当前时间之后的下一个周五 17:00:00 UTC；若该时刻已过则顺延 7 天，确保演示页永不归零。每秒更新并补零至两位，导航栏共用同一数据源。
   布局：最小高度 `max(100svh, 780px)`，居中 Flex 纵列，`padding-top: 96px`。背景由后至前分层：虚空黑底色；三团径向光晕（`rgba(39,242,255,0.34)` 位于 18% 28%、`rgba(255,47,179,0.38)` 位于 84% 66%、`rgba(183,156,255,0.30)` 位于 56% 12%，各自在约 70% 处淡至透明）；底部三分之一处铺设丁香紫透视地面网格（64px 格距，1px 线条 `rgba(183,156,255,0.16)`，`rotateX(68deg)`，带渐隐遮罩）；右上角 220px 电光青 `WireGlobe`（1px 描边，5 条经线与 5 条纬线）；边缘散落 8 枚 `PixelStar`。文档流顺序：眉标、宽 100% 且高 `clamp(240px, 46svh, 440px)` 的画布块、副标、倒计时行、按钮行。倒计时行：桌面端四枚 170px 宽胶囊面板，外圈 2px `--chrome-ring` 斜面包裹内层 `#0B0A14` 及顶部内高光，数字为 Martian Mono 700 `clamp(30px, 5.4vw, 78px)` 并填充 `--chrome-text`，面板内部数字下方为 11px 单位标签。两按钮并排，高 56px，主按钮填充 `--holo` 与虚空黑文字。两枚胶囊视窗绝对定位于 `bottom: 32px`、左右各距 40px、宽 250px，顶部胶囊标题栏左侧带小像素星、右侧带小 `x`，仅在视口宽度 ≥1180px 时显示。移动端 390px 适配：画布高 58vw 并采用两行艺术字，贴纸缩至 80%，四枚倒计时面板单行排列、间距 8px、数字 28px，按钮纵向全宽堆叠，线框地球缩至 110px，整体收纳在 844px 高度内。
   动效：首屏加载时眉标、副标、倒计时与按钮以 60ms 交错上浮淡入。加载 500ms 后贴纸从 scale 1.6 以弹簧落下。左右胶囊视窗以相反相位在 5s 内上下轻浮 6px。艺术字、光晕漂移与数字滚动见动效规范。
4. **全宽跑马灯带** — 循环滚动文字，每项之间以虚空黑像素星分隔：`'DROP 07'`、`'[DROP_NAME]'`、`'每款限量 [EDITION_SIZE] 件'`、`'永不补货'`、`'周五 17:00 UTC'`、`'DROP 06 4 分 12 秒售罄'`、`'[HOME_BASE]'`。拉丁字符全部大写。
   布局：全出血横带，高 72px（移动端 56px），填充 `--holo`，倾斜 `-1.5deg` 并与首屏底部重叠 24px，宽 104vw。使用 Unbounded 700 26px（移动端 18px）虚空黑文字。列表并排复制两份实现无缝循环。
   动效：`translateX(0 to -50%)` 28s 匀速无限循环，悬停暂停；减弱动态效果模式下静止。
5. **单品轮播** — id `pieces`。H2：「四款单品，仅此一批，永不补货。」导语：「每件均手工独立编号，售完即永久封版。拖拽浏览，点击选款。」每张卡片包含：3:4 实拍图、模切贴纸、20px Unbounded 700 单品名、等宽价格、一行面料规格，以及带圆点的等宽库存状态（当完全有货的尺码不超过 2 个时显示霓虹粉「抢购中」，否则显示电光青「剩余 N 个尺码」，N 为未售罄尺码总数）。当前选中卡片带等宽小标签「已选」与全息边框。第五张为锁定神秘卡：等宽标签 `'ITEM 05'`，由 `--chrome-text` 填充的 Unbounded 900 巨型 `'?'` 叠于代码绘制的 18% 不透明度青/紫/粉斜条纹底纹之上，配文案「倒计时归零即刻解锁。」与粉色票券贴纸 `'机密款'`。轮播下方设等宽计数器 `'01 / 05'` 与 2px `--holo` 进度条。左右切换按钮采用 Lucide `ArrowLeft` 与 `ArrowRight`。
   布局：标题居左、箭头按钮居右，置于内容最大宽内。卡片行全出血横向滚动，隐藏滚动条，`scroll-snap-type: x mandatory`，两侧内边距 40px（移动端 16px），间距 24px。卡片桌面宽 340px、移动端 78vw，圆角 28px，1.5px 30% 不透明度钢灰边框，背景 `#0F0D1C`，图片 `object-fit: cover`。贴纸探出卡片右上角 14px 并旋转 -8deg 至 11deg（卡片行顶部留出 32px 内边距避免裁切）。点击单品卡设置 `activeProductId` 并平滑滚至 `#size`；点击锁定卡在 300ms 内水平抖动 4px，不改变选中状态。
   动效：鼠标拖拽滚动：鼠标 `pointerdown` 时关闭 snap，随指针移动 `scrollLeft`，松开后恢复 snap，指针位移超过 6px 时拦截点击事件。箭头按钮每次 `scrollBy` 一张卡片加间距。手写 3D 倾角与光泽：`pointermove` 时在卡片上更新 `--rx = (0.5 - y)*10deg`、`--ry = (x - 0.5)*12deg`、`--mx`、`--my`，应用 `transform: perspective(900px) rotateX(var(--rx)) rotateY(var(--ry))`。光泽为覆盖图片的绝对定位层：`background: linear-gradient(115deg, transparent 30%, rgba(39,242,255,0.45) 42%, rgba(183,156,255,0.5) 50%, rgba(255,47,179,0.45) 58%, transparent 70%)`，`background-size: 220% 220%`，`background-position: var(--mx) var(--my)`，`mix-blend-mode: color-dodge`，悬停时 opacity 从 0 升至 0.85。触屏设备上光泽保持 0.5 不透明度并随卡片在滚动容器中的位移偏移。
6. **单品详情与尺码选择器** — id `size`。左侧：`PillWindow` 视窗内展示当前单品大图，标题栏显示单品 slug 拼接 `'.view'`，右上角附带该单品贴纸；下方排布四枚 64px 缩略图供切换单品。右侧：等宽标签 `'单品 0X / 04'`；H2 单品名；等宽价格；单品描述；尺码标题「选择你的尺码」及 XS、S、M、L、XL、XXL 六枚尺码芯片；规格行（面料、版型、产地、限量）。`--chrome-ring` 胶囊实时汇总条：显示 `'[piece name] / [size] / [price] / 限量编号 1 of [EDITION_SIZE]'`，未选尺码时显示「请先选择尺码以继续」。按钮「锁定该尺码」滚至 `#waitlist`，未选尺码时禁用。按钮下方附注：「美国境内统一运费 $9，全球 $24。发售后 5 个工作日内发出。」
   布局：全出血紫外暗调 `#160B36` 背景，大图背后垫一团粉色径向光晕。桌面端 7/5 两栏布局、间距 56px，移动端纵向堆叠且图在上。尺码芯片为 56px×44px 胶囊，Martian Mono 500：有货态为 1px 钢灰边框、镀铬白文字；选中态填充 `--holo`、虚空黑文字；库存紧张态为 1px 霓虹粉边框、粉色小圆点及芯片下方「剩 3 件」等宽微标签；售罄态为 45% 不透明度钢灰文字、芯片上斜划删除线、`aria-disabled` 不可点击、tooltip 与 `aria-label` 均为「已售罄」。芯片皆为原生 button 且带电光青焦点环，移动端自动折为两行每行三枚。
   动效：切换单品时通过 `AnimatePresence` 在 240ms 内交叉淡化图片并令文案轻滑 12px。选中尺码芯片时弹至 scale 1.08 后回弹。汇总条文案以 160ms 纵向微滑切换。
7. **造型画册横带** — id `lookbook`。H2：「深夜棚拍。」四张图块依次为：1) `lookbook-solo` 竖版照片；2) 电光青色块（`#27F2FF`）配虚空黑 `WireGlobe` 与等宽文案 `'棚拍记录 07 / 零闪光灯，两片色纸，彻夜成片。'`；3) `lookbook-duo` 宽幅照片；4) 霓虹粉色块（`#FF2FB3`）配 `--chrome-text` 像素星与虚空黑等宽演职表：`'摄影 Dara Voss · 造型 Mika Oyelaran · 制版 Ines Okafor · 印染 Theo Marchetti'`。横带下方注脚：「由 3F 工作室成员于拍摄现场实穿出镜。」
   布局：全出血 Flex 横行，桌面高 560px，间距 16px，每块圆角 28px：竖图宽 420px、电光青色块 300px、宽幅照片 900px、霓虹粉色块 300px，溢出时横向滚动。移动端高 420px、吸附滚动、每块宽 78vw，宽图保持 `object-fit: cover`。
   动效：仅桌面端：随区块滚过视口，使用 Motion `useScroll` 依次为四块施加 y 轴视差偏移 -24px、24px、-12px、18px。
8. **候补队列** — id `waitlist`。虚空黑 Unbounded 900 大标题：「在倒计时归零前抢先入列。」虚空黑正文：「当前已有 3,482 人在队列中。候补名单享 16:45 UTC 提前 15 分钟入场通道。」右侧表单视窗标题栏 `'join_the_line'`：顶部只读已选行展示单品缩略图、名称、尺码与价格，并附「更换」链接跳回 `#size`；邮箱输入框标签「邮箱」、占位 `'you@domain.com'`；提交按钮「立即排队」。四种交互状态：1) 默认空闲；2) 校验报错，行内配霓虹粉边框：邮箱格式不对时提示「邮箱格式似乎不完整，请尝试 name@domain.com。」，未选尺码时提示「请先选择尺码，已售罄尺码无法预约。」并附跳转 `#size` 的链接；3) 提交中：按钮显示「正在锁定席位」配小型镀铬旋转指示器，通过 `setTimeout` 持续 900ms，不发任何网络请求；4) 成功态：表单切换为排队凭证票根，抬头 `'已成功入列'`，排队编号 `'#' + (3483 + 邮箱哈希对 40 取模)`（64px Martian Mono 700 填充 `--chrome-text`），随后列出单品、尺码、价格、脱敏邮箱（首字母加点号与域名）、「提前通道 周五 16:45 UTC」，以及「修改登记信息」按钮（点击回到空闲态并保留原输入）。切勿声称已发送确认邮件。
   布局：全出血区块，背景 `linear-gradient(120deg,#27F2FF 0%,#B79CFF 42%,#FF2FB3 100%)` 并点缀虚空黑像素星。桌面端两栏：左侧 `clamp(40px, 6vw, 84px)` 大标题，右侧 480px 宽 `#0B0A14` 表单视窗（镀铬白文字、圆角 20px、胶囊标题栏）；移动端纵向堆叠。票根同宽，`--chrome-ring` 外框包裹深色内板，中部设虚线撕口并以 `radial-gradient` 遮罩在左右两侧裁出半圆缺口，底部为副券存根。表单使用 `onSubmit` 配合 `preventDefault`，邮箱正则为 `/^[^@\s]+@[^@\s]+\.[^@\s]+$/`，错误提示使用 `role='alert'`。
   动效：票根从 `y: -24px` 带 `-2deg` 倾角以弹簧落入归正，同时中心炸开 12 枚像素星并在 700ms 内淡出；减弱动态效果下无爆发动画。
9. **发售规则** — id `rules`。H2：「发售规则。」手风琴折叠列表，默认展开第一项。「何时正式开售？」：「周五 17:00 UTC。候补队列于 16:45 提前进入，倒计时归零后向公众开放。」「可以一次预约多件吗？」：「每个邮箱每款限锁一个尺码，最多预约四款，避免单人扫空整批库存。」「售罄后会补货吗？」：「不会。每款 [EDITION_SIZE] 件独立编号售完即永久退役。Drop 06 用时 4 分 12 秒全部售罄。」「运费与发货如何安排？」：「美国境内统一 $9，全球 $24，发售后 5 个工作日内寄出。也可于每周六 11:00 至 16:00 到 3F 工作室自提。」「支持退换货吗？」：「有库存情况下支持 14 天内调换尺码；其余编号单品均为最终售出，不退不换。」
   布局：紫外暗调 `#160B36` 背景。桌面端两栏：左侧为标题与 180px 丁香紫 `WireGlobe`，右侧为 760px 宽手风琴列表。每行呈胶囊两端收口条状，1px 40% 不透明度丁香紫边框，问题为 20px Hanken Grotesk 600，右侧 Lucide `Plus` 图标展开后转为 `X`。均采用带 `aria-expanded` 的原生 button，移动端纵向堆叠。
   动效：展开收起通过 Motion 高度动画在 220ms 内完成，图标旋转 45deg。
10. **页脚** — 横贯内容宽度的巨型描边全大写 `'[BRAND]'`（Unbounded 900，1.5px 镀铬白 `text-stroke`，透明填充）。下方三列信息：工作室「3F 工作室，铁箔巷 412 号，[HOME_BASE]」及「自提时间：周六 11:00 – 16:00」；联系邮箱 `'hello@' + 小写 [BRAND] + '.example'`（纯文本，非 mailto 链接）；页内跳转「单品」、「尺码」、「画册」、「规则」。底行文案：`'[BRAND] 主理[PRODUCT_LINE]。Drop 08 已在裁剪台上。'` 预留 Credit 规范中可选署名链接的位置。
   布局：虚空黑底色，顶部一条 1px `--holo` 分隔线，顶部内边距 80px、底部 40px。巨型描边字标按字符数以 `vw` 计算字号以铺满内容宽且不溢出（8 字符约 11.5vw）。移动端三列纵向堆叠。

## 素材
- 图像：下载 https://media.vibefather.ai/assets/b125a5e3-9f07-4a2d-a2b8-0362cb096275/piece-shell.webp 至 `public/images/piece-shell.webp`。Alt：「黑色背景上受青色与品红轮廓光照亮的皱感镜面银锡箔短款羽绒夹克」。用于余晖反光羽绒夹克卡片、详情视图与首屏胶囊视窗。署名：Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- 图像：下载 https://media.vibefather.ai/assets/b125a5e3-9f07-4a2d-a2b8-0362cb096275/piece-hoodie.webp 至 `public/images/piece-hoodie.webp`。Alt：「黑色背景上受青色与品红轮廓光照亮的侧面全息箔片水洗黑宽松连帽卫衣」。用于静电重磅连帽卫衣卡片与详情视图。署名：Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- 图像：下载 https://media.vibefather.ai/assets/b125a5e3-9f07-4a2d-a2b8-0362cb096275/piece-cargo.webp 至 `public/images/piece-cargo.webp`。Alt：「黑色背景上受青色与品红轮廓光照亮的幻彩丁香紫防撕裂阔腿工装裤」。用于轨道工装阔腿裤卡片与详情视图。署名：Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- 图像：下载 https://media.vibefather.ai/assets/b125a5e3-9f07-4a2d-a2b8-0362cb096275/piece-mesh.webp 至 `public/images/piece-mesh.webp`。Alt：「黑色背景上受青色与品红轮廓光照亮的半透霓虹粉双层网纱长袖上衣」。用于信号双层网纱长袖卡片与详情视图。署名：Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- 图像：下载 https://media.vibefather.ai/assets/b125a5e3-9f07-4a2d-a2b8-0362cb096275/lookbook-solo.webp 至 `public/images/lookbook-solo.webp`。Alt：「暗调影棚彩色轮廓光下身着镜面银羽绒夹克与丁香紫工装裤背对镜头的模特」。用作画册第一图块。署名：Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- 图像：下载 https://media.vibefather.ai/assets/b125a5e3-9f07-4a2d-a2b8-0362cb096275/lookbook-duo.webp 至 `public/images/lookbook-duo.webp`。Alt：「暗调影棚低雾中背影行走的两名模特，分别身着黑色连帽卫衣与粉色网纱上衣」。用作画册宽幅图块。署名：Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- 图像：下载环境贴图 https://dl.polyhaven.org/file/ph-assets/HDRIs/hdr/1k/studio_small_09_1k.hdr 至 `public/hdri/studio_small_09_1k.hdr`。仅用作 3D 艺术字的反射环境源。来源：Poly Haven，作者 Sergej Majboroda，许可证 CC0。
- 图像：纯代码绘制（不产生图片文件）：3D 艺术字几何体、首屏渐变与地面网格、`WireGlobe`（SVG）、`PixelStar`（9×9 网格上的 SVG rect 十字星芒）、贴纸（内联 SVG 异形：12 角星爆多边形、胶囊形、缺口票券，均带 5px 镀铬白描边、`paint-order: stroke` 与硬阴影）、锁定第五卡、排队票根与 favicon。
- 图标：打包引入 `lucide-react` (ISC)：ArrowLeft、ArrowRight、Plus、X、Check。像素星与标题栏小 `x` 手工绘制。
- 字体：通过 Fontsource npm 包自托管：`@fontsource/unbounded`（700、900，另含用于 3D 轮廓的 900 latin `.woff`）、`@fontsource/hanken-grotesk`（400、500、600）、`@fontsource/martian-mono`（500、700）。均为 OFL-1.1。
- 图像：在项目根目录创建 `ASSETS.md`，列出每个已下载文件的路径、来源 URL、作者与许可证：六张图片注明 `'Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template'`，HDRI 注明 `'Poly Haven / Sergej Majboroda / CC0'`，同时列出字体与 Lucide 及其许可证。

## 禁忌事项
- 严禁后端：无服务端代码、API 路由、数据库、鉴权、结账、支付或第三方 API。候补表单不向任何地址提交，也不发起网络请求。
- 严禁 CDN script/link 标签、严禁 `fonts.googleapis.com` 或 `fonts.gstatic.com`、严禁分析统计脚本。所有字体、图片、HDRI 与脚本均随 `dist/` 一起打包。
- 切勿使用 drei `Environment` 的远程 preset 或任何会在运行时请求远程主机的辅助工具。HDRI 仅从 `public/hdri/` 加载。
- 禁止外链盗图，必须将上述每个文件下载至项目中。禁止使用占位图服务及 Unsplash、Pexels、Pixabay。
- 禁止生成 Source Map，禁止将 `src/` 拷入 `dist/`，一律使用相对资源路径。`dist/` 须小于 20 MB。站内链接均为 `index.html` 的锚点，不得指向裸目录。
- 在 1440×900 与 390×844 下控制台零报错且无横向页面滚动条（倾斜跑马灯须包在 `overflow-hidden` 容器内）。若 WebGL 或字体拉取失败，须静默回退至 DOM 艺术字。
- 严格遵循动效规范中的 `prefers-reduced-motion` 处理。
- 严禁使用真实街头潮牌、奢侈品或运动品牌的 Logo、方框标、字母花纹或标牌设计；服装表面不得出现任何标志、文字或图案。
- 严禁复刻真实产品或联名款的标志性服装/球鞋廓形或印花，本页不得出现任何球鞋。
- 禁用商业或定制镀铬展示字体。金属镀铬质感仅来源于 OFL 字体轮廓上的 3D 物理材质，以及指定字体上的 CSS 渐变填充。
- 画册镜头中严禁出现真实名人、音乐人或模特肖像，不得出现人脸特写。
- 禁止出现带商标的发售平台名、零售商徽章、支付徽章，以及真实品牌的广告语与企划口号。
- 禁止使用与真实 Y2K 时代操作系统、游戏主机、手机厂商或播放器相关的图标、吉祥物、窗口控制按钮或角色。胶囊视窗顶栏仅使用本文规定的像素星与 `x`，绝不使用红黄绿三色圆点。
- 禁止从受限特效库复制全息卡片或金属字代码，倾角、光泽与镀铬效果均须按本规范从零编写。
- 切勿退化为奶油色或低饱和配色，也切勿将近黑底色换成浅色；首屏必须清晰呈现电光青、霓虹粉与丁香紫。
- 除可选的署名链接外，站内不得提及模板来源；除发售星期与时间外，不得出现具体日历日期。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/y2k-chrome-fashion-drop-page · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 许可） · 申请下架：https://vibefather.ai/takedown
