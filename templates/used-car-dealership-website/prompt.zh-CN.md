> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 二手车行网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为由 [FOUNDER] 在 [CITY] 经营、深耕行业 [EXPERIENCE] 的独立二手车行 [BRAND] 打造一款单页应用。这是一个可直接交互使用的线上展厅：包含 24 辆原创虚构品牌的实车库存并支持实时多维筛选与排序、每车专属详情页（含图集、完整参数与月供计算器）、最多三车横向对比、心愿收藏车单、旧车置换估价器以及购车分期说明。全站以石墨深灰与纯净白为主调，仅以信号黄作为唯一高饱和视觉焦点；配以明亮展厅内无车标通用车型的统一棚拍照片。所有车辆、价格、估值与金融条款均为虚构示例数据。

- 目标受众：核心受众是 [CITY] 周边夜里在手机上货比三家的二手车买家——他们希望不用先接听销售电话，就能一眼看清月供数字、行驶里程与退车政策。次要受众是可替换库存字段复用的房车、游艇、机车及机械设备经销商。
- 目标：引导访客顺畅完成从浏览到收藏心仪车辆、再到提交置换评估或预约试驾的全流程：让车源筛选真正顺手好用，让费用问题通过计算器一目了然，并用透明的质检项数、退换窗口与质保月数消除购车顾虑。
- 语调：沉稳、具体、零压迫感——规格表般利落的文字搭配等宽对齐数字。绝不使用倒计时、全大写催促标语或「今日特价」话术。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、vite (MIT)、typescript (Apache-2.0)、tailwindcss (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 创建 Vite 6 + React 18 + TypeScript 项目，设置 base 为 './'、build.outDir 为 'dist'、build.sourcemap 为 false。无后端、无服务端代码。
  - 安装 Tailwind CSS 3.4（含 PostCSS 与 Autoprefixer）。按下方精确色板扩展主题，fontFamily.display 设为 'Space Grotesk'、fontFamily.body 设为 'Inter'；对所有价格、里程与参数数字启用 Inter 的 tabular-nums（font-variant-numeric）。
  - 在 src/main.tsx 中通过 @fontsource/space-grotesk 与 @fontsource/inter 本地自托管 Space Grotesk（500、700）与 Inter（400、500、600、700）。严禁从 CDN 加载字体。
  - 在 src/router.ts 中手写轻量级哈希路由器：useHashRoute() 返回当前路径（''、'car'、'compare'、'saved'、'trade-in'），navigate() 更新 location.hash。路由定义：''（首页与车源库）、'#/car/<id>'（车辆详情；缺失或无效 id 一律回退至 1 号车，绝不出现空白页）、'#/compare'、'#/saved'、'#/trade-in'。每次路由切换时自动滚回页面顶部。
  - 使用来自 'motion/react' 的 Motion（motion、AnimatePresence、useReducedMotion）实现视图切换、卡片入场与对比托盘动画，并将所有动效绑定至 useReducedMotion()。
  - 将全部文案与数据集中存放在 src/content.ts：品牌信息、首屏文案、核心卖点、完整 24 车库存（字段：id、year、make、model、trim、body、fuel、transmission、miles、price、oneLineNote、inspectionScore）、按车身类型的图片映射、月供计算器默认值、置换估价参数、分期流程、购车步骤与常见问题。当变量值变更时，在此重写依赖文案，并由 [BRAND] 与 [PHONE] 动态派生本地存储键名与 tel: 链接，确保不残留默认品牌痕迹。
  - 严格收录以下 24 辆虚构品牌在库车辆（价格以美元计，品牌全为原创虚构）：2021 Avera Lumen SL 轿车 汽油 自动 38,400mi $18,900「一手车，自新车起全程正规保养」；2022 Avera Lumen SE 轿车 汽油 自动 24,900mi $16,400「仍是原厂原胎」；2020 Avera Vale GT 两厢车 汽油 手动 51,200mi $12,800「末代手动两厢钢炮」；2019 Avera Terran LX SUV 汽油 自动 67,500mi $15,700「无第三排版本，后备箱更规整」；2022 Avera Terran Hybrid SUV 混动 自动 29,300mi $23,900「手套箱附带混动电池检测报告」；2020 Bexley Ardor 轿车 汽油 自动 44,800mi $27,600「高配版本，带抬头显示」；2023 Bexley Ardor EV 轿车 纯电 自动 12,600mi $41,900「电池健康度 96%，附带家用充电桩」；2019 Bexley Wren 双门跑车 汽油 自动 58,900mi $21,400「双门全景天幕，车主爱惜有加」；2021 Bexley Meridian SUV 汽油 自动 39,700mi $31,800「原厂牵引套件，从未拖挂重物」；2018 Bexley Holt 旅行车 柴油 自动 72,100mi $17,900「柴油大扭矩，以高速巡航里程为主」；2021 Corvin Harlan Crew 皮卡 柴油 自动 61,300mi $28,400「实用工程皮卡，带货箱宝，底盘无锈」；2022 Corvin Harlan Shortbed 皮卡 汽油 自动 33,000mi $25,100「里程仅为展厅同款兄弟车的一半」；2020 Corvin Cadence MPV 汽油 自动 64,700mi $13,900「家用大七座，电动侧滑门全顺畅」；2023 Corvin Cadence EV MPV 纯电 自动 9,800mi $34,600「准新车况，仍在原厂质保期内」；2021 Dunmore Fable 双门跑车 汽油 手动 36,200mi $19,700「手动挡，限量车漆」；2022 Dunmore Fable Turbo 双门跑车 汽油 自动 19,400mi $24,300「涡轮版本，享认证二手车保障」；2020 Dunmore Rill 两厢车 混动 自动 47,500mi $15,900「通勤省油利器，综合 41 mpg」；2023 Dunmore Rill EV 两厢车 纯电 自动 11,200mi $29,800「纯电两厢，原厂刹车片余量充沛」；2019 Elna Piccolo 两厢车 汽油 手动 73,800mi $9,400「皮实耐造的入门代步小车」；2021 Elna Piccolo Plus 两厢车 汽油 自动 42,100mi $11,600「城市代步好手，已加装倒车雷达」；2020 Elna Sonder 轿车 汽油 自动 55,600mi $10,900「朴素靠谱，空调制冷给力」；2022 Elna Sonder Hybrid 轿车 混动 自动 26,800mi $16,900「混动三厢，通勤成本算得明明白白」；2020 Fennec Otter SUV 汽油 自动 59,400mi $14,800「紧凑 SUV，配大尺寸天窗」；2021 Fennec Otter Adventure SUV 混动 自动 35,600mi $19,900「行李架、拖车钩配混动四驱」。六大原创品牌：Avera、Bexley、Corvin、Dunmore、Elna、Fennec。
  - 在 content.ts 中按车身类型映射图片：轿车与双门跑车 → car-sedan.webp；SUV → car-suv.webp；两厢车与旅行车 → car-hatch.webp；皮卡与 MPV → car-pickup.webp；每辆车的详情图集均额外追加 car-interior.webp 与 showroom-hero.webp 作为第二、三张图。列表卡片以 4:3 比例展示对应车身类型照片。
  - 月供计算器精确公式：monthly = P × r(1+r)^n ÷ ((1+r)^n − 1)，其中 P = 车价 − 首付，r = 年利率 APR ÷ 1200，n = 贷款月数；控件包括车价（默认填入当前车价，可手动编辑）、首付滑块 $0–$15,000 步长 $500（默认车价的 10%）、期数胶囊 36 / 48 / 60 / 72（默认 60）、年利率滑块 3.9%–14.9% 步长 0.1（默认 7.9%）；结果区以 Space Grotesk 700 信号黄突出月供，并列出贷款本金、总利息与还款总额（均四舍五入至整美元）；注脚「仅供测算参考，不构成授信或贷款要约。」。
  - 旧车置换估价器精确算法：输入年份（2005–2023）、品牌（六大原创品牌）、车型（文本输入）、里程滑块 5,000–180,000、车况胶囊「极佳 / 良好 / 一般」；基准价 base = 32,000 − (当前年份常量 2026 − 年份) × 1,150 − 里程 × 0.09，下限为 2,000，再乘车况系数（极佳 1.1 / 良好 1.0 / 一般 0.82），四舍五入至最接近的 $250，并以 ±8% 区间展示，同时明细列出「车龄折旧」、「里程折旧」与「车况系数」；注脚「示例参考估值，实际收购价以现场绕车实检为准。」。将提交记录持久化至 localStorage 键名 [BRAND_SLUG]-trade-in。
  - 收藏车辆：每张卡片与详情页均配心形收藏开关，将车辆 id 数组持久化至 localStorage 键名 [BRAND_SLUG]-saved-cars；'#/saved' 以同款卡片渲染收藏车单，空状态显示「还没有收藏车辆——点击任意车辆上的爱心即可加入。」并附返回车源库的按钮。
  - 车辆对比：卡片上的「加入对比」开关可将车辆加入上限为 3 辆的对比队列；一旦选中 ≥1 辆，页面底部滑出石墨灰固定托盘，展示缩略图、移除按钮及跳转至 '#/compare' 的「对比 3 辆」按钮；对比页渲染横向参数表（价格、年份、里程、车身、能源、变速箱、质检评分、车行短评），同行中存在差异的单元格以信号黄高亮，相同项保持深墨色；当移除至不足 2 辆时回归托盘提示态。
  - 车源筛选：品牌多选胶囊、车身多选胶囊、能源多选胶囊、最高车价滑块（$8k–$45k）、最高里程滑块（10k–80k）、最早年份滑块（2018–2023）；排序下拉框选项：「价格：从低到高」（默认）、「价格：从高到低」、「里程：从低到高」、「年份：最新优先」。实时显示结果计数「当前展示 14 / 24 辆」。只要存在激活筛选即显示「清空全部」胶囊；筛选结果为 0 时展示「没有符合条件的车辆——放宽一项筛选试试。」并附清空按钮，绝不留白。
  - 仅使用以下 lucide-react 图标：Phone、Heart、Scale、Search、SlidersHorizontal、ChevronRight、ChevronLeft、ArrowRight、ArrowLeft、Menu、X、Check、CheckCircle2、Gauge、Fuel、CalendarCheck、ShieldCheck、MapPin、Calculator、Car、Star、Truck、FileCheck。
  - 将收藏车辆、对比选择与置换提交按 [BRAND_SLUG] 命名空间持久化至 localStorage；读取时校验 JSON 合法性，遇到异常数据静默恢复默认值。
  - 构建前务必将「素材」章节列出的六张生成图片下载至精确的 public 路径，并在项目根目录创建 ASSETS.md，逐一记录文件路径、源 URL、作者或生成模型及许可协议。
  - 使用简洁的 `<title>`（[BRAND]）与一枚网站图标（石墨灰方底配信号黄车钥匙轮廓）即可；无需 meta description、Open Graph 标签、JSON-LD 或 sitemap。

## 变量
- [BRAND] — 车行品牌名（默认：「雪松排车行」）。原创虚构二手车行名称，代码将据此生成车钥匙图形标志。
- [CITY] — 所在城市（默认：「贝尔港」）。展厅所在地，用于首屏、送车说明与页脚。
- [FOUNDER] — 车行主理人（默认：「陈明远」）。虚构主理人姓名，用于首屏与购车流程说明。
- [PHONE] — 联系电话（默认：「(555) 833-1277」）。支持致电与短信的专线；tel: 链接仅保留纯数字。
- [EXPERIENCE] — 从业年限（默认：「12 年」）。如「12 年」之类的简明表述，用于首屏与关于文案。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/used-car-dealership-website（默认：yes；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请围绕新内容重写所有标题、段落、标签与画面表述，并保持相同的篇幅、语调与结构。布局、色彩、字体排版与动效保持原样。
请将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/used-car-dealership-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
