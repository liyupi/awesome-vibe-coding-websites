> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 建筑风格精品咖啡烘焙工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[CITY_ORIGIN]）打造一个建筑风格精品咖啡烘焙工坊与品鉴吧旗舰网站，以 5 张定制生成的 Nano Banana 摄影作品为核心，图片下载自 https://media.vibefather.ai/assets/6d053427-0732-4bce-9bb7-01008ea97c0a/。温暖的建筑色调：石灰水洗石材（#F6F3EC）、磨光洞石（#EAE4D7）、烘焙浓缩咖啡棕（#231A14）、日晒赤陶（#B85D3B）和洗水鼠尾草绿（#5B6E58）。各区块严格按以下节奏排列：(1) 安静的粘性编辑式页头，配有极简手冲壶标志 + [BRAND]、链接（#lots、#craft、#brew-lab、#subscription、#tasting-bar）、'Book Tasting' 按钮，以及可打开滑出式购物车抽屉的实时 Roast Bag 计数器；(2) 首屏全出血建筑风格主视觉，尺寸 1440x900，使用 coffee-hero-tasting-bar.webp（洞石吧台，右侧三分之一处放琥珀色玻璃瓶，左侧为宁静的晨光石膏留白，承载沉静的衬线标题 '[HERO_HEADLINE]'、简洁的海拔/烘焙描述、'Explore Micro-Lots' 主按钮和 'Brew Ratio Lab' 幽灵链接）；(3) 单一产地微批次探索器（#lots）：筛选标签（All / Washed / Natural / Honey）横跨 6 个虚构高海拔微批次（例如 Gedeb Halo Beriti、Huila El Mirador、Tarrazu Las Lajas、Kirinyaga Peaberry、Boquete Volcan、Sidama Daye），包含海拔、品种、5 轴 SVG 风味雷达图（Floral、Citrus、Stone Fruit、Cocoa、Sweetness）、研磨选择器（Whole Bean / Pour-Over / Espresso），以及可用的 'Add to Roast Bag'，持久化在 localStorage 中；(4) 小批量滚筒工艺与烘焙进程编辑式跨页（#craft）：非对称双图视觉故事，搭配 coffee-drum-roaster-craft.webp 和 coffee-origin-beans-triptych.webp，配有交互式 3 阶段烘焙进程切换（Green Raw -> Light Nordic -> Medium Chestnut），更新一爆温度、发展百分比和杯测风味；(5) 交互式手冲粉水比与萃取实验室（#brew-lab）：搭配 coffee-pourover-bloom-macro.webp——咖啡粉量（12g-36g）、粉水比（1:14 至 1:18）和水温（88-96C）滑块，输出精确目标水量（ml）、闷蒸注水量、3 个定时注水阶段，以及交互式实时 SVG 手冲温度/萃取曲线；(6) 常设烘焙师订阅构建器（#subscription）：搭配 coffee-minimal-pouches-shelf.webp——选择烘焙配置（Filter Light / Espresso Balance / Explorer Mix）、袋数（1-3 袋）和频率（Weekly / Bi-Weekly / Monthly），实时计算节省百分比，一键 'Add Subscription to Bag'；(7) 品鉴室建筑与预订弹窗（#tasting-bar）：安静的到访时间、洞石吧台品鉴菜单、交互式座位预订抽屉弹窗，以及干净极简的页脚（[CONTACT_EMAIL]，零日历年份）。

- 受众：精品咖啡烘焙商、精品品鉴吧、直接贸易微批次进口商，以及建筑系酒店生活方式品牌。
- 目标：交付一个极具触感、高转化的精品咖啡旗舰网站，让编辑式摄影与真正实用的粉水比工具、流畅的购物车/订阅用户体验相遇。
- 语调：宁静、触感、风土痴迷、不慌不忙——建筑专著遇上京都第三波咖啡工艺。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/ibm-plex-mono（400、500）。
  - 从 https://media.vibefather.ai/assets/6d053427-0732-4bce-9bb7-01008ea97c0a/ 下载全部 5 张咖啡照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链。
  - 将微批次目录、风味雷达数据、烘焙进程阶段、冲泡实验室配方和订阅层级集中到 src/content.ts 中；将 Roast Bag 持久化到 localStorage。

## 变量
- [BRAND] — 烘焙坊品牌名称（默认："Kama Coffee Lab"）。虚构的精品咖啡烘焙坊名称
- [CITY_ORIGIN] — 烘焙坊所在城市（默认："Kyoto & Copenhagen"）。烘焙坊的建筑所在地
- [HERO_HEADLINE] — 主视觉编辑式标题（默认："High-altitude lots roasted for quiet mornings."）。平静的 6-8 词精品咖啡标题
- [CONTACT_EMAIL] — 烘焙坊联系邮箱（默认："tasting@kamacoffeelabs.example"）。虚构的烘焙坊邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/architectural-specialty-coffee-roastery（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/architectural-specialty-coffee-roastery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
