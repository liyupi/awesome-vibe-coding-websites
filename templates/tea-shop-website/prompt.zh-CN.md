> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 茶馆网站

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为位于 [CITY]、主营 [SPECIALTY] 的散茶铺 [BRAND] 打造一座沉静的单页茶室站点。暖调宣纸底色配低饱和橄榄绿与陶土色，辅以优雅衬线字体。六款茶品支持按茶类与是否含咖啡因筛选，每款附带风味笔记芯片；通过查询参数路由的商品详情页内置冲泡指南与可实际运行的焖泡计时器；文末以品鉴礼盒与月度茶罐示例收尾。

- 目标受众：家里有一把顺手茶壶与一方窗边座位的爱茶之人——身在 [CITY]、看茶先看风味笔记再看价格、喜欢给朋友挑品鉴礼盒的喝茶客。
- 核心目标：带访客从好奇自然过渡到心仪茶单：按茶类或无咖啡因筛选，点开某款茶试跑一次冲泡计时器，再收藏进本地茶架。
- 语气风格：安静而富有感官画面：蜜香、松烟、幽兰——先谈滋味，再讲信息，绝不推销。文字从不催促读者。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react + react-dom 18 (MIT)、motion (motion.dev) 11 (MIT)、lucide-react (ISC)、@fontsource/lora、@fontsource/alegreya-sans、@fontsource/spline-sans-mono (OFL)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 使用 npm create vite@latest 搭配 react-ts 模板初始化项目。项目根目录放两个 HTML 页面：index.html（入口 src/main.tsx）和 tea.html（入口 src/tea.tsx）。
  - vite.config.ts：设置 base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions.input { main: 'index.html', tea: 'tea.html' } }。切勿将 src/ 复制到 dist/ 中。
  - 通过 PostCSS 接入 Tailwind 3.4，content 设为 ['./index.html', './tea.html', './src/**/*.{ts,tsx}']。在 theme.extend.colors 中映射 paper、kraft、ink、olive、clay、clayDeep、stone、rule。
  - src/fonts.ts 导入 @fontsource/lora/400.css、600.css、@fontsource/lora/400-italic.css、@fontsource/alegreya-sans/400.css、500.css、700.css 以及 @fontsource/spline-sans-mono/400.css、500.css，并在两个入口文件中引入 fonts.ts。
  - src/index.css 中的全局 CSS：body 背景为 paper 并叠加细腻暖纸纹理（内联 SVG feTurbulence data-URI，2.5% 不透明度）；选中文本为 paper 底上的 clay 色；focus-visible 轮廓为 2px clay。
  - src/content.ts 存放全部文案与数据：teas 数组（含 slug、name、type 取值 green/black/oolong/herbal/white、caffeinated 布尔值、三条风味 notes 数组、每 100g 价格、steepSeconds、tempC、leafGrams、steeps、image、alt、whyLine）、sets 数组、订阅文案、brewBasics、address、hours。变量变更时重写此文件即可。
  - src/lib/brand.ts：由 [BRAND] 生成 brandSlug；localStorage 键名为 `${brandSlug}:shelf`，存储茶叶 slug 数组。
  - src/tea.tsx 读取 new URLSearchParams(location.search).get('id')；若 id 未知或缺失，默认渲染第一款茶（炉火琥珀 / Hearth Amber）——绝不展示空白页或 404 状态。
  - 冲泡计时器：纯 React 组件（setInterval 250ms，精准归零于 00:00，支持暂停与重置，借助 SVG stroke-dashoffset 呈现纤细陶土色进度环）。不发声、不弹窗通知，标签页隐藏时干净暂停（visibilitychange 暂停计数但保持界面显示）。
  - src/components/ 下的组件：Header.tsx、Reveal.tsx（Motion whileInView，淡入 + 上浮 14px，550ms，80ms 交错）、TeaCard.tsx、FilterBar.tsx、Sets.tsx、BrewBasics.tsx、Subscribe.tsx、Footer.tsx；tea.html 使用 BrewGuide.tsx、SteepTimer.tsx、ShelfButton.tsx。
  - public/favicon.svg：64px 纯代码绘制的陶土色冒热气茶杯轮廓（paper 底）。构建前将「素材」中的六张照片下载至 public/images/，并在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、tea.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 和六张 webp 图片。总大小控制在 20 MB 以内。

## 变量
- [BRAND] — 茶铺名称（默认：「琥珀与灰」）。虚构的茶铺名称。用于字标、页面标题、brandSlug（localStorage 键名）及所有提及处。切勿使用真实茶品牌或茶庄。
- [CITY] — 所在城市（默认：「杭州·满觉陇」）。茶铺所在地，出现在首屏眉标、订阅文案与页脚地址中。可以使用真实城市。
- [SPECIALTY] — 招牌特色（默认：「小批次乌龙茶与红茶」）。茶铺的拿手品类，用于首屏副文案与订阅文案，保持具体简洁。
- [SUB_PRICE] — 月度茶罐示例价（默认：「¥138/月」）。月度茶罐的示例价格字符串，文案中会注明仅供示例、本页不收款。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/tea-shop-website（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径和链接集中保存在同一个内容文件中（例如 `src/content.ts`），按区块组织键名，便于日后不改动组件即可替换内容。

## 设计规范
### 色彩
- 宣纸白 Paper `#F4EDDE` — 全站页面底色——带着一缕纸纹呼吸感的暖纸色。
- 牛皮纸 Kraft `#EAE0C9` — 交替区块色带、茶品卡片、冲泡指南面板。
- 墨褐 Ink `#2F2A22` — 主文字：标题、正文、价格、浅底按钮。
- 橄榄绿 Olive `#6F7A4F` — 低饱和绿：眉标、茶类芯片、链接、静止态计时环。
- 陶土色 Clay `#B26840` — 点缀色：主行动按钮、运行中计时环、激活筛选态、风味芯片边框、焦点环。
- 深陶土 Clay Deep `#96532F` — 陶土色的悬停与按压态。
- 砾石灰 Stone `#8B8171` — 辅助文字：图注、冲泡标签、轻声脚注。
- 细线棕 Rule `#D9CCB0` — 1px 细线：卡片边框、礼盒分隔行、页脚底线。

### 排版
- 展示字体 — 字标、H1、H2、茶名、礼盒名。Lora 衬线体，句首大写，行高 1.25；风味笔记使用斜体：Lora (OFL)，字重 400/600
- 正文字体 — 正文、按钮（500 字重、0.04em 字距）、图注、问答说明：Alegreya Sans (OFL)，字重 400/500/700
- 数字字体 — 冲泡计时器数字、冲泡参数、价格：Spline Sans Mono (OFL)，字重 400/500

### 布局与动效
- 间距：舒缓宽裕：桌面端区块垂直节奏 128px（移动端 80px），容器宽 1120px，内边距 32px，正文行高 1.7。网格间距 24px；商品页采用 6/6 分栏，栏间距 56px。
- 圆角：柔和而不圆胖：卡片与面板 10px，芯片与按钮 999px，图片 8px。
- 动效：如茶烟般缓升：入场淡入并上浮 14px，时长 550ms，交错 80ms；绝不弹跳。
- 动效：筛选时通过 Motion layout 动画在 380ms 内平滑重排茶品网格。
- 动效：首屏照片底缘有一缕纤细茶烟——单条 SVG 路径以 4s 周期缓缓升腾；在 prefers-reduced-motion 下定格为静态曲线。
- 动效：冲泡计时器进度环平滑消退（SVG stroke-dashoffset），运行时数字每秒轻柔呼吸一次（4% 不透明度微幅起伏）；点击暂停即刻定格。
- 动效：风味芯片与色卡式茶类芯片在切换时 220ms 交叉淡入淡出；开启减少动态效果后所有过渡转为即时变化。
- 图像风格：同一组暖调拍摄：每张照片都是茶——热气袅袅的倾注茶汤、麻布或深胡桃木上的干茶、粗陶茶壶与茶荷——在柔和温暖的侧窗光下呈现琥珀与陶土色调，浅景深、50-85mm 微距质感。无人像、无可读包装字样、无商标。

## 页面与区块
### [BRAND] — 茶类筛选、品鉴礼盒与月度茶罐（`index.html`）
1. **顶部导航** — Paper 背景吸顶页眉，滚动超过 12px 浮现 1px Rule 底线。左侧：[BRAND] 字标（Lora 600 20px，Ink 色）。中间导航（桌面端）：茶架、品鉴礼盒、月度茶罐——Alegreya Sans 500 14px，Stone 色悬停 180ms 变为 Ink 色，平滑滚动至锚点。右侧：「我的茶架」文字链接，附 Bookmark 图标及来自 localStorage 的实时数量。移动端：字标加双细线汉堡按钮（两条 1.5px Ink 线），打开全屏 Paper 遮罩层，锚点链接使用 Lora 26px。
   布局：单行布局，1120px 容器，上下内边距 18px。
   动效：底线随滚动淡入；移动遮罩在 240ms 内淡入并上浮 12px。
2. **首屏主视觉** — 分栏首屏：左侧 6 栏放置 hero-pour.webp（茶汤倾入玻璃杯中，热气穿过窗光袅袅升起），4:3 比例、8px 圆角；右侧 6 栏文案垂直居中。眉标「[BRAND] — [CITY] 散茶铺」（Alegreya Sans 700 12px 大写 0.2em 字距 Olive 色）。H1（Lora 400 clamp(40px, 5vw, 60px)，Ink 色）：「慢光阴，好茶叶。」副文案（Alegreya Sans 400 16px Stone 色，最大宽 46ch）：「[SPECIALTY]，在柜台现舀称重，带回家耐心冲泡。每款茶都随附冲泡卡——它的计时器就在这一页。」并排两个按钮：「挑选茶叶」（clay 填充、paper 文字、999px 圆角）与「看看礼盒」（描边幽灵按钮、1px Ink 边框）。按钮下方一行安静提示（Stone 13px，配 Timer 图标）：「每款茶叶详情页都内置冲泡计时器，陪你静候出汤。」
   布局：6/6 分栏；移动端将照片置于文案上方并留 24px 内边距。
   动效：文案按 550ms 依次交错入场（间隔 80ms）；一缕茶烟（单条 SVG 曲线，4s 循环）在照片底缘轻轻飘动；照片本身静止不动。
3. **按茶类浏览** — id='teas'。眉标「茶架」与 H2「六只茶罐，现称现装。」筛选栏含两组 999px 芯片：茶类（全部、绿茶、红茶、乌龙、花草、白茶）与咖啡因（不限、无咖啡因），默认 Kraft 填充、Ink 文字、Olive 边框；激活态反转为 Olive 填充配 paper 文字。六款茶精确数据：炉火琥珀（Hearth Amber）— 乌龙、含咖啡因、风味「蜜糖、焙谷、幽兰」、$14/100g；青岚蒸青（Meadow Steam）— 绿茶、含咖啡因、「青草、甜豌豆、榛子」、$12；花楸红茶（Rowan Black）— 红茶、含咖啡因、「麦芽、深色花蜜、松烟」、$11；炭焙月影（Roast Moon）— 乌龙、含咖啡因、「炭火、焦化黄油、无花果干」、$13；静绽花草（Quiet Bloom）— 花草、无咖啡因、「洋甘菊、蜂蜜、苹果皮」、$10；云幕白茶（Cloud Veil）— 白茶、含咖啡因、「甜瓜、新晒干草、春雨」、$16。每张卡片含：4:3 照片（8px 圆角）、茶名（Lora 600 19px）、三条风味斜体芯片（Kraft 填充、1px clay 边框、Lora italic 13px）、茶类与价格行（Spline Sans Mono 13px，「$14 / 100 g — 乌龙」），以及指向 ./tea.html?id=…（对应各茶 slug）的「查看此茶」链接。筛选时隐藏不匹配卡片，显示「显示 2 / 6 款茶」，激活任意筛选后出现「清除」按钮。
   布局：3 列网格（平板 2 列、手机 1 列），24px 间距，Kraft 卡片（10px 圆角、20px 内边距、1px Rule 边框）。
   动效：筛选切换时卡片通过 Motion layout 动画在 380ms 内平滑滑移；滚动入场为 550ms、80ms 交错。
4. **品鉴礼盒** — id='sets'。眉标「礼盒」与 H2「从哪一泡开始都好。」三行沉静排布（非卡片形态），以 Rule 细线分隔：「初遇三味 — 三罐 20 g 温和绿茶与花草茶 — $24」；「乌龙慢时光 — 两款乌龙搭配一把小陶壶 — $38」；「无咖晚安席 — 三款适合晚饭后慢饮的花草茶 — $28」。礼盒名用 Lora 600 22px，简介用 Alegreya Sans 15px Stone 色，价格用 Spline Sans Mono 16px clay 色。下方一行轻语：「礼盒与散茶罐采用同款牛皮纸包扎——不系丝带，不添繁琐。」
   布局：居中 760px 单栏，左对齐行布局，细线分隔，每行上下内边距 28px。
   动效：随滚动以 550ms、80ms 交错入场。
5. **月度茶罐** — id='subscribe'。Kraft 填充全宽圆角色带（10px 圆角），配 Olive 色 Package 图标。标题（Lora 600 22px）：「月度茶罐」。正文（Alegreya Sans 15px Stone 色，最大宽 60ch）：「每月挑出一罐 50 g 应季茶——深秋更焙火沉醇，初夏更清鲜明绿——随罐寄出专属冲泡卡。[SUB_PRICE]，随时暂停或跳过某月。」紧接诚实提示行（Stone 13px）：「本段为模板示例文案——页面不收取任何款项，也不存储订阅信息。」按钮「了解茶单」滚回茶架区；无结账流程。
   布局：居中单栏，最大宽度 680px，内边距 44px。
   动效：随滚动淡入一次，时长 550ms。
6. **冲泡基础** — 眉标「冲泡基础」与 H2「三个习惯，茶更好喝。」下排三条简短贴士，各配一枚 Olive 色 lucide 图标：Scale「称茶不凭感觉 — 每 150 ml 水投茶 3 g，就是全部秘诀」；Thermometer「先看水温再投茶 — 沸水留给红茶，别烫坏嫩绿」；Timer「紧结乌龙先轻润一巡 — 唤醒茶球，再开始计时」。标题用 Lora 17px，正文用 Alegreya Sans 14px Stone 色。下方图注：「一份温和的日常冲泡建议。」
   布局：3 列网格，24px 间距，无卡片底色——直接在 Paper 上排布图标与文字；移动端堆叠。
   动效：随滚动以 550ms、80ms 交错入场。
7. **页脚** — 1px Rule 顶线，下方 Paper 底三栏布局：字标；含 MapPin 的「[CITY] 织岚巷 5 号」、含 Clock 的「周一至周六 10:00–18:00」、含 Phone 的「(802) 555-0126」；缩小复现的导航锚点。底部小字（Stone 12px）：「本页所有茶叶、风味笔记与价格均为虚构示例。」并附可选 [CREDIT] 链接。
   布局：三栏排布，移动端以 32px 间距纵向堆叠。
   动效：无——页脚保持静止。

### [BRAND] — 茶品详情、冲泡指南与计时器（`tea.html`）
1. **茶品详情** — 读取 ?id= 参数；若 id 未知或缺失则默认渲染炉火琥珀（Hearth Amber）。6/6 分栏。左侧：4:3 照片（8px 圆角），下方图注（Stone 13px）：「拍自店内柜台——你带走的那罐现称现装，绝不摆拍。」右侧栏：Olive 色大写茶类眉标（「乌龙 — 含咖啡因」或「花草 — 无咖啡因」）、茶名（Lora 400 40px Ink 色）、三条风味斜体芯片、价格行（Spline Sans Mono「$14 / 100 g」）。下方为冲泡指南面板（Kraft 底、10px 圆角、24px 内边距），三行配 lucide 图标：Thermometer「水温 — 85°C」、Scale「茶水比 — 3 g / 150 ml」、Timer「时间 — 3:00，可冲 3 泡」——数值按每款茶从 content.ts 读取（炉火琥珀 85°C / 3:00；绿茶 75°C / 2:30；花草茶 100°C / 6:00；白茶 80°C / 4:00；红茶 95°C / 3:30；炭焙月影 90°C / 3:30）。紧接可运行的冲泡计时器：大号 mm:ss 倒计时数字（Spline Sans Mono 500 56px）、随时间平滑消退的纤细陶土色进度环（80px SVG 圆环），以及三个克制的按钮与标签——开始/暂停（自动切换文案）、重置（恢复该茶默认时长），以及 Stone 12px 标签「正在冲泡 [name]」。按钮「存入我的茶架」将 slug 写入 `${brandSlug}:shelf` 并展示带 Check 图标的行内提示：「已保存在当前设备——仅作演示茶架，不会实际下单。」
   布局：6/6 分栏，栏间距 56px；右侧纵向排布指南与计时器；移动端照片居上。
   动效：运行时数字每秒以 4% 不透明度轻柔呼吸；进度环平滑收缩；开始/暂停与重置即时响应；保存提示在 240ms 内上滑 12px；减少动态效果模式下计时器完全可用但视觉保持静止。
2. **相关茶品** — 眉标「茶架上还有这些」，展示三款相关茶叶（当前茶之后的三个 slug 循环顺延）的紧凑卡片：4:3 照片、茶名、风味行、价格、指向 ./tea.html?id=… 的「查看此茶」链接。
   布局：3 列网格，24px 间距，卡片样式与主网格一致。
   动效：随滚动以 550ms、80ms 交错入场。

## 素材
- image：专为本模板制作的六张暖调茶摄影，可随模板一同分发。构建前请用 curl -L -o 逐一下载到 public/images/：https://media.vibefather.ai/assets/a61dccb9-1f8d-4222-a254-42161ff37c63/hero-pour.webp -> public/images/hero-pour.webp（首屏及炉火琥珀卡片/详情图；alt「琥珀色茶汤倾入玻璃杯，缕缕茶烟穿过温暖窗光」）；https://media.vibefather.ai/assets/a61dccb9-1f8d-4222-a254-42161ff37c63/leaf-green.webp -> public/images/leaf-green.webp（青岚蒸青；alt「燕麦色亚麻布上散落的干燥绿茶叶」）；https://media.vibefather.ai/assets/a61dccb9-1f8d-4222-a254-42161ff37c63/leaf-black.webp -> public/images/leaf-black.webp（花楸红茶；alt「暖侧光下深胡桃木桌面上的卷曲红茶条索」）；https://media.vibefather.ai/assets/a61dccb9-1f8d-4222-a254-42161ff37c63/leaf-oolong.webp -> public/images/leaf-oolong.webp（炭焙月影；alt「亚麻布上小陶碟里的紧结半球形乌龙茶」）；https://media.vibefather.ai/assets/a61dccb9-1f8d-4222-a254-42161ff37c63/leaf-herbal.webp -> public/images/leaf-herbal.webp（静绽花草；alt「暖色亚麻布上的干燥洋甘菊花朵」）；https://media.vibefather.ai/assets/a61dccb9-1f8d-4222-a254-42161ff37c63/leaf-white.webp -> public/images/leaf-white.webp（云幕白茶；alt「温润陶瓷盘中纤细的白茶芽针」）。在 ASSETS.md 中为每张图标注署名：「Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.」
- icon：仅使用 lucide-react：Timer、Thermometer、Scale、Package、Bookmark、Check、MapPin、Clock、Phone、ArrowRight。线宽 1.75，尺寸 16-24px，颜色继承。茶烟曲线与茶杯 favicon 为纯代码绘制 SVG。不得引入其他图标库。
- font：@fontsource/lora（400、600、400-italic）、@fontsource/alegreya-sans（400、500、700）与 @fontsource/spline-sans-mono（400、500），在 src/fonts.ts 中导入，使 Vite 将 woff2 字体打包进 dist/。切勿从 CDN 加载字体。

## 禁忌事项
- 无后端、无 API、无表单提交、无收款：茶架仅保存至 localStorage，月度茶罐明确说明为示例文案。
- 不使用真实茶叶品牌、茶园或进口商；茶铺名、茶名、品鉴笔记与价格均为虚构。
- 严禁任何养生或健康功效宣称——文案仅聚焦感官体验（滋味、香气、温度），冲泡卡绝不承诺任何疗效。
- 冲泡计时器仅作为本地实用小工具：无声音、无系统通知、除可见倒计时外无任何后台行为。
- 照片仅展示茶汤、干茶、茶器与注水瞬间——不出现人脸、手部、可读包装字样或商标。
- 不使用具体日历日期和实时时钟：营业时间为固定示例字符串，订阅文案中的月份仅为举例子；站点绝不显示当天日期。
- 未携带查询参数访问 tea.html 时默认展示第一款茶，绝不出现空白或未找到状态。
- 全部资源自托管：字体通过 Fontsource，图标通过 lucide-react，图片下载至 public/images/——无 CDN 标签、无统计脚本。
- 静态构建：代码压缩、无 source map、dist/ 中不得包含 src/，一条命令 npm run build 完成多页构建，dist/ 内含真实 tea.html 且总大小低于 20 MB。
- 所有站内链接均指向明确文件（./index.html#teas、./tea.html?id=…），绝不指向裸目录。
- 尊重 prefers-reduced-motion：关闭茶烟循环与数字呼吸；计时器本身保持完整功能。
- 在 1440×900 与 390×844 下零控制台报错运行；筛选器、计时器按钮与茶架收藏均支持纯键盘操作并具备清晰的陶土色焦点环。
- 除包含 [BRAND] 的简洁标题外不做额外 SEO 堆砌；站内绝不提及 VibeFather 或任何真实品牌；全部文案集中存于 src/content.ts。

---
— Prompt by VibeFather · https://vibefather.ai/t/tea-shop-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
