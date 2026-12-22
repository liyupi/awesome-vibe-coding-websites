> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 在线课程销售页

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的值；其余内容保持不变。

## 简介
为 [INSTRUCTOR] 主讲、教授「[TOPIC]」的在线课程 [COURSE] 打造一个单页销售着陆页，支持一次性支付 $[PRICE] 或分三期支付（约 $[PRICE]/3，具体方案金额精确维护于 `content.ts`）。页面须在一次纵向浏览中完成完整的长文案转化闭环：核心承诺 + 视频预告框首屏（诚实说明的占位弹窗）、学习成果条、六大模块课程大纲手风琴、讲师故事、三则学员成果示例、全款/三期分期定价及包含清单、30 天无忧退款保障，以及八个常见问答。单页结构：`index.html` 搭配锚点区块（`#curriculum`、`#instructor`、`#results`、`#pricing`、`#faq`）。全部交互在浏览器本地运行，不向任何服务器提交数据。

- 受众：22–45 岁的业余爱好者与转行学习者，浏览器里往往同时开着三个同类课程标签页，硬盘里躺着一堆半途而废的项目文件夹。当课程大纲足够扎实、学员成果足够真诚、退款保障打消最后顾虑时，他们就会果断报名。
- 目标：促成课程报名。访客在十秒内明白自己能做出什么作品且适合零基础；在三分钟内浏览完两个课程模块、一则成果案例以及退款保障。
- 语气：鼓舞人心且具体务实，像讲师发给新学员的第一封邮件：给出具体可衡量的成果（「你将做出一款 60 秒可玩的小游戏」），绝不夸大收入承诺，每一屏穿插一句温暖幽默的小玩笑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 `'motion/react'` 导入) (MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/domine (OFL-1.1)、@fontsource-variable/assistant (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅设一个 HTML 页面：`index.html`（入口 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。不要将 `src/` 复制进 `dist/`。
  - 通过 PostCSS 使用 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部颜色以 kebab-case 键名加入 `theme.extend.colors`（`cream`、`walnut`、`card`、`espresso`、`roast`、`marigold`、`marigold-deep`、`sage`、`rule`），并配置 `fontFamily`：`display: ['Domine', 'Georgia', 'serif']`、`sans: ['Assistant Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `14px`，并设置 `maxWidth: { container: '1080px' }`——如信纸般舒适的阅读宽度。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/domine/500.css'`、`'@fontsource/domine/700.css'` 与 `'@fontsource-variable/assistant'`；在入口文件中导入 `src/fonts.ts` 和 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型定义的全部文案、模块、课时、时长、学员成果、价格方案、包含项、FAQ 回答与图片路径）、`src/lib/brand.ts`（`courseSlug` 为将 [COURSE] 转为小写并将每段连续非字母数字字符替换为 `'-'` 的结果；邮箱采用类似 `'hello.' + instructorSlug + '.example'` 风格的虚构地址：`instructor@` + 去除连字符的 `courseSlug` + `.com`）、`src/lib/storage.ts`（以 `try/catch` 封装的安全 `localStorage` 读写，键名以 `courseSlug + ':'` 为前缀）。
  - 状态管理：`src/store/plan.ts` 是一个轻量外部状态库（基于 `useSyncExternalStore`），保存 `{ plan: 'full' | 'three' }` 并持久化到 `localStorage` 的 `courseSlug + ':plan'` 键中；定价卡片、吸顶报名按钮与页尾最终 CTA 共用同一方案价格。
  - `src/components/` 中的组件：`Header.tsx`（吸顶导航，常驻读取实时方案价格的报名按钮）、`Hero.tsx`（`VideoFrame.tsx`——封面图、播放图标、时长角标；`PlayModal.tsx`——诚实说明的占位弹窗）、`OutcomeStrip.tsx`、`Curriculum.tsx`（`ModuleAccordion.tsx`）、`Instructor.tsx`、`Results.tsx`（`ResultCard.tsx`）、`Pricing.tsx`（`PlanToggle.tsx`、`IncludedList.tsx`）、`Guarantee.tsx`、`Faq.tsx`、`FinalCta.tsx`、`Footer.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`。由 `src/pages/Home.tsx` 组合拼装。
  - 首次构建前，使用 `curl -L -o` 按指定文件名将「素材」下所列全部图片下载至 `public/images/`。构建过程本身绝不发起任何网络请求。
  - 按「素材」章节说明编写 `public/favicon.svg`。`index.html` 设置 `lang="zh-CN"`、`<meta name='theme-color' content='#FAF6EE'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[COURSE] — 从零学会[TOPIC]</title>`。
  - 按「素材」章节要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 目录包含 `index.html`、带哈希值的 JS/CSS、`woff2` 字体、`favicon.svg` 及六张图片，总体积控制在 10 MB 以内。

## 变量
- [COURSE] — 课程名称（默认："微游工坊"）。虚构课程标题，用于页面标题、首屏、页眉、页脚、`localStorage` 键名及报名按钮（「立即报名 — $[PRICE]」）。切勿使用真实课程名。
- [TOPIC] — 课程教授内容（默认："从零亲手制作迷你 2D 小游戏"）。一句概括所学技能的简短表述，用于驱动首屏承诺、模块标题、两则学员成果与三个 FAQ 回答。须保持对零基础学习者真实友好（无需任何前置经验）。
- [INSTRUCTOR] — 主讲人（默认："林致远"）。虚构讲师姓名，用于个人简介、视频弹窗（「来自[INSTRUCTOR]的一句话」）、学员成果背景以及页脚署名。切勿使用真实人物姓名。
- [PRICE] — 一次性全款价格（默认："149"）。纯数字形式的全款价格。默认值对应的三期分期方案严格为 3 × $55（总计 $165，明码标示）；若 [PRICE] 变更，则在 `content.ts` 中按三分之一取整加 $16 重新计算分期价格并标明总额。该变量同步驱动定价卡片、吸顶 CTA 与页尾最终 CTA。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/online-course-sales-page（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。若你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签及配图说明；布局、色彩、字体与动效保持不变。
将全部文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/online-course-sales-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
