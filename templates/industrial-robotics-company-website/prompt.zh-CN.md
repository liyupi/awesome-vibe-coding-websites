> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 工业机器人公司网站

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一套采用钢灰工业视觉的单页 B2B 官网，服务于专注 [PRIMARY_USE] 原创工业机械臂的制造商「[BRAND] 机器人」。首屏以全出血洁净厂房实景照铺底，以机械臂为视觉锚点并配等宽规格芯片；随后依次展开：四项核心数据带；三款机械臂（TL-120、TL-190、TL-260）的标签页规格表，每款均配有一张原创代码绘制的 SVG 侧面轮廓图；四张带量化实证句的行业应用卡片；全宽部署周期视差横幅；纯本地计算的投资回报率（ROI）计算器（操作员与班次滑块，基于当前所选机型与明确公式实时核算）；三篇配图客户案例；以及纯客户端演示预约表单。所有规格参数、价格与 ROI 测算结果均为虚构示例数据，并在页面中清晰标注。

- 目标受众：正在评估资本设备的 [AUDIENCE]，以及希望将该模板改造用于其他参数驱动型工业设备的硬件创始人与自动化系统集成商。
- 目标：将硬核数据摆在首位——技术参数、落地实证与回本周期——并通过 #demo 表单将工厂团队高效转化为现场演示预约。
- 语气风格：工业化、精准利落。使用简短的陈述句、规范工程单位与等宽字体数据标注。笃定而无空洞口号，每一项量化主张均标注为示例数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 motion/react 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/saira (OFL-1.1)、@fontsource-variable/barlow (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 搭配 react-ts 模板初始化项目。单页结构：项目根目录 index.html，入口为 src/main.tsx。package.json 脚本：dev 'vite'，build 'tsc -b && vite build'，preview 'vite preview'。
  - vite.config.ts：base 设为 './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。图片存放在 public/images/ 中，以 './images/<file>' 相对路径引用。确保 dist/ 总大小控制在 6 MB 以内。
  - 通过 PostCSS 接入 Tailwind 3.4，content 设为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 中扩展颜色（steel、panel、panel-2、line、chip、ink、slate、faint、orange、orange-deep、orange-tint），fontFamily：display ['Saira Variable', 'system-ui', 'sans-serif']、sans ['Barlow Variable', 'system-ui', 'sans-serif']、mono ['IBM Plex Mono', 'ui-monospace', 'monospace']，maxWidth { container: '1180px' }，borderRadius { card: '6px', chip: '3px', btn: '4px', photo: '6px' }。
  - src/fonts.ts 导入 @fontsource-variable/saira (600, 700)、@fontsource-variable/barlow (400, 500, 600) 以及 @fontsource/ibm-plex-mono (400.css, 500.css, 600.css)；src/main.tsx 导入 src/fonts.ts 与 src/index.css。index.css 包含 Tailwind 图层、body 背景色 #ECEEF0 与文字色 #1D2126，以及 @media (prefers-reduced-motion: reduce) 媒体查询块将 CSS 动画与过渡缩短至 0.01ms。
  - 目录结构：src/content.ts（强类型定义所有文案、机械臂参数、行业、案例，不含 FAQ）、src/lib/brand.ts（brandSlug、emailDomain、companyName、address）、src/lib/roi.ts（纯函数 ROI 数学模型）、src/components/（Header.tsx、MobileMenu.tsx、Hero.tsx、StatBand.tsx、Arms.tsx、ArmProfile.tsx、Industries.tsx、InstallBand.tsx、RoiCalculator.tsx、Cases.tsx、DemoForm.tsx、Footer.tsx、Button.tsx、Reveal.tsx），以及按页面顺序编排各区块的 src/App.tsx。
  - src/lib/roi.ts 导出 computeRoi({operators, shifts, hourlyRate, armPrice})，严格实现 ROI 区块中给出的数学公式；组件内部绝不重复推导数值。小时人工费率通过剥离 [LABOR_RATE] 中的非数字字符解析得到。
  - Reveal.tsx 用 Motion 的 whileInView 向上淡入动画包裹区块（opacity 0 -> 1，y 20 -> 0，duration 0.6，ease [0.22, 1, 0.36, 1]，viewport once 且 amount 0.2），开启减弱动态效果时直接静态呈现。在应用根部包裹 MotionConfig reducedMotion='user'。
  - index.html：lang 设为 zh-CN（或按站点语言），<meta name='theme-color' content='#ECEEF0'>，<link rel='icon' href='./favicon.svg' type='image/svg+xml'>，<title>[BRAND] 机器人 — 面向 [PRIMARY_USE] 的工业机械臂</title>。public/favicon.svg 为品牌标志图形（安全橙底色方块配白色胶囊机械臂轮廓）。
  - 构建前使用「素材」中的 curl 命令将全部六张图片下载至 public/images/，并按「素材」要求在项目根目录撰写 ASSETS.md。

## 变量
- [BRAND] — 品牌名称（默认值：「拓凡」）。虚构公司名；站内品牌统称为「[BRAND] 机器人」。绝不使用任何真实机器人厂商名称，也不可使用易让人联想到真实厂商的名称或标识。
- [AUDIENCE] — 采购决策受众（默认值：「中型制造工厂厂长」）。用于首屏副标题、行业引言与演示表单文案。
- [PRIMARY_USE] — 核心作业场景（默认值：「码垛与机床上下料」）。描述机械臂日常作业的简短短语，贯穿首屏、行业、案例与页脚介绍。可替换为焊接、点胶、实验室搬运等，并同步重写实证数据句。
- [LABOR_RATE] — 示例人工时薪（默认值：「$38」）。作为 ROI 计算器默认全口径人工时薪（货币符号后跟数字）。计算器内明确标注为可编辑示例值。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/industrial-robotics-company-website 的小号「Template by VibeFather」署名链接（默认值：yes；删除此行可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签和图片描述，保持相同的篇幅、语气和结构。布局、配色、字体和动效保持不变。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 钢灰底色（steel） `#ECEEF0` — 页面背景，浅钢灰色
- 纯白面板（panel） `#FFFFFF` — 卡片、规格表、计算器、表单底色
- 浅灰面板（panel-2） `#F6F7F8` — 嵌入式区域、芯片、页脚底色
- 细线灰（line） `#D8DCE0` — 细描边与表格分隔线
- 芯片灰（chip） `#F1F3F5` — 等宽标签芯片背景
- 深炭黑（ink） `#1D2126` — 标题、主正文、机械臂线条描边
- 工业岩灰（slate） `#4E565E` — 正文文案
- 淡钢灰（faint） `#8A939C` — 图注、等宽标签、脚注
- 安全橙（orange） `#E8590C` — 工业安全强调色：CTA 按钮、激活标签竖条、关节环、实证数字、滑块填充
- 深安全橙（orange-deep） `#C44908` — 悬停与按下状态
- 浅橙底色（orange-tint） `#FCE9DF` — 高亮表格行、指标芯片、聚焦提示底色

### 字体排版
- 展示标题：H1 clamp(40px, 5vw, 64px) 行高 1.05 字距 -0.01em 字重 700；H2 clamp(28px, 3.4vw, 42px) 字重 700；卡片与机械臂标题 20-22px 字重 600：Saira Variable (OFL)，字重 600/700
- 正文文本：正文 16px/1.6，副标题 17px，导航 14px，按钮 15px 字重 600：Barlow Variable (OFL)，字重 400/500/600
- 等宽数据：规格芯片、表格键名、计算器数值、区块眉标（11-12px，字距 0.12em，全大写）、图注：IBM Plex Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基准网格。容器最大宽度 1180px，左右内边距 24px（640px 以下为 20px）。区块上下内边距在桌面端为 104px，移动端为 76px。区块标题下方留白 48px。卡片内边距 24-28px；规格表单元格上下内边距 14px。
- 圆角：利落工业倒角：卡片与照片 6px；芯片 3px；按钮与输入框 4px；滑块轨道直角。全站不使用胶囊圆角（pill）。
- 动效：机械臂标签页切换：轮廓 SVG 与规格表以 240ms 交叉淡入（opacity 0 -> 1），表格各行以 30ms 间隔交错显现；激活标签的左侧橙色竖条在 200ms 内平滑滑移。
- 动效：ROI 计算器：拖动滑块时，输出结果通过 Motion animate 对 motion value 执行 300ms 数值补间并按格式取整显示；滑块轨道从左至滑块头以橙色实时填充。
- 动效：部署横幅：背景照片随该区块滚动产生 0 -> 6% 的纵向视差位移（仅操作 transform）。
- 动效：滚动显现：向上淡入 20px，0.6s，缓动曲线 [0.22, 1, 0.36, 1]，仅触发一次，子项交错 0.06-0.08s。
- 动效：prefers-reduced-motion：取消交叉淡入（即时切换）、取消数值补间（即时刷新数字）、取消视差；滑块仍保留直接交互功能。
- 图像风格：六张生成照片呈现同一座现代化厂区的统一质感——整洁敞亮的现代厂房、天窗洒落的柔和均匀日光、抛光混凝土地面、冷灰与白色工业设备点缀小面积安全橙；画面无人物、无可读文字、无任何品牌标志。照片中的机械臂均为中性无品牌造型。页面内的机械臂参数图则采用原创代码绘制 SVG 侧面轮廓——胶囊式臂杆、球形关节、米白外壳配安全橙关节环，造型专为本模板设计，刻意区别于任何真实机器人品牌。

## 页面与区块
### 首页（`index.html`）
1. **内容文件与文案规范** — 本提示词中的文案基于默认值撰写（[BRAND] = 拓凡，[AUDIENCE] = 中型制造工厂厂长，[PRIMARY_USE] = 码垛与机床上下料，[LABOR_RATE] = $38）。将每一段文字、机械臂参数、行业、案例、芯片、表单标签与页脚链接全部集中存放在 src/content.ts 中并由组件渲染，组件内不写死任何文案。当变量值改变时，须针对新的品牌、受众与核心场景重写所有标题、副标题、行业实证句、客户案例与表单引言，同时保持相同的版式结构与条目数量（3 款机械臂、4 个行业、3 篇案例、3 项计算器输出）。在 src/lib/brand.ts 中派生品牌信息：brandSlug = [BRAND] 转小写（或拼音/英文标识，将非字母数字替换为 '-'，默认 torvan）；emailDomain = 去除连字符的 brandSlug + '.com'（默认 torvan.com）；companyName = [BRAND] + '机器人有限公司'；address = '俄亥俄州代顿市铸造路 700 号 C 栋，45404'（更换品牌时同步改写）。机械臂型号保留 TL-120 / TL-190 / TL-260 及对应绘制几何，除非构建者自定义全新产品线。所有数据（参数、售价、回本周期、实证指标）均为面向虚构品牌的示例值，须按各区块要求保留示例声明；不放置客户 Logo 墙，不放虚构案例之外的客户评价。
   布局：无视觉输出。content.ts 导出强类型对象：brand、nav、hero、stats、arms（3 款，含规格与价格）、industries（4 项）、cases（3 项）、roiCopy、demo、footer。区块排列顺序：顶部导航、首屏、核心数据带、机械臂产品线、行业应用、部署横幅、ROI 计算器、客户案例、预约演示、页脚。
2. **顶部导航（全局，吸顶）** — 左侧：品牌图标 + 字标「[BRAND] ROBOTICS」（Saira 700，16px，全大写，字距 0.04em；或「[BRAND] 机器人」）。品牌图标为 28px 内联 SVG——圆角 3 的安全橙（#E8590C）方块，内部为白色胶囊机械臂字形：两段成角度的圆角矩形连杆加两个白色关节圆点，2px 描边。导航链接（Barlow 500，14px，#4E565E，悬停 #1D2126）：机械臂（#arms）、行业应用（#industries）、投资回报（#roi）、客户案例（#cases）。右侧：安全橙方角按钮「预约演示」（href #demo）。
   布局：顶部固定，高 66px，通栏宽度；内部容器 1180px，水平内边距 24px，flex 两端对齐垂直居中。始终保持纯白 #FFFFFF 背景与 1px 底部 #D8DCE0 边框（无透明态）。视口小于 900px 时隐藏导航链接，保留精简版按钮与一个 40px 图标按钮（Lucide Menu），点击后自导航栏下方展开通栏抽屉面板（#FFFFFF 背景，#D8DCE0 底边），内含 18px、行高 56px 的四个链接及通栏「预约演示」按钮；点击 X、按 Esc 或点击任意链接均关闭抽屉。锚点平滑滚动并预留 74px 顶部偏移。
   动效：抽屉面板通过 Motion 执行 220ms ease-out 高度/透明度过渡。其余元素静止。
3. **首屏：洁净厂房中的机械臂** — 眉标（等宽 12px，全大写，字距 0.14em，white/80）：「[BRAND] 机器人 · [PRIMARY_USE]」。两行纯白 H1：「永不请假的」「额外班次。」副标题（18px，rgba(255,255,255,0.85)，最大宽 560px）：「[BRAND] 机械臂全天候三班倒承接 [PRIMARY_USE]——利用一个周末完成部署，以月而非年收回成本，专为 [AUDIENCE] 打造。」按钮组：安全橙主按钮「预约演示」（href #demo）与线框次按钮「测算投资回报」（1.5px 白色边框，href #roi）。规格芯片（等宽 12px 全大写，白字配 rgba(255,255,255,0.14) 半透明模糊底）：「臂展 1.9 M」、「负载 12 KG」、「重复精度 ±0.02 MM」。右下角图注（等宽 11px，white/70）：「3 号工位 TL-190 — 示例实景图」。
   布局：全视口首屏（min-height 90vh）。背景图 hero-arm.webp 绝对定位铺满，object-fit cover，object-position center 40%；叠加线性渐变遮罩 linear-gradient(90deg, rgba(18,22,26,0.78) 0%, rgba(18,22,26,0.35) 45%, rgba(18,22,26,0.15) 100%)。内容容器 1180px，左对齐垂直居中（padding-top 120px，padding-bottom 96px）：左侧栏（最大宽 620px）依次放置眉标、H1、副标题与按钮，按钮下方横向排列规格芯片（移动端自动折行）。移动端：H1 缩至 40px，芯片 3 项折行排布，隐藏右下角图注。
   动效：入场延迟 80ms 后，眉标、H1、副标题、按钮与芯片依次向上淡入（y 20 -> 0，交错 0.07s）。背景图加载时在 1.2s 内从 1.04 缩至 1（仅一次）。减弱动态效果下全部元素直接就位。
4. **核心数据带** — 四组虚构工程数据，等宽数值配说明标签：「3」/「款机型，同一套控制栈」；「40,000 H」/「平均无故障运行时间」；「±0.02 MM」/「TL-190 重复定位精度」；「48 H」/「标准周末部署周期」。均为示例数据。
   布局：首屏下方的通栏深色带，背景 #1D2126，上下内边距 36px。容器 1180px；四等分单元格之间以 1px rgba(255,255,255,0.14) 竖线分隔。数值使用 IBM Plex Mono 600、30px、#FFFFFF，单位略小（18px，#8A939C）。标签为等宽 11px 全大写，#8A939C，上边距 6px。移动端转为 2x2 网格并配水平分隔线。
   动效：滚动进入视口 30% 时各单元格以 0.07s 交错向上淡入（仅一次）。数字不做递增计数动画。
5. **机械臂产品线：标签页规格表（#arms）** — 区块眉标（等宽 12px，全大写，字距 0.14em，#8A939C）：「产品矩阵」。H2：「三款机械臂。参数一目了然。」副标题（17px，#4E565E）：「选择型号，侧面轮廓图与技术规格表同步切换。当前为演示系列示例参数，所有数值均为虚构。」纵向标签列表：TL-120 紧凑型 —「机床间紧凑工位」；TL-190 通用型 —「单产线码垛与上下料」（默认激活）；TL-260 重载型 —「整托盘码垛与冲压上下料」。规格表各行（左侧等宽键名，右侧数值）：TL-120 — 臂展 1.2 M · 负载 6 KG · 重复精度 ±0.03 MM · 底座占地 180×180 MM · 节拍时间 0.9 S · 适用场景：紧凑工位 · 参考价 $28,400（示例）；TL-190 — 臂展 1.9 M · 负载 12 KG · 重复精度 ±0.02 MM · 底座占地 220×220 MM · 节拍时间 1.1 S · 适用场景：单线作业 · 参考价 $41,900（示例）；TL-260 — 臂展 2.6 M · 负载 24 KG · 重复精度 ±0.05 MM · 底座占地 300×300 MM · 节拍时间 1.6 S · 适用场景：整盘重载 · 参考价 $63,500（示例）。参考价所在行使用浅橙底色（orange-tint）。表格下方放置线框按钮「获取 TL-190 报价」（型号文字随激活标签联动）指向 #demo，以及等宽脚注「示例参数 — 正式发布前请替换为实际型号规格」。
   布局：区块上下内边距 104px（移动端 76px），背景 #ECEEF0。区块标题左对齐最大宽 640px，下边距 48px。三栏网格（间距 28px；小于 900px 纵向堆叠）：标签栏（占 3 列）、机械臂轮廓图（占 5 列）、规格表（占 4 列）。标签栏：纵向列表，每行内边距 14px 16px，行间 1px #D8DCE0 分隔线，型号名称（Saira 600，18px）+ 一行定位说明（14px，#4E565E）；激活行左侧配 3px 安全橙竖条并采用 #FCE9DF 底色。轮廓图面板（ArmProfile.tsx）：纯白卡片，1px #D8DCE0 边框，圆角 6px，内边距 24px，居中渲染侧面轮廓 SVG，下方配等宽图注「TL-190 · 侧面轮廓 · 原创几何构型」（型号随标签联动）。规格表：纯白面板，1px #D8DCE0 边框，圆角 6px；行上下内边距 14px 配 1px #D8DCE0 分隔线；键名等宽 11px 全大写 #8A939C，数值 IBM Plex Mono 500、15px、#1D2126 右对齐；参考价行底色 #FCE9DF，数值色 #C44908。机械臂轮廓 SVG（viewBox 0 0 360 300）——原创几何结构，刻意区别于任何真实品牌：地面阴影椭圆 (180,268) rx120 ry14 填充 rgba(29,34,38,0.10)；底座板矩形 (120,252,120,12) rx3 填充 #D8DCE0 描边 #1D2126 1.5；立柱圆角矩形 (162,182,36,72) rx10 填充 #F3EFE7 描边 #1D2126 1.5；肩部球体圆 (180,170) r26 填充 #F3EFE7 描边 #1D2126 1.5，内缩 4px 绘 3px 描边 #E8590C 安全橙环；大臂胶囊圆角矩形 w150 h34 rx17（自肩部旋转 -40°）填充 #F3EFE7 描边 #1D2126 1.5，远端配 3px 橙环；肘部球体 r18 填充 #F3EFE7 描边 #1D2126 1.5 配橙环；小臂胶囊 w120 h26 rx13 旋转 +25°，同款配色处理；腕部球体 r12 配橙环；夹爪：手掌块矩形 w36 h22 rx4 与两根间距 6px 的平行指块矩形 w8 h34，填充 #1D2126。连杆长度按型号等比缩放：TL-120 ×0.75、TL-190 ×1.0、TL-260 ×1.3（底座与关节环尺寸保持恒定，图形自动重新居中）。
   动效：切换标签时，轮廓图与规格表以 240ms 交叉淡入（opacity 0 -> 1），规格表各行间隔 30ms 交错入场；激活标签左侧橙条滑移 200ms；底部报价按钮文字以 150ms 淡入切换。悬停标签行底色变为 #F6F7F8。减弱动态效果下即时切换。
6. **行业应用（#industries）** — 区块眉标：「落地场景」。H2：「四类车间，四组实证。」副标题：「面向 [AUDIENCE] 的演示产线示例成效——虚构设定、贴合产线逻辑、明确标注。」四张卡片：1）食品饮料包装（图标 Package，芯片「线尾码垛」）—「三套工位接管果汁灌装厂线尾码垛，换产耗时缩短 23%。」2）汽车零部件（图标 Car，芯片「冲压上下料」）—「一台 TL-260 在冲压车间夜班同步服务两条压机线，废品率下降 0.4 个百分点。」3）电子装配（图标 Cpu，芯片「PCB 搬运」）—「TL-120 机械臂在 SMT 产线间转运电路板，日均完成 11,000 次循环，重复精度 ±0.03 mm。」4）金属加工（图标 Hammer，芯片「锯床上料」）—「锯床上下料单元在午休期间无人值守连续作业，如今一名操作员可看管 4 台锯床。」每个实证数字（23%、0.4、11,000、4）均以安全橙高亮呈现。
   布局：区块上下内边距 104px，纯白背景 #FFFFFF。标题左对齐最大宽 620px，下边距 48px。2x2 网格（间距 20px；小于 900px 转为单列）。卡片底色 #F6F7F8，1px #D8DCE0 边框，圆角 6px，内边距 24px；顶行：40px 图标方块（#FCE9DF 底配深炭黑图标，圆角 3）+ 右侧芯片（#F1F3F5 底等宽 10px）；标题（Saira 600，20px，上边距 14px）；实证句（15px，#4E565E）。
   动效：卡片以 0.07s 交错向上淡入（仅一次）。悬停时卡片边框加深至 #8A939C，无其他多余动效。
7. **部署横幅（视差照片）** — 宽幅厂房实景照之上居中排布一行主旨：纯白 H2「周五进场落地，周一正式投产。」副标（等宽 12px 全大写，white/80）：「48 小时 · 两名工程师 · 首件试产即时验证」。不设按钮。
   布局：全出血横幅，最小高度 420px，position relative，overflow hidden。背景图 bay-wide.webp 绝对定位覆盖，translateY 随滚动驱动（视差）；叠层遮罩 linear-gradient(180deg, rgba(18,22,26,0.55), rgba(18,22,26,0.75))。居中内容区最大宽 720px，内边距 96px 24px：H2（Saira 700，clamp(28px,3.4vw,44px)，纯白），下方紧跟等宽副标。
   动效：视差效果：横幅穿过视口时背景图沿纵轴平移自身高度的 0 -> 6%（rAF 驱动，仅操作 transform）。文字内容向上淡入一次。减弱动态效果下图片固定、文字静态就位。
8. **ROI 投资回报计算器（#roi）** — 区块眉标：「投资回报测算」。H2：「两个滑块，算清回本周期。」副标题：「全部计算基于示例费率在浏览器本地完成——对外报价前请替换为贵厂实际数据。」左栏输入项：滑块「单班操作员人数」1-8（默认 2），滑块「每日班次数」1-3（默认 2）；其下方等宽说明行：「人工时薪 [LABOR_RATE]/小时 — 示例默认值，一处修改全局生效」，以及当前联动机型芯片：「所选机型：TL-190 · $41,900 示例价」（跟随机械臂标签页联动，默认 TL-190）。右栏输出结果及等宽标签：「年替代人工成本」（大号美元金额）、「预计回本周期」（月，保留 1 位小数）、「3 年净收益」（大号美元金额）。输出下方附测算假设芯片（等宽 11px，#4E565E 文字配 #F1F3F5 底）：「2080 小时/年」、「70% 稼动率」、「4%/年 维保费」、「集成费 $18,500/工位 + $2,400 培训费」。脚注（13px，#8A939C）：「采用虚构费率的示例演算。默认配置——2 名操作员、2 班倒、$38/小时搭配 TL-190——约可替代年人工成本 $221K，回本周期 6.8 个月，3 年净收益约 $531K。」
   布局：区块上下内边距 104px，背景 #ECEEF0。标题左对齐最大宽 640px，下边距 48px。计算器置于单个纯白面板中（1px #D8DCE0 边框，圆角 6px，内边距 32px），分两栏排布（间距 40px；小于 900px 纵向堆叠）。滑块：自定义 range 控件——高 4px 的 #D8DCE0 轨道，自左至滑块头以 linear-gradient 按值填充安全橙，22px 正方形滑块头（#1D2126 填充配 3px 安全橙边框），每个标签右侧显示等宽数值芯片。输出区：三项垂直叠放；数值使用 IBM Plex Mono 600、40px、#1D2126（「预计回本周期」单位「 个月」或「 MO」为 20px #8A939C）；每项上方配 11px 全大写等宽标签 #8A939C。假设芯片在输出下方自动折行。
   动效：滑块拖动时橙色轨道实时填充；任意输入或联动机型变更时，输出数值以 300ms 平滑补间过渡并按格式取整。减弱动态效果下即时跳变。数学模型（严格在 src/lib/roi.ts 中以纯函数实现）：rate = 提取 [LABOR_RATE] 中的数字；hours = operators * shifts * 2080；saved = hours * rate * 0.7；cells = operators；hardware = cells * armPrice；integration = cells * 18500 + 2400；total = hardware + integration；upkeep = 0.04 * hardware；netYear = saved - upkeep；paybackMonths = total / netYear * 12（保留 1 位小数）；threeYearNet = 3 * netYear - total。美元金额带千位分隔符且不保留小数；3 年净收益以完整美元数字显示。
9. **客户案例（#cases）** — 区块眉标：「车间实录」。H2：「三个部署案例，三组核心指标。」案例 1 — 照片 pallet-cells.webp，芯片「食品加工」，「湖岸食品」—「3 台 TL-190 负责线尾码垛。换产时间缩短 23%；原计划新招的 6 个空缺岗位转由内部调岗补齐。」指标芯片：「换产提速 23%」。案例 2 — 照片 conveyor-line.webp，芯片「金属冲压」，「万达冲压」—「2 台 TL-260 协同看管两条冲压产线。安装两个月内即跑通黑灯夜班。」指标芯片：「废品率降 0.4 个百分点」。案例 3 — 照片 detail-gripper.webp，芯片「电子制造」，「奥林电路」—「4 台 TL-120 在 SMT 产线间精准转运板卡，日均 11,000 次循环，重复精度 ±0.03 mm。」指标芯片：「11,000 次循环/日」。网格下方脚注（13px，#8A939C）：「以上客户名称与实施成效均为演示网站虚构示例。」
   布局：区块上下内边距 104px，纯白背景 #FFFFFF。标题左对齐，下边距 48px。三栏卡片网格（间距 24px；小于 900px 单列）。卡片底色 #F6F7F8，1px #D8DCE0 边框，圆角 6px，overflow hidden；顶部照片 4:3 裁切（cover；detail-gripper.webp 原图为方形，居中裁切）；内容区内边距 20px：行业芯片（#F1F3F5 底等宽 10px）、客户名（Saira 600，20px）、两行摘要（15px，#4E565E）、指标芯片（#FCE9DF 底配 #C44908 文字，等宽 11px）。
   动效：卡片以 0.07s 交错向上淡入（仅一次）。悬停时照片在框内平滑缩放 1 -> 1.03。减弱动态效果下保持静止。
10. **演示预约表单（#demo）** — 左栏：照片 bay-detail.webp（4:3，底边饰 3px 安全橙细条）及等宽图注「代顿展厅 3 号工位 — 示例实景图」。右栏：区块眉标「现场实测」。H2：「预约产线演示。」说明（16px，#4E565E）：「30 分钟实机演示，可选择我方展厅或贵厂车间——围绕 [PRIMARY_USE]、您的实际工件与目标节拍展开，面向 [AUDIENCE] 定制。我们将在一个工作日内通过邮件确认排期。」表单字段（标签为等宽 11px 全大写）：姓名（text，必填）、公司名称（text，必填）、工作邮箱（email，必填）、应用场景（select：码垛 / 机床上下料 / 工件检测 / 暂未确定）、补充说明（textarea，占位符「工件重量、目标节拍、工位尺寸——任何参考信息均可填写。」）。提交按钮：安全橙按钮「预约演示」。成功态面板：40px 浅橙方块内嵌安全橙 Check 图标，标题「预约已登记」，正文「感谢提交——我们将在一个工作日内由 hello@ + emailDomain 发送确认邮件。」，并配文字按钮「提交另一份预约」。校验报错：在字段下方以 #C44908 显示行内提示「此项为必填」/「请输入有效的工作邮箱」，并设置 aria-invalid。
    布局：区块上下内边距 104px，背景 #ECEEF0。两栏排布：照片占 5 列（桌面端 sticky top 96px），表单占 7 列置于纯白面板内（1px #D8DCE0 边框，圆角 6px，内边距 32px）。字段采用两列网格（姓名+公司、邮箱+场景、补充说明通栏）；输入框纯白底 #FFFFFF、1px #D8DCE0 边框、圆角 4px、内边距 12px 14px、聚焦外环 2px 安全橙。移动端照片置于表单上方且取消吸顶。
    动效：面板向上淡入（仅一次）。成功态面板以 220ms 淡入并从 0.98 缩至 1。表单提交时调用 preventDefault，仅变更本地前端状态，不发送任何网络请求。
11. **页脚** — 左侧：品牌图标 +「[BRAND] ROBOTICS」，一句话介绍「专注 [PRIMARY_USE] 的工业机械臂。」，以及地址「俄亥俄州代顿市铸造路 700 号 C 栋，45404」与联系邮箱 hello@ + emailDomain。三列链接：产品（机械臂 #arms、行业应用 #industries、投资回报 #roi）、验证（客户案例 #cases、预约演示 #demo）、公司（关于我们、维保服务、加入我们 -> #top）。底部版权行：左侧为「© 」+ companyName（不带年份、不带日期）；右侧为条款、隐私文字链接（#top）及一个 36px 图标按钮（Lucide Mail，mailto）。若启用则附带可选 [CREDIT] 链接。
    布局：内边距 64px 0 36px，底色 #F6F7F8，顶边 1px #D8DCE0。容器 1180px，12 列网格：品牌区占 5 列，三列链接各占 2 列（列标题 Barlow 600、13px、全大写、字距 0.08em；链接 14px #4E565E 悬停 #1D2126）。底部版权行上边距 48px、顶内边距 20px、顶边 1px #D8DCE0，13px #8A939C，flex 两端对齐。移动端品牌区通栏、链接区呈 2 列网格、底部行纵向堆叠。
    动效：仅保留链接颜色过渡，无其他动效。

## 素材
- 图片：本设计包含六张专属生成的工业实景图（由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发），风格高度统一：天窗采光的洁净现代厂房与无品牌工业设备，点缀小面积安全橙，无人物、无可读文字、无商标。请使用 curl -L -o 逐一下载至 public/images/ 并以 './images/<file>' 引用：https://media.vibefather.ai/assets/bb307245-6bbe-4ce1-95ab-6491c2ac1c4a/hero-arm.webp -> public/images/hero-arm.webp（首屏背景；alt「一台米白外壳配橙色关节环的中性无品牌机械臂矗立在洁净厂房内」）；https://media.vibefather.ai/assets/bb307245-6bbe-4ce1-95ab-6491c2ac1c4a/bay-wide.webp -> public/images/bay-wide.webp（部署横幅背景；alt「带天窗的宽阔无人厂房及成排工业设备」）；https://media.vibefather.ai/assets/bb307245-6bbe-4ce1-95ab-6491c2ac1c4a/pallet-cells.webp -> public/images/pallet-cells.webp（案例 1；alt「安全围栏内一台机械臂正将纯色纸箱码放至托盘」）；https://media.vibefather.ai/assets/bb307245-6bbe-4ce1-95ab-6491c2ac1c4a/conveyor-line.webp -> public/images/conveyor-line.webp（案例 2；alt「沿输送线照看多台机床的工业机械臂」）；https://media.vibefather.ai/assets/bb307245-6bbe-4ce1-95ab-6491c2ac1c4a/detail-gripper.webp -> public/images/detail-gripper.webp（案例 3；alt「双指工业机械夹爪特写」）；https://media.vibefather.ai/assets/bb307245-6bbe-4ce1-95ab-6491c2ac1c4a/bay-detail.webp -> public/images/bay-detail.webp（预约演示配图；alt「厂房一角的控制柜与安全围栏」）。共六个文件，不可擅自替换其他图片。
- 图片：纯代码绘制（无位图）：品牌图标与 public/favicon.svg（安全橙方块配白色胶囊机械臂轮廓），以及 ArmProfile.tsx——按「机械臂产品线」区块规范绘制的原创侧面轮廓 SVG（胶囊连杆、球形关节、米白填充、安全橙环、按型号缩放）。几何构型专为本模板原创，绝不可描摹或仿照任何真实厂商的机械臂外观。
- 图标：lucide-react (ISC)，按需导入：Package、Car、Cpu、Hammer、Check、Menu、X、Mail、ArrowRight、Settings、Wrench、Factory。不使用品牌图标或 Simple Icons。
- 字体：本地安装 @fontsource-variable/saira、@fontsource-variable/barlow 与 @fontsource/ibm-plex-mono（均为 OFL-1.1）并在 src/fonts.ts 中导入，由 Vite 将 woff2 文件打包进 dist/。
- 图片：在项目根目录编写 ASSETS.md 表格（路径、来源 URL、作者、许可证）：public/images/ 中每张图片占一行，标注对应的 media.vibefather.ai URL、作者「VibeFather」、许可证「Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template」；三个 Fontsource 字体包各占一行（OFL-1.1，https://fontsource.org）；lucide-react 一行（Lucide contributors，ISC，https://lucide.dev）；另附一行说明品牌图标、favicon 与机械臂轮廓图均为本项目原创代码绘制图形。

## 禁忌事项
- 严禁任何形式的后端：无服务端代码、API 路由、数据库、鉴权、邮件服务、统计分析或第三方 API。演示表单须调用 preventDefault 并仅切换本地界面状态；ROI 计算器为纯本地数学计算；绝不对外提交或发送数据。
- 严禁出现任何真实工业机器人公司、产品型号、Logo 或机械臂外观——绝不点名或影射真实厂商，也绝不绘制近似知名工业机械臂剪影的图形（如厚重橙色电控柜、方形铸件或红/黄涂装）。手绘机械臂须严格保持「机械臂产品线」中定义的原创胶囊与球形关节构型。
- 所有技术参数、价格、实证指标与 ROI 输出均为虚构示例；必须保留机械臂、ROI 与案例区块规定的示例标签与脚注，绝不将其包装为经认证或实测的数据。
- 严禁宣称任何安全或质量认证：页面任何位置不得出现 CE、UL、ISO 等标准徽章、标志或编号。
- 照片仅展示厂房与设备——画面中不得出现人物、人脸、可读文字或商标；严格使用列出的六张图片，严禁使用图库照片或占位图服务。
- 严禁从 fonts.googleapis.com、fonts.gstatic.com、Adobe Fonts 或任何 CDN 加载字体。仅限通过上述三个 Fontsource 包自托管，不使用商业字体。
- 严禁使用任何 CDN script 或 link 标签；所有脚本、样式、字体、图标与图片必须安装或下载至本地并打包进 dist/。运行时绝不可热链 media.vibefather.ai URL，须先下载本地文件。
- 生产构建禁止生成 source map（build.sourcemap false），且不得将 src/ 复制到 dist/ 中。
- 统一使用相对资源路径（Vite base './'，图片路径 ./images/<file>）。站内链接仅限使用 hash 锚点（#arms、#industries、#roi、#cases、#demo、#top）或 ./index.html，绝不使用裸目录或前导斜杠。
- 站点任何位置严禁出现日期或年份：无版权年份、无创立年份、无安装或活动日期。页脚版权行仅显示 companyName。
- 严禁从 Aceternity UI、Tailwind Plus / Tailwind UI 或任何付费模板中复制标签页、滑块、视差或计算器组件代码。所有功能须按本文规范独立实现。
- 严格尊重 prefers-reduced-motion：关闭交叉淡入、数值补间与视差，同时保证滑块与表单的直接交互正常可用。
- HTML 元素动画仅限操作 transform 与 opacity；绝不直接对 width、height、top 或 left 执行动画（滑块填充通过背景渐变实现，而非动画化宽度）。
- 必须在 1440x900 与 390x844 下零控制台报错、无横向滚动运行；ROI 计算器面板在移动端单屏内需完整容纳，且其假设芯片不得引发横向溢出。
- 除页脚可选的 [CREDIT] 链接外，站点内不得提及 VibeFather。

---
— Prompt by VibeFather · https://vibefather.ai/t/industrial-robotics-company-website · CC BY-NC 4.0（非商业用途；商业用途需持有 VibeFather Pro 许可）· 申请下架：https://vibefather.ai/takedown
