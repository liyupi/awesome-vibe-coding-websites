> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 习惯追踪应用落地页

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为虚构移动端习惯追踪应用「微露」打造的单页落地页。整体轻盈通透，以奶油米白为底，搭配缓缓飘动的柔和粉彩渐变光斑。两大核心亮点：一是一台纯 CSS 绘制的吸顶手机样机，随访客向下滚动浏览功能时，屏幕画面在四个应用内界面间平滑交叉切换；二是一张可交互的连续打卡日历，访客可点击日期，实时观看当前连胜天数、历史最长连胜与月度完成圆环同步更新。页面还包含习惯胶囊跑马灯、代码绘制首字头像的用户评价、带月付/年付切换的免费版与 Plus 定价卡、常见问题以及配备代码绘制下载按钮的下载卡片。

- 目标受众：总是反复重启日常作息、渴望一款温和而非苛刻的习惯追踪工具的忙碌人群。
- 目标：引导访客下载应用。所有主行动按钮均平滑跳转至下载区块，并通过交互演示让访客在安装前就切身感受应用的轻松氛围。
- 语调：温暖、鼓励、带一点轻快俏皮。句式简短，不制造愧疚感，不使用内卷或鸡血口号，宛如一位贴心帮你记事的好友。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react 18 (MIT)、react-dom 18 (MIT)、motion（从 motion/react 导入）(MIT)、lucide-react (ISC)、@fontsource-variable/fraunces (OFL-1.1)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、tailwindcss 3.4 + postcss + autoprefixer (dev) (MIT)、vite 5 + @vitejs/plugin-react (dev) (MIT)、typescript (dev) (Apache-2.0)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 使用 Vite react-ts 模板初始化项目；package.json 脚本为 dev = vite、build = tsc -b && vite build、preview = vite preview。
  - vite.config.ts 配置：plugins [react()]、base: './'、build: { sourcemap: false, outDir: 'dist' }。
  - tailwind.config.ts 配置：content 为 ['./index.html', './src/**/*.{ts,tsx}']；将「设计规范 > 色彩」中的全部色值扩展为颜色变量：cream、ink、muted、line、peach、lilac、mint、butter、violet、violet-deep、coral、frame；扩展 fontFamily：display 为 ['Fraunces Variable', 'Georgia', 'serif']，sans 为 ['Plus Jakarta Sans Variable', 'system-ui', 'sans-serif']。
  - 在 tailwind.config.ts 中定义关键帧动画：drift（22s ease-in-out infinite，translate 0,0 → 40px,-30px → -30px,20px → 0,0）、float（6s ease-in-out infinite，translateY 0 → -8px → 0）、marquee（40s linear infinite，translateX 0 → -50%）与 marquee-reverse（40s linear infinite，translateX -50% → 0），并暴露为 animate-drift、animate-float、animate-marquee 与 animate-marquee-reverse。
  - 在 src/index.css 中添加 @media (prefers-reduced-motion: reduce) 规则块，对 .animate-drift、.animate-float、.animate-marquee 与 .animate-marquee-reverse 设置 animation: none，并将 html 设为 scroll-behavior: auto；常规模式下 html 为 scroll-behavior: smooth 且 scroll-padding-top: 88px。
  - 在 src/main.tsx 顶部导入 '@fontsource-variable/fraunces' 与 '@fontsource-variable/plus-jakarta-sans'。body 应用 font-sans、text-ink 与 bg-cream。
  - 全部文案、习惯列表、日历初始种子数据、用户评价、价格与常见问题均集中存放在 src/content.ts 中并按区块索引，组件只从中读取数据。
  - src/components/ 下的组件划分：Nav、Hero、PhoneFrame、screens/TodayScreen、screens/StreakScreen、screens/WeekScreen、screens/RemindersScreen、HabitMarquee、FeatureScroll、StreakDemo、Testimonials、Pricing、Faq、DownloadCta、Footer、Logo、DownloadButtons、BackgroundBlobs。
  - PhoneFrame 接收 width prop（桌面端 300，移动端 240），通过 CSS transform 或缩放因子按比例缩放内部全部尺寸，严格维持 300:620 纵横比。
  - 所有包含 JS 驱动动效的组件均调用 motion/react 的 useReducedMotion()；返回 true 时跳过入场与悬浮动画，并即时切换手机屏幕画面。
  - index.html 设置 `<title>微露 — 温柔守住每个微小习惯</title>`（品牌名取自 [BRAND]）与 `<link rel="icon" href="./favicon.svg" type="image/svg+xml">`；将 favicon.svg（品牌 Logo 图形）置于 public/ 目录。

## 变量
- [BRAND] — 应用名称（默认：「微露」）。简短、原创、朗朗上口，用于导航字标、标题与全站文案。
- [APP_PURPOSE] — 一句话定位（默认：「一款温和庆祝每日微小成就的习惯追踪应用」）。驱动首屏副标题、功能文案与手机内界面内容。
- [AUDIENCE] — 目标用户（默认：「总是反复重启日常作息的忙碌人群」）。决定用户评价中的职业身份、常见问题与提醒文案的语气。
- [HABIT_EXAMPLES] — 四个示例习惯（默认：「喝水, 读 10 页书, 拉伸, 外出散步」）。恰好四项、逗号分隔，填充「今日」界面、跑马灯前四个胶囊及连胜日历演示的前三个选项，并为每项匹配恰当的 Lucide 图标。
- [PLUS_PRICE] — 付费方案价格（默认：「每月 $4.99 或每年 $35.99」）。月付及年付价格，据此自动计算年付折合月均价与取整后的省钱百分比。
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接至 https://vibefather.ai/t/habit-tracker-app-landing-page（默认：yes；删除此行可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请相应重写每条标题、段落、标签与画面说明——保持相同篇幅、语调与结构。布局、配色、字体与动效保持不变。
将所有文案、图像路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/habit-tracker-app-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
