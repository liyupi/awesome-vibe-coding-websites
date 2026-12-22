> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 物理治疗诊所网站

请严格按照以下说明构建此网站。用你自己的值替换 [VARIABLES]；其余内容全部保持不变。

## 简介
为 [CLINIC] 打造一个双页网站——一家位于 [CITY]、服务 [FOCUS] 的物理治疗诊所，自费诊疗 $[SELF_PAY] 起。网站需要温暖而坦诚：用通俗语言介绍常见病症、清晰的三步诊疗流程、三位理疗师的 AI 生成肖像（虚构占位图）、直面棘手问题的医保说明区块、可在客户端确认的新患者初诊登记表，以及带“营业中”实时状态指示的营业时间表。包含页面：`index.html`、`newpatient.html`。不使用医疗诊断措辞，不承诺疗效结果。所有功能均在浏览器端运行，不会向任何服务器提交数据。

- 目标受众：30–70 岁、饱受反复疼痛困扰且搞不清医保免赔额的成年人：术后膝关节康复、久坐办公腰背痛、跑者各类劳损。他们想知道这家诊所是否擅长处理自己这类问题、是否接受自己的保险，且不会因为拖延就医而被指责。
- 核心目标：促使访客填写初诊登记表。10 秒内，访客就能看到诊所承诺、理疗师面孔和新患者预约 CTA；2 分钟内，他们能找到对应病症并打开登记表。
- 语气风格：充满鼓励且实事求是，就像一位看过上千个同款肩膀的物理治疗师。用大白话讲解解剖部位，用典型康复历程（标注“示例”）说明预期过程，再带一句关于家庭康复练习依从性的小玩笑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/nunito (OFL-1.1)、@fontsource-variable/source-sans-3 (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。在项目根目录放置两个真实 HTML 页面：`index.html`（入口 `src/main-home.tsx`）和 `newpatient.html`（入口 `src/main-new.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0, rollupOptions: { input: { index: resolve(__dirname, 'index.html'), newpatient: resolve(__dirname, 'newpatient.html') } } }`。不要将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 使用 Tailwind 3.4，`content: ['./index.html', './newpatient.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中，将“设计规范”下的所有颜色以短横线命名键添加到 `theme.extend.colors`（`white-page`、`slate-mist`、`card`、`teal`、`teal-deep`、`teal-mist`、`ink`、`slate`、`coral`、`rule`、`good`），并配置 `fontFamily`：`display: ['Nunito', 'system-ui', 'sans-serif']`，`sans: ['Source Sans 3 Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `14px`，并添加 `maxWidth: { container: '1160px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/nunito/600.css'`、`'@fontsource/nunito/700.css'` 和 `'@fontsource-variable/source-sans-3'`；在两个入口文件中都导入 `src/fonts.ts` 和 `src/index.css`。
  - 文件结构：`src/content.ts`（所有文案、病症、步骤、理疗师、保险条目、营业时间与图片路径，均带类型定义）、`src/lib/brand.ts`（`clinicSlug` = 将 [CLINIC] 转为小写并将连续非字母数字字符替换为 `'-'`，`emailDomain` = 去掉连字符的 `clinicSlug` + `'.com'`，`phoneDigits` 用于 `tel:` 链接）、`src/lib/storage.ts`（用 `try/catch` 包裹的安全 `localStorage` 读写，键名以 `clinicSlug + ':'` 为前缀）、`src/lib/useOpenNow.ts`（根据营业时间表和客户端本地时钟计算是否正在营业）。
  - 状态管理：`src/store/intake.ts` 是一个轻量级外部 store（`useSyncExternalStore`），保存 `{ condition, history: string[], name, phone, sent }`，并持久化到 `localStorage` 键 `clinicSlug + ':intake'`。
  - `src/components/` 中的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`；首页组件：`Hero.tsx`、`Conditions.tsx`（`ConditionCard.tsx`）、`Approach.tsx`（`StepCard.tsx`）、`Therapists.tsx`（`TherapistCard.tsx`）、`Insurance.tsx`（`InsRow.tsx`）；新患者页组件：`IntakeForm.tsx`（`ConditionSelect.tsx`、`HistoryChecks.tsx`、`Confirmed.tsx`）、`HoursBlock.tsx`（`OpenNowPill.tsx`）、`GettingHere.tsx`。由 `src/pages/Home.tsx` 和 `NewPatient.tsx` 组合；两页均渲染 `Header` 和 `Footer`。
  - 首次构建前，使用 `curl -L -o` 将“素材”下清单中的每张图片按指定文件名下载到 `public/images/`。构建过程本身绝不发起网络请求。
  - 按“素材”说明创建 `public/favicon.svg`。两个 HTML 文件均配置：`lang="en"`、`<meta name='theme-color' content='#FDFDFB'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`。页面标题：`index.html` 为 `<title>[CLINIC] — [CITY]物理治疗诊所</title>`，`newpatient.html` 为 `<title>新患者预约 — [CLINIC]</title>`。
  - 按“素材”说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 中包含两个 HTML 文件、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 以及 6 张图片，总体积控制在 10 MB 以内。

## 变量
- [CLINIC] — 诊所名称（默认值：“桥畔物理治疗诊所”）。虚构诊所名称。用于文字标识、页面标题、页脚、邮箱（`hello@` + 去除连字符的 `clinicSlug` + `.com`）以及 `localStorage` 键名。切勿使用真实诊所或连锁机构名称。
- [CITY] — 所在城市（默认值：“明尼阿波利斯，明尼苏达州”）。诊所所在城市。用于标题、首屏、营业时间区块与页脚。可使用真实城市，街道地址须虚构。
- [FOCUS] — 服务人群（默认值：“受顽固关节疼痛困扰的成年人”）。描述目标患者的短语。驱动首屏文案、病症口吻及一条 FAQ。保持温暖而具体。
- [SELF_PAY] — 自费单次费用（默认值：“95”）。以纯数字表示的自费单次诊疗费。驱动保险区块的透明费用说明及一条 FAQ。建议保持在 75–150 之间。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/physical-therapy-clinic-website（默认值：yes；删除此行即可移除）

「页面与区块」下的文案按默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、语气和结构。布局、配色、字体与动效保持如下规范不变。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 配色
- 暖白页面 `#FDFDFB` — 两页通用的页面背景色。
- 雾灰底色 `#EFF3F2` — 交替区块背景色（常见病症、保险说明）、标签芯片、悬停填充。
- 纯白卡片 `#FFFFFF` — 病症卡片、理疗师卡片、初诊登记面板、提交确认面板。
- 松石青 `#1F7A6D` — 主色调：标题点缀、主按钮、选中标签、步骤编号、焦点轮廓线。
- 深松石青 `#155F55` — 悬停与按压态、页脚背景色。
- 浅青雾 `#E0F0ED` — 选中标签填充、图标底槽、营业中绿点光晕。
- 深墨绿 `#22302D` — 标题与正文文字、图标主色。
- 石板灰 `#5C6B68` — 辅助说明文字、图注、眉标、休息中状态。
- 暖珊瑚 `#E2795B` — 唯一的暖色点缀：新患者预约 CTA、康复历程圆点、示例疗效标签、悬停小标记。
- 细线灰 `#DEE5E2` — 1px 细分割线、卡片边框、输入框边框、分隔线。
- 确认绿 `#2E8B62` — 确认勾选图标、医保支持勾选、营业中状态圆点。

### 字体排版
- 展示标题：H1、H2、H3、病症名称、理疗师姓名、品牌文字标识——圆润亲和的 Nunito：Nunito (OFL)，字重 600/700
- 正文与界面：正文段落、眉标、按钮、表单、图注；营业时间与价格使用等宽数字（tabular numerals）：Source Sans 3 (OFL)，字重 400/600/700

### 布局与动效
- 间距：以 8px 为基准单位。容器最大宽度 1160px，居中对齐，两侧内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 为 `clamp(40px, 6vw, 72px)` Nunito 700、行高 1.06；H2 为 `clamp(28px, 3.8vw, 44px)` Nunito 700；H3 为 20px Nunito 700；导语为 Source Sans 400 17.5px / 行高 1.65、深墨绿 90% 不透明度；正文为 15.5px / 行高 1.7（最大行宽 62ch）；眉标为 Source Sans 700 12px 全大写、字距 0.14em、石板灰；图注为 13px 石板灰。按钮：高度 50px，Source Sans 700 14px。主按钮：松石青填充，纯白卡片文字。新患者 CTA：暖珊瑚填充，纯白卡片文字。次按钮：1px 松石青边框，松石青文字。输入框：高度 50px，1px 细线灰边框，纯白卡片填充，聚焦时变为松石青边框。全局焦点环：2px 松石青轮廓线，偏移 3px。
- 圆角：卡片、按钮、输入框、标签芯片和照片统一使用 14px。999px 仅用于胶囊标签、营业中状态圆点和康复历程圆点。
- 动效：缓动曲线：`--ease-out` 为 `cubic-bezier(0.22, 0.61, 0.36, 1)` 用于显现动画；`--ease-io` 为 `cubic-bezier(0.65, 0, 0.35, 1)` 用于表单切换和手风琴展开。整体温和沉稳。
- 动效：滚动显现：包裹在 `<Reveal>` 中的区块初始为 `opacity: 0`、`translateY(12px)`，当 15% 进入视口时以 700ms `--ease-out` 平稳落位（Motion `whileInView`，`viewport` 设为 `once`）。同级元素按 70ms 交错出现。
- 动效：首屏：治疗室照片在 2000ms 内从 `scale(1.04)` 缓落至 `1.0`；H1 向上浮现；一颗小小的暖珊瑚历程圆点轻柔脉动一次。
- 动效：病症卡片：悬停上浮 3px，图标底槽填充浅青雾色。
- 动效：诊疗流程：随着区块滚入视口，连接三张步骤卡的连线从左向右绘制；步骤数字依次弹出。
- 动效：理疗师卡片：悬停时肖像放大至 1.03；专长胶囊平滑交叉淡变为一句话介绍。
- 动效：保险条目：已支持的医保网络勾选图标按 60ms 交错出现。
- 动效：初诊表单：病史复选框选中时呈现描边打勾动画；校验未通过提交时轻晃 4px 一次并显示友善的行内提示；点击提交后在 300ms `--ease-io` 内切换至确认态，伴随确认绿打勾绘制动画、提示语「很快见面，[NAME]。」以及回显的对应病症说明。
- 动效：链接：`.link-draw` 在悬停和 `focus-visible` 时用 280ms 生长出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` —— 禁用缩放、描边绘制、弹出和交错显现，所有元素静止呈现；保留颜色和边框悬停反馈。在 `index.css` 中使用 CSS `@media`，并在组件中结合 Motion 的 `useReducedMotion`。
- 视觉与图像：明亮真实的摄影风格，全站 6 张图片均为本模板定制、画风高度统一：柔和自然光下的治疗室、浅色原木与温和绿植、无人物实景——不出现患者与人脸。理疗师肖像为 AI 生成的虚构人物工作照（指导肩部拉伸、观察步态、演示弹力带训练），作为真实诊所日后替换为自有团队照片的占位图。画面中不得出现可读文字或标牌。每张照片使用 `object-fit: cover` 并配合“素材”中指定的 `object-position`，圆角 14px，无阴影；位于暖白页面上的照片加 1px 细线灰描边。图注采用 Source Sans 13px 石板灰。代码绘制元素：favicon、历程圆点、勾选标记、标签芯片与确认对勾。图标仅使用 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 首页（`index.html`）
1. **内容文件与文案规范** — 以下全部文案均基于默认值撰写（[CLINIC] = 桥畔物理治疗诊所，[CITY] = 明尼阿波利斯，明尼苏达州，[FOCUS] = 受顽固关节疼痛困扰的成年人，[SELF_PAY] = 95）。将所有文案字符串和数值集中在 `src/content.ts` 中统一渲染，两个页面共享同一内容文件。若任意变量值发生变更，需重写首屏、全部 8 项病症、3 个步骤、3 位理疗师、4 条保险说明与 4 条 FAQ，使其贴合新诊所且真实可信，同时保持相同的结构与数量（8 项病症、3 个步骤、3 位理疗师、4 条保险说明、4 条 FAQ）。所有患者、理疗师和康复历程均为虚构；疗效说明保持体验式描述并附带「（典型历程，示例）」标注。基础信息：虚构地址「[CITY] 牧羊人巷 88 号」；电话 `(612) 555-0172`；营业时间：周一至周四 7:00–19:00，周五 7:00–15:00，周六 8:00–12:00（仅限手法治疗），周日休息；自费标准 `$[SELF_PAY]/次`；医保合作：「覆盖多数主流商业保险——五分钟内为您核验医保卡，并在第二次就诊前明确告知费用」；8 项常见病症（名称 · 通俗说明 · 历程说明）：「颈部与久坐腰背」/「目前是显示器占了上风」/「多数人在 3–4 次诊疗后转头会更轻松（典型历程，示例）」；「肩部困扰」/「抬手费劲、工位劳损、过了四十——我们都懂」/「肩袖不适的常见恢复周期约为 6–8 周（典型历程，示例）」；「膝关节」/「爬楼、深蹲，以及髌骨的脾气」/「许多人经过 4–6 次治疗即可较舒适地上下楼梯（典型历程，示例）」；「髋部与下背」/「默默承受一切压力的搭档」/「多数人反馈在第 2 至第 3 周晨起会更舒展（典型历程，示例）」；「术后康复」/「膝关节与肩关节置换术后，严格遵循康复方案」/「从首次就诊起即与您的主刀医生康复协议同步」；「跑者下肢」/「胫骨痛、髂胫束摩擦、足底筋膜」/「第一周起即制定渐进式重返跑步计划，与您并肩推进」；「手腕与拇指」/「键盘、手机、吉他留下的痕迹」/「通常经过 2–3 周温和调理即可缓解（典型历程，示例）」；「眩晕与平衡」/「前庭友好，不急不躁」/「体位复位治疗常在 1–3 次内让眩晕平稳下来（典型历程，示例）」。3 个步骤：1）「倾听与评估」——「先听您的故事，再做动作筛查——在我们对问题达成共识前绝不贸然治疗」；2）「治疗与教学」——「在合适时运用手法治疗，布置您真的愿意做的家庭练习，像处方一样精准定量」；3）「搭起康复之桥」——「从治疗床回到步道、健身房或花园——重回属于您的日常」。3 位理疗师（肖像 · 姓名 · 专长一句话 · 出诊日）：`pt-dana.webp` /「达娜·惠特菲尔德，DPT（虚构）」/「颈部问题、关联性头痛、前庭平衡」/「周一至周四」；`pt-marcus.webp` /「马库斯·奥耶拉兰，DPT（虚构）」/「术后膝关节、跑者损伤、壶铃力量」/「周二至周六」；`pt-lin.webp` /「林昭，DPT（虚构）」/「肩部康复、手法治疗、周末高尔夫球友」/「周一至周五」。4 条保险说明：「医保网络内」——「覆盖多数主流 PPO 计划——第二次就诊前完成核验」确认绿；「自费诊疗」——「每次 $[SELF_PAY]，不捆绑疗程套餐，含家庭练习指导」确认绿；「Medicare 医保」——「支持受理并按标准结算——就诊时带上医保卡即可」确认绿；「网络外保险？」——「我们提供正规报销明细单（Superbill）并坦诚说明报销概率——有时自费反而更划算」确认绿。4 条 FAQ：「需要医生转诊单吗？」——「本州政策允许直接就诊——大多数人无需转诊单即可开始治疗；我们也会帮您核对具体保险要求。」；「治疗会疼吗？」——「治疗本身不该让您疼痛；家庭练习可能在第二天带来轻微酸胀。我们会始终控制在您可接受的舒适范围内。」；「就诊应该穿什么？」——「方便活动的宽松衣物即可；看膝盖可穿短裤，看肩膀可穿背心。诊所也备有替换衣物。」；「大概需要几次治疗？」——「首诊当天就会给您坦诚的预期范围——多数情况为 4–8 次（典型历程，示例），而且每次就诊都会重新评估并调整方案。」
   布局：n/a
   动效：n/a
2. **顶部导航栏（所有页面）** — 左侧：品牌文字标识「[CLINIC]」（Nunito 700 18px），下方配副标「更自在的身体 · [CITY]」（10px 大写石板灰），链接至 `./index.html`。右侧导航（Source Sans 600 14px）：「常见病症」→ `./index.html#conditions`、「诊疗方式」→ `./index.html#approach`、「理疗师团队」→ `./index.html#therapists`、「保险与费用」→ `./index.html#insurance`；以及一个暖珊瑚按钮「新患者预约」→ `./newpatient.html`。视口宽度小于 800px 时：仅显示品牌文字标识 + 新患者预约按钮。
   布局：顶部吸顶（Sticky），高度 72px，94% 不透明度暖白背景加毛玻璃模糊，底部细线灰边框。
3. **首屏** — 双栏布局。左侧：眉标「物理治疗 · [CITY]」；H1 主标题「顽固关节，」/「*重拾自如。*」导语（最大宽度 500px）：「[CLINIC] 帮助 [FOCUS] 重返楼梯、花园、健身房与球场——从第一次就诊起就有清晰易懂的方案，还有您真的愿意跟着做的家庭练习。」主按钮「开始新患者预约」→ `./newpatient.html`，次按钮「查看常见病症」→ `#conditions`；信任背书行：「直接就诊——多数情况无需转诊单」；「第二次就诊前完成保险核验」；「自费 $[SELF_PAY]，无捆绑套餐」。右侧：`room-treatment.webp`（4:3 比例），配图注「二号治疗室——每次松解与训练都在这里开始」。
   布局：暖白页面背景，顶部内边距 104px；左侧占 6 列，右侧占 5 列并向右偏移 1 列。
4. **常见病症** — 区块 `id='conditions'`。眉标「每周常见困扰」，H2 标题「八个熟悉的故事。」8 张 `ConditionCard`（图标、病症名、通俗说明、暖珊瑚色历程标注），内容对应上述列表。底部说明：「所示康复历程均为典型情况（示例）——首诊当天我们会为您制定专属且坦诚的预期区间。」
   布局：雾灰底色背景。4x2 网格，间距 20px；卡片采用纯白卡片底色配细线灰边框；图标置于 44px 浅青雾圆角方框中；历程标注为 13px 暖珊瑚色。900px 以下为 2 列，600px 以下为 1 列。
5. **诊疗方式与理疗师团队** — 区块 `id='approach'`。眉标「诊疗如何展开」，H2 标题「倾听。治疗。搭桥。」三张带连线的 `StepCard`。区块 `id='therapists'`。眉标「理疗师团队」，H2 标题「三位理疗师，零机械式操练。」三张 `TherapistCard`：肖像（4:3，悬停缩放）、姓名、专长一句话、出诊日说明；下方附注：「每次复诊您都会见到同一位理疗师——连贯陪伴正是物理治疗最被低估的秘诀。」
   布局：暖白页面背景。步骤区块三列排布并带绘制连线；理疗师区块三列排布、间距 24px；肖像支持悬停缩放以及专长标签到一句话简介的交叉淡变。
6. **保险说明与页脚** — 区块 `id='insurance'`。眉标「费用透明，直白作答」，H2 标题「前台没有意料之外的账单。」纯白卡片上的 `InsRow` 配确认绿勾选，展示上述 4 条保险说明。一旁配静谧实景照片：`room-gym.webp`，图注「康复之桥在这里慢慢筑起」（4:3）。页脚（深松石青背景，柔和浅骨白文字）：品牌文字标识 + 「更自在的身体 · [CITY]」；「[CITY] 牧羊人巷 88 号」、`(612) 555-0172`（`tel:` 链接）、`hello@` + `emailDomain`；营业时间区块；底部一行「© [CLINIC]。所示历程均为典型示例；您的康复方案将与您共同制定。」
   布局：保险区块采用雾灰底色（条目占 6 列，照片占 4 列偏移 1 列，900px 以下垂直堆叠）；页脚采用三栏布局。

### 新患者预约（`newpatient.html`）
1. **页面头图区** — 实色顶栏。眉标「新患者预约」，H1 标题「让我们先从您的故事开始。」导语：「只需六十秒填写表单，信息仅保存在当前浏览器中——真实诊所会提前发送给理疗师，让您首诊全程专注评估，不用再抱着写字板填表。」
   布局：暖白页面背景，内边距上 136px、下 48px，底部 1px 细分割线。
2. **初诊登记表单** — 纯白卡片上的 `IntakeForm`：`ConditionSelect`（上述 8 项病症 +「其他部位或问题——我们一起找出原因」）；`HistoryChecks`（多选：「在一次受伤后开始出现」/「已做过影像检查（MRI/X 光）」/「正在考虑手术」/「此前尝试过物理治疗」）；姓名 + 电话输入框；主按钮「提交我的初诊信息」，附说明「仅保存在当前浏览器中——不会发送到任何外部服务器。」确认态：确认绿打勾绘制动画，「很快见面，[NAME]。」、「我们会致电为您安排首次一小时评估——记得带条短裤和您想问的问题清单。」以及回显的病症选项；「修改登记信息」按钮可返回并保留已填内容。持久化至 `localStorage`。一旁放置 `HoursBlock`，含 `OpenNowPill` 与一周营业时间（高亮当天）。
   布局：雾灰底色背景；表单占 7 列，营业时间占 4 列并偏移 1 列；900px 以下垂直堆叠。
3. **交通指引** — 三行简洁图文列表：`MapPin`「牧羊人巷 88 号——一楼临街，进门全程无台阶」；`Car`「大楼后方设有免费停车场，牧羊人巷路边咪表时长也足以覆盖整次治疗」；`TrainFront`「距离绿线轻轨仅两个街区；走过来正好算热身」。结语：「首次就诊约需一小时。您只需带上填表时的好心态，咖啡我们来准备。」
   布局：暖白页面背景；列表项以细线分隔，最大宽度 720px；结语居中位于下方 48px 处。

## 素材
- 图像：为本设计定制的模板摄影图（可随模板自由分发）。请用 `curl -L -o` 逐一下载到 `public/images/`：https://media.vibefather.ai/assets/a35d3b49-4f19-45ea-be6d-2a4e4d5ee899/room-treatment.webp → `public/images/room-treatment.webp`（首屏；`object-position: 50% 55%`；alt「明亮的物理治疗室，室内摆放低矮治疗床和弹力带」）；https://media.vibefather.ai/assets/a35d3b49-4f19-45ea-be6d-2a4e4d5ee899/pt-dana.webp → `public/images/pt-dana.webp`（理疗师达娜卡片；alt「虚构物理治疗师达娜正在指导肩部拉伸」）；https://media.vibefather.ai/assets/a35d3b49-4f19-45ea-be6d-2a4e4d5ee899/pt-marcus.webp → `public/images/pt-marcus.webp`（理疗师马库斯卡片；alt「虚构物理治疗师马库斯正在观察步态」）；https://media.vibefather.ai/assets/a35d3b49-4f19-45ea-be6d-2a4e4d5ee899/pt-lin.webp → `public/images/pt-lin.webp`（理疗师林昭卡片；alt「虚构物理治疗师林昭正在演示弹力带训练」）；https://media.vibefather.ai/assets/a35d3b49-4f19-45ea-be6d-2a4e4d5ee899/room-gym.webp → `public/images/room-gym.webp`（保险区块配图；alt「康复训练区一角，配有器械架、弹力带和跑步机」）；https://media.vibefather.ai/assets/a35d3b49-4f19-45ea-be6d-2a4e4d5ee899/room-wait.webp → `public/images/room-wait.webp`（新患者页侧边小图；alt「安静的候诊一角，摆放两把椅子与绿植」）。共计 6 个文件。
- 图像：在项目根目录编写 `ASSETS.md`，以表格列出 path、source URL、author、license——每张照片占一行（来源 `media.vibefather.ai, made for this template`，作者 `VibeFather`，许可 `Distributed with the template`），并列出 `@fontsource/nunito` 与 `@fontsource-variable/source-sans-3`（OFL-1.1）以及 `lucide-react`（ISC）。理疗师肖像遵循肖像规范，均为 AI 生成的虚构人物；所有照片中均不出现患者。
- 图标：仅使用 `lucide-react`：`Activity`、`Bone`、`Footprints`、`Dumbbell`、`PersonStanding`、`Keyboard`、`Waves`、`HeartPulse`、`Check`、`MapPin`、`Car`、`TrainFront`。描边宽度 1.75，尺寸 16–24px，颜色继承父级。历程圆点、手绘风格勾选、标签芯片与 favicon 均为 SVG。`public/favicon.svg`：`viewBox="0 0 32 32"`，一个 32x32、圆角 `rx="9"`、填充 `#1F7A6D` 的矩形，内含纯白卡片色（`#FFFFFF`）的柔和拱桥图标。不再添加其他 Logo，诊所名称始终以纯文字排印。
- 字体：按“项目配置”安装 `@fontsource/nunito` 和 `@fontsource-variable/source-sans-3`，并在 `src/fonts.ts` 中导入。Vite 会自动将 woff2 字体文件打包进 `dist/`。
- 图像：代码绘制图形包括：历程圆点、描边勾选、步骤连接线、标签芯片、favicon。除上述 6 张照片外不得引入任何其他位图；不加插画；不引入地图瓦片。

## 禁忌事项
- 无后端、无真实表单提交、不向任何 API 发起 fetch：初诊表单仅保存在浏览器本地（`localStorage`）并明确告知访客；`tel:` 链接由纯数字电话号码生成。
- 每个内部链接都必须指向明确的文件名（`./index.html`、`./index.html#conditions`、`./index.html#approach`、`./index.html#therapists`、`./index.html#insurance`、`./newpatient.html`）——绝不可指向裸目录。
- 不使用医疗诊断、治愈或保证疗效的表述：病症均以体验式口吻描述，康复周期均标注“典型历程（示例）”，文案明确说明个人方案会与患者共同制定。
- 全部资源自托管：字体通过 Fontsource 引入，图标通过 npm 包或内联 SVG，图片下载到 `public/images/`。禁止任何 CDN `<script>` 或 `<link>` 标签、禁止 Google Fonts、禁止统计分析脚本。
- 生产构建规范：代码压缩、不生成 source map、不将 `src/` 复制进 `dist/`、仅需单条 `npm run build` 命令完成构建，`dist/` 输出体积控制在 10 MB 以内。
- 不出现真实诊所、医院或保险公司名称（医保网络仅作泛称描述，不放保险公司 Logo）；理疗师肖像为 AI 生成的虚构人物，不得对应任何真实个人；照片中不出现患者或患者人脸；不出现可读标牌文字。
- 站内任何位置不得出现具体日期或年份；页面绝不显示当天日期。
- 除可选的页脚致谢链接外，站点内部绝不提及 VibeFather 或任何其他品牌；全部文案均为虚构原创内容。
- 严格尊重 `prefers-reduced-motion`：禁用缩放、连线绘制、弹出与交错显现，所有内容静止呈现；保留颜色与边框悬停状态。
- 网站须在 1440x900 桌面端与 390x844 移动端均无任何控制台报错正常运行；下拉选择、复选框与表单均支持纯键盘操作并具备清晰的焦点环。
- 文案保持温暖直白：禁用 lorem 占位符，禁用「全人疗愈之旅」等空洞套话；所有病症、营业时间与费用均集中维护在 `src/content.ts` 中。

---
— Prompt by VibeFather · https://vibefather.ai/t/physical-therapy-clinic-website · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 许可）· 下架申诉：https://vibefather.ai/takedown
