> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 保洁服务预约页

请完全按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为服务于 [CITY] 的家庭保洁团队 [BRAND] 打造单页在线预约网站，基础单次上门价 $[BASE] 起，再按房间数透明计价。访客在一次顺畅的页面滚动内即可完成报价与预约：卧室与卫生间数量步进器、带周期折扣的频次胶囊、附加项目开关、标准清洁清单、带时段的 14 天日期选择器，以及收集姓名和地址并在客户端确认的预约汇总面板。全站为单页 `index.html`，含 `#calculator`、`#checklist`、`#book` 等区块。所有逻辑均在浏览器本地运行，不向任何服务器提交数据。

- 目标受众：28–55 岁忙碌的家庭与租客，习惯在手机上对比两家保洁服务。他们希望在二十秒内看到靠谱报价，用大白话了解服务包含哪些项目，并且无需打电话就能选好上门日期。
- 核心目标：促成预约。十秒内让访客看到价格承诺与报价计算器；一分钟内算出自己的实付总价并挑中心仪的上门时段。
- 语调风格：清爽、直白、带点轻快气泡感——擦亮的玻璃窗配利落大白话。具体列出服务内容，杜绝「匠心深洁美学」类空话，顺带开一个关于踢脚线的小玩笑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/poppins (OFL-1.1)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。项目根目录仅一个 HTML 页面：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下所有颜色以 kebab-case 键名添加到 `theme.extend.colors`（`white-page`、`mist`、`card`、`sky-ink`、`sky-deep`、`sky-mist`、`slate`、`citrus`、`citrus-deep`、`good`、`rule`），并设置 `fontFamily`：`display: ['Poppins', 'system-ui', 'sans-serif']`、`sans: ['Plus Jakarta Sans Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `16px`，并新增 `maxWidth: { container: '1140px' }`。
  - 在 `src/fonts.ts` 中引入 `'@fontsource/poppins/500.css'`、`'@fontsource/poppins/700.css'` 与 `'@fontsource-variable/plus-jakarta-sans'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带类型定义的全部文案、单价、附加项、清洁清单项、时段、评价及图片路径）、`src/lib/brand.ts`（`brandSlug` 为 `[BRAND]` 转小写并将连续非字母数字替换为 `'-'`，`emailDomain` 为去连字符的 `brandSlug + '.com'`，`phoneDigits` 用于 `tel:` 链接）、`src/lib/storage.ts`（带 `try/catch` 保护的 `localStorage` 读写封装，键名前缀为 `brandSlug + ':'`）、`src/lib/quote.ts`（纯计价函数：`quote({bedrooms, bathrooms, frequency, addons[]})`——基础价 `$[BASE]` + 每间卧室 `$28` + 每间卫生间 `$19`，频次系数：单次 `1.0` / 两周一次 `0.85` / 每周一次 `0.75`，附加项按固定价计入；返回明细条目与总价）。
  - 状态管理：`src/store/booking.ts` 是一个轻量外部状态库（`useSyncExternalStore`），保存完整预约草稿 `{ bedrooms, bathrooms, frequency, addons[], date, window, name, address, note }` 及已预约标志 `booked`，持久化至 `localStorage` 的 `brandSlug + ':booking'` 键。预约汇总与确认页均从中读取。
  - `src/components/` 组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`；`Hero.tsx`（含代码绘制的 `SparkleBadge.tsx`）、`Calculator.tsx`（`Stepper.tsx`、`FrequencyPills.tsx`、`AddonToggle.tsx`、`QuoteLine.tsx`）、`Checklist.tsx`、`DatePicker.tsx`（`DayChips.tsx`、`WindowChips.tsx`）、`SummaryPanel.tsx`（`BookingForm.tsx`、`Confirmed.tsx`）、`TrustStrip.tsx`、`Reviews.tsx`。由 `src/pages/Home.tsx` 组合呈现。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」下列出的每张图片下载至 `public/images/`。构建过程本身不发起任何网络拉取。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html` 设置 `lang="zh-CN"`、`<meta name="theme-color" content="#FBFDFF">`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、`<title>[BRAND] — [CITY]家庭保洁，20 秒透明报价</title>`。
  - 按「素材」要求在项目根目录撰写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 以及四张照片，总体积控制在 8 MB 以内。

## 变量
- [BRAND] — 公司名称（默认值：「晴泡家洁」）。虚构保洁公司名，用于字标、标题、页脚、邮箱（`hello@` + 去连字符的 `brandSlug` + `.com`）及 `localStorage` 键名。绝不使用真实公司或连锁品牌。
- [CITY] — 服务城市（默认值：「成都」）。团队服务所在城市，用于首屏、用户评价所在社区及页脚。可使用真实城市名，街道名称需虚构。
- [BASE] — 基础单次价格（默认值：「89」）。纯数字基础价——报价计算在此基础上加收每间卧室 $28、每间卫生间 $19。页面上所有价格均由 `src/lib/quote.ts` 基于此数字推导。
- [FOCUS] — 清洁对象（默认值：「家庭住宅与公寓」）。简明具体的服务对象短语，驱动首屏文案、清洁清单语气与用户评价（例如「家庭住宅与公寓」「小型办公室与工作室」）。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/cleaning-service-booking-page 的小号「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中按区块组织，方便后续替换内容而无需改动组件代码。

## 设计规范
### 色彩
- 净白底色 `#FBFDFF` — 全站页面主背景色。
- 晨雾灰蓝 `#EFF4F8` — 交替区块背景（清洁清单、用户评价）、标签底色与悬停填充。
- 卡片纯白 `#FFFFFF` — 计算器面板、预约汇总卡、附加项卡片与确认面板。
- 天空墨蓝 `#1F5FA8` — 主色：标题强调色、主按钮、选中胶囊与焦点环。
- 深空蓝 `#174A85` — 主按钮悬停态与页脚背景色。
- 淡天蓝 `#E3EFFA` — 选中标签底色、步进器凹槽与汇总总价条。
- 石板灰 `#5A6B7A` — 次级文字、图注、眉标与未选中标签。
- 柑橘暖黄 `#F2A93B` — 唯一暖调强调色：实时报价数字、附加项价格、星芒装饰、省钱徽章与已预约印章。
- 深柑橘 `#D98F1F` — 柑橘色悬停态与折扣徽章文字。
- 清新绿 `#2E9E6B` — 清单对勾、信任保障条图标与预约成功对勾。
- 细线灰 `#DDE6EC` — 1px 细分隔线、卡片边框与输入框边框。

### 字体排版
- 展示字体：H1、H2、H3、区块标题、报价数字与字标：Poppins (OFL)，字重 500/700
- 正文与界面：正文、按钮、清单、表单字段、图注；所有价格启用等宽数字（tabular-nums）：Plus Jakarta Sans (OFL)，字重 400/600/700

### 布局与动效
- 间距：8px 基准单位。容器最大宽度 1140px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 `clamp(40px, 5.8vw, 72px)` Poppins 700、行高 1.06；H2 `clamp(28px, 3.8vw, 44px)` Poppins 700；H3 20px Poppins 500；实时总价 Poppins 700 40px 柑橘暖黄等宽数字；导语 Plus Jakarta 400 17px / 1.65；正文 15.5px / 1.7（最大行宽 64ch）；眉标 Plus Jakarta 700 12px 大写风格、字距 0.14em 石板灰；图注 13px 石板灰。按钮：高 50px，Plus Jakarta 700 14.5px；主按钮天空墨蓝底配纯白字，次按钮 1px 天空墨蓝描边配天空墨蓝字。输入框：高 50px，1px 细线灰边框、纯白底，聚焦切换天空墨蓝边框。全局焦点环：2px 天空墨蓝外框、偏移 3px。
- 圆角：卡片、计算器、按钮、输入框、附加项磁贴与汇总面板统一 16px。仅胶囊按钮、步进器按钮、徽章与星芒使用 999px 全圆角。
- 动效：缓动曲线：`--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)` 用于入场显现与价格跳变；`--ease-io cubic-bezier(0.65, 0, 0.35, 1)` 用于预约确认状态切换。干脆轻快。
- 动效：显现：包裹在 `<Reveal>` 中的模块初始 opacity 0、`translateY(12px)`，进入视口 15% 时以 600ms `--ease-out` 落定（Motion `whileInView`，仅触发一次）。同级元素错峰 70ms。
- 动效：价格行：每次报价变更在 400ms `--ease-io` 内滚动计数至新金额（`tabular-nums` 保持宽度稳定）；发生变动的明细行以淡天蓝背景闪亮 300ms 一次。
- 动效：步进器：每次增减数字轻弹 1.0→1.15→1.0（200ms）；`+/-` 按钮为 40px 圆形。
- 动效：频次胶囊：选中胶囊填充天空墨蓝，同时柑橘暖黄的「立省 15%」/「立省 25%」徽章缩放弹出（240ms）。
- 动效：附加项磁贴：切换选中时，一道柑橘色对勾以 240ms 宽度展开划过磁贴，价格明细行随之滑入。
- 动效：日期标签：选中填充淡天蓝并带天空墨蓝描边；不可约日期呈 40% 不透明度并加删除线；整条日期栏支持水平贴合滚动（scroll-snap）。
- 动效：清洁清单：滚动进入视口时，清新绿对勾沿路径描边绘制一次（`stroke-dashoffset`，40ms 错峰）。
- 动效：预约确认：面板以 280ms `--ease-io` 滑动切换；代码绘制的柑橘色「已预约」圆章带轻微回弹缩放盖下，四周小巧的四角星芒同时轻弹绽放一次。
- 动效：链接：`.link-draw` 在悬停及 `focus-visible` 时用 250ms 生长出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce`——取消滚动计数（即时显示数值）、取消描边、弹跳与扫过动画；保留颜色与边框悬停变化。在 `index.css` 中使用 CSS `@media` 并在组件中配合 Motion 的 `useReducedMotion`。
- 图像与视觉：明亮通透的实景风格摄影，四张均为本模板统一定制：日光满溢的房间、纯白与天蓝配色点缀柑橘暖意、清爽洁净的居家细节（不做脏乱前后对比拼接，只呈现焕然一新的空间）。绝不出现人物——仅展示房间、洗手台、叠好的毛巾与清洁工具篮。画面中无可读文字或商标。所有照片使用 `object-fit: cover` 与「素材」指定的 `object-position`，圆角 16px，无阴影；置于净白底色上的照片配 1px 细线灰描边。图注采用 Plus Jakarta Sans 13px 石板灰。纯代码绘制元素：星芒、预约印章、步进器符号、清单对勾与 favicon。图标仅使用 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 在线预约 (`index.html`)
1. **内容文件与文案规范** — 以下文案均按默认值编写（`[BRAND]` = 晴泡家洁，`[CITY]` = 成都，`[BASE]` = 89，`[FOCUS]` = 家庭住宅与公寓）。请将所有文案、费率与清单统一放入 `src/content.ts` 渲染。若变量值变化，请相应重写首屏、清单、附加项、评价与表单文案，使其贴合新团队且真实可信，同时保留结构与数量（2 个步进器；4 个附加项；8 条清单；3 个时间窗；3 条评价）。所有住户、保洁员与数据均为虚构。计价逻辑（`src/lib/quote.ts`）：基础价 `$[BASE]` + `$28`/卧室 + `$19`/卫生间；频次系数：单次 ×1.0、每两周 ×0.85、每周 ×0.75；附加项固定价：烤箱内部 $39、室内玻璃窗 $49、冰箱内部 $29、代洗衣物一筐 $19。每日服务时段：8–11 点、11–2 点、2–5 点。信任承诺：全员投保与信用背书；每次固定同两位保洁员上门；自带全套清洁用品（可备注低敏配方）；48 小时内不满意免费返工。
   布局：无
   动效：无
2. **顶部导航栏** — 左侧为字标：一枚代码绘制的柑橘色星芒图标 +「[BRAND]」（Poppins 700 19px），下方副行「[FOCUS]保洁 · [CITY]」（10px 大写风格石板灰），链接至 `./index.html`。右侧导航：「透明报价」→ `#calculator`、「服务清单」→ `#checklist`、「真实评价」→ `#reviews`，以及一个小号天空墨蓝按钮「预约保洁」→ `#book`。820px 以下仅显示字标 + 预约按钮。
   布局：吸顶定位，高 72px，92% 净白背景毛玻璃，底部 1px 细线灰边框。
3. **首屏** — 双栏布局。左侧：眉标「[CITY][FOCUS]保洁服务」；H1「明码实价。」/「*让家焕然一新。*」；导语（最大宽 500px）：「拨两下按钮，到手就是真实报价——基础价 $[BASE]，按房间透明叠加，定期保洁更划算。不用打电话，没有『稍后顾问联系您』，直接挑个上门日子就行。」主按钮「立即算价」→ `#calculator`，次按钮「查看服务清单」→ `#checklist`；信任短行（三枚清新绿对勾）：「全员投保与背调」「固定搭档每次上门」「自带全套清洁用品」。右侧：`kitchen-clean.webp`（4:3），角落别着一枚柑橘色星芒徽章「一尘不染，但不冰冷」。
   布局：净白背景，顶部内边距 112px；左侧 6 栏，右侧 5 栏并向右偏移 1 栏。
4. **报价计算器** — 区块 `id='calculator'`。眉标「20 秒透明估价」，H2「你的房间，自己算账。」单张纯白卡片分为两行：第一行——步进器：「卧室」（1–6，默认 2）与「卫生间」（1–4，默认 1）并排摆放，配 `−`/`+` 圆形按钮与 Poppins 700 28px 数量显示；频次胶囊：「单次」（无徽章）、「每两周」（立省 15% 徽章）、「每周一次」（立省 25% 徽章）。第二行——附加项开关磁贴（图标、名称、价格）：「烤箱深度清洁」$39（`Flame`）、「室内玻璃擦拭」$49（`AppWindow`）、「冰箱内部整理清洁」$29（`Refrigerator`）、「代洗叠衣一筐」$19（`Shirt`）。卡片底部固定 `QuoteLine` 报价条：「本次上门」明细行（基础价 + 房间费 + 附加项 − 周期折扣显示为「−15% 每两周定期」），以及醒目的实时总价「约 $131 / 次」（Poppins 700 40px 柑橘暖黄），附注「定期上门可享折上减；本模板采用示例费率」。
   布局：晨雾灰蓝背景。纯白面板最大宽 720px，内边距 24px，圆角 16px；步进器置于淡天蓝凹槽；附加项呈 2×2 磁贴网格（16px 圆角，右上角切换对勾）。
5. **标准清洁清单** — 区块 `id='checklist'`。眉标「每次上门均包含」，H2「大白话清洁清单。」双列排布八项服务，配清新绿对勾：「厨房：台面、水槽、灶台，还有冰箱顶上那层总被忘记的灰」「卫生间：彻底刷洗抛光，把你平时不敢直视的镜子擦亮」「地面：先吸尘再湿拖，角落绝不糊弄」「全屋除尘：层板、窗台，以及踢脚线（没错，连踢脚线也擦）」「整理铺床：用你提前备好的床品铺平收好」「清理垃圾：打包带走并套好新垃圾袋」「摆件复位：逐件拿起擦净底面再放回，绝不绕着擦」「贴心留言卡：若发现灯泡不亮、水龙头微漏或一只英勇的蜘蛛，都会留言告知」。右侧配图 `bathroom-clean.webp`（4:3），图注：「镜面终极考验：无水痕，无借口。」
   布局：净白背景。清单占 7 栏，配图占 4 栏并偏移 1 栏。900px 以下纵向堆叠。
6. **日期选择与预约** — 区块 `id='book'`。眉标「挑选日期」，H2「希望我们哪天来？」`DatePicker` 包含：`DayChips`——未来 14 天（星期 + 日号；周日呈 40% 禁用并附提示「团队休息日」；示例数据中已约满的某一天加删除线），下方为 `WindowChips` 时间窗「8–11 点 · 11–2 点 · 2–5 点」。右侧（移动端位于下方）为吸顶 `SummaryPanel`：读取状态库中的明细（房间数、频次与折扣、每项附加服务）、总价，以及表单字段——姓名、详细地址、门禁/停车备注（选填）、联系电话；主按钮「确认预约」，附说明「本演示仅在当前浏览器保存预约记录——正式站点会发短信确认。」提交后（需填妥姓名 + 地址 + 日期 + 时段）：切换至 `Confirmed` 状态——柑橘色「已预约」圆章携星芒缩放盖下，标题「[DAY] [WINDOW]，不见不散。」（Poppins 26px），回显预约明细，附语「什么都不用准备，什么都不用操心，交给我们。」及「修改我的预约」按钮（点击返回并保留预填内容）。状态持久化至 `localStorage`。
   布局：晨雾灰蓝背景。双栏布局：日期选择占 7 栏，汇总面板占 4 栏偏移 1 栏并吸顶 `top: 96px`。1024px 以下纵向堆叠且取消吸顶。
7. **信任保障条与用户评价** — `TrustStrip`（净白通栏，三项清新绿对勾）：「全员投保、背调与信用担保」「每次上门都是熟悉的同两位保洁员」「自带全套用品——可按需选用低敏无香配方」。区块 `id='reviews'`。眉标「来自真实家庭」，H2「三间厨房，三条真心话。」三张评价卡：1）「『报价滑块算出来是多少，最后就收多少。这年头，这简直比浪漫还稀缺。』」——「林婉清 · 浣花溪 · 每两周一次」。2）「『每次来的都是同两位师傅——连家里挑剔的小狗都不再冲门口抗议了。』」——「陈哲与周敏 · 桐梓林 · 每周一次」。3）「『我把这份清洁清单念给青春期孩子当成最后通牒，结果对房间和孩子都管用。』」——「宋明远 · 攀成钢 · 每月一次」。
   布局：净白背景；三张纯白卡片间距 24px，引文 16.5px / 1.7，署名 13px 石板灰，社区名用深柑橘高亮。
8. **页脚** — 深空蓝背景，纯白浅色调文字。三栏排布：1）星芒字标 +「[BRAND]」，副行「[FOCUS]保洁 · [CITY]」；2）「联系我们」：`hello@` + `emailDomain`、`(720) 555-0162`（`tel:` 链接）、「周一至周六 8:00–17:00」；3）「页面导航」：透明报价、服务清单、真实评价、预约保洁锚点。底行：「© [BRAND]。示例价格，真心洁净。」
   布局：纵向内边距 64px，三栏布局，底行位于 15% 纯白细线下方 32px。768px 以下纵向堆叠。

## 素材
- 图片：本设计专属定制照片（可随模板免费再分发）。请使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/b395798e-cc8c-452c-aaf0-d0a72f0f6179/kitchen-clean.webp → `public/images/kitchen-clean.webp`（首屏；`object-position: 50% 50%`；alt「明亮洁净的厨房，一尘不染的操作台与空净水槽」）；https://media.vibefather.ai/assets/b395798e-cc8c-452c-aaf0-d0a72f0f6179/bathroom-clean.webp → `public/images/bathroom-clean.webp`（清单配图；alt「光洁如新的洗手台与整齐折叠的白色毛巾」）；https://media.vibefather.ai/assets/b395798e-cc8c-452c-aaf0-d0a72f0f6179/living-fresh.webp → `public/images/living-fresh.webp`（评价或信任区配图；alt「整洁明亮的客厅，蓬松的抱枕与干净地板」）；https://media.vibefather.ai/assets/b395798e-cc8c-452c-aaf0-d0a72f0f6179/caddy-supplies.webp → `public/images/caddy-supplies.webp`（预约区配图；alt「窗边摆放整齐的清洁工具篮，内有喷瓶与叠好的擦拭布」）。共四个文件。
- 图片：在项目根目录撰写 `ASSETS.md`，以表格列出路径、来源 URL、作者与许可证——每张照片各占一行（来源 `'media.vibefather.ai, made for this template'`，作者 `'VibeFather'`，许可证 `'Distributed with the template'`），外加 `@fontsource/poppins`、`@fontsource-variable/plus-jakarta-sans`（OFL-1.1）与 `lucide-react`（ISC）。切勿用图库图片或包含人物、面孔、手部及可读商标的图片替换。
- 图标：仅使用 `lucide-react`：`Flame`、`AppWindow`、`Refrigerator`、`Shirt`、`Plus`、`Minus`、`Check`、`Sparkles`、`CalendarDays`、`Clock`、`MapPin`、`Phone`、`Mail`。描边宽度 1.75，尺寸 16–24px，颜色继承。星芒（四角星）、「已预约」圆章与 favicon 均为手绘 SVG。`public/favicon.svg`：`viewBox="0 0 32 32"`，一个 `rx="9"` 填充 `#1F5FA8` 的 32×32 圆角矩形，居中一枚纯白（`#FFFFFF`）四角星芒图形。不另设徽标：公司名始终以文字排版呈现。
- 字体：安装 `@fontsource/poppins` 与 `@fontsource-variable/plus-jakarta-sans`，按「项目配置」说明在 `src/fonts.ts` 中引入。Vite 会将 woff2 文件打包进 `dist/`。
- 图片：纯代码绘制：星芒、「已预约」圆章、步进器符号、清单对勾、日期卡片与 favicon。除四张照片外不使用其他位图；无插画；无地图瓦片。

## 禁忌事项
- 严禁后端、表单外发或任何 API 请求：报价逻辑为 `src/lib/quote.ts` 中的纯客户端计算；预约与确认仅保存在浏览器 `localStorage` 中，并在表单下方如实说明。
- 单页内所有跳转均为锚点链接（`./index.html#calculator`、`#checklist`、`#book`、`#reviews`）。
- 所有资源全部自托管：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，图片下载至 `public/images/`。严禁 CDN `<script>` 或 `<link>` 标签、Google Fonts 或统计脚本。
- 生产构建：压缩产物、无 source map、不将 `src/` 复制到 `dist/`、单条 `npm run build` 命令完成，`dist/` 体积控制在 8 MB 以内。
- 严禁使用真实保洁公司或连锁品牌；照片中严禁出现人物、面孔或手部；画面中不得有可读文字或商标；页面价格需明确标明为示例计价。
- 全站不出现具体年份或实时日期：日期选择器仅展示未来 14 天且不高亮「今天」，站点绝不显示当天真实日期。
- 除页脚可选的署名链接外，站内绝不提及 VibeFather 或任何其他真实品牌；所有文案均为原创自然简体中文。
- 遵循 `prefers-reduced-motion`：取消滚动计数、扫过、弹跳与描边绘制；保留颜色与边框悬停反馈。
- 页面必须在 1440×900 桌面端与 390×844 移动端零控制台报错正常运行；步进器、胶囊、磁贴、日期卡与表单均支持纯键盘操作且具备清晰焦点环；移动端汇总面板始终触手可及（位于日期选择器下方，不可隐藏）。
- 文案保持具体实在：严禁 lorem 占位符与「净享奢居」类虚浮措辞；所有单价、附加项与时间窗均集中存放在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/cleaning-service-booking-page · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 授权）· 移除请求：https://vibefather.ai/takedown
