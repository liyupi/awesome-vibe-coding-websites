> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 金融科技应用落地页

请完全按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一个用于发布 [APP] 的单页落地页——这是一款集消费与储蓄于一体的移动账户应用，配备 [CARD_NAME] 实体/虚拟借记卡与 [RATE] 储蓄年化利率（示例数值）。首屏内置纯 CSS 绘制的手机模型并循环演示界面；向下滚动会同步切换手机屏幕；卡片展示、储蓄目标圆环与安全层级模块全部由代码绘制。仅包含单页 `index.html`，所有交互均在浏览器本地运行，不向任何服务器提交数据。

- 目标受众：曾因一笔莫名其妙的手续费而毅然换银行的用户——他们希望在第一屏就能看到清晰直白的利率、用卡条款与安全机制说明。
- 核心目标：促进候补名单登记与应用商店点击。访客在十秒内即可看到手机演示、利率与主按钮；两分钟内即可完整浏览储蓄目标进度环与卡片揭晓动效。
- 语气风格：坦诚聊钱：精准数字、短句直述、拒绝浮夸吹嘘，只在恰当处放一句关于电子表格的冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目，仅保留一个真实 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不得将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 集成 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以短横线命名键名注册「设计规范」下的全部色彩（`ink`、`panel`、`glass`、`line`、`bone`、`mist`、`mint`、`mint-deep`、`mint-mist`、`gold`、`slateink`、`good`），`fontFamily` 设为 `display: ['Space Grotesk Variable', 'system-ui', 'sans-serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `14px`，并添加 `maxWidth: { container: '1200px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/space-grotesk'` 与 `'@fontsource-variable/inter'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带类型的全部文案、特性、储蓄目标、FAQ 行、利率与条款）、`src/lib/brand.ts`（`appSlug` 为将 [APP] 转小写并把连续非字母数字字符替换为 `'-'`，`emailDomain` 为去除连字符后的 `appSlug + '.com'`，`cardLabel` 来自 [CARD_NAME]）、`src/lib/storage.ts`（用 `try/catch` 封装的安全 `localStorage` 读写，键名为 `appSlug + ':waitlist'`）、`src/lib/format.ts`（`money(n)` 采用千分位分组且不显示小数分）。
  - 状态管理：`src/store/waitlist.ts` 为轻量外部状态库（`useSyncExternalStore`），保存 `{ email, saved }` 并持久化到 `localStorage`。
  - `src/components/` 下的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`；`Hero.tsx`（内含 `PhoneMock.tsx` 及 `ScreenBalance.tsx`、`ScreenGoals.tsx`、`ScreenCard.tsx`）、`FeatureRail.tsx`（`FeatureCard.tsx`）、`CardShowcase.tsx`（`BankCard.tsx`、`NumberMask.tsx`）、`GoalsSection.tsx`（`GoalRing.tsx`）、`RoundUp.tsx`、`Security.tsx`（`LayerStack.tsx`）、`Waitlist.tsx`、`Faq.tsx`（`FaqRow.tsx`）、`StoreButtons.tsx`。由 `src/pages/Home.tsx` 组合拼装。
  - `PhoneMock`：300×612px 的 `div`，`border-radius: 44px`，1px 细线边框，深墨底面叠加细腻的自上而下玻璃光泽（`linear-gradient`），内含刘海胶囊与底部指示条。屏幕填满机身并循环切换：余额 → 目标 → 卡片，每屏 3.2s，交叉淡入淡出 400ms。桌面端应用 `transform: rotateX(6deg) rotateY(-14deg)`（外层容器 `perspective: 1200px`），移动端平放展示。鼠标悬停或聚焦时暂停轮播，`prefers-reduced-motion` 下完全静止并固定在余额屏。
  - `ScreenBalance`：骨白色余额数字在首次可见时向上滚动计数（¥16,840.60，Inter 700 等宽数字），配薄荷绿增幅胶囊「本周 +¥435.40」、三条交易明细行（图标圆点、商户名、金额）以及本周消费柱状条。
  - `ScreenGoals`：两个 `GoalRing`（SVG 圆环，可见时驱动 `stroke-dashoffset` 动画）：「里斯本旅行 68%」与「应急备用金 41%」，外加一行零钱攒存提示「本周零钱攒存已入账 ¥98.20」。
  - `ScreenCard`：等比缩放在手机内的 `BankCard` 卡面，配后四位芯片标签及一对已冻结/已消费迷你进度条。
  - `BankCard`：340×214px 的 SVG/CSS 卡片：深墨底面叠加薄荷绿至透明的对角柔光渐变、抽象 EMV 风格金属芯片（圆角矩形绘制，无任何真实卡组织标志）、Space Grotesk 600 字体的 [CARD_NAME]，以及 `NumberMask`「•••• •••• •••• 4127」，悬停或聚焦时展开为完整虚构卡号（`aria-label` 保留掩码形式）。
  - `FeatureRail`：页面滚动经过该区块时，四项特性依次激活（`IntersectionObserver`）并驱动 `PhoneMock` 同步切换对应屏幕（余额 → 卡片 → 目标 → 零钱攒存）。移动端则将特性纵向堆叠为常规卡片，手机保持常规轮播。
  - 首次构建前无需下载任何图片——所有视觉元素均由代码绘制。按「素材」说明创建 `public/favicon.svg`。
  - `index.html`：`lang="zh-CN"`，`<meta name="theme-color" content="#0A1120">`，`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`，`<title>[APP] — 规矩好用的移动账户</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件与 `favicon.svg`，总体积控制在 5 MB 以内。

## 变量
- [APP] — 应用名称（默认："青蕨银行"）。虚构应用名称，简洁利落。用于字标、页面标题、页脚、联系邮箱（`hello@` + 去除连字符的 `appSlug` + `.com`）以及卡面。严禁使用真实银行或金融科技品牌。
- [RATE] — 储蓄利率（默认："4.6%"）。核心储蓄年化利率（APY）示例值。出现在首屏、目标区块与 FAQ 小字中，演示文案中附近须始终附带「（示例利率）」。
- [CARD_NAME] — 卡片名称（默认："青蕨卡"）。虚构借记卡名称，出现在卡面与卡片展示区块。全站不得出现真实卡组织。
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/fintech-app-landing-page（默认：是；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与视觉说明——保持同等篇幅、语气与结构。布局、色彩、字体与动效保持原规范不变。
将所有文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块键名组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 深海墨 `#0A1120` — 全局页面背景与卡面底色。
- 面板蓝 `#101A2E` — 卡片、区块面板与手机机身底色。
- 琉璃蓝 `#16233C` — 抬升面板、悬停填充、选中填充、玻璃光泽基底。
- 细线蓝 `#23324E` — 1px 分割细线、卡片边框、输入框边框、手机边框。
- 骨瓷白 `#EEF3F8` — 主文字、余额数字与标题色。
- 雾灰蓝 `#8FA0B8` — 次级文字、图注、眉标与交易商户名称。
- 薄荷绿 `#3DDC97` — 唯一鲜活强调色：利率标签、主按钮、圆环进度、聚焦光环、涨跌胶囊。
- 深薄荷 `#22B37A` — 主按钮的悬停与按压态。
- 薄荷雾 `#12332E` — 芯片底色、选中态背景与浅染色面板。
- 暖金 `#E5B54B` — 仅用于卡片金属芯片及卡面一处暖色细节。
- 岩墨深 `#08121C` — 薄荷绿或骨瓷白填充上的文字色。
- 确认绿 `#3DDC97` — 成功状态、候补登记勾选与验证圆点。

### 排版
- 展示字体：H1、H2、利率大数字、卡名、字标 —— Space Grotesk，科技感中透出温和质感：Space Grotesk (OFL)，字重 500/700
- 正文与界面：正文、交易记录、表单、图注；所有金额使用等宽数字（tabular numerals）：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：以 8px 为基础单位。容器最大宽度 1200px 并居中，侧边内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 104px、1024px 以下 76px、640px 以下 60px。字阶规范：H1 `clamp(40px, 5.4vw, 66px)` Space Grotesk 700、行高 1.05；H2 `clamp(26px, 3.5vw, 42px)` Space Grotesk 700；利率大数字 Space Grotesk 700 56px 且 `%` 占 `0.5em`；导语 Inter 400 17px / 1.65 骨瓷白 90% 透明度；正文 15.5px / 1.7；眉标 Inter 600 12px 大写、字距 0.16em 雾灰蓝；图注 13px 雾灰蓝。按钮：高 50px，Inter 600 14px；主按钮薄荷绿填充配岩墨深文字，次按钮 1px 细线蓝边框配骨瓷白文字。输入框：高 50px，琉璃蓝填充，1px 细线蓝边框，聚焦态薄荷绿边框 + 2px 外偏聚焦环。
- 圆角：卡片与面板 14px，按钮与输入框 10px，胶囊与芯片 999px，手机机身 44px。
- 动效：缓动曲线：`--ease-io` `cubic-bezier(0.65, 0, 0.35, 1)` 用于屏幕切换与圆环进度；`--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)` 用于入场显现，呈现顺滑的产品演示质感。
- 动效：显现：由 `<Reveal>` 包裹的区块从 `opacity: 0`、`translateY(16px)` 起步，进入视口 15% 时经 700ms `--ease-out` 落位（Motion `whileInView` 单次触发），同级元素交错 70ms。
- 动效：首屏：手机先平置入场并在 900ms 内旋转至 3D 倾斜姿态；H1 逐行上升显现；利率标签轻弹一次（`scale` 0.96→1）。
- 动效：手机轮播：如「初始化配置」所述每 3.2s 交叉淡入切换屏幕；该机制在减弱动效下直接回退为静止在余额屏。
- 动效：`FeatureRail`：随各特性激活，手机屏幕在 400ms 内交叉淡入切换对应画面，激活卡片上浮 2px 并点亮左侧 1px 薄荷绿竖条。
- 动效：余额计数：金额数字在首次可见时于 900ms 内平滑递增至目标值（等宽数字，无抖动）。
- 动效：`GoalRings`：可见时 `stroke-dashoffset` 在 900ms `--ease-io` 内绘制至对应百分比，百分比数字同步递增。
- 动效：`NumberMask`：悬停或聚焦时掩码圆点在 240ms 宽度缓动中展开为数字，数字展开前带 1px 轻模糊以营造揭晓感。
- 动效：候补名单提交：表单平滑交叉淡化为确认绿勾选提示行「已保存 — 本演示仅在当前浏览器中暂存你的邮箱。」
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时于 260ms 内绘制出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` — 手机冻结在余额屏，关闭数字递增（直接显示终值），圆环静态绘好，取消芯片弹跳；保留色彩与边框悬停反馈。结合 `index.css` 的 `@media` 与 Motion 的 `useReducedMotion` 实现。
- 图像与视觉：全站不使用任何照片——所有视觉均由代码绘制：手机模型及三套内置界面、带抽象芯片的 SVG 借记卡、储蓄目标圆环、零钱攒存小票、安全层叠栈以及站点图标。严禁真实卡组织图形（无 Visa/Mastercard/Amex 造型）、无平台商店官方徽章（应用商店按钮使用 lucide 图标通用绘制）、无人物。图标仅用 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 金融科技应用落地页 (`index.html`)
1. **内容文件与文案规范** — 下文所有文案均按默认值编写（[APP] = 青蕨银行，[RATE] = 4.6%，[CARD_NAME] = 青蕨卡）。将全部文案、特性、储蓄目标、交易记录、FAQ 行与条款统一放入 `src/content.ts` 并由此渲染。若任一变量变更，需相应重写 H1、特性说明、储蓄目标、交易记录与 FAQ，使之贴合新应用且真实可信，同时维持相同的结构与数量（4 项特性、2 个目标圆环、3 条交易记录、4 条 FAQ）。特性列表：「真正零月费」「费用就是零，小字条款也一样」；「[RATE] 储蓄年化（示例利率）」「自定义存钱目标，亲眼看着圆环一步步填满」；「无感零钱攒存」「每笔消费自动向上取整，差额悄悄存进指定目标」；「[CARD_NAME] 全球畅刷」「掏出手机轻点一下即可随时锁卡」。储蓄目标：「里斯本旅行」68% ¥9,520/¥14,000；「应急备用金」41% ¥14,350/¥35,000。交易记录：「街角鲜食集市」−¥295.20；「通勤地铁卡」−¥19.00；「月度薪资」+¥13,580.00。FAQ：「我的资金有存款保险吗？」「本页为模板演示——真实应用会在此处注明合作存管银行与保障额度。」；「办卡需要费用吗？」「演示答案：办卡免费、零月费、锁卡解冻同样免费。」；「储蓄利息何时发放？」「每月一号结息——[RATE] 为演示用示例利率。」；「不想用了可以销户吗？」「在应用内点两下即可关闭，不设挽留迷宫（本演示根本不存储你的真实账户）。」所有利率与费用数字均为虚构示例值，出现处须注明「示例」。
   布局：不适用
   动效：不适用
2. **顶部导航栏** — 左侧：字标「[APP]」（Space Grotesk 700 19px 骨瓷白）配一颗薄荷绿圆点；其下为「消费 + 储蓄」（10px 大写雾灰蓝）。右侧导航（Inter 500 14px）：「核心功能」→ `#features`、「借记卡」→ `#card`、「安全机制」→ `#security`，以及紧凑主按钮「加入候补」→ `#waitlist`。720px 以下仅保留字标与按钮。
   布局：顶部粘性定位，高 68px，深海墨 92% 不透明度配背景虚化，底部 1px 细线蓝边框。
3. **首屏** — 两列布局。左侧（6 列）：眉标「规矩好用的新银行」；H1「管钱，不再折腾。」；导语「[APP] 将日常消费与储蓄合二为一：零月费、自动蓄满的目标圆环，以及绝不玩噱头的 [RATE] 储蓄利率（示例）。」；行动行：主按钮「加入候补名单」→ `#waitlist`，旁置 `StoreButtons`；信任背书行（薄荷绿勾选）：「零月费」「一键锁卡」「境外可用（示例条款）」。右侧（5 列，偏移 1 列）：在柔和薄荷绿径向微光之上循环播放的 `PhoneMock`。
   布局：深海墨背景，顶部内边距 128px；手机在其列内居中。
4. **特性联动导轨** — 区块 `id="features"`。眉标「做好四件实在事」；H2「每一句承诺，对应一个界面。」左侧：四张 `FeatureCard`（来自内容清单）纵向堆叠；激活态卡片带左侧薄荷绿竖条与琉璃蓝底色。右侧：桌面端粘性定位的 `PhoneMock`，屏幕画面随当前激活特性自动切换。900px 以下隐藏手机模型，卡片独立展示并附微型行内界面提示。
   布局：面板蓝底色；两列布局：左侧 6 列放卡片，右侧 5 列放粘性手机（`top: 96px`）。
5. **卡片展示** — 区块 `id="card"`。左侧（5 列）：微呈 3D 倾角并带地面投影的 `BankCard`；下方图注「悬停查看卡号——这是演示卡片，数字纯属虚构。」右侧（6 列，偏移 1 列）：眉标「[CARD_NAME]」；H2「一张好卡，不玩虚头巴脑。」；三条配 lucide 图标的条款行：「零月费」「无最低余额门槛」；「随时冻结与解冻」「应用内一键操作，即时生效」；「境外无忧消费」「零跨境交易手续费（示例条款）」。
   布局：深海墨背景；卡片列居中；条款以细分割线分行排布。
6. **储蓄目标与零钱攒存** — 区块 `id="goals"`，面板蓝背景。眉标「自动化存钱」；H2「你会忍不住常看一眼的进度环。」左侧：两个并排的 `GoalRing`（68% / 41%），下方标明目标名与金额。右侧：`RoundUp` 面板——小票风格卡片（琉璃蓝底、细线蓝边框），展示三笔消费向上取整的过程（¥29.40 → ¥30.00 · ¥89.25 → ¥90.00 · ¥56.70 → ¥57.00），差额以薄荷绿高亮，底部汇总行「本周已为里斯本旅行攒入 ¥1.65」。
   布局：两列间距 24px（900px 以下纵向堆叠）；目标圆环直径 180px。
7. **安全机制** — 区块 `id="security"`。眉标「稳妥守护，明明白白」；H2「用大白话说清安全，不藏在免责小字里。」代码绘制的 `LayerStack`：三层叠放的玻璃面板，标注「设备核验」「即时锁卡」「实时提醒」，随滚动依次扇形展开（每层多偏移 12px，60ms 交错）。一旁列出四句直白说明：「资金存管于合作银行（本演示不具名真实机构）。」/「完整卡号只存于应用内，不印在实体卡面。」/「每次登录都会先向你的设备发送确认。」/「防范盗刷，一键锁卡比事后申诉更快。」图注：「虚构产品的示例安全说明。」
   布局：深海墨背景；左侧 5 列放层叠栈，右侧 6 列（偏移 1 列）放文字说明。
8. **候补名单** — 区块 `id="waitlist"`。宽幅琉璃蓝卡片配顶部 1px 薄荷绿亮边：眉标「加入候补名单」；H2「开放注册时，第一时间通知你。」；单行邮箱输入框 + 主按钮「预留名额」；小字说明「演示提示：不会发送任何数据，你的邮箱仅保留在当前浏览器。」提交后交叉淡化为确认绿勾选提示行。卡片下方放 `StoreButtons` 行并配注「也顺便假装上架了各大应用商店（不用再自己做记账表格了）。」
   布局：面板蓝背景；卡片最大宽度 640px 居中，内边距 40px。
9. **常见问题与页脚** — 四条 `FaqRow`（加号旋转为叉号）置于琉璃蓝行容器内。页脚：左侧字标 + `'hello@' + emailDomain`；右侧「© [APP]。示例产品、示例利率、一切皆为演示。」与指向 https://vibefather.ai 的「Built with a VibeFather template」链接。
   布局：FAQ 单列最大宽度 760px；页脚高 76px，顶部细线蓝边框。

## 素材
- 图像：无照片、无下载图片：所有视觉均由代码绘制（手机模型、三套屏幕、SVG 借记卡、圆环、小票、安全层叠栈、站点图标）。切勿拉取或热链任何外部图片。
- 图像：在项目根目录编写 `ASSETS.md`，列出所有代码绘制素材（手机模型、卡片、圆环、小票、层叠栈、站点图标——标注「代码原创绘制」）及 npm 包：`@fontsource-variable/space-grotesk` 与 `@fontsource-variable/inter` (OFL-1.1)、`lucide-react` (ISC)。
- 图标：仅使用 `lucide-react`：`ArrowRight`、`Check`、`Eye`、`EyeOff`、`Globe2`、`Lock`、`Smartphone`、`Snowflake`、`Zap`。描边宽度 1.75，尺寸 16–24px，颜色继承父级。`public/favicon.svg`：`viewBox="0 0 32 32"`，32×32 圆角方块填充 `#0A1120`，内含由两个圆角矩形构成的薄荷绿（`#3DDC97`）抽象「F」形几何印记。严禁使用任何真实品牌标志。
- 字体：按「初始化配置」安装 `@fontsource-variable/space-grotesk` 与 `@fontsource-variable/inter` 并在 `src/fonts.ts` 中导入，由 Vite 将 woff2 字体打包进 `dist/`。

## 禁忌事项
- 严禁后端、表单真实提交或 API 请求：候补名单仅在浏览器本地（`localStorage`）保存并明确告知；应用商店按钮为静默锚点并附诚实说明。
- 所有内部链接均指向具体文件名或页内锚点（`./index.html`、`#card`）——绝不指向裸目录；整站严格保持单页。
- 严禁出现真实银行、卡组织、金融科技品牌或其图形标志（无 Visa/Mastercard/Amex 造型，无 Apple/Google 官方商店徽章——按钮须通用绘制）；借记卡完全属于虚构品牌。
- 严禁将虚构利率、费率或保险额度当作真实承诺展示：每个数字均须为虚构示例并在附近注明「示例」；严禁出现真实监管机构名称（FDIC、FCA 等）——演示文案仅说明真实应用会写明合作银行。
- 严禁使用照片与人物图像；所有视觉元素均须由代码绘制。
- 全站完全自托管：字体经 Fontsource 打包，图标经 npm 包或内联 SVG 提供。严禁 CDN `<script>` 或 `<link>` 标签、严禁 Google Fonts、严禁统计脚本。
- 生产构建：代码压缩、无 sourcemap、不得将 `src/` 复制到 `dist/`，单条命令 `npm run build` 完成，输出目录 `dist/` 小于 5 MB。
- 全站不出现任何日期或年份；页面绝不显示当天日期。
- 除页脚署名链接外，站内文案不得提及 VibeFather；所有文案使用自然流畅的简体中文虚构编写。
- 严格遵循 `prefers-reduced-motion`：手机固定在首屏画面，关闭数字递增计数，圆环静态呈现，取消层叠扇形展开；保留色彩与边框悬停效果。
- 页面必须在 1440×900 桌面端与 390×844 移动端零控制台报错运行；卡号揭晓、候补表单、FAQ 与所有按钮均须支持纯键盘操作并带清晰聚焦光环。
- 保持坦诚聊钱的克制语气：杜绝「颠覆性」「革命性」等浮夸词汇，不谈加密货币；全部字符串集中存放在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/fintech-app-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
