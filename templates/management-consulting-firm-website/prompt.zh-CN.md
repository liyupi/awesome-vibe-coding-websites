> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 管理咨询公司网站

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
专为管理咨询公司 [FIRM] 打造的单页官网，扎根于 [CITY]，核心专长为 [SPECIALTY]，累计交付 [ENGAGEMENTS]+ 个咨询项目（示例）。网站必须呈现资深合伙人亲口对话般的质感：五大业务领域、六篇深度洞察文章、三个带示例量化结果的匿名化案例、四张合伙人肖像（AI 生成的虚构人物）、一条实绩信任条，以及纯前端确认的咨询合作意向表单。单页结构 `index.html`，通过锚点串联各区块（`#practices`、`#insights`、`#cases`、`#people`、`#contact`）。全部交互在浏览器本地完成，不向任何后端提交数据。

- 目标受众：年营收 1000 万至 2 亿美元企业的 CEO 与 COO，他们需要真正资深的外脑支持，却对大型咨询机构的形式主义敬而远之。他们会快速扫视思考深度：犀利的文章观点、带数字的匿名实战案例、言谈宛如一线操盘手的合伙人。
- 核心目标：开启一次高质量的项目洽谈。访客在十秒内便能看清核心专长；两分钟内读完一篇洞察与一则案例，并打开合作咨询表单。
- 语调风格：合伙人直述口吻：短促笃定的陈述句、直面真实取舍、偶有克制的冷幽默。绝不使用「协同效应（synergies）」之类的空洞套话。每一个数据均附带示例标注。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/spectral (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境搭建：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅设一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：配置 `base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部色彩以短横线命名加入 `theme.extend.colors`（`offwhite`、`mistpaper`、`inknavy`、`steel`、`steel-mist`、`slate`、`rule`、`brassline`），并设置 `fontFamily`：`display: ['Spectral', 'Georgia', 'serif']`，`sans: ['Inter Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `2px`，并扩展 `maxWidth: { container: '1200px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/spectral/500.css'`、`'@fontsource/spectral/600.css'` 与 `'@fontsource-variable/inter'`；从入口文件导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型定义的全部文案、业务领域、洞察文章、案例、合伙人、统计数据与图片路径）、`src/lib/brand.ts`（`firmSlug` 为 `[FIRM]` 转小写并将连续非字母数字字符替换为 `'-'`，`emailDomain` 为去除连字符后的 `firmSlug + '.com'`）、`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写，键名以 `firmSlug + ':'` 为前缀）。
  - 状态管理：`src/store/engagement.ts` 为轻量外部状态仓库（`useSyncExternalStore`），保存 `{ area, company, name, email, note, sent }` 并持久化至 `localStorage` 键 `firmSlug + ':engagement'`。
  - `src/components/` 中的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`SectionRule.tsx`（极细分割线 + 小型大写区块标签）、`Footer.tsx`；`Hero.tsx`、`Practices.tsx`（带编号的 `PracticeCard.tsx`）、`Insights.tsx`（`PostCard.tsx`）、`Cases.tsx`（`CaseCard.tsx` 与 `MetricRow.tsx`）、`People.tsx`（`PartnerCard.tsx`）、`TrustStrip.tsx`、`EngagementForm.tsx`（`AreaSelect.tsx`、`Confirmed.tsx`）。由 `src/pages/Home.tsx` 组合拼装。
  - 首次构建前，使用 `curl -L -o` 按「素材」中给出的精确文件名将每张图片下载至 `public/images/`。构建过程本身不发起任何网络请求。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html`：设置 `lang="zh-CN"`、`<meta name="theme-color" content="#FBFAF6">`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、`<title>[FIRM] — [CITY][SPECIALTY]管理咨询</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 内仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与六张图片，总大小控制在 8 MB 以内。

## 变量
- [FIRM] — 机构名称（默认：「枢衡咨询」）。虚构的咨询机构名称，用于文字标志、页面标题、页脚、联系邮箱（`partners@` + 去除连字符的 `firmSlug` + `.com`）以及 `localStorage` 键名前缀。严禁使用真实咨询公司名称。
- [CITY] — 所在城市（默认：「马萨诸塞州波士顿」）。机构所在地，用于页面标题、首屏标语与页脚，可使用真实城市名。
- [SPECIALTY] — 核心专长（默认：「战略与定价」）。简短凝练的业务核心词，驱动页面标题、首张业务卡片权重与一则代表案例。
- [ENGAGEMENTS] — 项目交付数（默认：「140」）。示例项目数量（纯数字），在信任条中展示一次并标注「（示例）」，建议取值 60–300。
- [CREDIT] — 在页脚保留一枚小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/management-consulting-firm-website（默认：yes；删除此行即可移除）。

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请按相同长度、语调与结构重写每一句标题、段落、标签与配图描述。布局、色彩、字体与动效严格按规范保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中，并按区块键值组织，便于日后无需修改组件即可替换内容。

## 设计规范
### 色彩
- 素纸白 `#FBFAF6` — 全页底层画布背景。
- 雾纸灰 `#F1EFE8` — 交替区块背景（深度洞察、合伙人团队）与悬停填充。
- 墨海军蓝 `#1C2B36` — 主副标题与正文墨色、页脚背景与首屏遮罩。
- 钢青蓝 `#3E6680` — 主色：强调元素、主按钮、选中状态、量化指标数字与焦点外环。
- 浅钢雾 `#E4EBF0` — 选中态领域胶囊与卡片浅色铺底。
- 石板灰 `#5F6E78` — 次要文字、图注与区块标签。
- 细线灰 `#DDD9CF` — 1px 极细分割线、卡片边框与输入框边框。
- 黄铜细线 `#A98A54` — 克制的第二点缀色：业务编号、案例刻度线与小型大写装饰细节。

### 排版
- 展示字体：H1、H2、业务标题、案例名称、合伙人姓名、文字标志 — Spectral 衬线体，凌厉如董事会备忘录：Spectral (OFL)，字重 500/600
- 正文与界面字体：正文、标签、按钮、表单、图注；所有指标采用等宽数字（tabular numerals）：Inter (OFL)，字重 400/600/700

### 布局与动效
- 间距：以 `8px` 为基准单位。容器最大宽度 `1200px` 居中，左右内边距桌面端 `48px`、平板端 `32px`、`640px` 以下 `20px`。12 列网格，列间距 `24px`。区块垂直内边距桌面端 `112px`、`1024px` 以下 `84px`、`640px` 以下 `64px`——宛如纸质备忘录的克制留白。字号体系：H1 `clamp(44px, 6.4vw, 84px)` Spectral 500、行高 `1.04`；H2 `clamp(30px, 4vw, 50px)` Spectral 500；业务标题 `22px` Spectral 600；量化指标数字 Spectral 600 `40px` 钢青蓝等宽数字；导语 Inter 400 `17.5px / 1.65`（90% 墨海军蓝）；正文 `15.5px / 1.7`（`max-width 64ch`）；区块标签 Inter 700 `11px` 大写、`0.22em` 字距、石板灰；图注 `13px` 石板灰。按钮：高度 `50px`，Inter 700 `14px`。主按钮：钢青蓝填充、素纸白文字。次按钮：`1px` 墨海军蓝描边。输入框：高度 `50px`、`1px` 细线灰边框、素纸白底色、聚焦时切换为钢青蓝边框。全站焦点环：钢青蓝 `2px` 轮廓外扩 `3px` 偏移。
- 圆角：卡片、按钮、输入框与摄影图统一 `2px`——呈现硬朗的备忘录折角；仅药丸徽章与业务领域选择胶囊使用 `999px`。
- 动效：缓动曲线：显现采用 `--ease-out` `cubic-bezier(0.22, 0.61, 0.36, 1)`；表单状态切换采用 `--ease-io` `cubic-bezier(0.65, 0, 0.35, 1)`。节奏精准从容，切合合伙人气质。
- 动效：显现：包裹在 `<Reveal>` 中的内容块初始为 `opacity: 0`、`translateY(12px)`，当进入视口 12% 时通过 Motion `whileInView`（`viewport once`）以 `700ms --ease-out` 落位；同级元素错峰 `70ms`。
- 动效：首屏：作战室摄影图微微压暗并稳定落位；H1 两行标题以 `130ms` 错峰上升 `16px`；核心专长词下方绘制出一道 `1px` 黄铜细线。
- 动效：业务卡片：黄铜编号 01–05 依次跳数显现一次；悬停时从左侧滑入一道 `2px` 钢青蓝边线。
- 动效：洞察网格：卡片以 `4px` 轻升显现；悬停时标题下方绘出细线，阅读时长跳变为黄铜细线色。
- 动效：案例区：指标数字在进入视野时向上计数一次（`600ms`）；「（示例数据）」注记始终保持静止不参与动画。
- 动效：合伙人区：悬停时人像轻放至 `1.03`，一句话履历交叉淡入。
- 动效：咨询表单：业务领域胶囊选中时由浅钢雾切换为钢青蓝填充；校验未通过提交时轻晃 `4px` 并显示行内错误提示；提交后以 `300ms --ease-io` 切换为确认态（`Confirmed`）——一枚手绘钢青蓝「RECEIVED（已收悉）」备忘录印章缩放落印，显示「感谢您，[NAME]。」与「一位合伙人将在两个工作日内回复——带着真问题，而不是一份模板 PPT。」
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时用 `260ms` 生长出 `1px currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` —— 关闭所有计数、绘制、缩放与错峰动画；全部元素静止就位；仅保留色彩与边框悬停反馈。在 `index.css` 中使用 CSS `@media` 并结合组件内 Motion 的 `useReducedMotion` 实现。
- 图像风格：风格统一的实拍风摄影：阴天自然窗光下的董事会会议室、深沉墨海军蓝基调、资深顾问的笃定神态。首屏展现合伙人作战室讨论场景（AI 生成的虚构人物围绕文件长桌深度研讨——无可读文字）；合伙人肖像为同一光影下的 AI 生成虚构顾问；另有一张细节特写展现带抽象批注标记的纸质文档（无可读字词）。全站无任何客户商标，画面中无可读文字。每张照片采用 `object-fit: cover` 并配合「素材」指定的 `object-position`，圆角 `2px`，无投影。图注使用 Inter `13px` 石板灰。纯代码绘制元素：favicon、业务编号、`RECEIVED` 印章、领域胶囊与指标行。图标仅限 `lucide-react`，描边宽度 `1.75`。

## 页面与区块
### 咨询事务所 (`index.html`)
1. **内容文件与文案规则（Content file and copy rules）** — 下方所有文案均按默认值编写（`[FIRM]` = 枢衡咨询、`[CITY]` = 马萨诸塞州波士顿、`[SPECIALTY]` = 战略与定价、`[ENGAGEMENTS]` = 140）。将每一句文案与数字集中写入 `src/content.ts` 并由此渲染。若任意变量值变化，请相应重写首屏、全部五项业务、六篇洞察标题与导语、三则案例与指标、四位合伙人、信任条与联系表单文案，使其贴合新机构且可信，同时保持相同的结构与数量。所有客户均按行业匿名化处理，每个指标须标注「（示例数据）」。五大业务：1「企业战略」——「该在何处发力、该果断舍弃什么——按周定夺，而非拖成季度」；2「定价体系」——「无人敢动的利润杠杆，我们用数据精准撬动」；3「运营提效」——「吞吐量、交付质量，以及阻碍二者的冗余会议」；4「组织设计」——「更少层级、更明权责、更体面的交接与退出」；5「商业尽调」——「穿透资料室表格，看清真实运营底色」。六篇洞察（标题 · 导语 · 阅读时长）：「无人执行的定价体检」·「大多数五千万美元规模企业从未做过的三周自检」· 7 分钟；「战略本质是一份拒绝清单」·「我们请每位客户动笔写下的一页备忘录」· 5 分钟；「你的组织架构其实就是一项定价决策」·「管理层级为何最终都会体现在毛利率上」· 6 分钟；「会议资产盘点」·「如何稳妥砍掉 30% 的例会而不丢进度」· 4 分钟；「走出电子表格的尽职调查」·「签字落笔之前，先去产线现场走一圈」· 8 分钟；「续约本身就是一款产品」·「把客户流失当成一份产品设计简报来解」· 6 分钟。三则匿名案例：「食品饮料行业，年营收 6000 万美元」·「高端商超品牌的定价架构重塑」—「两个季度毛利率提升 +4.2 个百分点（示例）」；「工业服务行业，400 名外勤技师」·「调度与派单路径重构」—「原班人马下响应耗时缩短 −18%（示例）」；「软件企业，C 轮阶段」·「并购后组织架构整合」—「6 周完成整合，核心骨干零流失（示例）」。四位合伙人：`p-elena.webp`「埃琳娜·巴斯克斯」·「管理合伙人 · 战略」·「前一线企业操盘手，对六十页空洞 PPT 过敏。」；`p-james.webp`「詹姆斯·奥卡福」·「合伙人 · 定价」·「能端着咖啡把计量经济学讲透的学者。」；`p-sunna.webp`「金善雅」·「合伙人 · 运营」·「深耕工厂车间与数据室，拒绝一切作秀。」；`p-diego.webp`「迭戈·马林」·「合伙人 · 尽调」·「读资产负债表像读建筑平面图一样直觉敏锐。」信任条：「[ENGAGEMENTS]+ 交付项目（示例）」；「6 位资深顾问，拒绝金字塔式派单」；「深耕领域：食品、工业、软件」；「平均项目周期：8 周」。
   布局：n/a
   动效：n/a
2. **顶栏导航（Header）** — 左侧为文字标志 `[FIRM]`（Spectral 600 `19px`），链接至 `./index.html`。右侧导航（Inter 600 `13px` 大写宽字距）：「业务领域」→ `#practices`、「深度洞察」→ `#insights`、「匿名案例」→ `#cases`、「核心团队」→ `#people`；最右为一枚紧凑的钢青蓝按钮「发起项目咨询」→ `#contact`。视口小于 `760px` 时仅保留文字标志 + 咨询按钮。
   布局：顶部吸顶（Sticky），高度 `70px`，95% 素纸白底配背景模糊，底部 `1px` 细线灰边框。
3. **首屏（Hero）** — 满屏 `warroom.webp`（`88svh`，最小高度 `600px`）覆以墨海军蓝渐变遮罩。眉标（70% 骨白）：「管理咨询 · [CITY]」。两行 H1 主标题：「资深洞察，」/「*八周为期，按时交付。*」导语（85% 骨白，`max-width 520px`）：「[FIRM] 由六位亲历一线运营的合伙人创立——专注 [SPECIALTY]，一口价透明收费、全程合伙人亲自主导、严守交付周期。」主按钮「发起项目咨询」→ `#contact`，照片叠加次按钮「阅读深度洞察」→ `#insights`。底部 70% 墨海军蓝信息带：「一口价收费，事前明确」·「合伙人亲自交付」·「[ENGAGEMENTS]+ 交付项目（示例）」。
   布局：照片 `object-position: 50% 45%`；墨海军蓝渐变遮罩 `0.55→0.2→0.9`；文案锚定于左下角距底 `112px` 处。
4. **业务领域（Practices）** — 区块 `id='practices'`。`SectionRule` 标示「业务领域」。五张带编号的编辑风卡片（黄铜色 01–05）：依次呈现上述五大业务标题与一句话阐释。下方一行克制注脚：「每一次合作均从为期两周的诊断起步——一口价收费，即便止步于此亦物有所值。」
   布局：素纸白背景。五张卡片排布于错落 12 列网格中（3 + 2 两行），雾纸灰底色配极细边框；编号采用黄铜细线色 Spectral `28px`。
5. **深度洞察（Insights）** — 区块 `id='insights'`。`SectionRule` 标示「深度洞察」。3×2 网格陈列六张 `PostCard`：文章标题（Spectral 600 `19px`）、导语（`15px` 石板灰）、阅读时长标注；悬停时标题下方绘出细线。底部文字链接「全部文章皆在此处——这座观点档案库，就是我们的提案书」（占位锚点 `'#'`）。
   布局：雾纸灰背景；桌面端 3 列间距 `20px`（`900px` 以下 2 列，`640px` 以下 1 列）；卡片采用素纸白底配细线灰边框。
6. **匿名案例（Cases）** — 区块 `id='cases'`。`SectionRule` 标示「匿名案例」。三张 `CaseCard`：行业行（小型大写石板灰）、项目标题（Spectral `22px`）、一行带计数动效的 `MetricRow` 示例结果（Spectral `40px` 钢青蓝等宽数字）及「（示例数据）」注记。底部收束行：「签署保密协议后可提供客户推荐查证——以上数据为匿名综合示例。」
   布局：素纸白背景；三列布局间距 `24px`；指标行顶部配极细分割线。
7. **核心团队（People）** — 区块 `id='people'`。`SectionRule` 标示「核心团队」。四张 `PartnerCard`：4:3 肖像图（悬停轻放 `1.03`）、姓名、小型大写职位头衔、悬停时交叉淡入的一句话个人注脚。下方说明：「签下项目的人，就是亲自交付项目的人。没有金字塔外包，没有临场换人。」
   布局：雾纸灰背景；四列布局间距 `24px`；人像加细线灰描边与 `2px` 圆角。
8. **信任条、联系表单与页脚（Trust, contact and footer）** — 素纸白底上的 `TrustStrip`：极细线横向排列上述四项核心实绩，采用等宽数字并标注示例属性。区块 `id='contact'`。`SectionRule` 标示「联系我们」。卡片上的 `EngagementForm`：`AreaSelect`（五大业务领域单选/多选胶囊）、公司名称、姓名、邮箱、简述（placeholder：「请用两句话说明您正面对的核心难题？」）；主按钮「发起项目洽谈」，下方提示：「仅保存于当前浏览器——正式上线站点会直达合伙人收件箱，本演示不发送任何数据。」提交后切换为 `Confirmed` 确认态：展示 `RECEIVED` 备忘录印章、「感谢您，[NAME]。」、「一位合伙人将在两个工作日内回复——带着真问题，而不是一份模板 PPT。」、回显所选业务领域，并提供「修改内容」按钮（回填原表单），持久化存储于 `localStorage`。页脚（墨海军蓝底色，骨白文字）：文字标志、「[SPECIALTY]管理咨询 · [CITY]」、「`partners@` + `emailDomain`」、锚点链接；底部 10% 骨白细线下方一行：「© [FIRM]。本页案例数据均为匿名综合示例。」
   布局：信任条高 `56px`；表单最大宽度 `620px`；页脚三栏排布，底栏置于 10% 骨白细线之下。

## 素材
- 图片：本模板专用配图（可随模板自由再分发）。请使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/2b385578-4d36-42f5-8fd5-4156a1f36ca8/warroom.webp → `public/images/warroom.webp`（首屏；`object-position: 50% 45%`；alt：「围绕文件长桌深度研讨的合伙人团队，虚构咨询顾问」）；https://media.vibefather.ai/assets/2b385578-4d36-42f5-8fd5-4156a1f36ca8/p-elena.webp → `public/images/p-elena.webp`（合伙人埃琳娜；alt：「埃琳娜·巴斯克斯，虚构管理咨询顾问」）；https://media.vibefather.ai/assets/2b385578-4d36-42f5-8fd5-4156a1f36ca8/p-james.webp → `public/images/p-james.webp`（合伙人詹姆斯；alt：「詹姆斯·奥卡福，虚构管理咨询顾问」）；https://media.vibefather.ai/assets/2b385578-4d36-42f5-8fd5-4156a1f36ca8/p-sunna.webp → `public/images/p-sunna.webp`（合伙人金善雅；alt：「金善雅，虚构管理咨询顾问」）；https://media.vibefather.ai/assets/2b385578-4d36-42f5-8fd5-4156a1f36ca8/p-diego.webp → `public/images/p-diego.webp`（合伙人迭戈；alt：「迭戈·马林，虚构管理咨询顾问」）；https://media.vibefather.ai/assets/2b385578-4d36-42f5-8fd5-4156a1f36ca8/document-detail.webp → `public/images/document-detail.webp`（案例区侧边小图；alt：「带有抽象批注记号的纸质方案文档」）。共计六张图片。
- 图片：在项目根目录编写 `ASSETS.md`，以表格列出路径、来源 URL、作者与许可证——六张图片各占一行（来源 `'media.vibefather.ai, made for this template'`，作者 `'VibeFather'`，许可证 `'Distributed with the template'`），另列 `@fontsource/spectral`、`@fontsource-variable/inter`（OFL-1.1）与 `lucide-react`（ISC）。照片中的所有人物均为遵循肖像规范的 AI 生成虚构顾问；全站无任何客户商标或可读画面文字。
- 图标：仅克制使用 `lucide-react`：`ArrowUpRight`、`ArrowRight`、`Check`、`Plus`。描边宽度 `1.75`，尺寸 `16–24px`，颜色继承父级。业务编号、`RECEIVED` 印章、胶囊与 favicon 均为纯代码绘制 SVG。`public/favicon.svg`：`viewBox="0 0 32 32"`，`32x32` 方块填充 `#1C2B36`，内置黄铜细线色（`#A98A54`）标尺刻度图形（一条带两枚刻度的对角斜线）。不设其他图形 Logo：机构名称始终以排版字体呈现。
- 字体：按「环境搭建」说明安装 `@fontsource/spectral` 与 `@fontsource-variable/inter` 并在 `src/fonts.ts` 中导入，由 Vite 将 woff2 字体直接打包进 `dist/`。
- 图片：纯代码绘制元素包括业务编号、`RECEIVED` 印章、领域胶囊、指标刻度线与 favicon。除上述六张照片外不使用任何位图、插画或地图瓦片。

## 禁忌事项
- 严禁后端、表单真实提交或任何 API 请求：项目咨询意向仅保存在浏览器本地（`localStorage`）并明确告知用户。
- 单页内所有站内链接均为锚点（`./index.html#practices`、`#insights`、`#cases`、`#people`、`#contact`）以及页脚的 `mailto` 链接。
- 严禁出现真实咨询机构、客户名称或可追溯的真实项目成果：所有案例均按行业匿名化并标注「（示例数据）」；绝不使用任何客户 Logo 或文字标墙。
- 全部静态资源本地自托管：字体经由 Fontsource 打包，图标通过 npm 包或内联 SVG 引入，图片下载至 `public/images/`。严禁任何 CDN `<script>` 或 `<link>` 标签、严禁 Google Fonts、严禁第三方统计脚本。
- 生产构建规范：开启压缩、关闭 source maps、不得将 `src/` 复制到 `dist/`，单条命令 `npm run build` 完成，输出目录 `dist/` 控制在 8 MB 以内。
- 合伙人肖像均为 AI 生成虚构人物而非现实中的任何人；任何照片中均不得出现可读文字；文档批注须保持抽象线条。
- 全站不出现任何日历日期或年份；深度洞察仅标注阅读时长而不标发布日期；网站绝不显示当天日期。
- 除可选的页脚致谢链接外，站点内部绝不提及 VibeFather 或任何其他品牌；全部文案均为原创自然规范的简体中文。
- 完整遵循 `prefers-reduced-motion`：关闭所有计数、绘制、缩放与错峰动画；元素保持静止就位；保留色彩与边框悬停反馈。
- 页面必须在 1440x900 桌面端与 390x844 移动端下以零控制台报错稳定运行；领域胶囊与表单均须支持纯键盘操作并具备清晰焦点环。
- 保持合伙人直述语气：严禁占位假文、严禁空洞的「协同效应」话术；每一项指标与统计数字均集中存于 `src/content.ts` 并附带示例标注。

---
— Prompt by VibeFather · https://vibefather.ai/t/management-consulting-firm-website · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 授权） · 移除申请：https://vibefather.ai/takedown
