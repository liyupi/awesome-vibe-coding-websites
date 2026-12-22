> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 编程训练营网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为为期十六周、教授 [PROGRAM] 的训练营 [SCHOOL] 构建一个单页式官网：涵盖按周拆解的课程时间线、三个示例班期、示例毕业去向、学费与分期方案、三位讲师简介、纯客户端申请表单以及简明常见问题。全站仅一个页面 `index.html`，所有交互均在浏览器本地运行。

- 目标受众：趁午休时间浏览、对夸张宣传保持警惕的转行者——他们想看清逐周学习路线、明码标价、付款方式，以及教学真实扎实的证据，重干货轻口号。
- 核心目标：转化报名申请。访客在十秒内看懂课程承诺并看到申请按钮；两分钟内读完课程大纲并打开申请表单。
- 语调风格：质朴的校园教务风：确切的周次、具名的实战项目、坦诚的示例数据标注，外加一个关于自动售货机的小玩笑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/zilla-slab (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化（若最新模板升级至更高主版本请锁定版本），仅保留唯一 HTML 页面：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不要将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 配置 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名注册「设计规范」中的全部颜色（`chalk`、`panel`、`cream`、`line`、`ink`、`softink`、`green`、`green-deep`、`green-mist`、`clay`、`slateink`、`good`），并配置 `fontFamily`：`display: ['Zilla Slab', 'Georgia', 'serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `10px`，添加 `maxWidth: { container: '1160px', read: '720px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/zilla-slab/400.css'`、`'@fontsource/zilla-slab/600.css'`、`'@fontsource/zilla-slab/500-italic.css'` 与 `'@fontsource-variable/inter'`，并在入口文件引入 `src/fonts.ts` 与 `src/index.css`。
  - 目录与模块：`src/content.ts`（强类型定义学校、课程方向、阶段大纲、班期、去向数据、学费方案、讲师、FAQ 与全站文案）、`src/lib/brand.ts`（`schoolSlug` 为将 [SCHOOL] 转小写或对应英文标识并将连续非字母数字字符替换为 `'-'`，`emailDomain = schoolSlug` 去除连字符 + `'.com'`，`applyMail = 'apply@' + emailDomain`）、`src/lib/storage.ts`（包裹在 `try/catch` 中的安全 `localStorage` 读写，键名为 `schoolSlug + ':app'`）。
  - 状态管理：`src/store/app.ts` 实现一个轻量的外部 store（基于 `useSyncExternalStore`），保存持久化至 `localStorage` 的申请草稿 `{ name, email, track, format, why }`，提交后标记为已发送状态。
  - 组件放在 `src/components/`：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`、`Hero.tsx`（含 `NextCohortChip.tsx`）、`Curriculum.tsx`（含 `PhaseRow.tsx` 与 `TopicTags.tsx`）、`Cohorts.tsx`（含 `CohortTable.tsx`）、`Outcomes.tsx`（含 `StatCard.tsx`）、`Tuition.tsx`（含 `PlanCard.tsx`）、`Instructors.tsx`（含 `InstructorCard.tsx`）、`Apply.tsx`（含 `Field.tsx`、`TrackSelect.tsx`）、`Faq.tsx`（含 `FaqRow.tsx`），由 `src/pages/Home.tsx` 组合拼装。
  - 申请表单在失焦（blur）时校验（字段下方显示 Clay 红报错）：姓名非空、邮箱格式正确、已选班型、申请动机至少 40 字并配实时字数统计；全部合法前提交按钮保持禁用；提交成功后平滑交叉淡入为 Good 成功面板：`'申请已本地保存——本演示仅存于当前浏览器；真实学院会在两个工作日内发信至 '` + `applyMail` + `' 与你联系。'`
  - 首次构建前，使用 `curl -L -o` 按「素材」中给出的精确文件名将全部图片下载到 `public/images/`；构建本身不发起任何网络请求。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html` 设置 `<meta name='theme-color' content='#FCFBF7'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>` 以及 `<title>[SCHOOL] — 十六周掌握[PROGRAM]</title>`。
  - 在项目根目录编写「素材」中要求的 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、`woff2` 字体、`favicon.svg` 与三张讲师肖像，总体积控制在 7 MB 以内。

## 变量
- [SCHOOL] — 学院名称（默认值："铜线学院"）。虚构学院名称，简洁利落，用于品牌字标、页面标题、页脚与申请邮箱（`apply@` + 去除连字符的 `schoolSlug` + `'.com'`）；严禁使用真实学校名。
- [PROGRAM] — 课程方向（默认值："全栈 Web 开发"）。具体明确的教学方向短语，用于同步改写 H1、各阶段课题、里程碑项目与 FAQ，保持具体实在。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」署名链接，指向 https://vibefather.ai/t/coding-bootcamp-website（默认值：yes；删除本行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调与结构重写所有标题、段落、标签与图片说明；布局、色彩、字体与动效保持如下规范不变。
请将所有文案、图片路径和链接集中在同一个内容文件中（例如 `src/content.ts`），按区块建立键名，以便后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 粉笔白 Chalk `#FCFBF7` — 全站页面背景底色。
- 纯白面板 Panel `#FFFFFF` — 卡片、表格与申请表单面板底面。
- 奶油米 Cream `#F4F1E8` — 交替底色区块（课程大纲、学费方案）与标签填充。
- 细线 Line `#E4E0D4` — 1px 极细分割线：表格行、卡片边框与时间线轨道。
- 墨灰 Ink `#20221C` — 标题、正文与图标主色。
- 柔墨 Soft Ink `#5D6055` — 导语、图注、眉标与示例标注文字。
- 校园绿 Green `#2E7D54` — 全站唯一强调色：主按钮、阶段周次、链接、焦点环与高亮学费方案。
- 深校园绿 Green Deep `#236242` — 主按钮的悬停与按下态。
- 薄雾绿 Green Mist `#E7F1EA` — 标签底色、表格行悬停态与选中班型。
- 陶土红 Clay `#B4543A` — 表单校验错误提示与免责说明星号。
- 深石板绿 Slate Ink `#0F1A14` — 绿色底面上的深色文字。
- 成功绿 Good `#2E7D54` — 提交成功提示状态色（简洁别名）。

### 字体排印
- 展示字体：H1、H2、阶段标题、方案名称——校园感粗衬线体 Zilla Slab：Zilla Slab (OFL)，字重 400/600
- 正文与界面：段落、表格、表单、标签——Inter；统计数据与剩余名额采用等宽数字：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：采用 `8px` 基础网格。主容器最大宽 `1160px` 居中，左右内边距桌面端 `48px`、平板 `32px`、`640px` 以下 `20px`。区块上下内边距桌面端 `96px`、`1024px` 以下 `72px`、`640px` 以下 `56px`。字号规范：H1 `clamp(36px, 5vw, 60px)` Zilla 600、行高 `1.08`；H2 `clamp(26px, 3.4vw, 40px)` Zilla 600；阶段标题 Zilla 600 `22px`；正文 `15.5px / 1.7`；导语 `17px / 1.65` Soft Ink；眉标 `12px` 600 大写、字距 `0.14em` Soft Ink；图注与示例说明 `12.5px`；统计大数字 `32px` Zilla 600 等宽数字。按钮高 `48px`，Inter 600 `14px`；主按钮 Green 实心配白字，次按钮 Panel 底配 `1px` Line 边框。输入框与下拉框高 `48px`，Panel 底色、`1px` Line 边框，聚焦态亮起 Green 边框加 `2px` 外偏移环。全站焦点样式统一为 `2px` Green 轮廓、`3px` 偏移。
- 圆角：卡片、面板、按钮与输入框 `10px`；表格外框 `8px`；标签胶囊 `999px`。
- 动效：缓动曲线 `--ease-out: cubic-bezier(0.22, 0.61, 0.36, 1)`。保持稳重校园节律：每个区块只做一次克制显现，拒绝花哨炫技。
- 动效：区块显现：包裹在 `<Reveal>` 中的区块进入视口 15% 时以 `600ms` 轻柔上浮 `12px`（Motion `whileInView`，仅触发一次），同级子项错峰 `70ms`。
- 动效：课程时间线：各阶段行依次显现；左侧竖直时间线轨道随区块滚动通过 `useScroll` 驱动 `scaleY` 向下延展；知识点标签以 `40ms` 错峰淡入。
- 动效：班期表格：表格行以 `40ms` 错峰显现，悬停行铺满薄雾绿（Green Mist）。
- 动效：毕业去向统计：数字在首次进入视口时做一次 `700ms` 等宽递增计数。
- 动效：学费方案卡：中间的「分期方案」卡片带 `1.5px` Green 边框且悬停上抬 `4px`；选中态仅为视觉呈现，无真实结账流程。
- 动效：申请表单：字段报错以 `160ms` 淡入；字数统计实时跳动；提交成功以 `260ms` 交叉淡入为成功绿（Good）面板。
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时以 `240ms` 展开一条 `1px` `currentColor` 下划线。
- 动效：无障碍减弱动效（`prefers-reduced-motion: reduce`）：关闭入场显现、轨道绘制与数字计数（直接显示最终数值），全部元素处于静止且完全可用状态；在 `index.css` 中配合 `@media` 与 Motion 的 `useReducedMotion` 实现。
- 视觉与图像：三张风格统一、由 AI 生成的虚构讲师肖像：粉笔白工作室背景墙下的自然光、商务休闲着装、温暖亲切，年龄与族裔多元（一位 30 多岁黑人男性、一位 40 多岁白人女性、一位约 30 岁东亚女性），均不肖似任何真实个人。肖像采用 `object-fit: cover`、`10px` 圆角、`1px` Line 细框；下方配 Inter `12.5px` Soft Ink 说明文字标明为占位肖像。除此之外不再放置其他照片，其余全部依靠排版、表格与标签构筑层次。图标仅使用 `lucide-react`，描边宽 `1.75`；favicon 为手绘 SVG。

## 页面与区块
### 训练营主页 (`index.html`)
1. **内容文件与文案规则** — 以下全部文案围绕默认值编写（[SCHOOL] = 铜线学院，[PROGRAM] = 全栈 Web 开发）。所有字符串、阶段、班期、统计数据、学费方案、讲师与 FAQ 均存放在 `src/content.ts` 并由此渲染。若变量更改，请同步改写 H1、四个阶段的主题与里程碑、班期表、毕业去向、学费名称与 FAQ 以契合新课程，同时严格保留结构与数量（4 个阶段、3 个班期、4 项统计、3 套方案、3 位讲师、5 条 FAQ）。四个阶段（周次 · 标题 · 知识点 · 里程碑）：`'第 1–4 周'` `'扎实基础'` `['踏实写好 HTML 与 CSS','循序渐进的 JavaScript','Git 协作，以及如何给 Git 善后','结对编程训练']` 里程碑 `'上线一个自己毫不脸红的个人网站'`；`'第 5–8 周'` `'真正的全栈'` `['有护栏的 React 工程化','自己编写 API，而不只是调用','不止于 SELECT * 的数据库','不再发怵的身份认证']` 里程碑 `'交付含登录、数据与部署的完整应用'`；`'第 9–12 周'` `'产品实战周'` `['按真实工单拆解开发','给出与接受高质量代码评审','能扛住真实业务的自动化测试','无障碍体验全面打磨']` 里程碑 `'团队协作完成一份模拟真实需求的产品（示例）'`；`'第 13–16 周'` `'求职冲刺'` `['作品集精修打磨','友善而真刀真枪的模拟面试','薪资谈判实战演练','校友项目路演交流']` 里程碑 `'带着作品集、好故事与求职路线图出发'`。三个班期（名称 · 班型 · 上课时间 · 示例余位）：`'秋季班'` 全日制 `'周一至周五，9:00–17:00'` `'仅余 4 席（示例）'`；`'冬季班'` 兼职班 `'周二/四晚 + 周六上午'` `'余 12 席（示例）'`；`'春季班'` 全日制 `'周一至周五，9:00–17:00'` `'即将开放'`。毕业去向（带免责说明的示例统计）：`'87% 六个月内入职（示例）'`；`'+$21k 中位薪资涨幅（示例）'`；`'420 位校友（示例）'`；`'每班 14 名学员'`；免责声明：`'以上为虚构记录中的示例数字——选择任何真实学院前，请务必索要其经核验的真实数据。'` 学费方案：`'一次性付清'` `'$8,400'` `'单次支付，立减 $600'`；`'分期付款'` `'$8,900'` `'分六期月付（示例方案）'` [高亮推荐]；`'奖学金通道'` `'每班设 2 个半价席位——简短申请表，透明评定标准（示例）'`。讲师团队（姓名 · 职务 · 一句话简介）：`'马库斯·贝尔'` `'基础阶段负责人'` `'带过 31 期学员，至今仍逐行读完每个仓库'`；`'达娜·惠特菲尔德'` `'全栈阶段负责人'` `'最爱故意把代码弄坏，好让你学会亲手修好'`；`'朴宥娜'` `'职业发展负责人'` `'听过几乎所有面试回答，有一半当场就能帮你提分'`。常见问题：`'需要编程基础吗？'` `'只要熟悉日常电脑操作即可，代码零基础完全没问题——第一周从零讲起。'`；`'如果中途跟不上怎么办？'` `'每期每周四个晚上都有答疑时间，并支持无条件顺延重修下一期（示例政策）。'`；`'课程是远程的吗？'` `'全程远程授课，每期会在学员集中的城市组织两次线下交流。'`；`'你们包就业吗？'` `'靠谱的学院都不会承诺包就业；我们承诺扎实冲刺、全程辅导与真诚引荐（示例）。'`；`'那校园里的自动售货机怎么样？'` `'远程校园——零食请自带。'` 全部姓名、数字与政策均为虚构示例内容。
   布局：不适用
   动效：不适用
2. **页眉** — 左侧：品牌字标 `'[SCHOOL]'`（Zilla 600 `20px`）旁配一枚绿色小方块图形，下方为 `10px` 大写 Soft Ink 副标 `'十六周编程训练营'`。右侧导航（Inter 500 `14px`）：`'课程大纲'` → `#curriculum`、`'学费方案'` → `#tuition` 以及紧凑主按钮 `'立即申请'` → `#apply`。宽度低于 `720px` 时仅保留字标与申请按钮。
   布局：顶部吸顶，高 `64px`，95% 透明度 Chalk 底色配背景模糊与 Line 底边线。
3. **首屏** — 眉标 `'新班期招募中（示例）'`；H1 `'十六周，掌握[PROGRAM]。'`；导语 `'小班制教学、具名实战项目、尊重转行者作息的节奏。由至今仍在一线交付代码的工程师亲授。'` 行动按钮行：主按钮 `'申请秋季班'` → `#apply`，次按钮 `'浏览课程大纲'` → `#curriculum`。按钮旁配 `NextCohortChip` 薄雾绿胶囊标签：`'下一班期：秋季班 · 余 4 席（示例）'`。下方信任要点行（配绿色勾选图标）：`'每班 14 名学员'`、`'全程远程'`、`'设奖学金名额（示例）'`。
   布局：Chalk 底色，偏左居中栏最大宽 `680px`，顶部内边距 `120px`；不放首屏大图，以清晰的字体排印作为视觉主角。
4. **课程时间线** — 区块 `id='curriculum'`，Cream 底色。眉标 `'十六周学习路线'`；H2 `'按周拆解，步步有据。'` 四行 `PhaseRow` 排布在竖直 Line 轨道上：左侧 `110px` 固定宽的绿色周次标签（等宽感 Inter 600 `13px`），右侧为阶段标题、薄雾绿 `TopicTags` 知识点标签，以及以 Zilla 500 斜体书写的里程碑行（`'里程碑 — …'`）。
   布局：阅读栏最大宽 `860px`，轨道距左 `12px`，各阶段间距 `48px`（宽度低于 `760px` 时周次标签折到标题上方）。
5. **班期安排表** — 区块 `id='cohorts'`。眉标 `'开班日程'`；H2 `'三种入学节奏（示例日程）。'` `CohortTable` 置于带 Line 边框的 Panel 上，列头为「班期 / 班型 / 上课时间 / 名额」；数据来自班期清单；名额单元格含「余」字时显示绿色胶囊标签，否则显示 Soft Ink 文本；表格下方配说明 `'班型与名额为示例内容——真实开班信息将在此更新。'`
   布局：阅读栏最大宽 `860px`，使用真实 `<table>` 语义标签，行高 `52px`；宽度低于 `720px` 时转为堆叠卡片。
6. **毕业去向** — 区块 `id='outcomes'`。眉标 `'学员去向（示例）'`；H2 `'敢坦诚拿给家人看的数字。'` 四张 `StatCard` 横排一行（`900px` 以下 2×2）：大号等宽统计值（Zilla 600 `32px`）+ 标签，且每张卡标签均明确标注 `'（示例）'`。下方居中附带陶土红星号的免责声明行。
   布局：Chalk 底色，4 列间距 `24px`；免责声明居中，最大宽 `560px`。
7. **学费与分期** — 区块 `id='tuition'`，Cream 底色。眉标 `'学费与资助'`；H2 `'明码标价，不设迷雾。'` 三张 `PlanCard`：方案名（Zilla 600 `20px`）、价格（Zilla 600 `30px`）、说明语，以及幽灵样式按钮 `'选择 [name]'`（指向 `#apply`、带 `title='演示'` 的纯演示锚点）；中间分期方案按「设计规范」高亮。卡片下方展示奖学金通道行及小字提示 `'所有方案均为虚构学院的示例定价。'`
   布局：3 列间距 `24px`（`860px` 以下单列）；中间卡片向上抬升 `8px` 并配绿色边框。
8. **讲师团队** — 区块 `id='instructors'`。眉标 `'谁来授课'`；H2 `'三位讲师，三十一期沉淀。'` 三张 `InstructorCard`：3:4 肖像、姓名（Zilla 600 `19px`）、职务（`13px` Green）、一句话简介（Inter `15px` Soft Ink）。行底附注：`'占位肖像——由 AI 生成的虚构人物（正式使用时请替换为真实讲师照片）。'`
   布局：Chalk 底色，3 列间距 `24px`（`860px` 以下单列），肖像各占等宽列。
9. **申请表单** — 区块 `id='apply'`。一张带 `1px` 顶部 Green 边条的宽幅 Panel 卡片：左侧——眉标 `'入学申请'`、H2 `'两分钟，坦诚聊聊。'`、正文 `'告诉我们你现在的起点；每一份申请我们都会认真回复（真实学院会这么做——本演示仅将你的填写保存在本地浏览器）。'` 与附注 `'不用写长篇大论。申请动机栏至少 40 字，因为三言两语装不下一个计划。'` 右侧——表单字段：姓名、邮箱、`TrackSelect`（三个示例班期选项）以及带实时字数统计的申请动机文本框，配主按钮 `'提交申请'`。成功后按「项目配置」切换为成功绿（Good）面板。
   布局：Chalk 底色，卡片最大宽 `1040px`，双栏排版、内边距 `40px`（`900px` 以下纵向堆叠）。
10. **常见问题与页脚** — 五行 `FaqRow`（置于 Panel 行上，展开时加号旋为叉号）。页脚：左侧为品牌字标 + `'apply@' + emailDomain`；右侧为 `'© [SCHOOL]。一家数据坦诚标注的虚构编程训练营。'` 以及指向 `https://vibefather.ai` 的 `'Built with a VibeFather template'`。
    布局：FAQ 单列最大宽 `760px`；页脚高 `72px`，顶配 Line 细线。

## 素材
- 图片：本设计专属生成的讲师肖像（可随模板免费再分发），均为 AI 生成的虚构人物，不肖似任何真实个人。使用 `curl -L -o` 逐一下载至 `public/images/`：https://media.vibefather.ai/assets/ee8294a2-56de-453f-9a6d-d822541395c7/instructor-marcus.webp → `public/images/instructor-marcus.webp`（讲师 1；替代文本 `'讲师马库斯·贝尔肖像'`）；https://media.vibefather.ai/assets/ee8294a2-56de-453f-9a6d-d822541395c7/instructor-dana.webp → `public/images/instructor-dana.webp`（讲师 2；替代文本 `'讲师达娜·惠特菲尔德肖像'`）；https://media.vibefather.ai/assets/ee8294a2-56de-453f-9a6d-d822541395c7/instructor-yuna.webp → `public/images/instructor-yuna.webp`（讲师 3；替代文本 `'讲师朴宥娜肖像'`）。共三个文件。若变量修改，保留肖像作为虚构占位图，仅在 `content.ts` 中替换讲师姓名。
- 图片登记：在项目根目录编写 `ASSETS.md`，用表格记录路径、来源 URL、作者与许可协议——每张肖像一行（来源 `'media.vibefather.ai，为本模板生成'`，作者 `'VibeFather'`，许可 `'随本模板分发'`），另加 `@fontsource/zilla-slab`、`@fontsource-variable/inter` (OFL-1.1) 与 `lucide-react` (ISC) 行，并明确注明肖像为 AI 生成的虚构占位人物。
- 图标：仅使用 `lucide-react`：`ArrowRight`、`Check`、`GraduationCap`、`MapPin`、`Plus`、`Users`。描边宽 `1.75`，尺寸 `16–22px`，颜色继承自文字。`public/favicon.svg`：`viewBox="0 0 32 32"`，`32×32` `#2E7D54` 圆角方块配白色翻开书本加代码尖括号图案，不含任何品牌标志。
- 字体：安装 `@fontsource/zilla-slab` 与 `@fontsource-variable/inter`，按「项目配置」说明在 `src/fonts.ts` 中导入，由 Vite 将 `woff2` 文件打包进 `dist/`。

## 禁忌事项
- 严禁包含后端、真实表单提交、API 请求或在线收款：申请仅保存在 `localStorage` 且文案如实说明；学费方案按钮均为纯演示锚点。
- 所有站内链接必须指向明确文件名或页内锚点（`./index.html`、`#curriculum`、`#apply`）——绝不指向裸目录；全站有且仅有一个页面。
- 严禁使用真实学校、真实训练营、现有课程大纲或其文案；学院、讲师、阶段、制度与每一项数字均须为虚构示例内容，且每项去向统计必须标注 `'（示例）'`。
- 严禁将就业率或薪资涨幅包装为既定承诺；FAQ 必须如实表明靠谱的学院不会承诺包就业。
- 讲师肖像为 AI 生成的虚构人物，年龄与族裔多元、不肖似真实个人；严禁放冒充真实人物的学员照片或证言。
- 全站任何位置严禁出现日历日期或年份：班期采用季节性示例标签，课表采用星期规律，不打印当天日期。
- 所有资源全部自托管：字体经由 Fontsource 引入，图标通过 npm 包或内联 SVG 打包，肖像下载至 `public/images/`。严禁使用 CDN `<script>` / `<link>`、Google Fonts 或第三方统计脚本。
- 生产构建：开启压缩、无 source map、不将 `src/` 复制入 `dist/`、单条命令 `npm run build` 完成构建，`dist/` 总体积控制在 7 MB 以内。
- 除页脚署名链接外，切勿在网站正文中提及 VibeFather；全部文案均为原创简体中文。
- 严格尊重 `prefers-reduced-motion`：禁用入场显现、时间线绘制与数字跳动计数，一切内容保持静止且完整可用。
- 站点必须在 `1440×900` 桌面端与 `390×844` 移动端（表格自动转为堆叠卡片）正常运行且零控制台报错；导航、表单、FAQ 与按钮均须支持纯键盘操作并展现清晰焦点环。

---
— Prompt by VibeFather · https://vibefather.ai/t/coding-bootcamp-website · CC BY-NC 4.0（非商业使用；商业用途需获得 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
