> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 活动赞助招商方案演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向在 [HOST_CITY] 举办、汇聚 [ATTENDEE_COUNT] 工程领袖与一线构建者的开发者峰会 [EVENT_NAME]，打造高对比度舞台粗野主义风格的 11 页 16:9 赞助与参展招商方案演示文稿。整体以主舞台曜石黑（#0B0C0E）、悬浮碳灰（#14161A）、电感酸性荧光青绿（#C8F93C）、纯粹舞台白（#F8FAFC）与利落 1px 网格描边（#272B33）构筑视觉冲击，搭配极具张力的 Space Grotesk + DM Sans + JetBrains Mono 舞台排版。11 页极具感染力的 16:9 幻灯片层层递进：(01) 主舞台海报封面（[EVENT_NAME]、[HOST_CITY]、[ATTENDEE_COUNT]、第四届 / Edition IV，不出现任何公历年份）；(02) 峰会规模与构建者势能计分卡（4,800 位线下构建者、28,000 位直播观众、64% 为 Staff/VP/创始人级别、往届 NPS 4.9/5）；(03) 参会者职级分布与采购决策权 SVG 图解；(04) 工程角色与行业技术栈分布；(05) 四大主舞台议题专场与动手实战工作坊；(06) 招牌交互页——赞助档位与 SVG 展厅平面图 ROI 测算器（支持选择档位：首席冠名伙伴 $65K / 主题演讲赞助 $38K / 核心展区特装 $22K / 初创展示舱 $9.5K，或直接点击交互式 SVG 展厅区域——主舞台入口、咖啡吧核心区、工作坊长廊、初创长廊——即时高亮展位位置，并实时测算预期有效胸牌扫码量、预计商机管道数与预估单条线索成本 CPL）；(07) 拎包入驻展台搭建与品牌休闲区联动；(08) 线上直播、数字分发与会后内容长尾触达；(09) 往届赞助商实战成效与合作方证言（3 位虚构 DevTools 首席营销官）；(10) 完整赞助权益交付对比矩阵；(11) 展位预订与招商联络台（[SPONSOR_EMAIL]），内置“打印为 PDF”按钮。具备完整的演讲者人机交互体验：支持方向键 / Space / Home / End 翻页、移动端触摸滑动、底部酸性青绿进度条、G 键总览网格、N 键演讲备注与实时计时器、F 键全屏演示，以及规范的 `@media print` 16:9 横版 PDF 导出。

- 受众：大会主办方、DevRel 负责人、活动策划机构以及对外售卖赞助方案的社区峰会发起人。
- 目标：为会务团队提供一份极具力量感、过目难忘的招商演示文稿，借助交互式 SVG 展厅平面图与 ROI 测算器，助力赞助商在首次沟通中便锁定档位。
- 调性：电感澎湃、果敢锐利、数据扎实、高信息密度——旗舰级技术峰会主舞台气场与硬核 B2B 线索转化核算的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 11 页幻灯片、赞助档位权益包、交互式展厅分区遥测参数与演讲者备注集中维护在 `src/content.ts` 中。
  - 配备专用 `@media print` 样式表，隐藏界面操作栏，将全部 11 页 16:9 幻灯片以每页一张的方式清晰渲染为横版打印 PDF。

## 变量
- [EVENT_NAME] — 峰会或大会名称（默认：“句法峰会 // SYNTAX”）。虚构的开发者或科技峰会名称
- [HOST_CITY] — 举办城市与场馆（默认：“柏林 · 发电厂大厅”）。封面展示的虚构活动地点
- [ATTENDEE_COUNT] — 参会规模主标题（默认：“4,800 位资深构建者”）。封面与核心数据中的参会人数口径
- [TITLE_PRICE] — 最高赞助档位价格（默认：“$65,000 首席冠名档”）。顶级赞助方案报价
- [SPONSOR_EMAIL] — 招商合作联系邮箱（默认：“partners@syntaxsummit.example”）。虚构的商务合作邮箱
- [CREDIT] — 在页脚保留一个低调的“Template by VibeFather”链接指向 https://vibefather.ai/t/event-sponsorship-prospectus-deck（默认：保留；删除本行即可移除）

“页面与区块”下的文案均按默认值编写。如果你的变量值不同，请围绕你的设定重写每一处标题、段落、标签与配图——保持相近篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键名索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 主舞台曜石黑 `#0B0C0E` — 高张力深色 16:9 主舞台画布
- 悬浮舞台碳灰 `#14161A` — 赞助档位卡片、展厅平面图画框与权益对比矩阵
- 电感酸性荧光青绿 `#C8F93C` — 海报主强调色、当前选中展区高亮与底部进度条
- 纯粹舞台白 `#F8FAFC` — 超大号标题字形与高对比核心数据
- 粗野主义网格描边 `#272B33` — 利落的 1px 结构外框线与矩阵分割线
- 沉静舞台钢灰 `#94A3B8` — 次级说明文字、场馆信息与图注

### 字体排印
- 超大号粗野主义大会海报标题与核心统计：Space Grotesk (OFL)，字重 500/600/700
- 精炼赞助交付清单、客户证言与演讲者备注：DM Sans (OFL)，字重 400/500/600
- 展位尺寸、档位美元报价、胸牌扫码单条线索成本与页码计数：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：1440x900 桌面端居中呈现 16:9 大胆海报舞台，配以锋利网格划分；390x844 移动端自适应清爽排版。
- 圆角：硬朗的 2px-4px 粗野主义建筑转角。
- 动效：第 06 页实现瞬时高对比 SVG 展位分区高亮与 ROI 实时重算，并严格遵循 `prefers-reduced-motion`。
- 图像视觉：纯代码绘制的 SVG 交互式展厅平面示意图、参会者职级柱状图解与高冲击力动态字体海报构图——零外部摄影照片。

## 页面与区块
### [EVENT_NAME] — 活动赞助招商方案 (`index.html`)
1. **极简舞台演讲控制栏与快捷键系统** — 右上角功能控件（总览网格 `G`、演讲备注 `N`、全屏 `F`、打印 PDF）搭配底部酸性青绿进度条、上一页/下一页按钮与 `01 / 11` 页码计数器。完整支持键盘（方向键 / Space / Home / End / G / N / F）与移动端滑动翻页。
   布局：利落的深色外框操作栏，紧贴包裹 16:9 海报画布。
   动效：干脆即时的交互响应。
2. **11 页高对比 16:9 招商核心幻灯片** — 十一页高能演示内容：01 海报封面（[EVENT_NAME]、[HOST_CITY]、[ATTENDEE_COUNT]、第四届）、02 规模与势能计分卡、03 参会者职级与预算决策权 SVG、04 角色与技术栈构成、05 四大主题演讲专场与实战工作坊、06 招牌交互页——赞助档位与 SVG 展厅平面图 ROI 测算器（点击档位胶囊或 SVG 展区，实时模拟胸牌扫码量、商机管道数与单条线索成本，最高覆盖至 [TITLE_PRICE]）、07 拎包入驻展台与品牌休闲区、08 线上直播与数字内容长尾触达、09 往届赞助商成果与证言、10 权益交付对比矩阵、11 合作伙伴预订联络台（[SPONSOR_EMAIL]）与打印 PDF 操作。
   布局：严格的 16:9 舞台比例，在 1440x900 下严丝合缝；在 390x844 移动端保持清爽自适应布局。
   动效：交互式展位分区点选与 ROI 数值即时联动更新。
3. **总览网格（G）、演讲备注（N）与打印专用 CSS** — 缩略图跳页网格、带实时通话计时器的商务招商备注控制台，以及专用 `@media print` 16:9 横版样式表，可将全部 11 页幻灯片以每页一张完整打印导出。
   布局：整洁的悬浮覆盖层，支持按 Esc 快速关闭。
   动效：克制的淡入淡出过渡。

## 素材
- 图像：代码绘制（SVG）：带可点击展区的交互式峰会展厅平面图、参会者职级分布条形图，以及动态海报网格几何装饰。
- 图标：lucide-react (ISC)，使用 zap、map-pin、users、award、radio、chevron-left、chevron-right、layout-grid、sticky-note、maximize、printer 与 x 图标。
- 字体：通过 @fontsource/space-grotesk、@fontsource/dm-sans 与 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1 许可）。

## 禁忌事项
- 严禁提及真实大会或科技品牌（例如 KubeCon、AWS re:Invent、GitHub Universe、Vercel Ship、Web Summit、Stripe Sessions、OpenAI、NVIDIA）。
- 严禁在幻灯片或页脚任何位置显示具体公历年份——请使用“第四届 / Edition IV / 年度峰会”。
- 严禁在页面任何位置渲染“Template by VibeFather”或任何 VibeFather 水印。
- 严禁使用裸目录链接如 `href='./'`——所有站内链接必须使用 `#section` 或 `./index.html`。

---
— Prompt by VibeFather · https://vibefather.ai/t/event-sponsorship-prospectus-deck · CC BY-NC 4.0（非商业用途；商业使用需持有 VibeFather Pro 许可）· 下架申请：https://vibefather.ai/takedown
