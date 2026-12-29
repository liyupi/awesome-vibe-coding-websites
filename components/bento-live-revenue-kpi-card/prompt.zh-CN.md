> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹极白摄影棚画布（#FFFFFF），在 Bento 指标卡四周留出充裕呼吸留白。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。

---

# Bento 实时营收 KPI 卡片

请严格按照以下规范构建该网站。将文中的 `[VARIABLES]` 替换为你自己的内容，其余设计、布局、动效与工程约束保持完全一致。

## 简介
这是一个面向 `[BRAND]` 的单页原子化 UI 组件工坊，整个视口聚焦于一枚旗舰级交互式 Bento 营收 KPI 指标卡片。画布首屏居中呈现一枚大比例金融遥测卡片，集成弹簧插值等宽滚动计数器、支持指针与触控滑动擦洗的平滑弯曲 SVG 迷你折线图、弹簧滑移 `7D` / `30D` / `1Y` 周期胶囊切换器、动态正负增幅徽章、三种可切换卡片材质（浅色、暗色、磨砂玻璃）、极简实时属性控制条、纯 Web Audio API 合成的微妙刻度音效，以及底部可折叠的 React / Tailwind CSS v4 / shadcn TSX 一键复制抽屉。

- 目标受众：需要一枚高触感、零重型图表库依赖、自带可擦洗曲线交互的营收指标卡片的产品工程师、SaaS 创始人与 UI 设计师，可直接复制落入 Tailwind v4 与 shadcn React 项目。
- 核心目标：在首屏即刻提供开箱可玩的单一组件展示舞台，让用户沿曲线滑动探查逐期数据、切换时间周期与卡片表面材质、模拟不同增长情景与实时脉冲进账，并一键复制零外部 CDN 的 TSX 代码。
- 气质与语气：锐利、理性、具触觉精度——瑞士金融数据清晰度与现代光学玻璃工艺的融合，零冗余废话。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), clsx (MIT), tailwind-merge (MIT), @fontsource-variable/outfit (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `@vitejs/plugin-react` 与 `@tailwindcss/vite`，设置 `base: './'` 与 `build: { sourcemap: false, minify: 'esbuild' }`，确保静态相对路径托管干净无误。
  - 在 `src/main.tsx` 中引入 `@fontsource-variable/outfit`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并在 `src/index.css` 中通过 Tailwind v4 `@theme` 映射 `--font-display`、`--font-sans` 与 `--font-mono`。
  - 将应用组织为清晰的模块化多文件工程，至少包含 16 个职责单一的源文件：`src/main.tsx`、`src/App.tsx`、`src/index.css`、`src/content.ts`、`src/types/kpi.ts`、`src/lib/cn.ts`、`src/lib/datasets.ts`、`src/lib/sparkline.ts`、`src/lib/sound.ts`、`src/lib/code-generator.ts`、`src/hooks/useAnimatedNumber.ts`、`src/hooks/useMorphingSeries.ts`、`src/hooks/useReducedMotion.ts`、`src/components/RollingCounter.tsx`、`src/components/InteractiveSparkline.tsx`、`src/components/BentoRevenueKpiCard.tsx`、`src/components/StudioHeader.tsx`、`src/components/ControlDock.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 将全部默认品牌文案、指标标题、增长情景定义与基线缩放倍率集中存放在 `src/content.ts` 中，修改变量即可同时驱动页面渲染卡片与可复制代码片段。
  - 在 `src/lib/sparkline.ts` 中采用纯 TypeScript 实现 Catmull-Rom 样条转 SVG 三次贝塞尔曲线数学计算与闭合面积渐变路径生成；将 `7D`、`30D` 与 `1Y` 三组序列统一规范为精确的 24 个采样点，从而在切换周期时经由 `requestAnimationFrame` 实现逐点丝滑形变。
  - 在 `src/lib/sound.ts` 中完全基于 Web Audio API 合成克制柔和的触觉微音效：光标跨过折线采样桶时发出随数值高低微微变频的细腻滴答声、切换 `7D` / `30D` / `1Y` 胶囊时给出清脆微弹声、实时营收脉冲跳动时附带极轻柔提示音。仅在用户首次手势后解锁 `AudioContext`，并提供常驻可见的静音开关。
  - 在 `src/lib/code-generator.ts` 中动态生成独立可运行的 React + Tailwind v4 + shadcn 风格 TSX、实时联动调用 JSX 与 CSS Token 代码，输出字符串中严禁包含任何外部 CDN URL。

## 变量
- [BRAND] — 极简顶栏中展示的工坊或产品名称（默认：「木髓账本」）。请使用虚构的 SaaS、数据分析、计费或创作者商业品牌名。
- [METRIC_LABEL] — 卡片左上角展示的核心营收 KPI 标题（默认：「净经常性收入」）。2 至 6 个简明金融指标词。
- [CURRENCY_SYMBOL] — 滚动计数器默认的货币符号前缀（默认：「¥」）。单个货币符号，如 `$`、`€`、`£` 或 `¥`。
- [BASE_AMOUNT] — 用于按比例推导全部时间周期的 30 天基准营收整数（默认：`148920`）。纯数字整数，不含逗号与货币符号。
- [ACCENT_HEX] — 正向增长折线与增幅高光的主强调色 HEX 值（默认：`#10B981`）。请选用视觉对比度鲜明的翠绿、钴蓝或靛蓝色。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/bento-live-revenue-kpi-card（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、标签与示例文案；版式、配色、字体与动效规范保持不变。
请将全部文案、路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可整体替换内容。

## 设计规范
### 色彩
- 黑曜石画布 `#090D16` — 具深邃板岩层次的暗色工坊背景与暗色黑曜石卡片底色
- 釉瓷卡片 `#FFFFFF` — 搭配纤细建筑描边的纯净浅色卡片表面
- 工坊雾灰 `#EEF2F8` — 叠加微细点阵纹理的浅色工坊画布背景
- 鲜明翠绿 `#10B981` — 正向增长折线描边、面积光晕、实时脉冲圆点与正向增幅徽章主色（`[ACCENT_HEX]`）
- 电光靛蓝 `#4F46E5` — 棱镜渐变背景辅助光晕与周期/工坊激活控件强调色
- 信号珊瑚红 `#F43F5E` — 下行收缩情景的折线描边与负向增幅徽章警示色
- 青色折射 `#06B6D4` — 透过磨砂玻璃卡片表面浮现的辅助极光渐变辉光
- 深岩墨 `#0F172A` — 浅色表面上的高对比度核心数字与标题主色

### 字体排印
- 核心指标计数器与标题：Outfit Variable (OFL)，字重 500/600/700
- 卡片标签与工坊控件：Inter Variable (OFL)，字重 400/500/600
- 等宽增幅、坐标读数与 TSX 代码：JetBrains Mono Variable (OFL)，字重 400/500/600

### 布局与动效
- 间距：均衡的单屏工坊构图——顶部 56px 精简导航栏，居中自适应 Bento 核心舞台（桌面端 `min-height: 460px`，移动端 `360px`），展示一枚宽 480px 的旗舰 KPI 卡片并留足四周呼吸空间；下方承接紧凑的双排悬浮控制坞，底部收敛为可折叠代码抽屉。
- 圆角：旗舰 Bento KPI 卡片采用 24px 外圆角并内嵌 1px 镜面高光环；分段周期胶囊与增幅徽章采用 `9999px` 全胶囊圆角；悬浮控制坞采用 16px 外圆角。
- 动效：弹簧阻尼等宽数字（`tabular-nums`）滚动计数器在时间周期、增长情景、实时脉冲跳动或光标擦洗目标变化时，于 420ms 内平滑插值滚动金额数字。
- 动效：24 点 SVG 迷你折线在 `7D`、`30D`、`1Y` 或增长情景切换时，经由 `requestAnimationFrame` 三次缓出（380ms）实现逐点丝滑形变。
- 动效：`7D` / `30D` / `1Y` 分段胶囊激活指示条通过实测宽度与位移动画（320ms `cubic-bezier(0.22, 1, 0.36, 1)`）水平弹簧滑移。
- 动效：鼠标悬停或触控沿折线拖动擦洗时，纤细垂直准星线与双环发光信标精准锁定至最近曲线采样点，全程零布局抖动。
- 动效：严格遵循 `prefers-reduced-motion: reduce`，在减弱动态模式下关闭实时脉冲光环并将过渡收敛为干脆的瞬时切换。
- 视觉与图像：100% 纯代码精密绘制——纯数学 Catmull-Rom 三次贝塞尔 SVG 折线图、多层垂直渐变面积填充、SVG 发光滤镜、点阵画布纹理、磨砂玻璃高光倒角环与 Lucide 图标，零外部位图。

## 页面与区块
### [BRAND] — Bento 实时营收 KPI 卡片工坊 (`index.html`)
1. **极简工坊顶栏** — 左侧组合：18x18 极简内联 SVG 几何账本标志（锚点使用 `href="#"`）、`[BRAND]` 品牌名、微细分隔线与「Bento 营收 KPI」标识。右侧组合：三段式画布背景切换器（`浅色`、`暗色`、`渐变`——默认选中 `渐变`，以鲜明的靛蓝/翠绿/青色流体光场衬托 Bento 卡片与磨砂玻璃质感）、Web Audio 音效开关（使用 `Volume2` / `VolumeX` 图标）以及 `</> TSX` 抽屉开关按钮。
   布局：全宽极简顶栏（最大宽度 1180px 居中，高度 56px，移动端水平内边距 20px / 桌面端 32px），采用紧凑胶囊排布，390px 移动端零横向溢出。
   动效：画布背景切换器内置平滑滑移指示胶囊，图标按钮按压提供利落缩放反馈。
2. **首屏原子 Bento KPI 核心舞台** — 首屏正中呈现唯一一枚大比例实时可交互的 `BentoRevenueKpiCard`（桌面端最大宽度 480px，390px 移动端满宽加 16px 两侧留白）。卡片内部包含四个精巧层级：（1）卡片顶栏——左侧显示 `[METRIC_LABEL]`，并在实时流开启时呈现柔和呼吸脉冲绿点；右侧嵌入弹簧滑移的 `7D` / `30D` / `1Y` 分段周期胶囊切换器（默认激活 `30D`）；（2）主指标读数区——大号 `tabular-nums` 等宽滚动货币计数器（例如 `¥148,920.00`，Outfit Variable 700，桌面端 42px / 移动端 34px，`.00` 小数后缀降低不透明度以突出主数），并排配有一枚利落的指向型增幅徽章（如 `+18.4%` 搭配 `TrendingUp` / `TrendingDown` 图标，在鲜明翠绿与信号珊瑚红之间平滑切换正负极性）。擦洗曲线时，内联副标题顺滑切为当前探查桶明细（如 `第 18 期 · +¥6,410 区间营收`——仅使用相对周期序号，绝不出现真实公历年份），移开指针后平滑回归总计；（3）支持悬停与触控擦洗的弯曲 SVG 折线图（高度 148px）——平滑 Catmull-Rom 贝塞尔曲线叠加垂直渐变面积填充、细虚线基线参考尺、交互式垂直准星细线、紧锁曲线采样点的双环发光信标圆点，以及安全限定在图表边界内的悬浮数据读数胶囊；（4）精简底部微指标条——根据当前序列与货币实时计算 3 项对齐统计（`峰值`、`期均`、`年化速率`）。卡片正下方设一行克制交互提示：「悬停或拖动曲线擦洗明细 · 切换 7D / 30D / 1Y 观察曲线形变」。
   布局：居中工坊舞台框（最大宽度 960px，`rounded-3xl` 容器叠加建筑点阵肌理与随背景同步的氛围径向光效），尺度经过精准把控，使完整 Bento KPI 卡片与材质切换胶囊在 1440×900 桌面端与 390×844 移动端均舒适落于首屏内。
   动效：切换周期与情景时逐点 RAF 曲线形变、弹簧滚动数字、鼠标准星与触控拖拽顺滑追踪，以及实时脉冲进账时的翠绿涟漪微闪。
3. **卡片材质切换与实时属性微调条** — 紧贴核心卡片下方的两排悬浮控制条。第一排「卡片表面材质胶囊」：3 枚触觉表面选择胶囊（`浅色`、`暗色`、`磨砂玻璃`——渐变背景下默认 `磨砂玻璃`，可任意组合验证浅色釉瓷、暗色黑曜石与光学磨砂玻璃在各背景下的对比度与通透度）。第二排「4 项极简实时属性控件」：（1）`增长情景` 分段开关（`强劲增长` / `稳健爬坡` / `短期回撤`），动态切换曲线走势、计数目标值与翠绿/珊瑚红正负极性；（2）`货币符号` 微型胶囊组（`$` / `€` / `£` / `¥`，初始化自 `[CURRENCY_SYMBOL]`）；（3）`实时数据流` 开关（`开` / `关`，默认开启——每 3.4 秒注入一笔细腻的真实感小额进账，驱动数字平滑滚动与脉冲光点闪烁）；（4）`曲线形态` 开关（`平滑曲线` Catmull-Rom 与 `锐利折线` 线性几何即时切换）。
   布局：居中悬浮磨砂控制坞（最大宽度 880px）。表面材质胶囊单行居中排布；4 项属性控件在桌面端呈均衡 4 列横条，在 390px 移动端转为整齐 2×2 网格，所有触控目标高度 >= 44px 且零横向溢出。
   动效：胶囊组配备弹簧滑移指示条，开关触发 Web Audio 清脆微响，卡片表面在 260ms 内完成材质过渡。
4. **底部可折叠代码与 shadcn TSX 抽屉** — 锚定于底部的精简代码栏，初始保持收起状态（展示 `</> React · Tailwind v4 · shadcn TSX`、当前表面主题/周期/情景状态胶囊、一键 `复制 TSX` 按钮及瞬时 `已复制` 确认反馈、`展开代码` 切换按钮）。展开后呈现带语法高亮的 3 标签代码面板：（1）`BentoRevenueKpiCard.tsx`（完整自包含 shadcn 兼容 React + Tailwind v4 组件，内置纯 SVG Catmull-Rom 路径算法与滚动数字 Hook）；（2）`Usage.tsx`（随当前材质、周期、货币、情景与曲线形态实时同步的调用 JSX 片段）；（3）`tokens.css`（CSS 自定义变量与等宽数字排版样式）。下方附单行极简注脚（`[BRAND] · 精密数据遥测组件工坊`，若加链接仅用 `href="#"`，绝不出现公历年份）。
   布局：居中容器（最大宽度 960px，底部留白 28px），使用平滑 CSS `grid-rows` 折叠展开。等宽代码视口（`JetBrains Mono Variable`，最大高度 380px）将横向滚动严格约束在 `<pre>` 容器内部，确保 390px 移动端稳固不溢出。
   动效：300ms 抽屉平滑展开收起、标签下划线滑动过渡以及复制按钮的翠绿对勾形变。

## 素材
- font：通过 npm 包 `@fontsource-variable/outfit` (OFL-1.1)、`@fontsource-variable/inter` (OFL-1.1) 与 `@fontsource-variable/jetbrains-mono` (OFL-1.1) 自托管，在 `src/main.tsx` 中本地导入。严禁加载任何远程字体 CDN。
- icon：通过 `lucide-react` (ISC) 提供界面控制与数据趋势图标（`TrendingUp`、`TrendingDown`、`Sun`、`Moon`、`Sparkles`、`Volume2`、`VolumeX`、`Code2`、`Copy`、`Check`、`ChevronDown`、`Activity`、`SlidersHorizontal`）；自定义内联 SVG 绘制极简账本标志与完整可交互 Catmull-Rom 折线图。
- image：无需任何外部位图图片。全部曲线、发光数据信标、点阵工坊网格、磨砂玻璃倒角环与氛围极光渐变均由纯 SVG 与 CSS 绘制，并在 `ASSETS.md` 中登记所用开源包与自托管字体。

## 禁忌事项
- 严禁在 HTML、CSS、TypeScript、注释或可复制的 TSX/CSS 代码片段字符串中写入任何外部 CDN URL（例如 `cdn.jsdelivr.net`、`unpkg.com`、`cdnjs.cloudflare.com`、`fonts.googleapis.com` 或 `fonts.gstatic.com`）。
- 严禁在锚点元素上使用 `href="./"`；站内品牌或页脚链接统一使用 `href="#"`，所有交互控件使用原生 `<button>`。
- 严禁将页面膨胀为多卡片后台仪表盘、侧边栏壳子或营销落地页——首屏居中始终只保留唯一一枚旗舰交互 Bento KPI 卡片。
- 严禁安装重型外部图表库（如 Chart.js、Recharts、ECharts 或 ApexCharts）或携带外部音频文件；可擦洗 Catmull-Rom SVG 折线图与 Web Audio 微音效必须采用纯 TypeScript 实现。
- 严禁出现真实公历年份或具体日历日期（仅使用相对周期标签如 第 1–7 天、第 1–30 期、第 1–12 月）、真实金融科技品牌名，或在演示界面中硬编码 VibeFather 字样。
- 严禁在 `dist/` 中输出 source maps、后端接口、外部 API 请求或控制台报错/警告；确保在 1440×900 桌面端与 390×844 移动端均具备零溢出的高精响应体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bento-live-revenue-kpi-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
