> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电商品牌战略演示文稿

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
一套董事会议级别的 11 页 16:9 交互式演示文稿，面向虚构的 DTC 精品家用咖啡器具品牌 [BRAND]（主打产品 [FLAGSHIP_SKU]），用于呈现其全渠道扩张战略。严格遵循 VibeFather 交互式演示文稿工艺标准：每页保持克制的高管级信息密度（一目了然的醒目核心指标、简洁的建筑感产品摄影、清晰的 SVG 数据可视化——绝不堆砌拥挤的文字墙）；支持完整键盘导航（← / → / Space / Home / End）、触控滑动、底部细微进度条与页码指示器（“01 / 11”）；按 G 键打开实时 11 页缩略图总览网格；按 N 键切换浮动演讲者备注与实时演示计时器抽屉；按 F 键切换全屏；并提供专用的“打印 / 导出 PDF”按钮，由干净的 16:9 `@media print` 样式表驱动（每张横向页面精准渲染一页幻灯片并隐藏所有界面控件）。亮点包括第 07 页的招牌交互式全渠道营收模拟器（配备 DTC 官网占比 %、精品零售合作门店 %、咖啡豆订阅连带率 % 与精品酒店合作 % 滑块，实时动态计算 3 年预测营收、综合毛利率 %、LTV:CAC 比率，并驱动多年份 SVG 堆叠营收柱状图平滑更新）。

- 目标受众：DTC 品牌创始人、电商增长负责人、零售战略顾问与消费品融资路演团队。
- 核心目标：将 Dieter Rams 风格工业质感与 Kinfolk 美学相融合的咖啡器具摄影，与清晰、具备投资人路演水准的交互式全渠道战略演示文稿结合，并支持干净导出为 PDF。
- 语调风格：高管级清晰度、触手可及的工业设计权威感与克制严谨的排版——杜绝廉价演示剪贴画与臃肿的要点文字墙。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、600、italic）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中维护全部 11 页幻灯片定义、演讲者备注、变量默认值、客户细分数据、单客经济模型数值、渠道组合财务模型参数、零售扩张城市以及 Q4 发布里程碑。
  - 将全部 6 张生成的咖啡器具摄影图下载至 `public/images/`，并通过 `./images/<file>` 相对路径引用。
  - 在 `src/index.css` 中编写专用的 `@media print` 样式表，隐藏所有演示界面控件，并以清晰的 16:9 横向比例逐页渲染全部 11 页幻灯片（`break-after: page`）。

## 变量
- [BRAND] — 咖啡器具品牌名（默认：「醇器制造」）。虚构的精品家用咖啡器具品牌
- [FLAGSHIP_SKU] — 旗舰产品名称（默认：「Forma 精密手冲一体机」）。桌面旗舰咖啡设备名称
- [DECK_TITLE] — 演示文稿标题（默认：「全渠道增长与零售扩张战略」）。高管级战略演示主标题
- [TARGET_ARR] — 三年营收目标（默认：「3 亿元目标 GMV」）。核心财务增长目标
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/ecommerce-brand-strategy-deck（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

## 设计规范
### 配色
- 浓缩胡桃黑 `#1C1613` — 封面页、深色硬件章节、交互式模拟器控制台与主文字墨色
- 暖脂燕麦白 `#F6F1E9` — 主要的明亮杂志感幻灯片画布背景
- 烘焙亚麻米 `#EAE1D3` — 克制的指标卡片、对比分栏与表格表面
- 焦焙赤陶橙 `#C45D35` — 主强调柱条、营收曲线高亮、活跃渠道标记与底部进度条
- 拉丝黄铜金 `#C89D5C` — 深色浓缩胡桃黑页面上的次级质感数据强调色
- 烘焙褐灰 `#5C4D44` — 次级说明文字、坐标轴标签与页面脚注（已通过 AA 对比度校验）

### 排版
- 幻灯片展示标题与核心大数字：Fraunces (OFL)，字重 400/600
- 精炼幻灯片要点、标签与演讲者备注：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 页码索引（01/11）、LTV/CAC 比率、毛利率与计时器：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：视口居中的 16:9 幻灯片舞台（`aspect-[16/9]`、`max-w-[1280px]`），四周由沉静的浓缩胡桃黑演示桌面环绕；在 1440x900 桌面端严丝合缝且无内部滚动溢出，在 390x844 移动端自然适配为可左右滑动的全高演示卡片。
- 圆角：利落的编辑画框风格（6px-12px），搭配 1px 细腻石色/黄铜分割线与充裕页边距。
- 动效：键盘或点击翻页时呈现顺滑的方向性淡入/滑动切换。
- 动效：第 07 页渠道组合模拟器中的实时 SVG 堆叠营收柱状图与动态跳动的 KPI 数字；遵循 `prefers-reduced-motion`。
- 图像风格：六张风格统一的中画幅精品咖啡工业设计摄影图：雕塑感哑光黑桌面意式咖啡机（封面）、胡桃木手柄极简鹅颈电热水壶、精密锥刀磨豆机特写、未漂白模压纸浆高端开箱包装、阳光充沛的旗舰零售品鉴吧台室内，以及温暖晨光手冲仪式桌面。

## 页面与区块
### [BRAND] — [DECK_TITLE] (`index.html`)
1. **极简演示控制栏与快捷键浮层** — 底部低干扰半透明控制坞，提供上一页/下一页箭头、可点击页码指示器（“01 / 11”）、纤细焦焙赤陶橙进度条、缩略图网格按钮（“G”）、演讲者备注与实时计时器开关（“N”）、全屏按钮（“F”）以及调用 `window.print()` 的“打印 / PDF”按钮。键盘事件支持 `ArrowLeft`、`ArrowRight`、`Space`、`Home`、`End`、`G`、`N`、`F` 与 `Escape`（焦点位于输入框内时自动忽略）。
   布局：固定在底部的半透明控制条（`@media print` 打印时自动隐藏）。
   动效：进度条宽度平滑过渡。
2. **第 01–04 页：封面、市场转向、旗舰产品矩阵与核心客群画像** — 第 01 页（封面——浓缩胡桃黑深色页）：右侧出血排版的意式咖啡机摄影图（`./images/hero-espresso.webp`），Fraunces 主标题「[BRAND] · [DECK_TITLE]」，副标题融入 [FLAGSHIP_SKU] 与 [TARGET_ARR]，搭配等宽字体董事会机密演示标签。第 02 页（桌面咖啡消费转向——暖脂燕麦白）：3 组超大号 Fraunces 市场数据呼出（「68% 在家冲煮精品咖啡」、「¥2,900 平均硬件客单价」、「3.4x 耗材复购连带」），搭配晨光手冲仪式摄影图（`./images/ritual-pourover.webp`）。第 03 页（核心硬件生态矩阵）：利落 3 列陈列 `./images/hero-espresso.webp`（[FLAGSHIP_SKU] ¥4,680）、`./images/kettle-studio.webp`（Arc 鹅颈温控壶 ¥1,380）与 `./images/grinder-macro.webp`（Burr-01 精密磨豆机 ¥2,080），并标注毛利率徽章（58%–64%）。第 04 页（三大高 LTV 买家细分群体）：清爽 3 列建筑感卡片对比「仪式架构师」、「审美升级派」与「精品酒店空间买家」，列明客单价 AOV、复购率与获客渠道。
   布局：每页严格按照 16:9 画幅精算留白，每页精炼高管文案控制在 <=60 词（中文同等精炼密度）。
   动效：干脆利落的幻灯片切换动效。
3. **第 05–08 页：单客经济模型、包装护城河、交互式渠道组合模拟器与零售扩张地图** — 第 05 页（单客经济与 LTV:CAC 桥接）：清晰 SVG 瀑布图拆解 ¥4,680 客单价 AOV → 61% 毛利率 → ¥560 综合获客成本 CAC → 4.8x 24 个月 LTV:CAC，并体现精品咖啡豆订阅带来的增量拉升。第 06 页（开箱体验与包装护城河）：以 `./images/packaging-craft.webp` 为视觉锚点的画册式跨栏，展示零塑料模压纸浆内托、压纹风味手册与降低 18% 货运体积的工程优势。第 07 页（招牌交互页——全渠道营收与毛利模拟器）：浓缩胡桃黑交互式财务看板，配备 4 枚触感范围滑块（DTC 官网占比 %、精品零售门店数 20–180 家、咖啡豆订阅连带率 15%–65%、硬件平均客单价 AOV ¥2,200–¥5,600）及 3 个一键预设情景（「DTC 优先」、「全渠道均衡」、「零售规模扩张」），实时联动更新清晰的 SVG 三年营收堆叠柱状图、综合毛利率 %、EBITDA 利润率 % 与投资回收月数。第 08 页（核心城市零售旗舰扩张版图）：代码绘制的风格化 SVG 枢纽地图，呈现 6 座目标旗舰城市，右侧搭配阳光品鉴吧台室内照（`./images/retail-bar.webp`）。
   布局：第 07 页采用清晰的 12 列分栏（左侧 5 列触感滑块与预设按钮，右侧 7 列实时 SVG 图表与 4 张 KPI 卡片），在 16:9 画幅内完整呈现且无需滚动。
   动效：第 07 页实时 SVG 柱高插值动画。
4. **第 09–11 页：Q4 节庆发布日历、资本配置计划与高管总结** — 第 09 页（Q4 与节庆旺季发布节奏）：横向 4 季度可视化里程碑时间轴，从 Q1 供应链模具定型贯通至 Q4 节庆礼盒与快闪品鉴吧台落地。第 10 页（增长资金配置与财务护栏）：利落 2 列资本配置拆解（40% 库存与模具、30% 创作者内容与零售陈列、20% 二代磨豆机研发、10% 营运安全储备），并附清晰回本护栏指标。第 11 页（收官承诺——浓缩胡桃黑深色页）：凝练 3 条董事会核心结论、以 [TARGET_ARR] 作为视觉锚点主标题，以及简洁的联系信息与一键「打印 / 导出 PDF」及「重新播放」操作按钮。
   布局：全部 11 页统一采用 16:9 编辑网格与等宽字体编号页眉。
   动效：干净利落的翻页过渡。

## 素材
- image：下载 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/hero-espresso.webp 至 `public/images/hero-espresso.webp` — 柔和建筑棚拍光下的雕塑感哑光浓缩咖啡黑与拉丝精钢桌面意式机，配温润胡桃木手柄（用于封面与产品矩阵）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/kettle-studio.webp 至 `public/images/kettle-studio.webp` — 哑光赤陶炭黑色极简鹅颈电热水壶，搭配车削胡桃木手柄，置于哑光洞石台面（用于产品矩阵）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/grinder-macro.webp 至 `public/images/grinder-macro.webp` — 精密工业设计棚拍图，哑光阳极氧化炭黑单剂电动磨豆机配滚花黄铜刻度环（用于产品矩阵）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/packaging-craft.webp 至 `public/images/packaging-craft.webp` — 杂志感开箱静物摄影，未漂白可持续模压纸浆硬件内托、赤陶牛皮纸盒与哑光粗陶品鉴杯，表面严格无任何商标印字（用于包装护城河页）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/retail-bar.webp 至 `public/images/retail-bar.webp` — 阳光充沛的建筑感精品咖啡硬件旗舰展厅，配备竖纹暖橡木品鉴吧台、粗陶器皿与沉静灰泥墙面（用于零售扩张页）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/ritual-pourover.webp 至 `public/images/ritual-pourover.webp` — 金色晨光照亮洞石中岛台上的手工竖棱陶瓷手冲滤杯，热气在玻璃分享壶上方轻缓升腾（用于市场转向页）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- icon：使用 `lucide-react` (ISC) 提供 `chevron-left`、`chevron-right`、`layout-grid`、`sticky-note`、`maximize`、`printer`、`sliders` 与 `trending-up` 图标。
- font：通过 `@fontsource/fraunces`、`@fontsource/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono` 自托管加载（均为 OFL-1.1）。

## 禁忌事项
- 严禁在单页中堆砌密集文字墙，或在 16:9 桌面端幻灯片内部出现纵向滚动条。
- 严禁遗漏键盘导航（`ArrowLeft`/`ArrowRight`/`Space`/`Home`/`End`）、`G` 缩略图总览网格、`N` 演讲者备注与计时器、`F` 全屏模式或 16:9 `@media print` PDF 打印支持。
- 严禁提及任何真实的咖啡设备品牌或真实连锁零售商。
- 严禁在演示文稿任何位置渲染「Template by VibeFather」或任何 VibeFather 水印/字样。
- 严禁使用 `href='./'` 之类的裸目录链接——所有内部链接必须为 `#slide-1` 或 `./index.html`。
- 严禁加载外部 CDN 字体、外部图片 URL 或后端 API；`dist/` 目录中不得包含 source maps。
- 严禁在幻灯片中出现 2025 或 2026 等具体公历年份——请统一使用「第 1 年 / 第 2 年 / 第 3 年」与「Q1–Q4」。

---
— Prompt by VibeFather · https://vibefather.ai/t/ecommerce-brand-strategy-deck · CC BY-NC 4.0（非商业免费；商业使用需 VibeFather Pro 授权） · 移除申请：https://vibefather.ai/takedown
