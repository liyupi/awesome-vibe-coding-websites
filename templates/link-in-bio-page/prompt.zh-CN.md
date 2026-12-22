> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 个人主页链接页

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为专注于 [NICHE] 的创作者 [CREATOR]（「[TAGLINE]」）打造一个移动优先的单页个人主页链接页。交互设计坚持单手拇指优先：带珊瑚红光环的头像、一句话简介、四个大号链接按钮（均以 '#' 占位）、最新视频卡片、两张迷你商品卡、一组手绘通用社交图标，以及行内校验且仅在本地浏览器保存的邮件订阅框。全站仅一个 index.html 页面，一切都在浏览器本地运行，不向任何外部服务器提交数据。

- 目标受众：深夜十一点从社交平台简介点进来的手机访客：八成来自移动端，几秒钟内决定去向。他们想直奔最新一期视频、小店，或者顺手订一份周信——点击区域要大，绝不让人到处找。
- 核心目标：让拇指顺手点向最重要的两三件事：看视频、逛小店、订周信。在 390×844 手机屏上核心内容首屏可见。
- 语气风格：创作者本人的口吻：温暖、简短、带一点俏皮。按钮标题写成动词或小惊喜（如「围观那次翻车的窑变釉」），绝不写成呆板的菜单名。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 'motion/react' 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/baloo-2 (OFL-1.1)、@fontsource-variable/figtree (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 使用 npm create vite@latest 搭配 react-ts 模板初始化项目。项目根目录保留一个 HTML 页面：index.html（入口 src/main.tsx）。
  - vite.config.ts：设置 base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。切勿将 src/ 复制到 dist/ 中。
  - 通过 PostCSS 接入 Tailwind 3.4，content 设为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 的 theme.extend.colors 中以短横线命名加入设计规范里的所有色彩（cream、sand、card、charcoal、ash、coral、coral-deep、coral-mist、sage、rule），配置 fontFamily：display ['Baloo 2', 'Georgia', 'serif']、sans ['Figtree Variable', 'system-ui', 'sans-serif']。将 borderRadius DEFAULT 设为 18px——让页面显得圆润亲切——并添加 maxWidth { phone: '420px' }。
  - 在 src/fonts.ts 中导入 '@fontsource/baloo-2/500.css'、'@fontsource/baloo-2/700.css' 与 '@fontsource-variable/figtree'；在入口文件中引入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（强类型的全部文案、链接、商品、视频标题与时长、社交标签及邮件订阅文案）、src/lib/brand.ts（creatorSlug = [CREATOR] 转小写并将连续非字母数字字符替换为 '-'，emailDomain = 去除连字符的 creatorSlug + '.com'）、src/lib/storage.ts（带 try/catch 保护的 localStorage 读写工具，键名统一以 creatorSlug + ':' 为前缀）。
  - 状态管理：src/store/email.ts 为轻量外部 store（useSyncExternalStore），维护 { email, done } 并持久化至 localStorage 键 creatorSlug + ':email'；提交合法邮箱后将 done 置为 true 并渲染行内成功提示；点击「换一个邮箱」可重置表单。
  - src/components/ 下的组件：AvatarRing.tsx（带珊瑚红圆环与在线状态点的圆形头像，字母圆标仅作图片加载兜底）、BioBlock.tsx、LinkButton.tsx（图标、标题、副标题、箭头）、VideoCard.tsx（封面图、播放徽章、时长标签）、ProductMini.tsx、SocialRow.tsx（手绘通用图形）、EmailCapture.tsx、FooterLine.tsx、Reveal.tsx（Motion whileInView，轻柔入场）。由 src/pages/Home.tsx 组合。
  - 首次构建前，使用 curl -L -o 按「素材」中给出的精确文件名将全部图片下载到 public/images/。构建过程本身绝不发起网络请求。
  - 按「素材」说明编写 public/favicon.svg。index.html 设置 lang en、<meta name='theme-color' content='#FAF5EC'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>、<title>[CREATOR] — 链接、小店与周信</title>，以及包含 viewport-fit=cover 的 viewport meta。
  - 按「素材」说明在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 以及图片素材。总大小控制在 5 MB 以内。

## 变量
- [CREATOR] — 创作者名称（默认：「窑火与静隅」）。虚构的创作者昵称或工作室名。用于页面标题、名称区块、字母徽标、页脚、联系邮箱（hello@ + 去除连字符的 creatorSlug + '.com'）及 localStorage 键名。切勿使用真实创作者。
- [TAGLINE] — 一句话简介（默认：「小批量手作陶艺，大份量日常平静」）。紧随名称之下的一行个性介绍，体现创作内容，驱动简介区与邮件订阅的号召文案。
- [NICHE] — 创作领域（默认：「慢工制陶与工作室日常」）。一句具体精炼的创作主题，驱动视频卡片标题、商品名称与两条链接副标题。
- [SHOP_HINT] — 小店简称（默认：「杯子小铺」）。文案中提及小店的亲切称呼（如「杯子小铺」、「手作杂货铺」），用于购物链接按钮及商品区小标题。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/link-in-bio-page（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径和链接集中保存在同一个内容文件中（例如 `src/content.ts`），按区块组织键名，便于日后不改动组件即可替换内容。

## 设计规范
### 色彩
- 暖奶油 Cream `#FAF5EC` — 全站页面背景。
- 柔沙色 Sand `#F1E8D9` — 链接按钮底色、卡片凹槽、芯片填充。
- 卡片白 Card `#FFFDF8` — 视频卡片、商品迷你卡与邮件订阅面板。
- 木炭灰 Charcoal `#33302B` — 标题、链接主文案、正文与图标色。
- 窑灰 Ash `#7A756B` — 辅助文字、副标题、图注与输入框占位提示。
- 珊瑚橙 Coral `#E2725B` — 全站主点缀色：头像圆环、在线圆点、主按钮、播放徽章、价格、焦点环、链接箭头。
- 深珊瑚 Coral Deep `#C55B45` — 按钮按压态、箭头悬停态、订阅成功勾选图标。
- 浅珊瑚 Coral Mist `#FBE9E2` — 邮件订阅成功面板底色、按钮选中/按压轻染色。
- 鼠尾草绿 Sage `#7C8B6F` — 安静的辅助色：状态圆点备选色、小型营业提示、页脚圆点。
- 细线米 Rule `#E5DCCB` — 1px 细线、卡片边框与输入框边框。

### 排版
- 展示字体：创作者名称、链接按钮标题、价格、邮件订阅标题：Baloo 2 (OFL)，字重 500/700
- 正文与界面：简介、副标题、图注、按钮、订阅正文：Figtree (OFL)，字重 400/600

### 布局与动效
- 间距：4px 基准，拇指优先。整页为单一 420px 居中窄栏（max-width phone），桌面端两侧延展 Cream 背景。左右内边距 20px；块内间距 16px；区块间距 32px。链接按钮：高 60px、通栏宽、18px 圆角，左 22px 图标、中间上下堆叠 Baloo 2 700 16px 标题 + Figtree 400 12.5px 副标题、右 18px 箭头。头像 88px 配 3px 珊瑚红圆环与 12px 状态圆点。视频卡片：16:9 封面、18px 圆角。迷你商品卡：64px 缩略图、名称与价格同行、高 56px。邮箱输入框高 50px、提交按钮高 50px。字阶：名称 Baloo 2 700 26px；简介 15px Ash；无区块小标签（纯靠块间距呼吸）；说明文字 12.5px。全站焦点环：2px Coral 轮廓外偏 3px，确保每个可点击元素清晰可见。
- 圆角：按钮、卡片与邮件面板 18px；头像、状态圆点、芯片、播放徽章与社交圆形图标 999px。
- 动效：缓动曲线：--ease-out cubic-beta(0.22, 0.61, 0.36, 1)（即 cubic-bezier(0.22,0.61,0.36,1)）；--ease-io cubic-bezier(0.65, 0, 0.35, 1)。轻快友好。
- 动效：加载入场：各区块按顺序（头像 → 简介 → 链接 → 视频 → 商品 → 社交 → 邮件）以 60ms 交错入场，每块以 450ms --ease-out 淡入并上浮 10px。桌面端整栏同时从 scale 0.98 平稳展开。
- 动效：链接按钮：按下缩放至 0.97 并以 60ms 轻弹回位（whileTap）；桌面端悬停上浮 2px 且右箭头轻推；悬停时左侧图标轻摆一次（rotate ±4deg，300ms）。
- 动效：头像：页面加载时珊瑚红圆环描边绘制一次（stroke-dashoffset，800ms）；状态圆点轻柔脉动（scale 1→1.25，2000ms 循环，减少动态模式下关闭），旁注「本周正常发货 · 工作室开放」。
- 动效：视频卡片：播放徽章柔和呼吸（scale 1→1.08，2400ms 循环）；点击（href '#'）时在卡片下方短暂显示 2 秒行内提示：「正式页面会直接打开视频——这里先作演示停留。」
- 动效：邮件订阅：校验不通过时横向轻抖 4px 一次并提示「这个邮箱看起来少了个点号」；成功后 220ms 淡入切换为 Coral Mist 面板并弹出手绘勾选动画。
- 动效：社交图标：悬停抬升 3px 并轻转 -6deg（200ms），均为带 aria-label 的按钮。
- 动效：prefers-reduced-motion: reduce — 关闭一切循环动效（圆环直接绘满、圆点静止）、关闭交错延迟（所有区块直接显现）、按压仅变色。在 index.css 使用 CSS @media 并在组件内配合 Motion 的 useReducedMotion。
- 图像风格：四张内容图片采用统一暖调柔和摄影（奶油、陶土、鼠尾草色系）——工作室一角、器物细节与静物成品，画面中不出现人像、人脸或手部，无可读文字或商标。头像采用 AI 生成的创作者工作肖像（围裙、沾着陶泥的双手轻捧陶碗、真诚微笑——虚构人物）置于珊瑚红圆环中；手绘字母圆标仅作图片加载兜底。社交图标均为手绘通用符号（相机圆环、声波、抽象音符而非真实小鸟剪影、信封）——绝不使用真实平台商标。链接按钮图标使用 lucide-react，线宽 2。

## 页面与区块
### 链接主页（`index.html`）
1. **内容文件与文案规范** — 以下文案按默认值编写（[CREATOR] = 窑火与静隅，[TAGLINE] = 小批量手作陶艺，大份量日常平静，[NICHE] = 慢工制陶与工作室日常，[SHOP_HINT] = 杯子小铺）。所有文字与数字统一写入 src/content.ts 并从中渲染。若变量值不同，请按新创作者完整重写简介、四条链接标题/副标题、视频卡片、两款商品及邮件订阅文案，保持结构与数量一致（4 条链接、1 个视频、2 款商品、4 个社交图标）。所有外链均以 '#' 占位；受众、视频与商品皆为虚构，不宣称任何真实粉丝数或销量。邮箱规则为 hello@ + emailDomain。头像 portrait-creator.webp 为贴合默认创作者的 AI 生成虚构人物（虚构陶艺师，不酷似任何真实个体），alt 保持「创作者，一位虚构的陶艺师」。
   布局：无
   动效：无
2. **头像与简介** — 居中排布：88px 圆形创作者头像 portrait-creator.webp，外绕珊瑚红圆环、右下角缀状态圆点（alt「创作者，一位虚构的陶艺师」）；名称「[CREATOR]」（Baloo 2 700 26px）；简介「[TAGLINE]」（Figtree 15px Ash）；下方小芯片「一人工作室」。头像为 AI 生成虚构人物，使用者可随时替换为自己的照片。
   布局：纵向堆叠，元素间距 12px，顶部距安全区留白 40px；头像 88px 正圆。
3. **链接按钮组** — 四枚大号按钮（高 60px、Sand 填充、1px Rule 边框），左图标 + 中间双行文案 + 右箭头：1）PlayCircle 图标 —「围观那次翻车的窑变釉」—「工作室新片 · 14 分钟」— '#'。2）ShoppingBag 图标 —「逛逛 [SHOP_HINT]」—「每周五晚六点补货，九点前常售罄」— '#'。3）Mail 图标 —「窑边周信」—「大多数周日寄出一封关于 [NICHE] 的诚实小信」— '#email（锚点平滑滚动到订阅框）'。4）MapPin 图标 —「本季线下手作市集」—「四场排期、一张清单、绝不踩空」— '#'。每个按钮点击均为 '#' 占位，第三项锚点跳转至邮箱订阅区。
   布局：四条纵向堆叠，间距 12px，占满整栏宽度。点击热区 ≥60px；右对齐 Coral 色 ArrowUpRight（18px）。
4. **最新视频卡片** — Card 面板：16:9 封面图 studio-wheel.webp，中央嵌播放徽章（56px Coral 圆配 Paper 播放三角），右下角贴时长芯片「14:02」；下方标题（Baloo 2 700 17px）：「那次意外美翻了的翻车釉色」，配副说明（Figtree 13px Ash）：「走近 [NICHE] · 第 12 期」。点击展示行内演示提示（见动效规范）。
   布局：通栏宽度，18px 圆角，1px Rule 边框，内边距 12px；16:9 封面 12px 圆角。
5. **迷你商品卡片** — 两张迷你卡左右并排（各占 50% 减间距）：1）mug-speckled.webp —「晨间芝麻釉马克杯」—「$38」— 附注「大家最爱拍的那只杯子」。2）vase-mini.webp —「草木灰迷你花插」—「$26」— 附注「插一支花就刚刚好」。两张均指向 '#'，上方一行小标题「来自 [SHOP_HINT]」（Figtree 600 12.5px Ash）。
   布局：两列 12px 间距；单卡左侧 64px 圆角缩略图，右侧首行 Baloo 2 700 14px 品名 + Coral 700 14px 价格，下行 12px Ash 附注；Card 底、1px Rule 边框、14px 圆角。
6. **社交图标行** — 四个纯代码绘制的通用圆章图标（36px 圆形、Sand 底、Charcoal 线条；绝不使用真实平台标志），居中横排间距 16px，分别带 aria-label：「照片」（手绘相机圆环）、「视频」（圆角方框内的播放三角）、「音频」（手绘声波）、「来信」（信封图标）。链接均为 '#'。
   布局：居中单行，上下外边距 24px。
7. **邮件订阅框** — id='email'。Card 面板：标题（Baloo 2 700 18px）「大多数周日，一封小信」；副文（Figtree 14px Ash）：「刚出窑的新作品、开裂的遗憾，以及终于试成的釉方。绝不制造更新焦虑。」输入与按钮行：邮箱输入框（placeholder 'you@inbox.com'）与 Coral 主按钮「订阅」；校验失败行内提示；成功后切换为 Coral Mist 面板：手绘勾选图标、「已加入——保存在当前浏览器中。正式上线后会接入你的邮件订阅工具。」及用于重置的「换一个邮箱」文字按钮。
   布局：通栏宽度，18px 圆角，内边距 16px；屏幕窄于 380px 时输入框与按钮改为上下通栏堆叠。
8. **页脚一行** — 居中 12px Ash 文案：「[CREATOR] · 陶土与 [NICHE] 的日常」，上方一条细线，配 Sage 绿圆点与「无 Cookie、无追踪器——只有纯粹的链接」，并附可选 [CREDIT] 链接。
   布局：顶部内边距 32px，上方细线，底部预留移动安全区边距。

## 素材
- image：专为本设计制作的模板照片（可随模板自由分发）。请使用 curl -L -o 逐一下载到 public/images/：https://media.vibefather.ai/assets/508996cd-4e84-4ea9-b437-2504f297d847/studio-wheel.webp → public/images/studio-wheel.webp（视频封面；alt「温暖工作室光线下拉坯机上初见雏形的陶碗」）；https://media.vibefather.ai/assets/508996cd-4e84-4ea9-b437-2504f297d847/mug-speckled.webp → public/images/mug-speckled.webp（商品 1；alt「亚麻布上的一只芝麻点陶瓷马克杯」）；https://media.vibefather.ai/assets/508996cd-4e84-4ea9-b437-2504f297d847/vase-mini.webp → public/images/vase-mini.webp（商品 2；alt「插着一支干花的草木灰釉迷你花插」）；https://media.vibefather.ai/assets/508996cd-4e84-4ea9-b437-2504f297d847/studio-shelf.webp → public/images/studio-shelf.webp（仅桌面端使用：主栏背后 6% 不透明度的淡雅背景衬图；alt「柔光下摆满待干陶坯的工作室木架」）。以上四张内容图，另加 https://media.vibefather.ai/assets/508996cd-4e84-4ea9-b437-2504f297d847/portrait-creator.webp → public/images/portrait-creator.webp（圆形头像；alt「创作者，一位虚构的陶艺师」）。共计五个图片文件。
- image：在项目根目录编写 ASSETS.md，以表格列出 path、source URL、author、license——每张照片占一行（source 填 'media.vibefather.ai, made for this template'，author 填 'VibeFather'，license 填 'Distributed with the template'），另附 @fontsource/baloo-2 与 @fontsource-variable/figtree (OFL-1.1) 及 lucide-react (ISC) 的条目。切勿替换为图库照片或带有真实人物、人脸、手部或可读商标的图片。
- icon：仅使用 lucide-react：PlayCircle、ShoppingBag、Mail、MapPin、ArrowUpRight、Play、Check。线宽 2，尺寸 18–24px，颜色继承。社交图标、头像字母兜底圆环、状态圆点、播放徽章与订阅勾选均为手绘 SVG——绝不使用真实平台标志，也绝不混入外部图标库。手写 public/favicon.svg：viewBox 0 0 32 32，32x32 圆角矩形（rx 10）填充 #E2725B，内嵌 Paper（#FFFDF8）色圆润双扣链接符号（两个相扣的圆角括弧）。不另设 Logo：创作者名始终以文字排版呈现。
- font：安装 @fontsource/baloo-2 与 @fontsource-variable/figtree，并按「技术栈」在 src/fonts.ts 中导入，由 Vite 将 woff2 字体打包进 dist/。
- image：纯代码绘制：头像字母兜底与圆环、状态圆点、播放徽章与时长芯片、四个通用社交图标、邮件勾选图标以及 favicon。除上述照片外不引入其他位图、插画或地图瓦片。

## 禁忌事项
- 无后端、无表单提交、无任何 API 请求：邮件订阅仅保存在 localStorage 中并诚实说明；所有链接与社交图标均以 '#' 占位。
- 全部资源自托管：字体通过 Fontsource，图标通过 npm 包或内联 SVG，图片下载到 public/images/。不使用任何 CDN `<script>` 或 `<link>` 标签、Google Fonts 或统计脚本——并在页脚明确写明。
- 生产构建：代码压缩、无 source map、不得将 src/ 复制进 dist/、单一命令 npm run build，dist/ 总大小低于 5 MB。
- 不使用真实创作者、真实受众或真实商品；全站严禁真实社交平台图标（仅用通用手绘符号）；内容静物照中不出现人脸或手部；头像加载兜底采用手绘字母圆标。
- 不出现具体日期或年份；不展示真实或暗示性的粉丝数、订阅数；页面绝不显示当天日期。
- 除页脚可选署名链接外，站内任何位置不得提及 VibeFather 或其他品牌；全部文案集中存放在 src/content.ts。
- 尊重 prefers-reduced-motion：关闭呼吸脉动循环与交错入场；按压仅变色；无动效时所有内容仍完整可见。
- 页面须在 1440x900 桌面端与 390x844 移动端零控制台报错运行；移动端坚持拇指优先（全部点击热区 ≥52px、适配安全区内边距、零横向滚动）；所有交互元素均支持纯键盘操作与清晰焦点环。
- 保持文案具体鲜活：拒绝 lorem 占位文，拒绝提及任何第三方「link tree」聚合工具品牌名；所有链接标题、价格与视频时长均存于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/link-in-bio-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
