> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑风精品咖啡烘焙工坊

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [BRAND]（[CITY_ORIGIN]）打造的建筑风精品咖啡烘焙工坊与品鉴吧旗舰网站，由从 https://media.vibefather.ai/assets/6d053427-0732-4bce-9bb7-01008ea97c0a/ 下载的 5 幅定制生成 Nano Banana 摄影作品担纲主视觉。温暖建筑配色体系：石灰涂刷石面（#F6F3EC）、哑光洞石台面（#EAE4D7）、深烘浓缩棕褐（#231A14）、日晒赤陶（#B85D3B）与水洗鼠尾草绿（#5B6E58）。严格按以下节奏编排区块：(1) 静谧吸顶编辑顶栏，含极简手冲滤杯徽标 + [BRAND]、导航链接（#lots、#craft、#brew-lab、#subscription、#tasting-bar）、“预约品鉴”按钮以及可唤出侧滑购物车抽屉的实时烘焙袋计数；(2) 1440x900 首屏之内的全幅建筑主视觉，采用 coffee-hero-tasting-bar.webp（右侧三分之一呈现洞石吧台与琥珀色分享壶，左侧沉静晨光灰泥留白承托舒缓衬线主标题“[HERO_HEADLINE]”、精炼海拔/烘焙说明、“探索微批次”主按钮及“冲煮粉水比实验室”幽灵链接）；(3) 单一产地微批次浏览器（#lots）：支持处理法筛选标签（全部 / 水洗 / 日晒 / 蜜处理），涵盖 6 款虚构高海拔微批次（如耶加雪菲格德布、薇拉观景台、塔拉珠拉哈斯、基里尼亚加圆豆、波奎特火山、西达摩达耶），呈现海拔、豆种、5 轴 SVG 风味雷达（花香、柑橘、核果、可可、甜感）、研磨度选择器（原豆 / 手冲 / 意式），以及持久化至 localStorage 的“加入烘焙袋”功能；(4) 小批量滚筒烘焙工艺与烘焙进程专题画报（#craft）：非对称双图视觉叙事，将 coffee-drum-roaster-craft.webp 与 coffee-origin-beans-triptych.webp 搭配交互式 3 阶段烘焙进程切换（生豆原态 -> 浅度北欧烘 -> 中度栗褐烘），实时更新一爆温度、发展率 % 与杯测风味描述；(5) 交互式手冲粉水比与萃取实验室（#brew-lab）：配以 coffee-pourover-bloom-macro.webp——提供咖啡粉量（12g–36g）、粉水比（1:14 至 1:18）与水温（88–96C）滑块，精确输出目标注水量（ml）、闷蒸注水克重、三段计时注水流程及实时 SVG 手冲温度/萃取曲线；(6) 常备烘焙师订阅配置器（#subscription）：配以 coffee-minimal-pouches-shelf.webp——可选烘焙取向（浅烘手冲 / 均衡意式 / 探索混搭）、袋数（1–3 袋）与配送周期（每周 / 每两周 / 每月），实时计算订阅省幅 % 并支持一键“将订阅加入烘焙袋”；(7) 品鉴室空间建筑与预约弹窗（#tasting-bar）：静谧营业时段、洞石吧台品鉴套餐、交互式席位预约抽屉弹窗以及极简页脚（[CONTACT_EMAIL]，不含日历年份）。

- 受众：精品咖啡烘焙商、独立品鉴吧、直采微批次生豆进口商及建筑美学生活品牌。
- 目标：打造极具触感与高转化率的精品咖啡旗舰站，让编辑级摄影美学与真正实用的冲煮粉水比工具及流畅购袋/订阅体验浑然一体。
- 调性：沉静、富有触感、痴迷风土、不疾不徐——建筑专著美学邂逅京都第三波咖啡手作工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/ibm-plex-mono (400, 500)。
  - 将全部 5 幅咖啡摄影从 https://media.vibefather.ai/assets/6d053427-0732-4bce-9bb7-01008ea97c0a/ 下载至 public/images/，并通过 ./images/*.webp 引用——严禁外链。
  - 将微批次目录、风味雷达数据、烘焙进程阶段、冲煮实验室公式与订阅档位集中管理于 src/content.ts；烘焙袋状态持久化至 localStorage。

## 变量
- [BRAND] — 烘焙工坊品牌名（默认：“釜室咖啡工坊”）。虚构的精品咖啡烘焙品牌名
- [CITY_ORIGIN] — 工坊所在城市（默认：“京都 · 哥本哈根”）。烘焙工坊建筑所在地
- [HERO_HEADLINE] — 首屏编辑主标题（默认：“高海拔微批次，只为静谧清晨而烘。”）。沉静凝练的精品咖啡主标题
- [CONTACT_EMAIL] — 工坊联系邮箱（默认：“tasting@kamacoffeelabs.example”）。虚构的烘焙工坊邮箱
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/architectural-specialty-coffee-roastery 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architectural-specialty-coffee-roastery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
