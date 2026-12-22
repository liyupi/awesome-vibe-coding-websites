> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 幼儿园网站

请完全按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为位于 [CITY]、秉持「[FOCUS]」理念且坚持 [RATIO_NOTE] 的幼儿园 [SCHOOL] 打造单页官方网站。页面旨在让家长彻底安心：按年龄段划分的班型课程、一日生活时间轴、三位老师肖像（AI 生成虚构人物）、清晰透明的学费标准、坦诚实用的家长常见问题，以及纯客户端确认的探园预约表单。全站为单页 `index.html`，包含 `#programs`、`#day`、`#teachers`、`#tuition`、`#tour` 区块。全部逻辑在浏览器本地运行，不向外部提交数据。

- 目标受众：一周内要探访三家幼儿园、深夜十点还在手机上仔细功课的 2–5 岁幼童家长。他们最关心师生比、一日作息、学费是否透明，以及老师是否看起来愿意蹲下来平视孩子说话。
- 核心目标：促成探园预约。十秒内让家长看到办园承诺、和蔼的老师面孔与预约入口；两分钟内读完一日流程与透明学费。
- 语调风格：温暖亲切的幼师口吻：短句真诚、细节具体、对幼儿奇思妙想报以温柔幽默。若提及教育术语，必附通俗大白话解释。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/baloo-2 (OFL-1.1)、@fontsource-variable/nunito-sans (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化。项目根目录仅一个 HTML 文件：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部颜色以 kebab-case 键名添加到 `theme.extend.colors`（`warmwhite`、`milkyway`、`card`、`skydeep`、`skymist`、`ink`、`slate`、`crayon`、`crayon-deep`、`rule`、`good`），并配置 `fontFamily`：`display: ['Baloo 2', 'system-ui', 'sans-serif']`、`sans: ['Nunito Sans Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `16px`，并新增 `maxWidth: { container: '1120px' }`。
  - 在 `src/fonts.ts` 中引入 `'@fontsource/baloo-2/600.css'`、`'@fontsource/baloo-2/700.css'` 与 `'@fontsource-variable/nunito-sans'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带类型定义的全部文案、费率、时间表、课程班型、一日节点、FAQ 问答及图片路径）、`src/lib/brand.ts`（`schoolSlug` 为 `[SCHOOL]` 转小写并将连续非字母数字替换为 `'-'`，`emailDomain` 为去连字符的 `schoolSlug + '.com'`）、`src/lib/storage.ts`（带 `try/catch` 保护的 `localStorage` 读写封装，键名前缀 `schoolSlug + ':'`）。
  - 状态管理：`src/store/tour.ts` 是一个轻量外部存储（`useSyncExternalStore`），保存 `{ day, age, name, phone, sent }` 并持久化至 `localStorage` 的 `schoolSlug + ':tour'` 键。
  - `src/components/` 组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`；`Hero.tsx`、`Programs.tsx`（`ProgramCard.tsx`）、`DayTimeline.tsx`（`StopCard.tsx`）、`Teachers.tsx`（`TeacherCard.tsx`）、`Tuition.tsx`（`RateRow.tsx`）、`Faq.tsx`、`TourForm.tsx`（`DayChips.tsx`、`AgeSelect.tsx`、`Booked.tsx`）。由 `src/pages/Home.tsx` 组合。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」下列出的全部图片下载至 `public/images/`。构建过程本身不发起任何网络拉取。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html` 设置 `lang="zh-CN"`、`<meta name="theme-color" content="#FBF8F2">`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、`<title>[SCHOOL] — 位于 [CITY] 的幼儿园</title>`。
  - 按「素材」说明在项目根目录撰写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 及六张照片，总体积控制在 10 MB 以内。

## 变量
- [SCHOOL] — 园所名称（默认值：「蓝雀花园幼儿园」）。虚构园所名，用于字标、标题、页脚、邮箱（`hello@` + 去连字符的 `schoolSlug` + `.com`）及 `localStorage` 键名。绝不使用真实幼儿园名。
- [CITY] — 所在城市（默认值：「杭州」）。园所所在城市，用于标题、首屏、营业时间与页脚。可使用真实城市名，街道地址须虚构。
- [FOCUS] — 教育特色（默认值：「在真泥巴与游戏里长大的自然探索」）。具体温暖的育儿理念短语，驱动首屏文案、课程介绍与一条 FAQ。
- [RATIO_NOTE] — 师生比说明（默认值：「每班严格 1:8，托班 1:6」）。简短直观的师生配比说明，用于信任条与课程卡片。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/preschool-website 的小号「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中按区块组织，方便后续替换内容而无需改动组件代码。

## 设计规范
### 色彩
- 暖纸白 `#FBF8F2` — 全站页面主背景色。
- 奶雾米 `#F1EDE3` — 交替区块背景（班型课程、学费标准）、标签底色与悬停填充。
- 卡片纯白 `#FFFFFF` — 课程卡片、教师卡片、探园预约面板与已预约状态。
- 深晴蓝 `#3A6EA5` — 主色：标题强调色、主按钮、选中标签、时间轴圆点与焦点环。
- 浅云蓝 `#E3EDF7` — 选中标签底色、图标底槽与时间轴基线。
- 炭墨灰 `#2F3338` — 标题、正文与图标主色。
- 石板灰 `#66707A` — 次级文字、图注、眉标与关闭状态。
- 蜡笔橘 `#EE8B4A` — 唯一暖调强调色：预约探园主 CTA、学费金额、时间轴高亮节点与焦点装饰。
- 深蜡笔橘 `#D2742F` — CTA 悬停与按压态。
- 细线米灰 `#E2DCCE` — 1px 细分隔线、卡片边框与输入框边框。
- 草木绿 `#3E8E6D` — 在园状态圆点、预约成功对勾与资质核验勾。

### 字体排版
- 展示字体：H1、H2、H3、班型名称、教师姓名与字标——圆润如绘本的 Baloo 2：Baloo 2 (OFL)，字重 600/700
- 正文与界面：正文、眉标、按钮、表单、图注；学费与时间启用等宽数字：Nunito Sans (OFL)，字重 400/600/700

### 布局与动效
- 间距：8px 基准单位。容器最大宽 1120px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 `clamp(40px, 6vw, 72px)` Baloo 2 700、行高 1.08；H2 `clamp(28px, 3.8vw, 44px)` Baloo 700；H3 21px Baloo 700；学费金额 Baloo 700 32px 蜡笔橘等宽数字；导语 Nunito 400 17.5px / 1.65 90% 炭墨灰；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Nunito 700 12px 大写风格、字距 0.15em 石板灰；图注 13px 石板灰。按钮：高 50px，Nunito 700 14px；主按钮深晴蓝底配白字；探园 CTA 蜡笔橘底配白字；次按钮 1px 深晴蓝描边。输入框：高 50px，1px 细线米灰边框、纯白底，聚焦切换深晴蓝边框。全局焦点环：2px 深晴蓝轮廓、偏移 3px。
- 圆角：卡片、按钮、输入框、选项与照片统一 16px。仅胶囊标签、时间轴圆点与状态小点使用 999px 全圆角。
- 动效：缓动曲线：`--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)` 用于入场显现与时间轴绘制；`--ease-io cubic-bezier(0.65, 0, 0.35, 1)` 用于表单状态切换。温和稳健——贴合幼儿园的从容节奏。
- 动效：显现：包裹在 `<Reveal>` 中的模块初始 opacity 0、`translateY(12px)`，进入视口 15% 时以 750ms `--ease-out` 落定（Motion `whileInView`，仅触发一次）。同级元素错峰 75ms。
- 动效：首屏：教室照片用 2200ms 从 `scale 1.04` 缓落至 `1.0`；H1 缓缓上浮；眉标旁一枚手绘小太阳轻晃一次（减弱动态效果下关闭）。
- 动效：一日时间轴：水平基线随区块滚动自左向右展开绘制；各时间节点圆点以 120ms 错峰依次弹出；高亮节点（午餐时间）填充蜡笔橘。
- 动效：课程卡片：悬停轻抬 3px，图标底槽填充浅云蓝；年龄徽章轻跳一次。
- 动效：教师卡片：悬停时肖像轻放至 `scale 1.03`，同时个人趣味短评柔和淡入。
- 动效：学费行：悬停划出一条 2px 深晴蓝细线；金额数字保持静止不做跳动。
- 动效：探园表单：选择星期标签时 150ms 填充深晴蓝；未填完整提交时轻晃 4px 并显示温和内联提示；提交后 300ms `--ease-io` 切换至 `Booked` 已预约面板——一枚代码绘制的蜡笔橘「期待相见」贴纸缩放弹出，文案「迫不及待想见到 [NAME]（还有陪着来的大人）。」，回显日期/年龄，并附「修改探园预约」按钮（保留预填内容）。持久化至 `localStorage`。
- 动效：链接：`.link-draw` 在悬停及 `focus-visible` 时用 280ms 生长出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce`——取消缩放、绘制、弹出与错峰；一切保持静止；保留颜色与边框悬停变化。在 `index.css` 中使用 CSS `@media` 并在组件中配合 Motion 的 `useReducedMotion`。
- 图像与视觉：明亮通透的实景风格摄影，六张均为本模板统一定制：阳光洒满的空教室与活动角落——绝不出现任何儿童面孔或身体，让积木玩具与小椅子替空间说话。教师肖像为 AI 生成的虚构人物（温暖、愿意蹲下来交流的气质），作为真实园所替换为自家教职工照片的占位图。画面中无可读文字或标牌。所有照片使用 `object-fit: cover` 与「素材」指定的 `object-position`，圆角 16px，无阴影；置于暖纸白上的照片带 1px 细线米灰描边。图注用 Nunito 13px 石板灰。纯代码绘制元素：favicon、太阳图标、时间轴圆点、贴纸与标签。图标仅使用 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 园所主页 (`index.html`)
1. **内容文件与文案规范** — 以下文案均按默认值编写（`[SCHOOL]` = 蓝雀花园幼儿园，`[CITY]` = 杭州，`[FOCUS]` = 在真泥巴与游戏里长大的自然探索，`[RATIO_NOTE]` = 每班严格 1:8，托班 1:6）。将所有文案与数字放入 `src/content.ts` 渲染。若变量值变化，请相应重写首屏、三个班型、七个时间轴节点、教师短评、学费、FAQ 与探园文案，保持相同结构与数量。所有教师、家庭与数据均为虚构；照片中严禁出现儿童。基础信息：虚构地址「[CITY]向日葵巷 47 号」；电话 `(303) 555-0169`；入园时间周一至周五 8:00–15:30，探园时段周二/周四 9:00 或 10:00；招收 2–5 岁；`[RATIO_NOTE]`；风雨无阻户外活动；提供上下午点心、午餐自带；资质以通用方式描述（「持证合规办园，资质副本陈列于前台」）。班型课程：「小幼苗班（2 岁）」「唱歌、感官探索，以及认真吃完点心的每一个上午」，配比 1:6，周二/四或周一/三/五；「小嫩芽班（3–4 岁）」「绘本故事、积木建构，以及泥巴厨房里的外交课」，配比 1:8，每周三天或五天；「小花苞班（学前 4–5 岁）」「在寻宝游戏里认字、在小小集市里算账，不靠刷题自然做好入学准备」，配比 1:8，每周五天。一日生活时间轴（节点 · 备注）：「8:00 入园与自由游戏」「一只只小书包进门，教室慢慢热络起来」；「9:00 晨间圆圈」「唱歌、看日历，还有一份格外认真的天气播报」；「9:30 自由区角」「美工、积木、过家家，以及科学桌上的本周实验」；「10:30 户外游戏」「下雨代表有水洼，园里常备小雨靴」；「11:30 午餐」「自带爱心便当，围坐小桌子，发表惊人美食评论」；「12:30 故事与午睡」「安静的身体、安静的绘本，外加几位倒头就睡的午休冠军」；「14:30 离园」「一枚小贴纸、一个好故事，和一个多半沾点泥巴的小家伙」。教师团队：`t-marisol.webp`「玛丽索·维加（虚构）」「小花苞班主班老师」「十二年幼教经验，四十步外就能化解一场积木纠纷」；`t-derek.webp`「德里克·恩肯迪里姆（虚构）」「小嫩芽班主班老师」「前自然公园巡护员，院子里的泥巴厨房正是他的杰作」；`t-hana.webp`「花奈·尹（虚构）」「小幼苗班主班老师」「精通两岁萌娃语，比听上去难得多」。学费标准（按月）：「每周两上午（小幼苗班）」「$420」；「每周三上午」「$580」；「每周五上午（各班通用）」「$860」；「全天班，每周三天」「$1,090」；「全天班，每周五天」「$1,450」；附注：「二胎家庭享 9 折；园所设有助学减免——探园时随口问一句，两行表格即可申请。」常见问题：「孩子入园前必须戒掉纸尿裤吗？」「不需要。尤其是小幼苗班，我们备有安静体贴的护理台，绝不给孩子压力。」；「午睡怎么安排？」「午饭后各班统一安排静休时间；配独立小床、自带床品，睡不着的孩子有老师轻拍后背。」；「园里提供餐食吗？」「提供上午与下午点心；午餐由家里自备（全园无坚果餐桌，每份餐盒清晰贴标）。」；「孩子送园时黏人哭闹怎么办？」「非常正常也完全欢迎——我们有一套『告别小窗』仪式，多数时候四分钟就好，偶尔十一分钟也没关系。」；「教室里有电子屏幕吗？」「全园仅有一台共用投影仪用于周五短片时间，其余时间『屏幕』都是望向花园的窗户。」
   布局：无
   动效：无
2. **顶部导航栏** — 左侧字标：「[SCHOOL]」（Baloo 700 18px），副行「2–5 岁 · [CITY]」（10px 大写风格石板灰），链接 `./index.html`。右侧导航（Nunito 600 14px）：「班型课程」→ `#programs`、「园内一日」→ `#day`、「教师团队」→ `#teachers`、「学费标准」→ `#tuition`；右侧配一个小号蜡笔橘按钮「预约探园」→ `#tour`。800px 以下仅显示字标 + 预约按钮。
   布局：吸顶定位，高 72px，95% 暖纸白模糊底，底部 1px 细线米灰边框。
3. **首屏** — 双栏布局。左侧：眉标「游戏化成长 · 2–5 岁 · [CITY]」；H1「小小的人儿，」/「*大大的清晨。*」导语（最大宽 500px）：「[SCHOOL] 坚持[FOCUS]——三间阳光教室、超小师生配比（[RATIO_NOTE]），还有会用小贴纸和完整句子和孩子聊一整天的老师。」主按钮「预约探园」→ `#tour`，次按钮「看看园内一日」→ `#day`；信任短行：「[RATIO_NOTE]」「风雨无阻户外活动」「周二/周四上午开放探园」。右侧：`room-play.webp`（4:3），配图注：「小小建筑师们到场前的积木角」。
   布局：暖纸白背景，顶部内边距 104px；左侧 6 栏，右侧 5 栏偏移 1 栏。
4. **班型课程** — 区块 `id='programs'`。眉标「三间成长教室」，H2「分龄陪伴，温柔成长。」三张 `ProgramCard`（年龄徽章、班型名、三行日常节奏描述、师生比胶囊、出勤天数胶囊），呈现全部班型。附注：「三个班共享整座操场、菜园与点心时间——泥巴也是大家一起玩的。」
   布局：奶雾米背景。三栏间距 24px；纯白卡片配细线米灰边框，年龄徽章置于浅云蓝圆圈中。
5. **一日时间轴** — 区块 `id='day'`。眉标「园内一日」，H2「从背起小书包到领走小贴纸。」水平 `DayTimeline`：七个时间节点（圆点、时间、名称、备注）配随滚动绘制的基线；午餐节点以蜡笔橘高亮。760px 以下转为带左侧竖线的纵向时间轴。
   布局：暖纸白背景；时间轴贯通容器宽度；平板端支持横向滚动查看节点。
6. **教师团队** — 区块 `id='teachers'`。眉标「我们的老师」，H2「三位孩子每晚睡前都会念叨的大朋友。」三张 `TeacherCard`（4:3 悬停轻放肖像、姓名、角色、一句话个性短评）。底部说明：「所有主班老师均持有学前教育资质与有效急救证书（示例信息，资质原件陈列于前台）。」
   布局：奶雾米背景。三栏间距 24px；肖像外加细线米灰细边。
7. **学费标准与常见问题** — 区块 `id='tuition'`。眉标「学费透明」，H2「按月收费，没有隐藏项。」以细线分隔的学费列表行（方案 · 金额）及下方减免说明。紧接常见问题区：五条手风琴折叠问答（问题 Baloo 700 17px，回答 15.5px / 1.7）。
   布局：暖纸白背景；学费区最大宽 640px；下方常见问题最大宽 720px。
8. **探园预约与页脚** — 区块 `id='tour'`。眉标「预约探园」，H2「二十分钟轻松逛园，欢迎带娃一起来。」纯白面板 `TourForm`：`DayChips`（周二/周四、9:00 或 10:00 两组选项标签）；`AgeSelect`（2 岁 / 3 岁 / 4 岁 / 5 岁）；姓名 + 联系电话；主按钮「提交探园预约」，附注「仅保存在当前浏览器——正式站点会发邮件至园所，本页不会向外发送数据。」提交后切换为 `Booked`：蜡笔橘「期待相见」贴纸、「迫不及待想见到 [NAME]（还有陪着来的大人）。」、回显日期与时段，以及保留预填的「修改探园预约」按钮，持久化至 `localStorage`。页脚（深晴蓝纯色或渐深底配浅色文字）：字标、「[CITY]向日葵巷 47 号」、`(303) 555-0169`（`tel:`）、`hello@` + `emailDomain`、作息时间；底行「© [SCHOOL]。持证办园，被爱包围，偶尔沾泥。」
   布局：奶雾米背景承载探园表单（面板最大宽 600px）；页脚深晴蓝纯色，三栏水平排布。

## 素材
- 图片：本设计专属定制照片（可随模板免费再分发）。请使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/3c706d5d-2ab2-4098-b3c2-0d76cbe48dc1/room-play.webp → `public/images/room-play.webp`（首屏；alt「阳光明亮的幼儿园教室，设有积木角与绘画架」）；https://media.vibefather.ai/assets/3c706d5d-2ab2-4098-b3c2-0d76cbe48dc1/t-marisol.webp → `public/images/t-marisol.webp`（教师卡片；alt「玛丽索·维加，虚构的幼儿园教师」）；https://media.vibefather.ai/assets/3c706d5d-2ab2-4098-b3c2-0d76cbe48dc1/t-derek.webp → `public/images/t-derek.webp`（教师卡片；alt「德里克·恩肯迪里姆，虚构的幼儿园教师」）；https://media.vibefather.ai/assets/3c706d5d-2ab2-4098-b3c2-0d76cbe48dc1/t-hana.webp → `public/images/t-hana.webp`（教师卡片；alt「花奈·尹，虚构的幼儿园教师」）；https://media.vibefather.ai/assets/3c706d5d-2ab2-4098-b3c2-0d76cbe48dc1/room-art.webp → `public/images/room-art.webp`（课程配图；alt「适合幼儿身高的画架与可水洗颜料」）；https://media.vibefather.ai/assets/3c706d5d-2ab2-4098-b3c2-0d76cbe48dc1/yard-mud.webp → `public/images/yard-mud.webp`（信任/一日配图；alt「带有泥巴厨房和小雨靴的户外游乐院子」）。共六个文件。
- 图片：在项目根目录撰写 `ASSETS.md`，以表格列出路径、来源 URL、作者与许可证——每张照片占一行（来源 `'media.vibefather.ai, made for this template'`，作者 `'VibeFather'`，许可证 `'Distributed with the template'`），另列 `@fontsource/baloo-2`、`@fontsource-variable/nunito-sans`（OFL-1.1）与 `lucide-react`（ISC）。注明教师肖像按肖像规范为 AI 生成的虚构人物；任何照片中均绝无儿童出镜，教室与庭院保持空镜。
- 图标：仅使用 `lucide-react`：`Sun`、`Blocks`、`Palette`、`CloudRain`、`Utensils`、`BookOpen`、`Smile`、`Check`、`Plus`。描边宽度 1.75，尺寸 16–24px，颜色继承。太阳图标、时间轴圆点、「期待相见」贴纸与 favicon 均为手绘 SVG。`public/favicon.svg`：`viewBox="0 0 32 32"`，填充 `#3A6EA5` 的 32×32 圆角矩形（`rx="9"`），内含纯白（`#FFFFFF`）小鸟轮廓与一枚蜡笔橘（`#EE8B4A`）小太阳圆点。不另设徽标：园所名始终以文字排版呈现。
- 字体：安装 `@fontsource/baloo-2` 与 `@fontsource-variable/nunito-sans`，按「项目配置」说明在 `src/fonts.ts` 中引入。Vite 会将 woff2 文件打包至 `dist/`。
- 图片：纯代码绘制：太阳图标、时间轴圆点与轨道、贴纸、选项标签与 favicon。除六张照片外无其他位图；无插画；无地图瓦片。

## 禁忌事项
- 严禁后端、表单外发或任何 API 请求：探园预约仅保存于浏览器 `localStorage` 并如实说明；`tel:` 链接由纯电话数字拼接。
- 单页内所有跳转均为锚点链接（`./index.html#programs`、`#day`、`#teachers`、`#tuition`、`#tour`）外加页脚 `mailto`。
- 任何照片中严禁出现儿童面孔或可识别儿童——教室与庭院保持空镜；仅三张教师肖像展示人物，且为 AI 生成的虚构成年人。
- 全部资源自托管：字体通过 Fontsource 引入，图标来自 npm 包或内联 SVG，照片下载至 `public/images/`。严禁 CDN `<script>` 或 `<link>`、Google Fonts 或统计埋点。
- 生产构建：压缩产物、无 source map、不将 `src/` 复制到 `dist/`、单条 `npm run build` 命令完成，`dist/` 体积控制在 10 MB 以内。
- 严禁使用真实幼儿园、真实监管机构名称或其徽章；资质以通用口吻说明；不使用真实地址。
- 全站不出现具体日期或年份；预约日期标签仅以星期命名；站点绝不显示当天日期。
- 除页脚可选的署名链接外，站内绝不提及 VibeFather 或任何其他品牌；所有文案均为自然原创简体中文。
- 遵循 `prefers-reduced-motion`：取消缩放、绘制、弹出与错峰；一切保持静止；保留颜色与边框悬停反馈。
- 页面必须在 1440×900 桌面端与 390×844 移动端零控制台报错正常运行；选项标签、选择器与表单均支持纯键盘操作且具清晰焦点环。
- 保持幼师般的温暖口吻：严禁 lorem 占位符与生涩学术黑话；所有学费、作息与师生比均集中存放在 `src/content.ts`。

---
— Prompt by VibeFather · https://vibefather.ai/t/preschool-website · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 授权）· 移除请求：https://vibefather.ai/takedown
