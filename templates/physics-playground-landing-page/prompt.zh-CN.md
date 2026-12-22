> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 物理游乐场落地页

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（[PRODUCT]）打造的单页落地页。首屏就是一个可把玩的物理玩具：在带边框的画布式竞技场中，[HERO_WORD] 的每一个字符与九枚迷你 UI 芯片（分享按钮、开关、色板、实时光标标签、滑块等）均作为独立刚体，由手写 2D 物理引擎驱动。它们自顶部错峰坠落、弹跳、堆叠并最终落稳在竞技场底部；访客可用鼠标或触控抓起任意物件肆意抛掷，在手机上倾斜设备还能改变重力方向。首屏之下，页面回归稳健清晰的 SaaS 节奏：特性跑马灯、六张内嵌循环迷你物理剧场的特性卡片、带月付/年付切换的三档定价表、带插画头像的客户评价、本地提交后降落彩纸方块的注册横幅、常见问题与页脚。

- 目标受众：希望工具既有玩乐手感、又能产出精准可交付成果的 [AUDIENCE]；其次是希望学习零依赖 2D 物理循环如何实现并复用到自家产品页的开发者与独立创客。
- 核心目标：让访客在首屏驻足把玩，随后自然浏览页面、挑选方案并在注册区留下邮箱。
- 语气风格：温暖、机智且务实。短句、具体数字、杜绝空洞热词。视觉呈现贴纸般的触感：饱满圆角积木块、粗犷近黑描边、硬朗偏移阴影、暖米白画布上的糖果色块，以及弹跳明快却不杂乱的动效。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：vite (MIT)、typescript (Apache-2.0)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、lucide（原生包，按单个图标导入）(ISC)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/figtree (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `vanilla-ts` 模板初始化。项目根目录放置单个 `index.html`，内含 `<div id="app"></div>` 与 `<script type="module" src="/src/main.ts">`。不引入任何 UI 框架或第三方物理引擎：物理引擎在 `src/physics/` 中纯手写。
  - `vite.config.ts`：`base: './'`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, target: 'es2020' }`。切勿将 `src/` 复制到 `dist/`。`package.json` 脚本：`dev: 'vite'`、`build: 'tsc --noEmit && vite build'`、`preview: 'vite preview'`。
  - 通过 PostCSS 配置 Tailwind 3.4，`content: ['./index.html', './src/**/*.ts']`。在 `tailwind.config.ts` 中按「设计规范」给出的精确短横线名称将全部颜色添加到 `theme.extend.colors`（`paper`、`paper-deep`、`card`、`ink`、`ink-soft`、`rule`、`tomato`、`butter`、`mint`、`sky`、`grape`、`tomato-tint`、`butter-tint`、`mint-tint`、`sky-tint`、`grape-tint`）。`fontFamily`：`display: ['Bricolage Grotesque Variable', 'system-ui', 'sans-serif']`、`sans: ['Figtree Variable', 'system-ui', 'sans-serif']`、`mono: ['JetBrains Mono', 'ui-monospace', 'monospace']`。`boxShadow`：`hard: '4px 4px 0 #1A1714'`、`'hard-md': '6px 6px 0 #1A1714'`、`'hard-lg': '8px 8px 0 #1A1714'`。`borderWidth: { 3: '3px' }`。`maxWidth: { container: '1200px' }`。
  - `src/fonts.ts` 导入 `'@fontsource-variable/bricolage-grotesque'`、`'@fontsource-variable/figtree'` 与 `'@fontsource/jetbrains-mono/500.css'`。`src/main.ts` 首先导入 `src/fonts.ts` 与 `src/style.css`，随后渲染页面。
  - `src/style.css` 包含 `@tailwind base/components/utilities` 及：`body` 背景 `#FBF6EC`、文字 `#1A1714`、`font-sans`、`antialiased`；`.dot-grid` 点阵背景（`radial-gradient(#1A171422 1.2px, transparent 1.4px) 0 0 / 22px 22px`）；`.btn`、`.btn-primary`、`.btn-outline`、`.pill` 与 `.chip` 组件类；`@keyframes marquee`（`translateX(0)` 至 `-50%`）、`@keyframes pop-in`（`scale(.6) opacity 0` 至 `scale(1) opacity 1`，`cubic-bezier(.34,1.56,.64,1)`）；以及 `@media (prefers-reduced-motion: reduce)` 代码块，禁用跑马灯、弹出动画与所有时长超过 `0.01s` 的 CSS 过渡。
  - 文件结构：`src/content.ts`（带类型的全部文案、数字、芯片定义、特性、定价方案、评价、FAQ 与图片路径，统一导出为一个对象）；`src/lib/brand.ts`（`brandSlug` 取小写连字符化的品牌标识，非字母数字连续段替换为 `'-'` 并去除首尾 `'-'`，默认 `wobblebox`；`emailDomain` 为去除连字符后的 `brandSlug + '.com'`）；`src/lib/storage.ts`（包裹在 `try/catch` 中的安全 `localStorage` 读写，键名前缀为 `brandSlug + ':'`）；`src/lib/motion.ts`（从 `matchMedia` 读取 `reducedMotion` 布尔值，并监听变化以重载竞技场布局）。
  - `src/physics/` 物理引擎模块（除 `render.ts` 外均为纯 TypeScript，不碰 DOM）：`vec.ts`（轻量 2D 向量工具：`add`、`sub`、`scale`、`dot`、`cross`、`rotate`、`length`）、`body.ts`（`Body` 类型：`id`、`w`、`h`、`x`、`y`（中心坐标）、`angle`、`vx`、`vy`、`av`、`invMass`、`invInertia`、`restitution`、`friction`、`isStatic`、`sleeping`、`sleepTime`、`grabbed`）、`collide.ts`（基于分离轴定理 SAT 的 OBB-OBB 碰撞检测，遍历 4 条面法线，返回法线、穿透深度，并通过将入射边裁剪至参考面求得 1–2 个接触点）、`world.ts`（`World` 类：`bodies`、`gravity {x,y}`、`step(dt)`、`addBody`、`removeBody`、`wakeAll`、`setBounds(width,height)`）、`drag.ts`（指针抓取与抛掷）、`loop.ts`（固定时间步长驱动循环）、`render.ts`（将各刚体变换写入对应 DOM 元素）。
  - 引擎常量（置于 `src/physics/world.ts` 并导出以便读者调参）：固定步长 `1/120 s`；每动画帧最多 5 个子步（超出余量直接丢弃）；向下重力加速度 `G = 2600 px/s^2`；密度 `0.001`，故 `mass = w*h*0.001`、`inertia = mass*(w*w + h*h)/12`；线阻尼每秒 `0.02`、角阻尼每秒 `0.6`，按 `v *= 1 / (1 + damping*dt)` 施加；最大线速度 `4000 px/s`；弹性系数 `restitution` 字母块为 `0.3`、芯片为 `0.45`；全部刚体摩擦系数 `0.55`；静态墙体 `invMass = 0` 且 `invInertia = 0`。
  - `World.step(dt)` 流程：(1) 对唤醒且非静态的刚体积分重力与阻尼速度；(2) 宽阶段：跳过 AABB 包围盒不相交以及双方均休眠或静态的刚体对；(3) 窄阶段调用 `collide.ts`；当唤醒刚体以高于 `30 px/s` 的相对速度接触休眠刚体时将其唤醒；(4) 顺序冲量求解器（sequential-impulse solver），迭代 10 次，逐接触点计算：仅当接近速度超过 `60 px/s` 时应用弹性恢复法向冲量，累计法向冲量钳制为 `>= 0`，库仑摩擦冲量钳制在 `+/- friction * normal impulse` 范围内，使用标准有效质量 `1/(invMassA + invMassB + (rA x n)^2 invIA + (rB x n)^2 invIB)`；(5) 积分位置与角度；(6) 位置修正：沿法线按 `max(penetration - 0.5, 0) * 0.35` 按逆质量比例推开重叠刚体对；(7) 休眠判定：若刚体线速度 `< 8 px/s` 且 `|av| < 0.08 rad/s` 持续 `0.6 s` 则进入休眠（速度清零）；被抓取中的刚体永不休眠。
  - 边界设定：每个物理世界按容器尺寸创建三面静态墙：顶边贴合容器底部的地板（厚 `200 px`），以及位于容器左右外侧的墙壁（厚 `200 px`、高 `4000 px`，向上远超顶部）。不设天花板：抛出的物件可飞出上沿再落回。若任一刚体（例如窗口缩放后）超出容器 `120 px` 以上，将其传送至最近有效 x 坐标的地板正上方并清零速度。
  - `loop.ts`：`Runner` 类提供 `start()`、`stop()` 及基于 `requestAnimationFrame` 时间戳的累加器（单帧 delta 钳制不超过 `1/20 s`）。当所有刚体休眠且无刚体被抓取时自动停机，并在唤醒事件（指针按下、倾斜变化、重置、摇一摇、窗口缩放）时重启。每个物理世界的容器均由 `IntersectionObserver` 监听：滚出视口即停，重回视口再启；同时监听 `document` 的 `visibilitychange` 启停。
  - `render.ts`：每个刚体映射为容器内绝对定位元素（`top: 0; left: 0; will-change: transform`）。每帧更新 `transform = translate3d(x - w/2 px, y - h/2 px, 0) rotate(angle rad)`。为使硬朗偏移阴影无论刚体如何旋转始终朝向右下方，将 `(6, 6)` 偏移向量反向旋转 `-angle`，按 `0.5 px` 取整，仅当角度变化超过 `0.01 rad` 时才写入 `style.boxShadow = `${sx}px ${sy}px 0 #1A1714``。
  - `drag.ts`：刚体元素触发 `pointerdown` 时调用 `setPointerCapture`，标记为已抓取并唤醒，记录抓取点在刚体局部坐标系下的位置并添加 `is-grabbed` 类（内部包裹层缩放至 `1.06`，阴影偏移由 6 增至 `10 px`，`z-index: 50`，`cursor: grabbing`）。每步在抓取点施加弹簧阻尼拉力：`desired velocity = (pointer - grabWorldPoint) * 25`（钳制至 `3500 px/s`），在抓取点施加冲量 `(desired - velocityAtGrabPoint) * effectiveMass * 0.5`，使偏心抓取时物件自然摆动旋转。缓存最近 6 次带时间戳的指针采样；在 `pointerup` 或 `pointercancel` 时将刚体线速度设为最近 `100 ms` 内的指针平均速度（钳制至 `3000 px/s`），保留角速度并释放。悬停刚体显示 `cursor: grab`。在每个刚体元素和竞技场上设置 `touch-action: none` 防止拖拽时触发页面滚动，同时在竞技场空白背景层保留 `touch-action: pan-y` 以便触摸空白处仍可上下滚动页面。
  - `src/hero/arena.ts` 基于 `content.ts` 构建首屏物理世界：为 `[HERO_WORD]` 的每个非空格字符创建字母刚体、为每枚芯片创建刚体，生成 DOM、排布初始出生点、运行下落入场，并绑定「重置」、「摇一摇」与重力倾斜。`src/hero/tilt.ts` 处理 `DeviceOrientationEvent`。`src/features/vignettes.ts` 为每张特性卡片创建独立微型 `World`。`src/signup/confetti.ts` 创建注册横幅的彩纸物理世界。`src/sections/*.ts` 各自导出一个根据 `content.ts` 返回区块 HTML 字符串的函数；`main.ts` 将其拼接挂载至 `#app`，再逐一激活交互模块（顶栏、竞技场、跑马灯、特性物理剧场、定价切换、FAQ、注册横幅）。
  - 首次构建前，使用 `curl -L -o` 按「素材」中给出的精确文件名将所有图片下载至 `public/images/`。构建过程绝不发起远程下载。
  - 按「素材」说明制作 `public/favicon.svg`。`index.html`：设置 `<meta name='theme-color' content='#FBF6EC'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — 多人协作绘制界面草图</title>`（当 `[PRODUCT]` 变更时相应调整破折号后的副标题）。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。`dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件、`favicon.svg` 与三张人物头像，总大小控制在 5 MB 以内。

## 变量
- [BRAND] — 品牌名称（默认值：「摇摆盒」）。虚构的产品名称，简短生动。用于字标、页面标题、页脚字母积木块、邮箱（`hello@` + `emailDomain`）及 `localStorage` 键名。绝不可使用真实公司名。
- [PRODUCT] — 产品定位（默认值：「一款多人协作的浏览器界面草图画布」）。简短描述短语。驱动首屏副标题、页面标题、特性卡片、芯片标签与 FAQ。最适合富有趣味感的创意或效率工具。
- [AUDIENCE] — 目标人群（默认值：「产品设计师和负责落地界面的工程师」）。简短人群短语。用于首屏注脚、定价引言与评价身份标签。
- [HERO_WORD] — 首屏物理大字（默认值："SKETCH LOOSE"）。首屏从天而降的积木字符。建议 6–14 个大写字母（一到两个词，也可换为简短字符块）。每个非空格字符都会生成一块可拖拽积木，空格用于分隔词语。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/physics-playground-landing-page（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签与图片说明。布局、色彩、字体与动效保持不变。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 暖纸白 paper `#FBF6EC` — 页面背景与竞技场背景（温润米白画布）
- 深暖纸 paper-deep `#F3EADA` — 交替区块背景（特性区、FAQ）、输入框底色
- 卡片白 card `#FFFDF8` — 卡片与白色芯片填充色
- 浓墨黑 ink `#1A1714` — 全部 3px 描边、硬朗偏移阴影、标题与正文文字、页脚背景
- 柔墨灰 ink-soft `#5B544B` — 次级文案、说明文字、元信息标签
- 细隔线 rule `#E4D9C6` — 卡片与 FAQ 内部细分隔线
- 番茄红 tomato `#FF5A36` — 主糖果色：主按钮、分享芯片、字母轮播首色
- 黄油黄 butter `#FFC93C` — 糖果色：跑马灯横带、主推方案卡片、注册横幅背景
- 薄荷绿 mint `#34D399` — 糖果色：开关轨道、成功态、批注芯片
- 天空蓝 sky `#4D8DFF` — 糖果色：光标标签、链接悬停色、字母轮播色
- 葡萄紫 grape `#A77BFF` — 糖果色：第二枚光标标签、徽章、字母轮播色
- 番茄浅底 tomato-tint `#FFE1D8` — 番茄色系特性卡片的物理剧场底色
- 黄油浅底 butter-tint `#FFF1C7` — 黄油色系卡片的物理剧场底色
- 薄荷浅底 mint-tint `#D5F6E9` — 薄荷色系卡片的物理剧场底色
- 天空浅底 sky-tint `#DCE8FF` — 天空色系卡片的物理剧场底色
- 葡萄浅底 grape-tint `#ECE3FF` — 葡萄色系卡片的物理剧场底色

### 字体排版
- 展示字体：字母积木块、区块标题、价格数字、品牌字标：Bricolage Grotesque Variable (OFL)，字重 600/700/800
- 正文字体：正文文案、按钮、导航、FAQ：Figtree Variable (OFL)，字重 400/500/600/700
- 等宽字体：如 `'Frame 12'` 的芯片标签、剧场代码标签、眉标：JetBrains Mono (OFL)，字重 500

### 布局与动效
- 间距：8px 基础单位。容器最大宽度 1200px，左右内边距 24px（640px 以下为 16px）。各区块桌面端上下内边距 112px，移动端 72px。卡片间距 24px（移动端 16px）。区块标题组合：眉标（等宽 13px 大写，字距 0.08em，ink-soft）位于 h2 上方 12px；h2 采用 Bricolage 800，桌面端 56px/1.0、移动端 36px/1.05，字距 -0.02em；下方 16px 接 18px Figtree 引言段落（最大宽 560px，ink-soft）。
- 圆角：通体圆润饱满：字母积木块 18px（移动端 10px），芯片与按钮为 999px 胶囊（方形芯片除外为 14px），卡片 24px，首屏竞技场外框 28px，注册面板 32px，输入框 999px。所有带框元素统一采用 3px ink 描边。
- 动效：首屏坠落——字母按阅读顺序间隔 90 ms 依次生成，出生高度位于竞技场顶部上方 `y = -140` 至 `-620 px`，带 `+/-0.15 rad` 随机倾角；最后一个字母生成后再隔 70 ms 在随机 x 位置依次生成各芯片；全部下落、回弹与落稳均由物理引擎计算，而非 CSS 动画。
- 动效：贴纸按压感按钮——悬停 `translate(-2px,-2px)` 且阴影由 4px 增至 6px（120ms ease-out）；按下 `translate(2px,2px)` 且阴影归零（60ms）。
- 动效：被抓取刚体抬起——按住期间内部包裹层缩放至 1.06、阴影偏移增至 10px；松手后以 180ms `cubic-bezier(.34,1.56,.64,1)` 回弹至 1.0 与 6px。
- 动效：跑马灯横带每 40 s 向左无缝循环滚动一圈，悬停时暂停。
- 动效：区块标题与卡片在 20% 进入视口时以「弹出」动效显现：由 `translateY(24px) scale(0.96) opacity 0` 落回原位（520ms `cubic-bezier(.34,1.56,.64,1)`），卡片之间错峰 70ms；由 `IntersectionObserver` 单次触发。
- 动效：特性物理剧场在卡片进入视口时落下物件，随后循环演示：全部物件休眠且无交互满 5 s 后，物件在 200ms 内缩放至 0 并重新坠落。
- 动效：定价切换滑块伴随 260ms 过冲缓动滑动；价格数字纵向滚动切换（旧值上滑退出、新值自下方上滑入场），时长 250ms。
- 动效：评价卡片默认带微倾角（`-2deg`、`1.5deg`、`-1deg`），悬停时在 200ms 内摆正至 `0deg` 并上移 `translateY(-4px)`。
- 动效：`prefers-reduced-motion`——禁用坠落入场、倾斜重力、摇一摇、空闲重播循环、跑马灯滚动、弹出动画与数字滚动。首屏与特性剧场物件默认以精心编排的静态落稳布局呈现；但拖拽交互仍保持可用，松手后在正常重力下自然落稳。
- 图像与视觉：首屏的视觉锚点就是带边框的物理竞技场本身——一套精心设计的虚构画布应用模拟界面（点阵网格、迷你工具栏、粗描边硬阴影的糖果字母块与 UI 芯片），绝非平淡背景上的纯文字排版。全部 UI 芯片、剧场物件、图标与装饰图形均由 HTML/CSS 代码与 Lucide 图标绘制；禁止使用任何真实设计工具截图或雷同界面边框。全站仅有的三张位图是虚构人物的 AI 生成评价头像，属于同一插画系列：扁平矢量插画、无描边、无五官细节、暖米白底配柔和马卡龙色块、肩部以上剪影。头像裁切为 64px 圆形并加 3px ink 描边。

## 页面与区块
### 首页（`index.html`）
1. **内容文件与文案规范** — 下方所有文案均按默认值编写（`[BRAND]` = 摇摆盒，`[PRODUCT]` = 一款多人协作的浏览器界面草图画布，`[AUDIENCE]` = 产品设计师和负责落地界面的工程师，`[HERO_WORD]` = SKETCH LOOSE）。将所有字符串、价格与数字统一放入 `src/content.ts` 渲染。若变量值不同，请按相同结构与数量重写首屏文案、九枚芯片标签（保留形状、尺寸与配色）、跑马灯条目、六张特性卡片及剧场物件、定价条款、客户评价与 FAQ，使其契合新产品且自然可信。所有人名、公司名与数字均为虚构。默认固定事实：公司「[BRAND] Labs」、虚构地址「418 Lantern Row, Suite 3, Portland, OR 97209」、邮箱 `hello@` + `emailDomain`、Team 方案 4 个工作小时内响应支持、`38,000` 支团队、已创建 `120 万` 块画布、来自 `2,300` 条评价的 `4.8/5` 平均评分。
   布局：无
   动效：无
2. **顶部导航栏（全局共享）** — 品牌字标：30px 圆角方块（tomato 填充、3px ink 边框、8px 圆角、3px 硬阴影、旋转 `-8deg`）内置 `[BRAND]` 首字（Bricolage 800 18px），右侧紧跟 `[BRAND]`（Bricolage 800 24px）。导航链接：「特性」（`./index.html#features`）、「定价」（`./index.html#pricing`）、「用户故事」（`./index.html#stories`）、「FAQ」（`./index.html#faq`）。右侧：文字链接「登录」（`./index.html#signup`）与小型主按钮「免费开始」（`./index.html#signup`）。
   布局：吸顶，高 72px，paper 背景，容器宽度。左侧字标、中间导航（Figtree 600 16px，间距 32px）、右侧操作。页面滚动超过 16px 后显现 3px ink 底部边框。768px 以下将导航与「登录」折叠为 44px 方形菜单按钮（Lucide `menu`，展开后切换为 `x`），点击在顶栏下方滑出全宽菜单面板，纵向排列 22px 链接并以 `rule` 细线分隔，底部置全宽「免费开始」按钮。
   动效：悬停品牌方块时左右摇摆（`-8deg` → `6deg` → `-8deg`，400ms）。菜单面板下移 12px 并淡入（200ms）。
3. **首屏区** — 视觉隐藏的 `h1`：「用 [BRAND] 随性勾勒——[PRODUCT]。」竞技场上方可见文案：眉标胶囊「NEW · 3.0 多人实时便签上线」（等宽 13px，card 底色，3px ink 边框，左侧 8px mint 圆点）；副标题（Figtree 500，桌面端 22px / 移动端 18px，最大宽 620px）：「[BRAND] 是 [PRODUCT]。随性到随时开玩，精准到直接交付。」；主按钮「免费开始画草图」配 Lucide `arrow-right`；描边按钮「查看定价」；按钮下方注脚（14px ink-soft）：「免费畅用 3 块画布 · 无需绑卡 · 深受 [AUDIENCE] 喜爱」。下方竞技场模拟画布窗口：左上迷你工具栏（card 底色胶囊，含五个 32px 图标按钮：Lucide `mouse-pointer-2` 激活态配 butter 填充、`square`、`circle`、`type`、`pen-tool`）；右上控制区：「摇一摇」胶囊（Lucide `sparkles`，粗指针设备与减弱动效下隐藏）、「重置」胶囊（Lucide `rotate-ccw`），以及「开启重力倾斜」胶囊（Lucide `smartphone`，仅在 `typeof DeviceOrientationEvent.requestPermission === 'function'` 时显示）。左下角提示（等宽 13px ink-soft）：「抓住任意物件，用力抛出去。」（首次抓取后 600ms 淡出）。字母刚体：对应 `[HERO_WORD]` 每个非空格字符，圆角方块内含 Bricolage 800 字符、ink 字色，填充色按 tomato、butter、mint、sky、grape 顺序循环。九枚芯片刚体（标签 · 桌面尺寸 px · 填充色）：1 「分享」按钮配 Lucide `share-2` · `132x52` · tomato；2 开关芯片（36x20 mint 轨道、右侧白钮 +「对齐网格」）· `168x52` · card；3 色板芯片（四个 22px 圆点：tomato、butter、mint、sky）· `136x52` · card；4 光标标签配 Lucide `mouse-pointer-2` +「小满」· `116x48` · sky；5 光标标签 +「林澈」· `112x48` · grape；6 等宽标签 `'Frame 12'` · `128x44` · butter（仅桌面端）；7 滑块芯片：等宽 `'透明度'`、64px 轨道与停在 80% 的圆钮、`'80%'` · `184x52` · card（仅桌面端）；8 批注芯片配 Lucide `message-circle` +「这个很棒！」· `160x52` · mint；9 方形新增按钮配 paper 色 Lucide `plus` · `56x56` · ink，14px 圆角。所有芯片统一 3px ink 边框、Figtree 600 16px 标签与随转硬阴影。「重置」让所有物件从初始位置重新落下；「摇一摇」赋予每个刚体 `900–1400 px/s` 的向上冲量、随机横向速度 `+/-500 px/s` 以及随机角速度 `+/-4 rad/s`。
   布局：区块上内边距 40px、下内边距 56px。文案块居中对齐，纵向间距 20px；按钮并排（480px 以下全宽堆叠）。竞技场位于注脚下方 40px：通容器宽，桌面高 480px、640–1023px 高 420px、640px 以下高 400px；card 底色叠加 `.dot-grid` 点阵，3px ink 边框，28px 圆角，`hard-lg` 阴影，`overflow: hidden`；工具栏与控制胶囊距顶边及两侧各 16px 浮于刚体层之上（`z-index: 60`），地板即竞技场内底边。字母块尺寸：竞技场宽 ≥900px 时 `96x112`（字号 68px），640–899px 时 `72x84`（字号 50px），640px 以下时 `46x54`（字号 32px）。640px 以下芯片缩放至 `0.75` 且不生成芯片 6 与 7。字母初始 x 坐标按阅读顺序居中排布，字间距 10px、词间距 0.6 倍字宽；若整行超出竞技场宽度（如移动端），第一词居中，第二词抬高 1 块居中叠落其上。芯片在竞技场宽度 15% 至 85% 间随机 x 坐标生成。
   动效：首帧绘制后 250ms 启动物理坠落（见「设计规范」）。重力倾斜（`src/hero/tilt.ts`）：仅在粗指针设备启用；iOS 点击「开启重力倾斜」胶囊后调用 `DeviceOrientationEvent.requestPermission()`，获准后隐藏（被拒则显示「倾斜已禁用」2 s 后隐藏）；其他移动设备直接监听。方向映射重力：读取 `gamma`（横屏 `screen.orientation.angle` 为 90 或 -90 时改读 `beta`，-90 时取反），`gx = G * clamp(angle / 35, -1, 1)`，`gy = sqrt(max(G^2 - gx^2, (0.3 G)^2))`，每事件施加 0.15 系数低通滤波，当重力矢量变化超过 2% G 时唤醒全部刚体。倾斜启用期间在原按钮处显示小型 mint 胶囊「倾斜已开」。减弱动效下无坠落：刚体默认以休眠态排布于精心设计的静态构图——字母按阅读顺序平放地板居中、间距 10px（窄屏分两行，第一词叠在第二词上），芯片按 `content.ts` 固定槽位停放于字母两侧或上方；禁用倾斜与摇一摇，但保留拖拽。
4. **特性跑马灯** — 条目：「无限画布」、「实时光标」、「吸附组件」、「导出代码」、「版本历史」、「像素级批注」、「离线模式」、「深色画布」。相邻条目间插入旋转 `12deg` 的 14px 方形分隔点，依次循环 tomato、mint、sky、grape 填充色配 2px ink 描边。
   布局：通栏横带，butter 背景，上下各 3px ink 边框，高 72px（移动端 56px）。文字采用 Bricolage 700，桌面 28px / 移动 20px，间距 40px。轨道内重复渲染两遍列表以实现无缝循环。
   动效：CSS `marquee` 关键帧，40 s 匀速无限滚动，悬停时 `animation-play-state: paused`。减弱动效下静态居中展示且 `overflow: hidden`。
5. **特性网格（`#features`）** — 眉标「核心功能」；h2「认真干活，也不失趣味。」；引言：「从潦草草图到上线界面，设计团队所需的一切都在这里，绝无沉重负担。」六张卡片（标题 · 正文 · 强调色 · 物理剧场物件）：1 「实名实时光标」·「一眼看见谁在画布上、正指向哪里。单块画板最多支持 50 位协作者，每人拥有专属配色。」· sky · 三枚光标标签「阿娜」「拉吉」「小乔」（sky、grape、tomato）坠落碰撞；2 「磁吸复用组件」·「做一次按钮，处处复用。修改母组件，所有实例一秒内同步更新。」· tomato · 五块 `64x28` 积木在同一 x 坐标落下叠成高塔；3 「钉死像素的批注」·「把反馈钉在精确像素上。修改落地后一键标记已解决。」· mint · 四枚批注胶囊（「再大点？」「超赞」「右移 4px」「可以发了」）配 Lucide `message-circle`；4 「每个版本完整留存」·「随时回溯 12 个月历史记录，恢复任意画框而绝不丢失今日进度。」· butter · 六块 `120x18` 等宽标签板 `'v12'` 至 `'v7'` 如纸叠落；5 「一键交付代码」·「将任意画框导出为干净的 React、Vue 或 HTML + Tailwind 代码，即拷即用。」· grape · 等宽标签块 `'<div>'`、`'<Button />'`、`'flex'`、`'gap-4'`、`'rounded-xl'`；6 「万米高空也能画」·「断网照样编辑。重新联网瞬间自动同步，冲突处并排清晰对比。」· mint · 三块 48px 方形图标块，含 Lucide `cloud-off`、`refresh-cw` 与 `check`。
   布局：paper-deep 区块背景。网格：≥1024px 为 3 列，640–1023px 为 2 列，更窄为 1 列，间距 24px。每张卡片：card 底色、3px ink 边框、24px 圆角、`hard-md` 阴影、`overflow: hidden`。上部为 200px 高物理剧场区，底色为对应强调色的 `-tint` 浅底叠加 `.dot-grid`，下方以 3px ink 横线分隔，内置独立带墙与地板的 `World`。下部 24px 内边距，含 28px 强调色圆角序号方块（等宽数字）、Bricolage 700 24px 标题与 Figtree 16px ink-soft 正文。
   动效：卡片错峰弹出。卡片悬停 `translate(-2px,-2px)`、阴影从 6px 增至 8px。剧场在卡片 30% 进入视口时坠落物件，按「设计规范」循环，物件均可通过同一 `drag.ts` 拖拽把玩，卡片离开视口时对应物理世界暂停。减弱动效下物件直接以排齐落稳态呈现（高塔与纸板默认叠好），不循环。
6. **定价方案（`#pricing`）** — 眉标「透明定价」；h2「选个方案，留住好心情。」；引言：「免费起步。团队超出三块画布时再升级。每个方案都专为 [AUDIENCE] 设计。」计费切换：「按月」/「按年」（按年旁配 mint 徽章「立省 20%」），默认按月。三档方案：「涂鸦版 Doodle」· 月年均为 `$0` ·「适合业余项目尝鲜」· 包含：3 块画布、2 位编辑者、30 天版本历史、PNG 与 SVG 导出、社区支持 · 描边按钮「免费开始」。「工作室版 Studio」· 按月 `$12` /编辑者/月，按年显示 `$9` /编辑者/月并注明「按年计费 `$108`/年」·「适合自由职业者与小型团队」· 包含：无限画布、无限查看者、12 个月版本历史、导出 React/Vue/HTML 代码、自定义组件库、离线模式 · 徽章「最受欢迎」· 主按钮「开启 14 天试用」。「团队版 Team」· 按月 `$24` /编辑者/月，按年 `$19` 并注明「按年计费 `$228`/年」·「适合每周迭代的产品团队」· 包含：工作室版全部功能、跨团队共享组件库、管理员角色与审计日志、私密画布、4 个工作小时优先支持 · 描边按钮「联系我们」（指向 `./index.html#signup`）。卡片下方备注：「师生凭校园邮箱免费享工作室版。非营利组织享团队版五折优惠。」
   布局：paper 背景。计费切换居中置于引言下方：3px 描边胶囊内含两段 120px 选项与在激活标签后滑动的 butter 滑块。桌面端三卡并排（900px 以下堆叠，移动端将 Studio 置顶），间距 24px，顶部对齐。卡片：card 底色、3px 边框、24px 圆角、`hard-md` 阴影、32px 内边距；方案名 Bricolage 700 24px；价格 Bricolage 800 64px 配 Figtree 16px ink-soft `'/编辑者/月'`；计费说明 14px；简介；3px 分隔线；特性列表配 22px mint 圆形底 Lucide `check` 图标；底部全宽按钮。Studio 卡片采用 butter 填充、桌面端 `scale(1.04)`、`hard-lg` 阴影，并在右上角叠放旋转 `6deg` 的「最受欢迎」徽章（grape 填充、ink 边框、等宽 13px）。
   动效：滑块过冲滑动、价格数字滚动遵循「设计规范」。卡片错峰弹出。
7. **用户评价（`#stories`）** — 眉标「真实口碑」；h2「从此不再害怕设计评审。」三枚数据胶囊横排：「38,000 支团队」、「120 万块已建画布」、「4.8/5（2,300 条评价）」（配 butter 色 Lucide `star`）。三条引语：1 「我们用这一块画布替代了三款工具加一块白板。设计评审时长从 60 分钟缩短到 25 分钟。」— 普莉亚·拉曼（Priya Raman），设计负责人，蕨岸医疗（Fernbank Health）（`portrait-priya.webp`，强调色 tomato）；2 「这是第一款我们工程师不用推倒重写的代码导出工具。新手引导改版提前两个迭代上线。」— 马库斯·奥卡福（Marcus Okafor），前端工程师，潮汐货运（Tidewater Freight）（`portrait-marcus.webp`，强调色 sky）；3 「现在我和客户视频时直接同屏画草图。他们边拖来拖去边笑，确认定稿快得多。」— 莉娜·福格特（Lena Vogt），自由产品设计师，汉堡（`portrait-lena.webp`，强调色 mint）。
   布局：paper 背景。数据胶囊居中折行排列（胶囊形、card 底色、3px 边框、hard 阴影、Bricolage 700 20px）。三张评价卡桌面并排、移动端堆叠，间距 28px。每张卡片：card 底色、3px 边框、24px 圆角、`hard-md` 阴影、28px 内边距，边框内顶部饰 10px 强调色条带，配大号强调色 Bricolage 800 开引号、Figtree 500 20px/1.45 引文，底部横向排布 64px 圆形头像（3px ink 边框，`object-fit: cover`）与姓名（Figtree 700）及身份（14px ink-soft）。桌面端三卡分别倾斜 `-2deg`、`1.5deg`、`-1deg`，移动端摆正无倾斜。
   动效：错峰弹出；悬停摆正并上浮遵循「设计规范」。
8. **注册横幅（`#signup`）** — h2「你的第一块画布，随时就位。」副标题：「免费畅用 3 块画布。无需绑卡，没有试用倒计时。」表单：邮箱输入框（placeholder `'you@studio.com'`，aria-label「邮箱地址」）与主按钮「领取我的画布」。若邮箱未通过基础格式校验，在输入框下方显示提示：「这串邮箱看起来有点晃悠，再检查一下？」有效提交后：`preventDefault`，将 `{ email, at }` 存入 `localStorage` 键 `brandSlug + ':signup'`，将表单替换为成功文案「已加入！请查收收件箱中的第一块画布链接。」与展示所填邮箱的迷你 mint 胶囊，同时向面板内降落 16 块彩纸方块。页面加载时若该键已存在，直接展示成功态而不重复掉落彩纸。表单绝不向外部发送任何数据。
   布局：容器宽面板，32px 圆角，butter 填充，3px ink 边框，`hard-lg` 阴影，桌面内边距 72px / 移动 40px，文字居中，最小高度 360px，`overflow: hidden`，`position: relative`。h2 为 Bricolage 800，桌面 52px / 移动 34px。输入框与按钮合入同一 3px 描边胶囊行（card 底色输入框，按钮嵌于右侧），最大宽 520px，480px 以下全宽堆叠。彩纸物理世界铺满面板且位于文案之下（仅彩纸块本身响应指针事件）。
   动效：彩纸为 16 块 `18–30 px` 糖果色方块，2px ink 边框、4px 圆角，沿面板顶部间隔 60ms 随机旋转落下，落堆在面板底部且依然支持拖拽把玩。减弱动效下彩纸直接平铺静置于面板底部。
9. **常见问题（`#faq`）** — 眉标「FAQ」；h2「你想知道的，都在这里。」六条问答：「免费版真的是永久免费吗？」—「是的。涂鸦版包含 3 块画布、2 位编辑者与 30 天历史，想用多久就用多久，需要更多时再升级。」；「能导入我现有的设计文件吗？」—「直接拖入 SVG、PNG、PDF 文件，或从剪贴板粘贴画框即可。导入后图层依然保持可编辑。」；「代码导出具体怎么用？」—「选中任意画框，选择 React、Vue 或纯 HTML，即可获得带 Tailwind 类名的组件代码，以及对应色彩和间距的 CSS 变量。」；「支持离线工作吗？」—「工作室版与团队版均支持。在飞机上也能照常编辑，恢复联网瞬间自动同步，冲突处并排展示。」；「取消订阅后我的画布会怎样？」—「所有画布仍可随时查看，并可随时导出为 SVG 或 JSON。12 个月内绝不删除任何数据。」；「有教育或非营利组织优惠吗？」—「师生凭校园邮箱免费获得工作室版；非营利组织享团队版五折优惠。」
   布局：paper-deep 背景。桌面双栏：左 4/12 放眉标、h2 与小卡片「还有疑问？写信至 `hello@` + `emailDomain`」（mailto 链接）；右 8/12 放手风琴列表。移动端单列。每条问答：card 底色、3px 边框、18px 圆角、hard 阴影，条间距 12px；问题行 Figtree 700 18px，右侧配 32px 圆形 butter 按钮内置 Lucide `plus`；回答为 Figtree 16px ink-soft，内边距 20px。按钮具备 `aria-expanded` 与 `aria-controls`。
   动效：单开模式（默认展开第一条）。加号旋转 `45deg`，回答高度在 240ms ease-out 内平滑展开。减弱动效下瞬间切换。
10. **页脚（全局共享）** — 顶部：以静态字母积木块拼出 `[BRAND]`（沿用首屏积木样式，桌面 56px、移动 36px，交替 `-4deg` / `3deg` 倾斜，糖果色循环）。四列导航：产品（特性、定价、用户故事、FAQ）、公司（关于我们、招贤纳士——「开放 4 个职位」、媒体资料包）、资源（帮助中心、模板库、社区）、联系（`hello@` + `emailDomain`、「[BRAND] Labs, 418 Lantern Row, Suite 3, Portland, OR 97209」）。底栏：「© [BRAND] Labs」与低调链接「隐私政策」、「服务条款」。所有站内链接指向 `./index.html` 或 `./index.html#<section-id>`，邮箱使用 `mailto:` 链接。
    布局：ink 背景，paper 文字，顶部 3px butter 边框。容器上内边距 72px：左侧放字母积木字标，右侧 4 列网格（移动端位于字标下方，排为 2×2）。列标题等宽 13px 大写 butter 色；链接 Figtree 16px 80% 透明度 paper 色，悬停升至 100%。底栏以 15% 透明度 paper 1px 细线分隔，14px 文字。
    动效：悬停页脚每个字母积木块时轻微摇摆（300ms 内转回 `0deg` 再复位）。减弱动效下无动效。

## 素材
- image：本设计专属生成的评价人物头像（Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template），三位均为虚构人物。使用 `curl -L -o` 下载至 `public/images/`：https://media.vibefather.ai/assets/1869ad30-0c17-4c37-978d-8a5e2fdf32bf/portrait-priya.webp → `public/images/portrait-priya.webp`（评价 1；alt「设计负责人普莉亚·拉曼的插画头像」）；https://media.vibefather.ai/assets/1869ad30-0c17-4c37-978d-8a5e2fdf32bf/portrait-marcus.webp → `public/images/portrait-marcus.webp`（评价 2；alt「前端工程师马库斯·奥卡福的插画头像」）；https://media.vibefather.ai/assets/1869ad30-0c17-4c37-978d-8a5e2fdf32bf/portrait-lena.webp → `public/images/portrait-lena.webp`（评价 3；alt「自由产品设计师莉娜·福格特的插画头像」）。共三个文件。渲染时声明 `width="64"`、`height="64"` 与 `loading="lazy"`。
- image：其余所有视觉均由代码绘制：首屏竞技场（CSS 点阵网格、工具栏、字母块、芯片）、特性剧场物件、跑马灯分隔块、彩纸块与页脚字母块均为 Tailwind 样式化的 HTML 元素。不使用其他位图、占位图服务或真实软件截图。
- image：`public/favicon.svg`，手写代码绘制：64x64 viewBox，包含一个 tomato 色圆角正方形（`x 6, y 14, 40x40, rx 10`, `4px #1A1714` 描边）和一个 butter 色圆角正方形（`x 26, y 6, 30x30, rx 8`，同款描边），绕自身中心旋转 `14deg` 叠压在前者右上方。
- icon：Lucide（`lucide` npm 包，ISC），逐个按需导入并通过 Lucide 的 `createElement` 渲染进标记：`menu`、`x`、`arrow-right`、`mouse-pointer-2`、`square`、`circle`、`type`、`pen-tool`、`sparkles`、`rotate-ccw`、`smartphone`、`share-2`、`message-circle`、`plus`、`cloud-off`、`refresh-cw`、`check`、`star`。描边宽 `2.25`，颜色 `currentColor`。
- font：通过 Fontsource npm 包自托管，在 `src/fonts.ts` 导入：`@fontsource-variable/bricolage-grotesque`、`@fontsource-variable/figtree`、`@fontsource/jetbrains-mono` (500)。全部为 OFL-1.1；由 Vite 将 woff2 打包进 `dist/`。
- image：在项目根目录编写 `ASSETS.md`，以表格列出路径、来源 URL、作者与许可证：三张人物头像（来源为其 `media.vibefather.ai` URL，作者 VibeFather，许可「Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template」）；Lucide 图标（https://lucide.dev，Lucide contributors，ISC）；三个 Fontsource 字体包（Fontsource / 原字体设计师，OFL-1.1）；`favicon.svg` 及全部代码绘制图形（本项目原创）。

## 禁忌事项
- 严禁引入任何第三方物理引擎库（Matter.js、Planck.js、Rapier、Box2D 移植版、p2、cannon）：2D 物理引擎必须在 `src/physics/` 中从零手写。
- 严禁包含后端：无服务端代码、API 路由、数据库、鉴权或第三方 API。注册表单仅写入 `localStorage`，绝不向外发送任何数据。
- 严禁出现真实设计工具的品牌名称、Logo、界面截图或可辨识产品边框。每一枚芯片、工具栏与模拟 UI 物件均归属于虚构品牌 `[BRAND]`。
- 严禁抄袭现有物理首屏网站或设计工具营销页的文案、口号或标题措辞；按本提示词原创撰写全部文案。
- 严禁使用吉祥物、卡通角色或借用插画；装饰图形均为代码绘制的通用几何体。
- 严禁使用真实定价、真实用户数或真实客户 Logo；所有数字、评价、人名与公司名均须虚构。不设 Logo 墙。
- 字体仅限通过 Fontsource 本地自托管。严禁从 fonts.googleapis.com、fonts.gstatic.com 或其他 CDN 加载字体，严禁使用商业字体。
- 严禁使用 CDN `<script>` 或 `<link>` 标签、统计分析脚本或外链图片：所有图片必须在构建前下载至 `public/images/`。
- 严禁使用 Unsplash、Pexels、Pixabay 或其他图库站点图片，严禁使用占位图服务。
- 仅产出生产构建：压缩混淆、禁用 source map、不将 `src/` 复制到 `dist/`、相对资源路径（`base: './'`）、`dist/` 总大小控制在 20 MB 以内。
- 所有内部链接必须指向明确文件名（`./index.html` 或 `./index.html#section`），不得指向裸目录或 `'/'`。
- 除页脚可选署名链接外，网站任何位置不得提及 VibeFather。
- 拖拽刚体时严禁引发页面滚动或产生控制台报错；站点必须在 1440×900 与 390×844 下零报错运行且无横向滚动。
- 当竞技场或物理剧场离开视口、标签页隐藏或所有刚体已休眠时，严禁空转物理循环。
- 严格遵循 `prefers-reduced-motion`：禁用坠落入场、倾斜重力、摇一摇、空闲重播循环、跑马灯滚动与弹出动效；渲染预先落稳的精致布局且保持拖拽可用。
- 严禁在页面加载时自动请求设备方向权限；仅在用户点击「开启重力倾斜」胶囊时请求，且在无需授权的设备上不显示该按钮。
- 除非用户主动要求，否则不得擅自更改技术栈（Vite 5、原生 TypeScript、Tailwind CSS 3.4）或引入 UI 框架。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/physics-playground-landing-page · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 申请移除：https://vibefather.ai/takedown
