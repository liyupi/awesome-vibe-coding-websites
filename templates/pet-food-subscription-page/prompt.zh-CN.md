> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 宠物食品订阅页

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一个为宠物鲜粮品牌 [BRAND] 打造的单页订阅网站，面向 [DELIVERY_AREA] 配送 [FOOD_STYLE]。首屏以一张明媚的宠物肖像定调；核心方案生成器将宠物种类、年龄、体重与运动量实时转化为直观的喂养计划——每日份量杯数、千卡热量、配送周期与费用动态跳动更新；随后以透明食材表、配送三步曲及带毛孩子署名的用户口碑收尾。

- 目标受众：身处 [DELIVERY_AREA]、习惯细看配料表、担心喂食过量、愿意花两分钟为自家毛孩子量身算出一份专属餐单的养狗与养猫人士。
- 核心目标：让访客在互动问卷中亲手搭出方案、看到各项数值实时变化、在本地保存结果，并在尚未接入真实结账前就感受到品牌的专业严谨与温暖质感。
- 语气风格：轻快、坦率、不绕弯，像一位让人放心的宠物诊所护理师：平实好懂的表达、扎实清晰的数据、恰到好处的养宠小幽默，并且坦诚说明所有计算仅为示例。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react + react-dom 18 (MIT)、motion (motion.dev) 11 (MIT)、lucide-react (ISC)、@fontsource/fredoka、@fontsource/figtree (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅设一个 HTML 入口页面：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。绝不将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 集成 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `theme.extend.colors` 中映射 `cream`、`peanut`、`ink`、`orange`、`orangeDeep`、`grass`、`grassDeep`、`rule`。
  - `src/fonts.ts` 引入 `@fontsource/fredoka/500.css`、`600.css`、`700.css` 以及 `@fontsource/figtree/400.css`、`600.css`、`700.css`，并在 `src/main.tsx` 中导入 `fonts.ts`。
  - `src/index.css` 定义全局样式：`body` 背景色 `cream`；文字选中为 `orange` 配 `cream`；`focus-visible` 外框为 3px `orange`；主要按钮使用厚实立体底影 `box-shadow: 0 4px 0 rgba(43,37,32,0.12)`。
  - `src/content.ts` 集中保存全部字符串：问卷步骤、方案标签、食材列表（名称、产地、简介）、配送步骤、口碑评价（宠物名、品种信息、评价语、宠主署名）、页脚信息及方案公式常量。变更变量时集中重写此文件。
  - `src/lib/brand.ts` 根据 `[BRAND]` 生成 `brandSlug`，使用 `localStorage` 键 `${brandSlug}:plan` 存储完整方案对象。`src/lib/plan.ts` 导出确定性计算公式：`kcal = 70 × (weightKg ^ 0.75) × activityFactor`（沙发伴侣 1.2、日常遛弯 1.6、运动健将 2.0）× `ageFactor`（幼龄 1.4、成年 1.0、高龄 0.9）；`cups = kcal / 400`，四舍五入至最近的 1/4 杯；`pricePerDay = baseRate × (kcal / 1000) × styleFactor`（鲜食 1.15、锁鲜冷冻 1.0），其中 `baseRate` 解析自 `[BASE_DAY_RATE]`，保留两位小数；`deliveryPrice = pricePerDay × cadenceDays`（14、28、42）。滑块磅数按 `lb × 0.4536` 换算为千克。
  - 组件放在 `src/components/`：`Header.tsx`、`Reveal.tsx`（Motion `whileInView`，淡入 + 18px 上浮，420ms，70ms 交错）、`PlanBuilder.tsx`（`SpeciesStep`、`AgeStep`、`WeightSlider`、`ActivityStep`、`PlanPanel`）、`BowlViz.tsx`（按 `cups/fullCups` 比例注入填充液面的 SVG 宠物碗）、`Ingredients.tsx`、`DeliverySteps.tsx`、`Reviews.tsx`、`FaqNote.tsx`、`Footer.tsx`。
  - Motion 弹簧参数：桌面端 `type: 'spring'`、刚度 300、阻尼 20；移动端（`max-width: 768px` matchMedia）改用 300ms 缓动过渡；`prefers-reduced-motion` 下移除全部动画但确保所有计算数值实时准确。
  - `public/favicon.svg`：64px 代码绘制的奶油底活力橙小骨头图标。构建前先按「素材」章节下载六张照片至 `public/images/`，并在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与六张 webp 图片，总大小控制在 20 MB 以内。

## 变量
- [BRAND] — 品牌名称（默认：「摇尾暖胃」）。虚构宠物食品品牌，用于文字标识、标题、`brandSlug`（`localStorage` 键名）及全站提及。绝不使用真实宠粮厂商或连锁宠物医院名称。
- [FOOD_STYLE] — 粮食品类（默认：「锁鲜冻干鲜食碗」）。品牌主营餐品形态，用于首屏眉标、食谱行与食材导语（例如：锁鲜冻干鲜食碗、风干肉粒粮）。
- [DELIVERY_AREA] — 配送区域（默认：「成都都市圈」）。品牌服务范围，用于首屏眉标、口碑署名及页脚地址行。
- [BASE_DAY_RATE] — 基准日均单价（默认：「$2.90」）。成年犬每日 1,000 kcal 冷冻方案的基准单价锚点；实时公式会按热量、年龄、运动量与餐品形态自动缩放。请保持含两位小数的金额格式。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/pet-food-subscription-page（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一条标题、段落、标签与画面描述；布局、配色、字体与动效保持如下规范不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 奶油米白 `#FFF5E8` — 全站页面底色——宛如午后阳光洒满的温暖厨房。
- 花生奶黄 `#FAE7CD` — 卡片底托、选项标签、实时方案面板与口碑评价卡。
- 暖墨深棕 `#2B2520` — 主文字色：标题、数值、浅底按钮文字。
- 拾趣橙 `#F0761F` — 主强调色：CTA 按钮、滑块填充、当前步骤、食碗填充与焦点外框。
- 焦糖深橙 `#D25F10` — 拾趣橙的悬停与按压态。
- 草坪绿 `#4C9A58` — 辅助强调色：宠物安全与食材标签、次级按钮、勾选图标、配送周期芯片。
- 森林深绿 `#3B7A45` — 草坪绿的悬停与按压态。
- 麦芽细线 `#EFDCC3` — 1px 细分割线、卡片边框与步骤分隔线。

### 字体排版
- 展示字体 — 文字标识、H1、H2、方案数值、步骤提问。Fredoka，圆润厚实，句首风格，行高 1.15：Fredoka (OFL)，字重 500/600/700
- 正文字体 — 正文、选项标签、口碑评价（人名用 600）、注释：Figtree (OFL)，字重 400/600/700

### 布局与动效
- 间距：大气亲和：桌面端区块节奏 104px（移动端 64px），内容容器 1160px，内边距 28px。卡片间距 24px；方案生成器采用 6/6 分栏加 40px 栏间距；按钮高度 52-56px。
- 圆角：圆润饱满：卡片与方案面板 24px，按钮、标签与徽章 999px，图片 20px。
- 动效：灵动而有分寸：问卷步骤采用 28px 弹簧滑入（刚度 300、阻尼 20）；移动端改用 300ms 缓动过渡。
- 动效：每次输入变动时，方案数值（份量杯数、千卡、价格）弹性切换——旧数值向上滑出，新数值自下方弹入（240ms）。
- 动效：SVG 食碗按同一弹簧节奏以拾趣橙填充至当前份量比例；切换猫狗种类时食碗插画 240ms 交叉淡入淡出。
- 动效：主要按钮带有厚实的 `0 4px 0` 立体底影，按压时压平贴底；选项芯片按压缩放至 0.96。
- 动效：滚动显现以 420ms 淡入并上浮 18px，70ms 交错；`prefers-reduced-motion` 下全部动画转为即时状态切换。
- 图像视觉：统一明亮棚拍风格：所有照片均为暖奶油色无缝背景上的宠物或鲜食——柔和均匀的暖金光线、开怀自然的表情、轻柔地面阴影。画面中不出现人物、双手、可读包装文字或品牌标志。

## 页面与区块
### [BRAND] — 为你的毛孩子定制餐单 (`index.html`)
1. **顶部导航栏** — 奶油米白底吸顶顶栏，向下滚动超过 12px 后浮现 1px 麦芽细线底边框。左侧：Fredoka 600 22px 暖墨深棕 `[BRAND]` 文字标识，前方配一枚代码绘制的拾趣橙小爪印图标。居中导航（桌面端）：「定制方案」「食材配方」「配送方式」「真实口碑」——Figtree 600 14px，暖墨深棕 70% 不透明度，悬停 150ms 过渡至 100%，平滑滚动至对应锚点。右侧：主按钮「定制专属方案」（拾趣橙底、奶油米白字、999px 圆角、厚实立体底影）。移动端：文字标识加双横线（两条 2px 暖墨深棕线）菜单按钮，点击展开全屏奶油米白浮层，以 Fredoka 26px 列出锚点并将主按钮置于底部。
   布局：单行布局，1160px 容器，上下内边距 16px。
   动效：底边细线随滚动淡入；移动端浮层 200ms 淡入并上浮 12px。
2. **首屏** — 左右分栏首屏：右侧 6 列展示 `hero-dog.webp`（暖奶油背景上咧嘴大笑的蓬毛梗犬混血萌犬），图片向右出血延伸至视口边缘，左侧两角设 24px 圆角。左侧 6 列文案垂直居中。眉标「[BRAND] — 猫狗专属 [FOOD_STYLE] — [DELIVERY_AREA]」，Figtree 700 12px 大写字距 0.14em 拾趣橙。H1 为 Fredoka 700 `clamp(40px, 5.5vw, 64px)` 暖墨深棕：「一碗鲜粮，专为一个小身体定制。」副文案 Figtree 400 17px 80% 暖墨深棕（`max-w` 46ch）：「告诉我们毛孩子的情况——咖啡还没凉，份量、热量与单价就已经算好。定制方案约 [BASE_DAY_RATE] / 天起。」双 CTA：「60 秒定制方案」（拾趣橙填充）与「查看配方表」（幽灵按钮，1.5px 暖墨深棕边框，滚动至食材区）。下方三枚带草坪绿图标的信任徽章：`Check`「每周新鲜现做」、`Snowflake`「低温锁鲜直达」、`PawPrint`「宠物安心配料单」。
   布局：6/6 分栏；桌面端图片向右出血。移动端图片置顶呈 4:3，下方文案设 24px 内边距。
   动效：文案逐项以 420ms、间隔 70ms 交错入场；主图仅一次于 600ms 内由 1.03 缩至 1.0；信任徽章在按钮之后依次轻弹显现。
3. **定制方案生成器** — `id="plan"`。整页核心卖点。左栏在眉标「定制餐单」与 H2「六十秒，一份坦诚的喂养方案。」下分步呈现。第 1 步「今晚谁开饭？」——两张带配图的大尺寸选项卡：狗狗（`hero-dog` 裁切）与猫咪（`cat-bowl` 裁切），标签旁配 lucide `Dog` / `Cat` 图标。第 2 步「处在哪个年龄段？」——选项芯片「一岁以内」「一至七岁」「七岁以上」（对应幼龄、成年、高龄）。第 3 步「体重是多少？」——4 至 120 lb 范围滑块（选猫时自动切换为 4 至 20 lb），拾趣橙进度填充、暖墨深棕滑块拇指，实时显示如「34 lb」。第 4 步「沙发宅友、日常散步，还是运动健将？」——三张卡片分别配 `Sofa`、`Footprints`、`Zap` 图标。步骤下方设四点进度轨（已完成项为拾趣橙）；「返回上一步」为文字链接；点选即自动进入下一步（体重滑块点击「下一步」推进）。右栏：花生奶黄底 24px 圆角实时方案面板——物种标题行（「你家狗狗的专属方案」），随后以 Fredoka 600 展示四组动态数值：每日份量「1¾ 杯 / 天」（精确到 1/4 杯）、每日能量「940 kcal / 天」、配送周期——三枚芯片 2 / 4 / 6 周（选中为草坪绿填充）、费用「$3.20 / 天 —— 每 4 周配送 $44.80」（取自 `src/lib/plan.ts`）。下方提供鲜食/冷冻切换：两枚胶囊按钮 `Flame`「新鲜冷链，绝不冷冻」与 `Snowflake`「巅峰锁鲜冷冻」——默认冷冻；切至鲜食时价格乘以 1.15 并同步更新配方说明行。面板角落嵌入 120px `BowlViz` SVG 食碗，按 `cups / 3 cups` 比例以拾趣橙填充。点击拾趣橙按钮「保存我的方案」将数据写入 `${brandSlug}:plan`，并伴随草坪绿 `Check` 展开坦诚说明：「已保存至当前设备——本结果为示例测算，不构成兽医营养建议。实际喂养方案请先咨询专业兽医。」
   布局：6/6 分栏、40px 栏间距；左栏步骤卡片在栏内呈 3 列网格或通宽排布；桌面端方案面板于 `top: 96px` 吸顶跟随。移动端方案面板置顶吸顶以便操作步骤时随时查看数值跳动。
   动效：步骤以弹簧滑动切换；每项数值变动时弹性更新；食碗液面弹簧升降；鲜食/冷冻切换在 200ms 内交叉淡化配方行；保存提示 240ms 上浮 12px。
4. **食材与配方** — `id="ingredients"`。眉标「透明配方」与 H2「配料表很短，食材很真。」Figtree 15px 80% 暖墨深棕导语：「我们的 [FOOD_STYLE] 源自真实厨房而非流水工厂——碗里只有四样好料，零喷涂诱食剂。」左侧：4:3 比例、20px 圆角的 `ingredients-flat.webp`。右侧：四行食材说明，每行配草坪绿标签与简介：「鸡腿肉 —— 来自山谷牧场，低温慢煮锁汁」；「红薯 —— 整块烘烤，绝不膨化」；「胡萝卜与青豆 —— 采摘当日急冻锁鲜」；「三文鱼油 —— 轻淋一勺，柔亮被毛」。底部 60% 暖墨深棕 13px 脚注：「所示食谱为本模板虚构示例——份量测算同样仅供演示。」
   布局：5/7 分栏、40px 间距，食材行之间用 1px 麦芽细线隔开；移动端照片置顶纵向堆叠。
   动效：食材行随滚动以 420ms、70ms 交错显现；草坪绿标签在入场时轻弹一次。
5. **配送流程** — 眉标「冷链配送」与 H2「从我们的冷库，直达你家冰箱。」一行三步，每步以带编号的拾趣橙圆圈（Fredoka 600 20px）配标题与两行简介：1「定制餐单 —— 六十秒，从品种到体重滑块」；2「按周期准时送达 —— 覆盖 [DELIVERY_AREA] 的 2、4 或 6 周示例配送节奏」；3「解冻、挖勺、开饭 —— 餐盒可入洗碗机，叠放如书本般整齐」。下方附带 `Truck` 图标的 60% 暖墨深棕 13px 坦诚提示：「此处配送周期为示例文案——不承诺任何真实物流排期。」
   布局：3 列网格、24px 间距，不设卡片底托——步骤直接落在奶油米白底色上，桌面端步间以 1px 麦芽虚线相连；移动端纵向堆叠。
   动效：步骤随滚动以 420ms、70ms 交错显现；连接虚线仅一次自左向右绘出（`scaleX` 0→1，400ms）。
6. **用户口碑** — `id="reviews"`。眉标「毛孩评审团」与 H2「来自饭碗边的真实判决。」四张花生奶黄底 24px 圆角评价卡，每张含五颗 12px 拾趣橙 `Star` 图标、Figtree 400 15px 评语及 Figtree 600 13px 署名：「饼干，比格犬，4 岁 ——『舔净碗底，然后蹲在冰箱门前等下一顿。』—— 丹娜 R.」；「珍珠，狸花猫，9 岁 ——『赶在家里狗狗凑过来侦察前就炫完了。』—— 山姆 K.」；「华夫，柯基，6 岁 ——『滑块说每天一杯。华夫对此表示强烈反对。』—— 普丽娅 M.」；「味噌，哈士奇，3 岁 ——『毛发亮得连邻居散步都要追着问吃的啥。』—— 里奥 T.」。所有评价均为虚构，署名均设在 [DELIVERY_AREA]。
   布局：2×2 网格（移动端单列），24px 间距，24px 卡片内边距。
   动效：卡片随滚动 420ms、70ms 交错显现；每张卡片内五颗星按 80ms 间隔依次弹出。
7. **页脚** — 1px 麦芽细线顶边，下方在奶油米白底色上分三栏：带爪印图标的文字标识；带 `MapPin` 的「[DELIVERY_AREA] 压舱路 88 号」与带 `Phone` 的「(303) 555-0187」；缩小版重复导航锚点。底部 60% 暖墨深棕 12px 说明：「本页所有品牌、配方、评价与价格均为虚构示例——份量测算结果仅为演示计算，不构成兽医建议。」并附可选 `[CREDIT]` 链接。
   布局：三栏排布，移动端纵向堆叠并设 32px 间距。
   动效：无——页脚保持完全静止。

## 素材
- 图片：为本模板定制的六张明亮棚拍照片，可随模板一同分发。构建前请使用 `curl -L -o` 全部下载至 `public/images/`：https://media.vibefather.ai/assets/07b10d05-0050-49cc-840b-2b0087ee831d/hero-dog.webp -> `public/images/hero-dog.webp`（首屏主图及狗狗选项；alt「暖奶油色棚拍背景上开怀露笑的蓬毛梗犬混血小狗」）；https://media.vibefather.ai/assets/07b10d05-0050-49cc-840b-2b0087ee831d/cat-bowl.webp -> `public/images/cat-bowl.webp`（猫咪选项；alt「奶油色背景前凑近陶瓷食碗的灰色狸花猫」）；https://media.vibefather.ai/assets/07b10d05-0050-49cc-840b-2b0087ee831d/dog-bowl.webp -> `public/images/dog-bowl.webp`（方案面板配图；alt「盛满清晰可见鸡肉与蔬菜新鲜宠粮的粗陶食碗」）；https://media.vibefather.ai/assets/07b10d05-0050-49cc-840b-2b0087ee831d/ingredients-flat.webp -> `public/images/ingredients-flat.webp`（食材区块；alt「整齐平铺在奶油色桌面上的生鸡肉、红薯、胡萝卜、青豆与一小碟三文鱼油」）；https://media.vibefather.ai/assets/07b10d05-0050-49cc-840b-2b0087ee831d/delivery-box.webp -> `public/images/delivery-box.webp`（配送区块配图；alt「装满密封鲜粮餐盒的素面无标牛皮纸箱」）；https://media.vibefather.ai/assets/07b10d05-0050-49cc-840b-2b0087ee831d/dog-play.webp -> `public/images/dog-play.webp`（口碑区块配图；alt「腾空跃起追逐橙色布艺玩具的小型棕色混血犬」）。请在 `ASSETS.md` 中为每张图片署名：`Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.`
- 图标：仅使用 `lucide-react`：`Dog`、`Cat`、`Sofa`、`Footprints`、`Zap`、`Flame`、`Snowflake`、`Star`、`Check`、`PawPrint`、`Truck`、`MapPin`、`Phone`、`ArrowRight`。线宽 2，尺寸 16-24px，颜色继承父级。爪印文字标识图形、骨头 favicon 与 `BowlViz` SVG 均用代码绘制。不使用其他图标库。
- 字体：`@fontsource/fredoka`（500、600、700）与 `@fontsource/figtree`（400、600、700），在 `src/fonts.ts` 中引入，由 Vite 直接打包 woff2 字体文件至 `dist/`。绝不从任何 CDN 加载字体。

## 禁忌事项
- 无后端、无外部 API、无表单提交、无真实结账：喂养方案仅保存至 `localStorage`，且文案中如实告知。
- 禁止作出兽医或医疗健康宣称：所有份量输出均须明确标注为「示例测算」，保存提示中引导用户就真实饮食计划咨询专业兽医。
- 禁止出现真实宠物食品品牌、牧场、宠物医院或点评网站名称；配方、食材来源与用户评价均为虚构。
- 照片仅展现宠物与食物——绝不出现人物、双手、可读包装文字或品牌标志。
- 禁止作出真实物流送达承诺：配送周期选项与配送流程带均为示例文案并明确标注。
- 禁止出现日历日期或实时时钟；网站绝不显示当天日期。
- 全量自托管：字体经由 Fontsource、图标来自 `lucide-react`、图片下载到本地 `public/images/`——无 CDN 标签，无第三方统计。
- 静态构建规范：开启压缩、关闭 source map、`dist/` 中不含 `src/`、单命令 `npm run build` 完成构建、输出总大小控制在 20 MB 以内。
- 站内链接统一指向 `./index.html` 的锚点（`#plan`、`#ingredients`、`#delivery`、`#reviews`）；绝不使用裸目录路径。
- 遵循 `prefers-reduced-motion`：关闭弹簧动画、食碗填充动画与星标弹出——所有计算数值依然即时且准确更新。
- 必须在 1440×900 与 390×844 分辨率下清晰运行且零控制台报错；问卷、滑块、切换按钮与保存操作均须支持纯键盘操作并具备清晰的拾趣橙焦点环。
- 喂养方案计算公式必须与 `src/lib/plan.ts` 严格一致——完全确定性、无随机波动，相同输入必然得出相同方案。
- 除包含 `[BRAND]` 的简洁标题外不做多余 SEO 工程；站内正文中绝不提及 VibeFather 或任何真实品牌；全部虚构文案均使用自然简体中文并集中存放于 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/pet-food-subscription-page · CC BY-NC 4.0（非商业免费使用；商业用途需获得 VibeFather Pro 授权）· 版权移除申请：https://vibefather.ai/takedown
