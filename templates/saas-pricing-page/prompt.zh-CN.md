> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SaaS 定价页

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为按席位计费的 [PRODUCT] 工具 [BRAND] 构建一个单页定价页面。页面需在一屏之内全面回应采购方关于定价的全部疑问：月付/年付切换开关（年付立省 20%）、可实时联动各档总价的席位滑块（1–100，默认 [SEAT_DEFAULT]）、基于 $[BASE_PRICE] 基准价派生的三张套餐卡片（入门版 ×1、团队版 ×2 推荐、商业版 ×4）、信任承诺条、带吸顶表头的 16 行功能对比表、简洁的企业版联系区块以及六问常见问题解答。全站单一页面：`index.html`，含各功能区块（首屏内嵌计算器，以及 `#compare`、`#enterprise`、`#faq`）。全部计算在浏览器本地完成，不向外部提交任何数据。

- 受众：28–50 岁、在浏览器里同时打开三个标签页比价的运营负责人与团队经理。他们想在几秒内算出自己团队人数的真实单席与总价，反感中档套餐动辄藏在「联系销售」背后，也会认真翻看 FAQ 排查退订陷阱。
- 目标：促使访客选定合适档位进入免费试用。十秒内看清周期开关与推荐套餐，三十秒内算清自身席位规模对应的实付总价。
- 语调：直率且略带冷幽默，像一张真正尊重读者的定价页。数字实在，不写「为每支团队量身定制的灵活方案」这类空话，全页最多保留一处克制的冷笑话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅一个 HTML 文件：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不要将 `src/` 复制到 `dist/`。
  - 通过 PostCSS（`tailwindcss` + `postcss` + `autoprefixer`）配置 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的每个色彩以 kebab-case 键名写入 `theme.extend.colors`（`white`、`mist`、`fog`、`ink`、`slate-ink`、`hairline`、`indigo`、`indigo-deep`、`indigo-mist`、`good`），并将 `fontFamily` 设为 `display: ['Space Grotesk Variable', 'system-ui', 'sans-serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `12px`，并添加 `maxWidth: { container: '1120px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/space-grotesk'` 与 `'@fontsource-variable/inter'`；在入口文件中导入 `src/fonts.ts` 和 `src/index.css`。
  - 文件组织：`src/content.ts`（带类型定义的所有文案、数值、套餐档位、功能对比行、FAQ 问答与企业版条款）、`src/lib/brand.ts`（`brandSlug` 取 [BRAND] 小写并将每段非字母数字字符替换为 `'-'`，`emailDomain` 取去掉连字符的 `brandSlug + '.com'`，`salesMail` 为 `'sales@' + emailDomain`）、`src/lib/pricing.ts`（纯定价计算函数：`perSeat(tier, cycle) = BASE × tier.multiplier × (cycle === 'annual' ? 0.8 : 1)`，`tierTotal = perSeat × seats`；`money(n)` 格式化美元金额，仅在存在小数分时显示两位小数）。
  - 状态管理：`src/store/pricing.ts` 实现一个极简外部状态库（`useSyncExternalStore`），维护 `{ cycle: 'monthly' | 'annual', seats: number }` 以及 `setCycle` 和 `setSeats`；不做持久化——定价页不需要记住访客。
  - 组件目录 `src/components/`：`Header.tsx`、`Footer.tsx`、`Eyebrow.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`CycleToggle.tsx`（含「立省 20%」标签）、`SeatSlider.tsx`、`TierCard.tsx`（含数字递增 `PriceLine.tsx`）、`TrustStrip.tsx`、`CompareTable.tsx`（含 `StickyHead` 表头行与渲染勾选/破折号/数字的 `Cell.tsx`）、`Enterprise.tsx`、`Faq.tsx`、`CtaBand.tsx`、`AppPanel.tsx`（SVG 产品界面示意）。由 `src/pages/Home.tsx` 组合拼装。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html` 设置 `lang='en'`、`<meta name='theme-color' content='#FFFFFF'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>` 与 `<title>定价方案 — [BRAND]</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件与 `favicon.svg`。总大小控制在 5 MB 以内——全站几乎无位图。

## 变量
- [BRAND] — 产品名称（默认：「Slateline 排班线」）。虚构的 SaaS 产品名称。用于字标、页面标题、页脚、邮箱（`hello@` 与 `sales@` + 去除连字符的 `brandSlug` + `.com`）以及 SVG 应用界面示意。严禁使用真实产品名。
- [PRODUCT] — 产品功能定位（默认：「团队排班与工时追踪」）。简短的产品品类描述短语，驱动首屏主标题、套餐特性条目、对比表行名与 FAQ 回答。保持足够通用，使全部 16 行对比表均合理契合。
- [BASE_PRICE] — 基础月付单价（默认：「12」）。入门版每席位月付价格（纯数字）。团队版为 ×2，商业版为 ×4；年付在所有档位均享 8 折（省 20%）。页面全部价格均由此数值派生。
- [SEAT_DEFAULT] — 默认席位数（默认：「10」）。席位滑块的初始数值（纯数字，范围 1–100）。贴合产品典型采购规模；计算器从此默认值起步实时联动。
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/saas-pricing-page（默认：开启；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语调和结构改写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持不变。
将所有文案、图片路径和链接统一存放在一个内容文件中（例如 `src/content.ts`），并按区块组织键值，方便后续替换内容而无需修改组件。

## 设计规范
### 色彩
- 纯白 `#FFFFFF` — 页面底色、套餐卡片与表头背景。
- 浅雾灰 `#F5F6F8` — 交替区块底色（对比表、FAQ）、输入填充与标签底色。
- 淡雾 `#EBEDF1` — 滑块轨道、表格隔行底色与禁用态。
- 深墨 `#101319` — 大标题、正文、对比表特性名称与图标色。
- 板岩灰 `#565E6C` — 次级文案、说明文字、眉标与单席价格行。
- 细线灰 `#E1E4EA` — 1px 分隔线、卡片边框与表格网格线。
- 靛蓝 `#4F46E5` — 全站唯一强调色：主按钮、推荐套餐描边环、开关激活态、滑块进度条、勾选图标与焦点环。
- 深靛蓝 `#4338CA` — 主按钮悬停与按压态、开关深色激活态。
- 浅靛雾 `#EEF2FF` — 推荐套餐柔色底、选中单元格与「立省 20%」标签底色。
- 翠绿 `#0E9F6E` — 信任条勾选图标与企业版可用状态圆点。

### 字体排版
- 展示字体（H1、H2、H3、套餐名称、大号价格数字、字标）：Space Grotesk (OFL)，字重 500/700
- 正文与界面字体（正文、眉标、按钮、导航、表格单元格、FAQ 及全部金额数字，启用 `font-variant-numeric: tabular-nums`）：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：以 8px 为基础单位。容器最大宽度 1120px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px——工具型页面比品牌画册更紧凑利落。字阶：H1 `clamp(40px, 5.6vw, 72px)` Space Grotesk 700、行高 `1.02`、字距 `-0.02em`；H2 `clamp(28px, 3.6vw, 44px)` Space Grotesk 700、字距 `-0.01em`；H3 20px Space Grotesk 700；价格大数字 44px Space Grotesk 700 配 `tabular-nums`；导语 17px / 行高 1.65 Inter 400（85% 深墨）；正文 15.5px / 行高 1.7 Inter 400（最大宽度 `66ch`）；眉标 12px 大写 Inter 600、字距 `0.14em` 板岩灰；辅助说明 13px Inter 400 板岩灰。按钮：高 46px，左右内边距 22px，14px Inter 600；主按钮为靛蓝底纯白字，次按钮为 1px `Ink/20%` 边框配深墨字，小号按钮高 34px。输入框：不需要（除 `mailto` 外无表单）。全局统一焦点环：2px 靛蓝轮廓配 3px 偏移。
- 圆角：卡片、周期开关、滑块手柄、标签与 FAQ 行统一 12px。999px 仅用于胶囊（推荐徽章、立省标签）与开关轨道。
- 动效：缓动曲线：`--ease-out: cubic-bezier(0.22, 0.61, 0.36, 1)` 用于入场与数字切换；`--ease-io: cubic-bezier(0.65, 0, 0.35, 1)` 用于周期开关与手风琴。克制、产品级质感——短距离、快落位。
- 动效：入场：由 `<Reveal>` 包裹的区块从 `opacity: 0`、`translateY(12px)` 起步，在 15% 进入视口时以 500ms `--ease-out` 落位（Motion `whileInView`，`viewport` 仅触发一次）。相邻兄弟元素交错 60ms。
- 动效：周期开关：滑块拇指以 200ms `--ease-io` 滑动并伴随轻微 `scaleX` 压缩感；页面内所有价格数字在 400ms `--ease-io` 内平滑过渡至新值（`tabular-nums` 保持等宽不抖动）；「立省 20%」标签仅在年付模式下淡入。
- 动效：席位滑块：按住拖拽时手柄按 `1.0→1.1→1.0` 轻弹；已选进度条即时跟随；总价在松手或步进时以 200ms 过渡更新。推荐套餐的总价字号略大，数值变化时轻跳一次。
- 动效：套餐卡片：悬停时上浮 3px 并伴细线阴影；推荐套餐常驻上浮 6px，配 2px 靛蓝描边环与浅靛雾柔和底色。
- 动效：功能对比表：表头行吸顶于页眉下方（`top: 76px`），采用 `White/95%` 叠加背景虚化；向下滚动时推荐套餐整列带一抹浅靛雾底色带；勾选单元格滚入视口时描边绘制一次（60ms 交错，减弱动态效果下禁用）。
- 动效：FAQ 手风琴：高度由 0 过渡至 `auto`、不透明度 0 至 1，260ms `--ease-io`；加号图标旋转 45 度化作关闭叉号。
- 动效：页眉：全程吸顶，`White/90%` 叠加背景虚化与底部细线边框（不做首屏透明态——这是实用工具型页面）。
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时在 250ms 内从无到有绘出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce`：禁用数字滚动（直接瞬时替换）、开关挤压、勾选描边与交错延迟；保留颜色、边框与阴影的悬停变化。在 `index.css` 中编写 CSS `@media` 并在组件中配合 Motion 的 `useReducedMotion` 实现。
- 图像风格：完全不使用照片——所有视觉元素均由代码绘制。首屏的 `AppPanel` 是一幅精炼的 SVG 产品界面示意（周视图排班条、班次色块、右侧统计栏与指针圆点），以细线灰描边搭配靛蓝与浅雾灰填充，严格呈现抽象 UI 几何感。勾选、破折号、滑块、开关、徽章与站点图标均以 SVG/CSS 实现。图标仅限 `lucide-react`，描边宽度 2。

## 页面与区块
### 定价方案（`index.html`）
1. **内容文件与文案规范** — 下方所有文案均基于默认值编写（`[BRAND] = Slateline 排班线`、`[PRODUCT] = 团队排班与工时追踪`、`[BASE_PRICE] = 12`、`[SEAT_DEFAULT] = 10`）。将全部字符串、数值与列表集中在 `src/content.ts` 中并据此渲染。若任一变量值发生变更，请同步改写每一处主标题、套餐卖点、对比表行名、FAQ 问答与 `AppPanel` 标签，使其对新产品而言具体可信，同时保持相同的结构与数量（3 档套餐、16 行对比表、4 条企业版条款、6 组 FAQ）。各档单价均由 `[BASE_PRICE]` 派生：入门版 `$12/席位` 月付、团队版 `$24/席位` 月付（推荐）、商业版 `$48/席位` 月付；年付各享 8 折（`$9.60`、`$19.20`、`$38.40`，保留两位小数）。14 天免费试用无需绑卡；30 天退款保障；随时自助退订。全部数字均为虚构示例。
   布局：无
   动效：无
2. **页眉** — 左侧：字标「[BRAND]」（Space Grotesk 700 19px），后紧跟一颗 8px 靛蓝圆点，链接至 `./index.html`。居中导航（Inter 500 14px）：「套餐方案」→ `#plans`、「功能对比」→ `#compare`、「企业版」→ `#enterprise`、「常见问答」→ `#faq`。右侧：低调文字链接「登录」（`href='#'`）与小号主按钮「免费开始」（`href='#'`）。820px 以下仅展示字标与「免费开始」。
   布局：顶部吸顶，高 76px，`White/90%` 背景虚化，底部 1px 细线边框，与主容器对齐。
3. **首屏与定价计算器** — 眉标「定价方案」。H1：「按真实团队规模付费。」导语（最大宽度 560px）：「面向 [PRODUCT] 的按席位透明定价。拖动滑块、切换周期——页面上看到的每一笔数字，就是你实际支付的金额。」`CycleToggle`：「月付 | 年付」，切至年付时显现「立省 20%」胶囊标签。下方为 `SeatSlider`：标签「需要多少席位？」配 Space Grotesk 700 22px 实时人数，滑块范围 `1–100`、步长 `1`，两端刻度「1」与「100+」，并附说明行「超过 100 席位时，企业版通常更划算——详见下方。」桌面端右侧为 `AppPanel` SVG 产品示意，配图注「[BRAND] 周排班视图——定格在预算核对现场。」
   布局：纯白背景，顶部内边距 96px。桌面端双列：计算器占 6 列，`AppPanel` 占 5 列且偏移 1 列。周期开关与席位滑块共置于同一个浅雾灰面板内（16px 圆角、28px 内边距），让计算器在视觉上浑然一体。1024px 以下转为单列，面板通栏铺满。
4. **套餐卡片** — 区块 `id='plans'`。三张卡片：「入门版」— `$[BASE_PRICE]/席位` 月付（年付 `$9.60`）—「适合正在告别电子表格的小型团队。」特性列表：「无限排班表」「工时追踪」「30 天历史记录」「邮件技术支持」。次按钮「免费开始」。「团队版」（推荐档，顶部徽章「最受欢迎」）— `$24/席位` 月付（年付 `$19.20`）—「适合把日常运转建在排班表上的成长型团队。」特性列表：「包含入门版全部功能」「角色与权限管理」「请假与调休追踪」「日历与薪酬系统集成」「优先技术支持」。主按钮「免费开始」。「商业版」— `$48/席位` 月付（年付 `$38.40`）—「适合面临合规审计的大型运营团队。」特性列表：「包含团队版全部功能」「审批流与审计日志」「自定义字段与导出」「单点登录 SSO (SAML)」「专属客户成功经理」。次按钮「免费开始」。每张卡片 CTA 下方附一行实时总价说明：「= 10 席位合计 $240/月」（Inter 500 13px 板岩灰）。所有价格均实时响应周期开关与席位滑块。
   布局：延续纯白背景。三列网格，间距 24px；推荐卡片常驻上浮 6px，配 2px 靛蓝边框环与浅靛雾底色，「最受欢迎」胶囊钉在卡片顶部边缘。卡片结构：套餐名 18px Space Grotesk 700、一句话定位 14px、44px 价格大字 + `/席位` + 计费周期说明、5 条 14px 勾选卖点、通栏 CTA 与总价说明。900px 以下纵向堆叠。
5. **信任承诺条** — 单条浅雾灰通栏，三项带翠绿勾选图标的承诺：「14 天免费试用——无需绑卡」「随时自助退订，无需电话挽留」「30 天无忧退款，省去繁琐盘问」。居中排布，14px Inter 500。
   布局：通栏条带，上下内边距 28px，三项等宽、图标与文字间距 16px，移动端自动换行。
6. **功能对比表** — 区块 `id='compare'`。眉标「方案对比」，H2「整整十六行，绝无小字免责条款。」表格结构：吸顶表头行（首格留空，依次为入门版、团队版、商业版——各表头单元格实时显示当前单席价格）；16 行按四个精巧分组表头归类（「排班调度」「考勤与工时」「权限与管控」「服务支持」）：1「无限排班表」✓ ✓ ✓；2「自主换班」— ✓ ✓；3「开放班次认领池」— — ✓；4「工时追踪」✓ ✓ ✓；5「请假与休假制度」— ✓ ✓；6「GPS 定位打卡」— — ✓；7「角色与权限」— ✓ ✓；8「多级审批流」— — ✓；9「审计日志（保留 1 年）」— — ✓；10「自定义字段」— — ✓；11「数据导出（CSV、XLSX）」— ✓ ✓；12「日历与薪酬集成」— ✓ ✓；13「API 接口访问」— — ✓；14「单点登录 SSO (SAML)」— — ✓；15「邮件技术支持」✓ ✓ ✓；16「优先支持与成功经理」— 团队版填文字「优先」、商业版填文字「专属」。勾选符为靛蓝色，不支持项采用淡雾色标准破折号「—」。
   布局：浅雾灰背景区块，表格置于纯白 12px 圆角、1px 细线边框容器内；表头行吸顶于 `top: 76px`；移动端首列左侧粘滞固定并带 `White/95%` 柔和阴影边缘；数据行高 44px、细线分隔，分组表头高 36px、11px 大写 Inter 600 板岩灰；团队版整列叠加 `Indigo Mist/50%` 柔色背景带。640px 以下表格整体支持横向滚动（首列粘滞）。
7. **企业版区块** — 区块 `id='enterprise'`。深墨色面板（纯白文字，16px 圆角）：左侧含浅靛雾色眉标「企业版」、H2「超过 100 个席位，或有合规采购流程要走。」以及四条带翠绿圆点的条款：「第 101 席位起享阶梯批量价」「SSO、SCIM 与签署数据处理协议 DPA」「99.9% 可用性 SLA 及违约抵扣」「指定真人技术顾问对接，绝不排队转工单」。右侧：深色背景主按钮「联系销售」（纯白按钮、深墨文字，`mailto` 指向 `sales@ + emailDomain`），附注「我们会在一个工作日内回复——通常比你预约演示的时间还要快。」
   布局：纯白背景，面板与容器等宽对齐，内部上下内边距 56px，桌面端 7/4 偏移 1 列双栏布局，垂直居中。
8. **常见问答** — 区块 `id='faq'`。眉标「定价常见问答」，H2「大家最常问的六个问题。」六组手风琴问答：1）「什么算一个付费席位？」——「任何需要登录系统的人。仅查看排班表的管理者免费；我们更希望你邀请全员协同，而不是向旁观者收费。」2）「可以在计费周期中途升降套餐吗？」——「可以，升档降档皆可。我们按天精准折算差额，并自动计入下一期账单。」3）「中途新增席位怎么计费？」——「上面的滑块已经说明一切：新增席位从加入当天按天折算，不会从月初整月起算。」4）「有永久免费版吗？」——「提供包含全部功能的 14 天免费试用，期满后可转入门版。我们不做残缺的永久免费版，因为服务成本高于微型账户的收入。」5）「年付折扣是怎么算的？」——「按年付款直接立省 20%。产品功能分毫不差——省下来的只是我们免去每月对账开票的行政成本。」6）「如果我们中途想退订怎么办？」——「随时自助取消，立即生效，数据保留 90 天供随时导出。没有挽留话术，也没有“请致电客服商议”。」
   布局：浅雾灰背景，手风琴行置于纯白底 1px 细线边框卡片内，问题为 17px Space Grotesk 500，回答为 15.5px / 行高 1.7 Inter、最大宽度 `66ch`，右侧配加号图标。容器最大宽度 760px。
9. **底部转化带与页脚** — 转化带：纯白背景配顶部 1px 细线边框，H2「十四天全功能免费试用，无需绑定银行卡。」配主按钮「免费开始」（`href='#'`）与次按钮「联系销售」（`mailto` 指向 `sales@ + emailDomain`）。页脚：`Ink/95%` 深色背景，三列布局：字标 + 「[PRODUCT] — 让人一眼看懂的透明定价。」；「方案导航」锚点（套餐方案、功能对比、企业版、常见问答）；「写信联系」列出 `hello@ + emailDomain` 与 `sales@ + emailDomain`。底栏在 `White/10%` 细线之下显示：「© [BRAND]。所有价格均以美元计价。」以及可选 [CREDIT] 链接。
   布局：转化带上下内边距 72px 居中排布；页脚上下内边距 56px、三列排布，底栏位于 `White/10%` 细线下方。

## 素材
- 图标：仅使用 `lucide-react`：`Check`、`Minus`、`Plus`、`ArrowRight`、`Building2`、`ShieldCheck`、`Timer`、`RefreshCw`、`Users`、`CalendarDays`、`Lock`。描边宽度 2，尺寸 16–24px，颜色继承父级。手写 `public/favicon.svg`：`viewBox='0 0 32 32'`，一个 `32x32`、`rx='8'`、`#4F46E5` 填充的圆角矩形，内嵌白色日历条图形（带两个顶部卡口与三个白色圆点的圆角矩形）。不制作其他图形 Logo：产品名称始终以字体排版呈现。
- 图片：全部由代码绘制——不使用照片、图库或外部图片。首屏 `AppPanel` 界面示意（周视图条带、班次块、统计侧栏、指针圆点）为内联 SVG，采用细线灰描边与靛蓝/浅雾灰填充；表格勾选、破折号、开关、滑块、标签和站点图标均为 SVG/CSS。仍须编写 `ASSETS.md`，列出 `lucide-react` (ISC)、`@fontsource-variable/space-grotesk` 和 `@fontsource-variable/inter` (OFL-1.1)，并注明「无图像素材；所有视觉图形均由 SVG/CSS 绘制。」
- 字体：按项目配置安装 `@fontsource-variable/space-grotesk` 与 `@fontsource-variable/inter` 并在 `src/fonts.ts` 中导入。Vite 会将 woff2 字体文件一并打包至 `dist/`。

## 禁忌事项
- 无后端、无表单提交、无任何 API 请求：周期切换、席位滑块与总价联动均为 `src/lib/pricing.ts` 中的纯前端数学计算；按钮均为静态链接（试用为 `'#'`，销售为 `mailto`）。
- 全部资源自托管：字体经由 Fontsource，图标使用 npm 包或内联 SVG。严禁使用任何 CDN `<script>` 或 `<link>` 标签、Google Fonts 或统计分析。
- 生产构建须压缩混淆、不生成 source map、不将 `src/` 复制到 `dist/`，通过单一命令 `npm run build` 在 `dist/` 输出，总大小不超过 5 MB。
- 严禁出现真实产品、真实定价页或支付品牌标志（不得放银行卡 Logo 或 Stripe/PayPal 徽章）；所有套餐名、数字与功能条目均为原创虚构。
- 全站任何位置不得出现日期或年份；页面绝不显示当天日期。
- 除页脚可选署名链接外，站点内部绝不提及 VibeFather 或其他任何真实品牌；全部文案均为虚构原创内容。
- 全局尊重 `prefers-reduced-motion`：禁用数字滚动递增、开关挤压、交错勾选描边与位移动画；保留色彩、边框与阴影的悬停反馈。
- 页面必须在 1440x900 桌面端与 390x844 移动端下零控制台报错正常运行；滑块、开关与手风琴仅凭键盘即可完整操作（方向键可调节滑块），吸顶表头绝不与吸顶页眉重叠，且所有交互元素均具备清晰可见的焦点环。
- 文案保持具体实在：不用占位假文，不写「为每支团队量身定制的灵活方案」；全页所有金额数字均从 `src/content.ts` 中的 `[BASE_PRICE]` 实时派生。

---
— Prompt by VibeFather · https://vibefather.ai/t/saas-pricing-page · CC BY-NC 4.0（非商业用途；商业用途需 VibeFather Pro 许可）· 申请移除：https://vibefather.ai/takedown
