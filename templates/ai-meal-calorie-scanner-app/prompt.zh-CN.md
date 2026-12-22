> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 膳食卡路里扫描 App

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
打造一款真正的全屏响应式移动优先 AI 营养与卡路里记录 PWA 应用 [BRAND]，服务于 [USER_NAME]（每日目标「[DAILY_GOAL_KCAL]」，主推扫描菜品「[FEATURED_SCAN]」）。移动端采用利落的 4 标签底部导航栏（今日、扫描、食记、趋势）；桌面端采用清爽左侧导航轨 + 均衡双栏健康工作区（严禁套假手机边框！）。核心视觉依托 6 张色调统一的俯拍健康餐实拍图并本地下载至 `public/assets/`（每张图唯一对应各自餐食与示例扫描！）。内置动态 SVG 每日热量与三大营养素圆环（蛋白质 / 碳水 / 脂肪）、交互式模拟「拍餐识别」工作室（含扫描光束动画 + SVG 食材标注标签 + 实时份量倍率滑块，一键记入今日食记）、富有触感的饮水打卡（+250ml）、7 日 SVG 摄入趋势图，以及通过 localStorage 持久化的收藏夹。明确标示为示意性个人健康记录界面（不作医疗功效声明）。

- 目标受众：消费级 AI 创业者、健康应用开发者、独立开发者以及打造营养与习惯追踪 PWA 的 UI 设计师。
- 核心目标：提供一款清新诱人、开箱即用的真实交互式 AI 膳食扫描与宏量营养素记录 PWA 起点模板。
- 风格基调：清透日光有机美学、温暖鼓励的健康匠心、零冰冷临床术语。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 Vite 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将「素材」中的全部 6 张俯拍健康餐 webp 实拍图下载至 `public/assets/`，并严格使用相对路径 `./assets/<file>` 加载。
  - 在 `src/content.ts` 中存放 6 道逼真的可扫描示例餐食（每道配唯一本地照片、食材定位坐标与热量/三大营养素拆解）、今日预置的 3 笔已记录餐食、饮水杯数与 7 日历史营养素数组；将所有已记录餐食、份量倍率调整、收藏与饮水打卡持久化到 localStorage。

## 变量
- [BRAND] — 健康应用名称（默认值：「轻食镜」）。虚构的 AI 营养扫描 PWA 名称
- [USER_NAME] — 成员姓名（默认值：「林麦雅」）。虚构的应用用户
- [DAILY_GOAL_KCAL] — 每日热量目标（默认值：「2,100 kcal」）。格式化每日摄入目标
- [FEATURED_SCAN] — 默认激活扫描餐食（默认值：「香煎三文鱼牛油果谷物碗」）。扫描工作室主推餐食
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/ai-meal-calorie-scanner-app（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

## 设计规范
### 色彩
- 日光嫩叶底 `#F8FAF7` — 主清透有机日光背景
- 纯白瓷面卡 `#FFFFFF` — 营养环仪表盘、扫描取景卡、食记行项与趋势图表
- 深林墨绿 `#14261C` — 主标题、卡路里数值与当前激活导航
- 牛油果绿 `#22C55E` — 热量达成环、拍餐识别主按钮、蛋白质/健康标签与饮水进度条
- 柑橘橙 `#F97316` — 碳水营养环、食材标注图钉与连续打卡火焰徽章
- 晴空补水蓝 `#0EA5E9` — 饮水记录水杯图标与脂肪/补水点缀
- 鼠尾草细线 `#E3EBE2` — 利落 1px 结构分隔线

### 字体排版
- 品牌标志、剩余热量大字显示与区块标题：Plus Jakarta Sans (OFL)，字重 600/700/800
- 餐食描述、食材成分拆解与食记标签：Inter (OFL)，字重 400/500/600
- 热量数值（620 kcal）、营养素克数（42g 蛋白）、份量倍率（1.25×）与日期：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：真正全屏响应式 PWA（严禁假手机外框！）。1440x900 桌面端：224px 左侧导航轨（品牌、4 个视图、快速扫描 CTA、示意健康提示、[USER_NAME] 个人卡片）+ 均衡双栏今日与实时扫描工作区（左侧：热量与营养素 SVG 圆环 + 带真实俯拍美食图的今日已记餐食 + 饮水追踪；右侧：交互式「拍餐识别」预览工作室，默认即呈现「[FEATURED_SCAN]」与发光食材标注标签，使桌面首屏一眼即辨为 AI 膳食扫描器！）。390x844 移动端：利落紧凑的不透明 56px 顶栏、纵向堆叠圆环 + 扫描主按钮 + 餐食列表 + 贴底对齐同一基线的原生 64px 4 标签底栏（今日、扫描、食记、趋势）。
- 圆角：清新触感消费级圆角：营养汇总与扫描取景卡 20px、餐食照片卡 14px、营养素胶囊/扫描图钉/水滴按钮 999px。
- 动效：在扫描工作室切换新菜品时，SVG `stroke-dashoffset` 营养环平滑过渡并触发利落的水平激光扫描线扫掠（在 `prefers-reduced-motion` 下直接瞬时呈现读数）。
- 动效：顺滑的水杯水位注满动效与份量倍率滑块实时重算热量。
- 视觉与图像：6 张色调统一的日光俯拍健康餐实拍图（salmon-avocado-bowl、matcha-chia-parfait、chicken-quinoa-salad、avocado-egg-toast、tofu-soba-noodles、berry-protein-smoothie），各自清晰呈现于对应餐食卡片与交互式 AI 扫描样本上并叠加 SVG 食材标注标签，另为 [USER_NAME] 绘制温暖的定制 SVG 人像头像。

## 页面与区块
### [BRAND] — AI 膳食扫描与每日营养素追踪器（`index.html`）
1. **自适应应用外壳 — 桌面左导航轨与移动端 4 标签底栏** — 桌面端 224px 纯白左侧导航轨，含 [BRAND] 叶片镜头 SVG 标志、牛油果绿「+ 拍餐识别」按钮、4 个视图（「今日」「扫描工坊」「膳食日记」「7 日趋势」）、精致的「示意性健康界面 · 非医疗建议」底部提示与 [USER_NAME] 定制 SVG 头像卡片。移动端（<768px）：紧凑不透明 56px 顶栏 + 固定贴底 4 标签底栏（「今日」「扫描」「食记」「趋势」），统一对齐至同一基线。
   布局：全屏响应式 PWA 应用壳层；严格杜绝任何假手机边框。
   动效：顺滑的视图切换过渡。
2. **今日概览 — 热量与营养素 SVG 圆环、饮水计数与今日已记餐食** — 核心营养总览卡配醒目的 SVG 每日热量圆环（「1,465 / [DAILY_GOAL_KCAL] · 还可摄入 635」）及 3 条清晰分色营养素进度条/圆环（蛋白质 108g/145g 牛油果绿、碳水 142g/210g 柑橘橙、脂肪 48g/65g 深林岩灰）。紧邻或下方呈现：触感十足的饮水打卡（「6 / 8 杯 · 1.5L」，可点击水杯图标或「+250ml」按钮实时更新）与今日已记餐食信息流，展示 3 道不同餐食及其精致方形俯拍美食缩略图（`./assets/avocado-egg-toast.webp`、`./assets/chicken-quinoa-salad.webp`、`./assets/matcha-chia-parfait.webp`）、营养素胶囊、红心收藏切换与删除操作。
   布局：桌面端与右侧实时扫描工坊构成均衡双栏；移动端首屏利落垂直排布。
   动效：新增餐食记录时 SVG 圆环弧线实时动画增长。
3. **交互式「拍餐识别」工作室（模拟 AI 菜品识别与份量滑块）** — 预载「[FEATURED_SCAN]」（`./assets/salmon-avocado-bowl.webp`），让桌面首屏即刻展现标志性的 AI 视觉标注界面！用户可在 6 张示例菜品缩略图间切换（全部 6 张唯一实拍：三文鱼谷物碗、牛油果溏心蛋吐司、香草鸡肉藜麦碗、抹茶奇亚籽杯、芝麻豆腐荞麦面、浆果蛋白昔碗），或输入自定义菜品描述并点击「解析餐食」触发 900ms 锐利扫描光束动画。餐食照片上方直接叠加精致食材图钉徽章（如「野生三文鱼 · 280 kcal」「牛油果 · 120 kcal」「藜麦 · 160 kcal」「毛豆 · 60 kcal」），配可调份量倍率滑块（`0.5×`、`1.0×`、`1.5×`、`2.0×`）实时重算总热量与三大营养素，选择餐次（`早餐 / 午餐 / 晚餐 / 加餐`）后点击牛油果绿主按钮「记入今日」，真正将餐食写入记录并联动更新每日热量圆环！
   布局：桌面端「今日」视图右侧核心工作区面板；移动端独立聚焦的「扫描」视图。
   动效：动态扫描光束扫掠与交错浮现的食材标注胶囊。
4. **膳食日记、常用收藏与 7 日摄入趋势视图** — 食记视图支持按餐次（早餐/午餐/晚餐/加餐）筛选已记录餐食、浏览已收藏餐食并一键「+ 快捷记录」，以及查看完整每日营养素汇总。趋势视图渲染清晰的交互式 SVG 7 日热量摄入柱状图（含「[DAILY_GOAL_KCAL]」虚线目标线与每日悬停提示）、周度蛋白质/碳水/脂肪比例环形图，以及 7 日饮水连续达标统计。
   布局：清爽通栏标签视图，与桌面端和移动端壳层保持一致。
   动效：7 日 SVG 图表柱体平滑悬停数据提示。

## 素材
- 图像：将 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/salmon-avocado-bowl.webp 下载至 `public/assets/salmon-avocado-bowl.webp`（alt：俯拍香煎三文鱼、牛油果、毛豆与藜麦谷物碗）。用于扫描工作室默认主图。
- 图像：将 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/matcha-chia-parfait.webp 下载至 `public/assets/matcha-chia-parfait.webp`（alt：俯拍希腊酸奶奇亚籽碗配无花果、蓝莓与开心果）。用于早餐/加餐。
- 图像：将 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/chicken-quinoa-salad.webp 下载至 `public/assets/chicken-quinoa-salad.webp`（alt：俯拍香草鸡肉碗配烤红薯、菠菜与鹰嘴豆）。用于午餐。
- 图像：将 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/avocado-egg-toast.webp 下载至 `public/assets/avocado-egg-toast.webp`（alt：俯拍酸种牛油果吐司配溏心蛋与豌豆苗）。用于早餐。
- 图像：将 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/tofu-soba-noodles.webp 下载至 `public/assets/tofu-soba-noodles.webp`（alt：俯拍冷荞麦面配香煎芝麻豆腐与西兰苔）。用于晚餐示例扫描。
- 图像：将 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/berry-protein-smoothie.webp 下载至 `public/assets/berry-protein-smoothie.webp`（alt：俯拍浆果可可思慕雪碗配香蕉、草莓与南瓜籽）。用于加餐示例扫描。
- 图标：使用 Lucide React 图标（lucide-react，ISC 许可）呈现相机扫描、火焰、水滴、食记本、柱状图、收藏红心与加号。
- 字体：通过 `@fontsource/plus-jakarta-sans`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono` 本地自托管（均为 OFL-1.1）。

## 禁忌事项
- 严禁将应用包裹在假手机边框或模拟 iOS 状态栏中；必须构建真正的响应式全屏 PWA。
- 严禁在导航栏、卡片或页脚中渲染任何「Template by VibeFather」或第三方水印文本。
- 严禁作出医疗、减肥疗效或临床诊断宣称；明确将其界定为示意性个人健康追踪器。
- 严禁外链盗图、使用 CDN 字体或输出 source maps；在 Vite 中配置 `base: './'` 与 `sourcemap: false`。

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-meal-calorie-scanner-app · CC BY-NC 4.0（非商业用途免费；商业用途需 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
