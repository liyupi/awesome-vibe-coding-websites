> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 财务顾问网站

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
专为独立纯咨询费模式财务顾问 [ADVISOR] 打造的单页网站，执业于 [CITY]，专注领域为 [FOCUS]，规划咨询费率为 $[HOURLY]/小时。网站需要在不承诺投资收益的前提下赢得深度信任：包含人像锚定的首屏、示例演算退休计算器（年龄、月投入、假设年化回报 → 示意图表）、大白话费用明细表、三项核心服务、虚构执业资历，以及纯前端确认的初次沟通预约表单。整站为单页 `index.html`，通过锚点区块衔接（`#calculator`、`#fees`、`#services`、`#book`）。每一组测算数字均附带「仅供示意，不构成财务建议」免责声明。全部逻辑在浏览器本地运行，不向任何服务器提交数据。

- 目标受众：45–65 岁临近退休、账户分散在三家前雇主名下的职场人士，以及一直想理清财务却迟迟未动的小微企业主。他们最警惕披着顾问外衣的理财推销员；整个页面必须传递出截然相反的坦诚气质。
- 核心目标：促成初次咨询预约。访客在十秒内即可看到真实亲和的顾问面孔、透明收费承诺与「纯咨询费」原则；两分钟内便会动手试玩计算器并挑好沟通日期。
- 语调风格：质朴、耐心、善用数字。每当提到专业术语便在同一句话里解释清楚。关于复利的冷幽默恰到好处地只出现一次。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/pt-serif (OFL-1.1)、@fontsource-variable/public-sans (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境搭建：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅设一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：配置 `base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部色彩以短横线命名加入 `theme.extend.colors`（`warmwhite`、`mist`、`charcoal-soft`、`ink`、`slate`、`green-deep`、`green-mist`、`brass`、`rule`），并设置 `fontFamily`：`display: ['PT Serif', 'Georgia', 'serif']`，`sans: ['Public Sans Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `10px`，并扩展 `maxWidth: { container: '1080px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/pt-serif/400.css'`、`'@fontsource/pt-serif/700.css'` 与 `'@fontsource-variable/public-sans'`；从入口文件导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型定义的全部文案、费率、假设参数、服务项、资历、FAQ 与图片路径）、`src/lib/brand.ts`（`advisorSlug` 为 `[ADVISOR]` 转小写并将连续非字母数字字符替换为 `'-'`，`emailDomain` 为去除连字符后的 `advisorSlug + '.com'`）、`src/lib/storage.ts`（带 `try/catch` 保护的安全 `localStorage` 读写，键名以 `advisorSlug + ':'` 为前缀）、`src/lib/projection.ts`（纯函数：`project({age, monthly, returnPct})` 按月复利逐年推算至 85 岁余额，并导出假设条件供页面展示）。
  - 状态管理：`src/store/call.ts` 为轻量外部状态仓库（`useSyncExternalStore`），保存 `{ day, name, email, sent }` 并持久化至 `localStorage` 键 `advisorSlug + ':call'`。
  - `src/components/` 中的组件：`Header.tsx`、`Reveal.tsx`（Motion `whileInView` 封装）、`Eyebrow.tsx`、`Footer.tsx`、`Disclaimer.tsx`（全站复用的「仅供示意，不构成财务建议」提示行）；`Hero.tsx`、`Calculator.tsx`（含 `AgeSlider.tsx`、`MonthlySlider.tsx`、`ReturnSlider.tsx`、手写 SVG 的 `ProjectionChart.tsx`）、`Fees.tsx`（`FeeRow.tsx`）、`Services.tsx`（`ServiceCard.tsx`）、`Credentials.tsx`（纯代码绘制的 `CredBadge.tsx`）、`BookCall.tsx`（`DayChips.tsx`、`Confirmed.tsx`）。由 `src/pages/Home.tsx` 组合拼装。
  - 首次构建前，使用 `curl -L -o` 按「素材」中给出的精确文件名将每张图片下载至 `public/images/`。构建过程本身不发起任何网络请求。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html`：设置 `lang="zh-CN"`、`<meta name="theme-color" content="#FBFAF6">`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、`<title>[ADVISOR] — [CITY]独立纯咨询费财务顾问</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 内仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体、`favicon.svg` 与四张图片，总大小控制在 8 MB 以内。

## 变量
- [ADVISOR] — 顾问姓名（默认：「马库斯·贝尔」）。虚构的财务顾问姓名，用于页面标题、首屏、联系邮箱（`hello@` + 去除连字符的 `advisorSlug` + `.com`）以及 `localStorage` 键名前缀。严禁使用真实人物或机构名称。
- [CITY] — 执业城市（默认：「俄勒冈州波特兰」）。事务所所在城市，用于页面标题、首屏标语与页脚，可使用真实城市名。
- [FOCUS] — 专攻领域（默认：「退休规划」）。事务所核心专长，驱动首屏副标题、第一张服务卡片与一条 FAQ，请保持为真实存在的财务规划方向。
- [HOURLY] — 小时费率（默认：「250」）。规划咨询每小时费用（纯数字），驱动费用表首行与透明收费说明文案，建议取值 150–400。
- [CREDIT] — 在页脚保留一枚小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/financial-advisor-website（默认：yes；删除此行即可移除）。

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请按相同长度、语调与结构重写每一句标题、段落、标签与配图描述。布局、色彩、字体与动效严格按规范保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中，并按区块键值组织，便于日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/financial-advisor-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
